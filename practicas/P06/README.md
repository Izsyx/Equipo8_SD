# Práctica 6 · Gestión de máquinas virtuales en la nube

**Instituto Politécnico Nacional · Escuela Superior de Cómputo**  
**Ingeniería en Sistemas Computacionales · Sistemas Distribuidos · Grupo 7CV1**  
**Ejecución del 6 al 7 de diciembre de 2026**

[Reporte académico en PDF](./reporte/Reporte_Practica_06_Gestion_de_VMs_AWS.pdf)

## Objetivo

Aprovisionar máquinas virtuales con arquitecturas ARM64 y x86-64, configurar su comunicación por red privada y verificar la recuperación de un servidor web a partir de una imagen. Comprobar también la integridad de un archivo subido y descargado desde almacenamiento de objetos.

## Entorno de trabajo

La guía se adaptó de OCI a **AWS, región `us-east-1`**. Se usaron EC2 para las VMs, VPC para la red, EBS y AMI para el respaldo y la recuperación, y S3 para almacenar el archivo de prueba. Los recursos se configuraron desde la consola gráfica. CloudShell se utilizó para establecer las sesiones SSH, configurar servicios y ejecutar pruebas.

Las capturas muestran los estados que se conservaron durante la ejecución. En los pasos iniciales de EC2, la evidencia disponible corresponde a la configuración aplicada y al inventario después del lanzamiento.

## Actividad 1 · Creación de las máquinas virtuales

### 1.1 Creación de la red en VPC

En **VPC → Crear VPC → VPC y más** se configuró un bloque IPv4 `10.0.0.0/16`, una zona de disponibilidad y dos subredes: la pública `10.0.0.0/24` y la privada `10.0.1.0/24`. Se eligió la opción sin NAT Gateway y sin endpoints adicionales. El asistente creó el Internet Gateway y las tablas de rutas. La subred pública quedó con una ruta a Internet y la privada con la ruta local.

La figura 1 permite identificar las dos subredes y las tablas de enrutamiento asociadas en `us-east-1a`.

![Figura 1. Mapa de recursos de la VPC](./evidencias/02-mapa-vpc.jpg)

*Figura 1. Mapa de recursos de la VPC. Fuente: captura de la práctica.*

### 1.2 Lanzamiento de las VMs iniciales

Desde **EC2 → Instancias → Lanzar instancias** se eligió Ubuntu Server 24.04 LTS. Se usó el par de llaves `p6-ssh`, un disco raíz gp3 de 8 GiB por instancia y el modo de créditos de CPU Estándar.

| Instancia | Tipo | Arquitectura | Subred | IPv4 pública |
| --- | --- | --- | --- | --- |
| `vm-web-01` | `t4g.micro` | ARM64 | Pública | Habilitada |
| `vm-backend-01` | `t3.micro` | x86-64 | Privada | Deshabilitada |

La figura 2 muestra el tipo `t4g.micro`, la VPC y la subred pública asignadas a `vm-web-01`.

![Figura 2. Detalles de la instancia web](./evidencias/03-web-detalles.jpg)

*Figura 2. Detalles de la instancia web. Fuente: captura de la práctica.*

La figura 3 muestra que `vm-backend-01` quedó en ejecución, con tipo `t3.micro` y sin dirección pública.

![Figura 3. Detalles del backend sin IPv4 pública](./evidencias/05-backend-sin-ip-publica.jpg)

*Figura 3. Detalles del backend sin IPv4 pública. Fuente: captura de la práctica.*

La figura 4 confirma que la interfaz del backend sólo utiliza una IPv4 privada.

![Figura 4. Interfaz de red de la máquina privada](./evidencias/06-backend-red-privada.jpg)

*Figura 4. Interfaz de red de la máquina privada. Fuente: captura de la práctica.*

Después del lanzamiento se abrió **EC2 → Instancias**. La figura 5 registra los estados de ejecución y las comprobaciones aprobadas de las dos máquinas iniciales.

![Figura 5. Instancias iniciales en ejecución](./evidencias/01-instancias-en-ejecucion.jpg)

*Figura 5. Instancias iniciales en ejecución. Fuente: captura de la práctica.*

### 1.3 Reglas de entrada y corrección del acceso SSH

En **EC2 → Grupos de seguridad → p6-sg-web → Editar reglas de entrada** se dejó TCP 80 desde `0.0.0.0/0` para probar nginx. La opción inicial «Mi IP» había generado una regla IPv6 para SSH, mientras que la VM se administraba mediante IPv4.

La figura 6 registra la configuración inicial, antes de reemplazar el origen de TCP 22.

![Figura 6. Reglas web antes de corregir el origen SSH](./evidencias/04-web-reglas-iniciales-antes-del-ajuste-ssh.jpg)

*Figura 6. Reglas web antes de corregir el origen SSH. Fuente: captura de la práctica.*

Se eliminó esa entrada IPv6 y se creó otra para **SSH, TCP 22**, limitada a la IPv4 de salida de CloudShell con máscara `/32`. Se mantuvo la entrada HTTP.

La figura 7 muestra ambos puertos en la configuración definitiva. Se ocultó la dirección concreta de origen de SSH en la captura para Git.

![Figura 7. Reglas definitivas para HTTP y SSH](./evidencias/33-reglas-web-finales-tcp-22-y-80.jpg)

*Figura 7. Reglas definitivas para HTTP y SSH. Fuente: captura de la práctica.*

### 1.4 Verificación por SSH e instalación de nginx

Se abrió una sesión desde CloudShell con **EC2 Instance Connect** usando el usuario `ubuntu`. Antes de aceptar la primera conexión se comparó la huella SSH con la que mostraba la salida de consola de EC2.

```bash
hostname
lscpu | head -n 12
free -h
df -h /
uname -m
```

En la figura 8, Ubuntu informa la arquitectura `aarch64`, dos CPU visibles y cerca de 904 MiB de memoria utilizable.

![Figura 8. Comprobación del hardware ARM por SSH](./evidencias/07-ssh-hardware-arm.jpg)

*Figura 8. Comprobación del hardware ARM por SSH. Fuente: captura de la práctica.*

Se instaló nginx con APT, se escribió una página de identificación y se habilitó el servicio al arranque.

```bash
sudo apt-get update
sudo apt-get install -y nginx
printf '%s\\n' '<h1>Practica 6 - nginx en AWS EC2</h1><p>IPN - ESCOM - Sistemas Distribuidos</p>' | sudo tee /var/www/html/index.html
sudo systemctl enable --now nginx
systemctl is-active nginx
curl -fsS http://localhost/
```

La figura 9 muestra que el servicio está activo y que la página se puede leer desde la propia instancia.

![Figura 9. Servicio nginx activo dentro de la VM](./evidencias/08-nginx-activo-en-la-vm.jpg)

*Figura 9. Servicio nginx activo dentro de la VM. Fuente: captura de la práctica.*

Para la prueba externa se consultó la IPv4 pública de la VM desde CloudShell. El navegador integrado bloqueó la apertura directa por HTTP, por lo que se registró esta comprobación desde la terminal.

La figura 10 muestra que nginx devolvió `HTTP/1.1 200 OK` y el HTML de la página a un cliente externo.

![Figura 10. Respuesta HTTP pública desde CloudShell](./evidencias/11-nginx-http-200-desde-fuera.jpg)

*Figura 10. Respuesta HTTP pública desde CloudShell. Fuente: captura de la práctica.*

### Preguntas de reflexión

**a) ARM y x86.** La A1.Flex en OCI permite elegir núcleos ARM y memoria. La E2.1.Micro AMD x86 ofrece 1 GB de RAM y capacidad de CPU fraccionaria con ráfagas, por lo que sirve para cargas ligeras. La diferencia observada en el laboratorio AWS será principalmente de arquitectura: ambos tipos micro seleccionados anuncian 2 vCPU y 1 GiB. La cifra observada de memoria utilizable puede ser menor, y el rendimiento real requeriría un benchmark. La cuota ARM refleja una decisión comercial de OCI para fomentar esa arquitectura. La documentación oficial consultada indica actualmente 1,500 OCPU-h y 9,000 GB-h mensuales para A1, frente a los 4 OCPU y 24 GB descritos en el material de la práctica. [OCI Always Free](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) · [Tipos EC2](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html).

**b) HTTP sin regla.** nginx seguiría respondiendo dentro de la VM, pero la solicitud desde el navegador quedaría sin respuesta al bloquearse el ingreso al puerto 80. El modelo de permisos explícitos reduce la superficie expuesta y obliga a decidir qué orígenes pueden llegar a cada servicio.

**c) Diferencias y similitudes respecto a VirtualBox.** En la nube se elige una imagen del catálogo en vez de montar una ISO local, se configura una red del proveedor con rutas y grupos en vez de adaptadores virtuales del equipo, y los recursos se aprovisionan remotamente por API con cuotas y costos. En ambos casos se asignan CPU, RAM y disco virtual, y se administra un sistema invitado con su configuración y aplicaciones.

## Actividad 2 · Comunicación entre máquinas virtuales

### 2.1 Topología y reglas del backend

```mermaid
flowchart TB
    Internet["Internet y CloudShell"] -->|"HTTP 80 y SSH 22"| Gateway["Internet Gateway"]
    subgraph VPC["VPC 10.0.0.0/16"]
        subgraph Publica["Subred pública 10.0.0.0/24"]
            Web["vm-web-01 · 10.0.0.155"]
        end
        subgraph Privada["Subred privada 10.0.1.0/24"]
            Backend["vm-backend-01 · 10.0.1.197"]
            Restaurada["vm-web-02 · 10.0.1.15"]
        end
        Web -->|"Ping, SSH 22 y HTTP 8000"| Backend
        Web -->|"HTTP 80"| Restaurada
    end
    Gateway --> Web
```

Se abrió **EC2 → Grupos de seguridad → p6-sg-backend**. Se permitió SSH y TCP 8000 desde `p6-sg-web`. Para la prueba de ping se añadió ICMP Echo Request desde `10.0.0.0/24`. El backend quedó sin IP pública y sin NAT Gateway. El tráfico de prueba usó las rutas locales.

La figura 11 registra las reglas de ICMP, SSH y TCP personalizado que se usaron para las pruebas de red y del servicio.

![Figura 11. Reglas de entrada del backend](./evidencias/10-backend-reglas-privadas.jpg)

*Figura 11. Reglas de entrada del backend. Fuente: captura de la práctica.*

### 2.2 Ping y acceso SSH privado

Desde `vm-web-01` se comprobó la conectividad ICMP contra la IP privada de la máquina de datos.

```bash
ping -c 4 -W 2 10.0.1.197
```

La figura 12 muestra cuatro paquetes enviados, cuatro recibidos y 0 % de pérdida.

![Figura 12. Prueba ICMP de la VM web al backend](./evidencias/09-ping-al-backend.jpg)

*Figura 12. Prueba ICMP de la VM web al backend. Fuente: captura de la práctica.*

Se estableció la sesión SSH al backend con `ProxyJump` a través de la VM web y una llave temporal, usando la IP privada como destino. Ya en el backend se comprobó la arquitectura y el origen de la conexión.

```bash
hostname
uname -m
ip -br -4 address
echo "$SSH_CONNECTION"
```

La figura 13 identifica la arquitectura `x86_64` y registra `10.0.0.155` como origen de la conexión a `10.0.1.197:22`.

![Figura 13. Sesión SSH en el backend mediante la máquina web](./evidencias/12-ssh-privado-por-la-vm-web.jpg)

*Figura 13. Sesión SSH en el backend mediante la máquina web. Fuente: captura de la práctica.*

### 2.3 Implementación y consulta del servicio SQLite

En la VM privada se creó una base SQLite con dos registros de prueba. Un servidor HTTP en Python expuso una consulta fija de solo lectura en `/muestras` por TCP 8000. Se instaló la unidad `p6-sqlite.service` en systemd y se comprobó el servicio desde el backend.

La figura 14 muestra el estado activo de la unidad y la respuesta JSON obtenida dentro de la propia VM privada.

![Figura 14. Servicio de SQLite activo en el backend](./evidencias/13-servicio-sqlite-backend.jpg)

*Figura 14. Servicio de SQLite activo en el backend. Fuente: captura de la práctica.*

La misma consulta se ejecutó desde la VM web por la IP privada del backend.

```bash
curl -fsS -i http://10.0.1.197:8000/muestras
```

En la figura 15, `vm-web-01` recibe HTTP 200 y los registros «Ensayo de red» y «Consulta remota».

![Figura 15. Consulta de datos desde la VM web hacia el backend](./evidencias/14-consulta-del-frontend-al-backend.jpg)

*Figura 15. Consulta de datos desde la VM web hacia el backend. Fuente: captura de la práctica.*

### Preguntas de reflexión

**a) Base privada.** La VM frontal acepta las solicitudes web, mientras la base admite únicamente tráfico de las máquinas autorizadas. Dar a la base una IP pública permitiría enrutar solicitudes hacia ella si sus reglas lo autorizan y aumentaría el impacto de una configuración errónea. Evitar esa exposición reduce el número de controles que tendrían que fallar para que un tercero alcance el servicio.

**b) Security List y NSG.** En OCI, una Security List afecta a las interfaces de la subred asociada y un NSG agrupa interfaces de recursos por función. La lista sirve para reglas comunes de la subred. El NSG es útil para distinguir servidores web y bases de datos aun si comparten subred. En AWS, el Security Group con estado aplica a interfaces, y la Network ACL sin estado a subredes, así que una ACL restrictiva requiere reglas de retorno explícitas. Las listas de OCI pueden incluir reglas con estado y sin estado. [Seguridad en una VCN](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/securityrules.htm) · [Network ACL en AWS](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html).

**c) Red global y regional.** La VPC de GCP es global y sus subredes son regionales. Esto facilita compartir un modelo de red entre regiones, a cambio de cuidar el alcance de cambios y la circulación de datos. Las redes de AWS, OCI y Azure son regionales. El aislamiento y el control sobre rutas son más explícitos, y conectar regiones exige configurar enlaces, rutas y reglas adicionales. [VPC de Google Cloud](https://cloud.google.com/vpc/docs/vpc).

## Actividad 3 · Respaldo y recuperación

### 3.1 Snapshot manual del disco de arranque

En **EC2 → Instancias → vm-web-01 → Almacenamiento** se identificó el volumen raíz gp3 de 8 GiB. Desde el volumen se abrió **Acciones → Crear instantánea** y se especificó la descripción `p6-backup-manual-vm-web-01-nginx`.

La figura 16 muestra el volumen elegido y el formulario con la descripción de la instantánea.

![Figura 16. Configuración del snapshot manual](./evidencias/15-configuracion-backup-ebs.jpg)

*Figura 16. Configuración del snapshot manual. Fuente: captura de la práctica.*

La figura 17 registra el aviso de AWS tras solicitar el respaldo. Después se consultó el estado de la instantánea.

![Figura 17. Confirmación de creación del snapshot](./evidencias/16-confirmacion-snapshot-ebs.jpg)

*Figura 17. Confirmación de creación del snapshot. Fuente: captura de la práctica.*

La figura 18 confirma que el respaldo manual alcanzó el 100 % y quedó en estado Completado.

![Figura 18. Snapshot de EBS completado](./evidencias/19-snapshot-ebs-completado.jpg)

*Figura 18. Snapshot de EBS completado. Fuente: captura de la práctica.*

### 3.2 Programación del respaldo automático

En **EC2 → Administrador del ciclo de vida** se preparó una política personalizada de snapshots EBS dirigida a un volumen mediante la etiqueta `p6-backup:web-root`. Se definieron dos calendarios en el formulario.

La figura 19 muestra el calendario semanal y la retención de cuatro copias.

![Figura 19. Borrador del calendario semanal](./evidencias/27-borrador-calendario-semanal.jpg)

*Figura 19. Borrador del calendario semanal. Fuente: captura de la práctica.*

La figura 20 muestra el calendario mensual y la retención de doce copias.

![Figura 20. Borrador del calendario mensual](./evidencias/28-borrador-calendario-mensual.jpg)

*Figura 20. Borrador del calendario mensual. Fuente: captura de la práctica.*

La figura 21 registra la revisión del borrador. La política quedó sin crear ni asignar y no se configuró un rol IAM nuevo para este ejercicio.

![Figura 21. Pantalla de revisión del borrador de la política](./evidencias/29-borrador-politica-pendiente-autorizacion.jpg)

*Figura 21. Pantalla de revisión del borrador de la política. Fuente: captura de la práctica.*

### 3.3 Creación de la AMI y lanzamiento de la VM restaurada

En **EC2 → Instancias → vm-web-01 → Acciones → Imagen y plantillas → Crear imagen** se definió `p6-web-nginx-arm64`, con Ubuntu ARM64 y el nginx ya instalado. Se conservó la opción de reiniciar la instancia al crear la imagen.

La figura 22 registra la instancia de origen, el nombre y la descripción de la AMI.

![Figura 22. Formulario de creación de la AMI](./evidencias/17-configuracion-ami-nginx.jpg)

*Figura 22. Formulario de creación de la AMI. Fuente: captura de la práctica.*

La figura 23 registra el aviso que indica que la imagen se estaba preparando.

![Figura 23. Confirmación de creación de la AMI](./evidencias/18-confirmacion-ami.jpg)

*Figura 23. Confirmación de creación de la AMI. Fuente: captura de la práctica.*

En la figura 24 aparece la AMI en la lista de imágenes propias. Una vez disponible, se eligió Lanzar instancia a partir de una AMI.

![Figura 24. AMI privada de la práctica seleccionada](./evidencias/24-ami-privada-disponible.jpg)

*Figura 24. AMI privada de la práctica seleccionada. Fuente: captura de la práctica.*

Para `vm-web-02` se conservó el tipo `t4g.micro`. En **Configuración de red** se seleccionó la subred privada, se deshabilitó la IPv4 pública y se reutilizó `p6-sg-web` para probar nginx desde la VPC.

La figura 25 muestra la AMI seleccionada, la subred privada, el grupo web y la asignación pública deshabilitada.

![Figura 25. Configuración de red de la instancia restaurada](./evidencias/25-restauracion-configuracion-red-privada.jpg)

*Figura 25. Configuración de red de la instancia restaurada. Fuente: captura de la práctica.*

En la figura 26 se observa que EC2 aceptó el lanzamiento de la nueva instancia.

![Figura 26. Confirmación del lanzamiento desde la AMI](./evidencias/26-lanzamiento-vm-restaurada.jpg)

*Figura 26. Confirmación del lanzamiento desde la AMI. Fuente: captura de la práctica.*

La figura 27 muestra que `vm-web-02` quedó en ejecución y recibió `10.0.1.15` como IP privada.

![Figura 27. Resumen de la VM restaurada](./evidencias/30-vm-restaurada-en-subred-privada.jpg)

*Figura 27. Resumen de la VM restaurada. Fuente: captura de la práctica.*

Desde la VM web original se consultó la IP privada de la VM restaurada. No se reinstaló nginx en la instancia de recuperación.

```bash
curl -fsS -i --max-time 8 http://10.0.1.15/
```

La figura 28 muestra que respondió nginx con la página de prueba conservada en la imagen.

![Figura 28. HTTP 200 en la VM restaurada](./evidencias/31-nginx-activo-en-vm-restaurada.jpg)

*Figura 28. HTTP 200 en la VM restaurada. Fuente: captura de la práctica.*

La figura 29 reúne las tres máquinas y muestra que cada una aprobó las tres comprobaciones de EC2.

![Figura 29. Inventario final con las tres instancias verificadas](./evidencias/32-tres-instancias-ec2.jpg)

*Figura 29. Inventario final con las tres instancias verificadas. Fuente: captura de la práctica.*

### 3.4 Configuración de S3 y comprobación del objeto

En **Amazon S3 → Crear bucket** se creó un bucket de uso general en `us-east-1`. Se mantuvo el bloqueo de acceso público y el cifrado predeterminado de S3.

En la figura 30 se muestra el formulario con la región y el tipo de bucket elegidos.

![Figura 30. Configuración del bucket de uso general](./evidencias/20-configuracion-bucket-s3.jpg)

*Figura 30. Configuración del bucket de uso general. Fuente: captura de la práctica.*

La figura 31 muestra el mensaje de creación del bucket, antes de cargar el archivo.

![Figura 31. Confirmación de creación del bucket](./evidencias/21-bucket-s3-creado.jpg)

*Figura 31. Confirmación de creación del bucket. Fuente: captura de la práctica.*

En la VM web se generó un archivo con el nombre del host, la arquitectura y el estado de nginx. Desde la misma VM se subió y descargó usando enlaces firmados temporales para el objeto. Las URLs firmadas no forman parte de la evidencia.

La figura 32 muestra `nginx-estado.txt` dentro del prefijo `evidencia/`.

![Figura 32. Objeto de prueba dentro del bucket privado](./evidencias/23-objeto-en-bucket-s3.jpg)

*Figura 32. Objeto de prueba dentro del bucket privado. Fuente: captura de la práctica.*

Se calcularon los hashes de ambos archivos y se compararon sus bytes.

```bash
sha256sum original.txt descarga.txt
cmp -s original.txt descarga.txt
```

En la figura 33 coinciden los hashes SHA-256, y la comparación confirmó que el archivo descargado era idéntico al original.

![Figura 33. Verificación de integridad del archivo en S3](./evidencias/22-integridad-s3-sha256.jpg)

*Figura 33. Verificación de integridad del archivo en S3. Fuente: captura de la práctica.*

### Preguntas de reflexión

**a) Respaldo de volumen e imagen.** Un respaldo del volumen protege el estado de un disco y permite crear un volumen para recuperar archivos o sustituir el disco. Una imagen incluye el sistema preparado para aprovisionar otra VM y los datos de arranque que el proveedor necesita. Usaría snapshots para puntos periódicos de recuperación y una imagen para replicar una configuración validada.

**b) Recuperación ante desastres.** Para una aplicación crítica establecería, como objetivo de ejemplo, un RPO de 15 minutos y un RTO de una hora. La base tendría respaldo de transacciones o réplica con ese intervalo. Conservaría imágenes de VM, infraestructura versionada y copias protegidas y accesibles desde el sitio de recuperación. En OCI usaría respaldos de volúmenes y objetos replicados donde las reglas de residencia lo permitan. Un calendario semanal por sí solo podría perder hasta una semana de cambios. Haría pruebas de restauración para medir el tiempo real y validar el punto recuperable.

**c) Objetos y bloques.** El almacenamiento de objetos facilita conservar copias con políticas de ciclo de vida, consultar archivos por API y elegir clases según frecuencia de acceso. Las clases frías pueden reducir almacenamiento y añadir costo o demora al recuperar. La durabilidad y disponibilidad dependen de la clase y su redundancia. Los discos en bloque favorecen accesos aleatorios y baja latencia, como los de un sistema de archivos o una base de datos, y suelen aprovisionarse por capacidad y rendimiento. Un disco y sus copias de respaldo cubren necesidades distintas.

## Actividad 4 · Comparativa entre proveedores (20 puntos)

### Tabla 1 · Servicios de VMs

La cuota de mercado corresponde a infraestructura cloud mundial del cuarto trimestre de 2025, incluidos IaaS, PaaS y nube privada alojada. La tabla de precios usa 730 horas de Linux bajo demanda en regiones de EE. UU., sin descuentos, discos, red, IPv4 ni impuestos. Son referencias de cómputo y no cotizaciones para México. Los porcentajes de SLA se aplican bajo las condiciones de cada contrato.

| Criterio | AWS EC2 | Azure VMs | GCP Compute Engine | OCI Compute |
| --- | --- | --- | --- | --- |
| Cuota mundial · Q4 2025 | 28% | 21% | 14% | ~3% |
| Procesador ARM propio | AWS Graviton, por ejemplo Graviton4 | Microsoft Azure Cobalt 100 | Google Axion, por ejemplo C4A | Ampere Altra en A1, diseño de Ampere utilizado por OCI |
| VM pequeña en capa gratuita | Micro elegibles como `t3.micro` y `t4g.micro` según cuenta y plan temporal | `B1s` y alternativas elegibles, hasta 750 h/mes durante la oferta inicial | `e2-micro`, una VM equivalente al mes en regiones elegibles de EE. UU. | `VM.Standard.E2.1.Micro`, 1 GB RAM, hasta dos dentro de Always Free |
| SLA de disponibilidad | 99.5% instancia individual. 99.99% regional en la configuración elegible multi-AZ | 99.9% instancia individual con discos Premium o Ultra elegibles. Hasta 99.99% en varias zonas | 99.9% individual para familias elegibles. Hasta 99.99% en varias zonas, según región y modalidad | 99.9% instancia individual. Hasta 99.99% con despliegue elegible en distintos dominios de disponibilidad, o 99.95% en distintos dominios de fallo para región con un dominio de disponibilidad |
| Costo mensual 2 vCPU y ~8 GB | `t4g.large`, N. Virginia, USD 0.0672/h → **49.06** | `Standard_B2ms`, East US, USD 0.0832/h → **60.74** | `e2-standard-2`, Iowa, USD 0.06701142/h → **48.92** | `A1.Flex` 2 OCPU ARM y 8 GB, tarifa pública de EE. UU. `2 × 0.01 + 8 × 0.0015` USD/h → **23.36** |
| Región en México | México Central, `mx-central-1` | Mexico Central, `mexicocentral` | Querétaro, `northamerica-south1` | Querétaro, `mx-queretaro-1`, y Monterrey, `mx-monterrey-1` |
| Herramienta IaC nativa | AWS CloudFormation | Azure Bicep sobre ARM | Infrastructure Manager, administrado con Terraform | OCI Resource Manager, administrado con Terraform |
| VMs confidenciales | EC2 con AMD SEV-SNP en tipos compatibles. Nitro Enclaves aísla procesos en un enclave | Azure Confidential VMs con AMD SEV-SNP o Intel TDX en familias compatibles | Confidential VM con AMD SEV-SNP o Intel TDX en familias compatibles | Confidential Computing con AMD SEV en formas compatibles |
| Instancias GPU para IA, ejemplos | EC2 P5, NVIDIA H100 | ND H100 v5, NVIDIA H100 | A3, NVIDIA H100 | BM.GPU.H100.8, NVIDIA H100 |
| Kubernetes gestionado | Amazon EKS | Azure Kubernetes Service (AKS) | Google Kubernetes Engine (GKE) | Oracle Kubernetes Engine (OKE) |

**Fuentes de la tabla 1.** [Synergy, mercado mundial Q4 2025](https://www.srgresearch.com/articles/genai-helps-drive-quarterly-cloud-revenues-to-119-billion-as-growth-rate-jumped-yet-again-in-q4) · [Cuota de Oracle en la gráfica de Synergy, reproducida por Statista](https://www.statista.com/chart/18819/worldwide-market-share-of-leading-cloud-infrastructure-service-providers/) · [AWS EC2 precios](https://aws.amazon.com/ec2/pricing/on-demand/) y [tarifa t4g.large](https://cloudparity.io/pricing/aws/t4g.large) · [Azure B2ms Linux East US](https://www.azurespeed.com/AzureVmPricing/Standard_B2ms?region=eastus) · [Google Compute precios](https://cloud.google.com/products/compute/pricing/general-purpose) · [Tarifa OCI A1](https://www.oracle.com/cloud/compute/pricing/) y [equivalencia OCPU/vCPU](https://docs.oracle.com/en-us/iaas/Content/Compute/References/computeshapes.htm).

**Servicios y contratos.** [AWS EC2 Free Tier](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html) · [Azure cuenta gratuita](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/create-free-services) · [GCP capa gratuita](https://cloud.google.com/free/docs/free-cloud-features#compute) · [OCI Always Free](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) · [SLA AWS](https://aws.amazon.com/compute/sla/) · [SLA Microsoft](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1) · [SLA GCP](https://cloud.google.com/compute/sla) · [SLA OCI](https://www.oracle.com/cloud/sla/) · [Azure Cobalt](https://azure.microsoft.com/en-us/blog/azure-cobalt-100-based-virtual-machines-are-now-generally-available/) · [Google Infrastructure Manager](https://cloud.google.com/infrastructure-manager/docs/overview) · [OCI Resource Manager](https://docs.oracle.com/en-us/iaas/Content/ResourceManager/Concepts/resourcemanager.htm) · [OCI Confidential Computing](https://docs.oracle.com/en-us/iaas/Content/Compute/References/confidential_compute.htm).

### Tabla 2 · Tendencias emergentes

| Pregunta | Respuesta investigada |
| --- | --- |
| ¿Qué procesador ARM lanzó Google en 2024? | **Axion**, procesador ARM diseñado por Google. La primera serie de VM en usarlo fue **C4A**, anunciada como disponible en octubre de 2024. [Google Cloud](https://cloud.google.com/blog/products/compute/try-c4a-the-first-google-axion-processor) |
| ¿Qué ventaja ofrece AMD SEV-SNP? | Protege memoria mientras la VM ejecuta datos y verifica su integridad mediante aislamiento por hardware. La atestación permite comprobar la configuración antes de entregar secretos. El cifrado en reposo protege información almacenada, por ejemplo, archivos y discos. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/confidential-computing/confidential-vm-faq-amd) |
| ¿Qué es CoreWeave y cómo creció en 2025–2026? | Es una nube especializada en infraestructura GPU para IA. El aumento de sus despliegues y la demanda de entrenamiento e inferencia impulsaron los ingresos de USD 1,915 millones en 2024 a 5,131 millones en 2025, un 168% de crecimiento. El informe fue publicado en 2026. [CoreWeave 10-K](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000104/crwv-20251231.htm) |
| ¿Qué es OpenTofu y por qué surgió? | Es una bifurcación comunitaria de Terraform tras el cambio de licencia de HashiCorp a BSL. Permite definir recursos de forma declarativa, planear cambios y aplicarlos con proveedores. Su primera versión estable se publicó en enero de 2024. [OpenTofu 1.6](https://opentofu.org/blog/opentofu-is-going-ga/) |
| ¿Cuántas regiones comerciales de los Big 4 existían en México en marzo de 2026? | **Cinco**. Una por AWS, Microsoft y Google, y dos de Oracle. Los cuatro tienen presencia en Querétaro y Oracle tiene una segunda región en Monterrey. [AWS](https://press.aboutamazon.com/2025/1/aws-launches-infrastructure-region-in-mexico) · [Azure](https://learn.microsoft.com/en-us/azure/reliability/regions-list) · [Google Cloud](https://cloud.google.com/blog/products/infrastructure/google-cloud-announces-41st-cloud-region-in-mexico) · [OCI](https://www.oracle.com/cloud/public-cloud-regions/) |
| ¿Qué elegirías para una fintech mexicana? | Propondría AWS México Central, con servicios críticos distribuidos en zonas locales y copias con residencia nacional según requisitos de la organización. Compararía latencia p95 desde México, servicios disponibles, costo de cómputo, discos, egreso y respaldo. Validaría con el área jurídica las reglas aplicables al tipo de entidad y al manejo de datos, junto con accesos, contratos y auditoría. La región facilita la residencia. El cumplimiento depende de la arquitectura y operación. [LFPDPPP](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf) · [Región AWS México](https://press.aboutamazon.com/2025/1/aws-launches-infrastructure-region-in-mexico) |

### Preguntas de análisis

**a) Multicloud.** Tener varios proveedores permite elegir servicios por su capacidad, reducir dependencia contractual y construir una estrategia de recuperación con riesgos distintos. La disponibilidad mejora cuando se diseñan replicación, conmutación y pruebas. El costo crece con la transferencia de datos, redes, controles de identidad duplicados y capacitación. OpenTofu define recursos con proveedores separados y muestra un plan de cambios antes de aplicarlos. Ansible organiza inventarios y ejecuta la configuración de los sistemas invitados mediante playbooks, con independencia del proveedor que aloja las VMs. En una operación pequeña mantendría una nube principal y justificaría cada dependencia externa por requisitos concretos. El 87% del enunciado depende de la encuesta y su muestra. [OpenTofu](https://opentofu.org/docs/) · [Ansible](https://docs.ansible.com/ansible/latest/getting_started/index.html).

**b) Migración a ARM.** Servicios web en Go o Java, microservicios con imágenes multiarquitectura y ciertas cargas de análisis se benefician si cuentan con dependencias ARM y pueden escalar de forma paralela. Los binarios comerciales compilados solo para x86, extensiones nativas sin soporte y aplicaciones que dependen de instrucciones x86 pueden exigir esa arquitectura. Antes de migrar revisaría las dependencias, compilaría para ARM64, haría pruebas de compatibilidad y mediría latencia p95, rendimiento, errores y costo por solicitud con tráfico equivalente. AWS presenta hasta 40% de mejora en relación precio-rendimiento en ciertos casos. El beneficio real depende del desempeño medido en esa carga. [AWS Compute Blog, Graviton](https://aws.amazon.com/blogs/compute/how-potential-performance-upside-with-aws-graviton-helps-reduce-your-costs-further/).

**c) GCP frente a AWS.** GCP ofrece tamaños ajustables en familias compatibles y descuentos automáticos por uso sostenido superiores al 25% del mes para recursos elegibles. El ahorro puede llegar al 30% en algunas familias. La serie E2 de la tabla queda fuera de ese descuento. AWS permite comprometer consumo con Savings Plans o reservar determinados atributos de instancias según modalidad. Los EC2 Instance Savings Plans anuncian hasta 72% de ahorro y Spot hasta 90%, con riesgo de interrupción. Como ejemplo de la tabla de precios de Google, `e2-standard-2` cuesta USD 48.92 al mes sin descuento y alrededor de USD 35.22 con el precio de Compute Flexible CUD de un año, para 730 h. Una startup con demanda variable podría comenzar con GCP E2 o una VM ajustada sin compromiso, o usar AWS Spot para lotes que toleren reinicios. Una empresa con carga base predecible debería cotizar AWS Savings Plans y GCP CUD con la misma región, horas y arquitectura, comprometer solo el piso de consumo y medir el costo total con red y almacenamiento. Los descuentos máximos de catálogo tienen condiciones distintas. [Descuentos de GCP](https://docs.cloud.google.com/compute/docs/sustained-use-discounts) · [Precios GCP](https://cloud.google.com/products/compute/pricing/general-purpose) · [AWS Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/sp-ris.html) · [AWS Spot](https://aws.amazon.com/ec2/spot/).

## Actividad 5 · Ensayo integrador (15 puntos)

### De la consola web a la infraestructura autónoma: cómo la IA está transformando la gestión de VMs en la nube

Administrar infraestructura consistía en elegir servidores, conectarlos a la red, instalar sistemas y atender fallas de forma presencial. Cada cambio dependía de inventarios, procedimientos y horas de trabajo. La virtualización desplazó parte de ese trabajo al software. Una consola web permitió crear una máquina en minutos, repetir configuraciones y asignar recursos sin intervenir directamente en el equipo físico. La infraestructura como código llevó esa idea más lejos. El equipo describe lo que quiere desplegar, revisa cambios con Git y usa herramientas como OpenTofu para aplicar el plan [1]. El patrón ha sido una abstracción progresiva. Primero aprendimos a definir una máquina sin tocar el servidor, luego a reproducir conjuntos de máquinas y redes mediante código. Ahora buscamos expresar objetivos de operación que un sistema pueda supervisar y, bajo condiciones definidas, ajustar.

La inteligencia artificial modifica la infraestructura desde ambos lados. En la demanda, el entrenamiento de modelos grandes requiere acelerar operaciones matriciales y mover datos entre muchas GPUs. La capacidad total depende de la memoria disponible, del ancho de banda de interconexión y del almacenamiento que alimenta a los aceleradores. La inferencia tiene prioridades distintas. Un servicio conversacional debe mantener tiempos de respuesta cuando aumenta el tráfico y puede combinar GPUs con CPUs, enrutamiento y procesamiento por lotes. CoreWeave, especializada en infraestructura de IA, informó ingresos de 5,131 millones de dólares en 2025 frente a 1,915 millones en 2024 [2]. Synergy estimó que el mercado mundial de infraestructura cloud alcanzó 419 mil millones de dólares en 2025 [3]. Las dos cifras describen escalas diferentes, pero juntas muestran por qué los operadores están ampliando y especializando su capacidad.

En la oferta, esa misma capacidad de análisis ayuda a operar máquinas convencionales. Por ejemplo, un equipo puede reunir métricas de CPU, memoria, disco y red, y generar recomendaciones para ajustar el tamaño de las instancias [4]. AIOps aplica analítica a métricas, eventos y registros para agrupar alertas, detectar cambios anómalos y priorizar la revisión de posibles fallas. Una política conservadora puede ampliar un grupo de VMs antes de un pico que se repite cada semana. FinOps complementa esto con una pregunta sobre valor. Reducir el precio por hora puede salir caro si aumenta la latencia, mientras que una VM más cara puede bajar el costo por trabajo completado. El informe de FinOps Foundation de 2025 identifica la medición del uso, el costo y el valor como prioridades al gestionar IA [5]. Por eso elegiría costo por solicitud, latencia p95 y tasa de error como indicadores para evaluar un ajuste.

La automatización gana valor cuando tiene límites verificables. Si un modelo recomienda reducir instancias después de observar tres días tranquilos, el personal debe saber si esos datos representan la demanda mensual y si hubo una falla de monitoreo. Aplicaría primero el cambio a una fracción del tráfico, con métricas y un mecanismo de reversión. Un ajuste reversible dentro de un presupuesto definido se puede automatizar con permisos limitados. Un cambio que afecte respaldos, llaves o reglas de residencia amerita revisión humana. Mantener el historial de propuestas y decisiones permite reconstruir qué ocurrió durante un incidente.

El debate sobre nube soberana añade otra dimensión. Guardar y procesar datos de ciudadanos mexicanos dentro de México ayuda a cumplir objetivos de residencia y permite mantener cargas cerca de sus usuarios. La soberanía también involucra quién administra las llaves, quién tiene acceso operativo, qué jurisdicción rige al proveedor y dónde quedan copias, registros, datos de soporte y telemetría. La ley federal mexicana sobre datos personales en posesión de particulares establece obligaciones para su tratamiento [6]. Para un sistema concreto revisaría cada flujo con el área jurídica y de seguridad. Una organización que contrata una región local aún debe configurar sus respaldos, limitar accesos y comprobar dónde se envían sus datos auxiliares.

Las regiones en Querétaro amplían las opciones de diseñar sistemas con infraestructura en el país. Google abrió su región de Querétaro en diciembre de 2024, y AWS anunció la apertura de México Central en enero de 2025 [7][8]. Para una empresa, esta cercanía puede favorecer aplicaciones interactivas, aunque el efecto debe verificarse con pruebas desde las redes que usan sus clientes. Para un organismo público, disponer de infraestructura local facilita evaluar servicios que manejan información sensible y establecer criterios verificables de residencia. También obliga a pensar en continuidad. Dos zonas pueden proteger frente a ciertos fallos locales. Un incidente regional exige otro sitio o un proceso alternativo de recuperación que respete los requisitos de datos.

En los próximos cinco años, los ingenieros del IPN pueden aportar capacidad para construir y verificar estas soluciones. En ESCOM, la formación en algoritmos, redes y sistemas operativos da una base para entender por qué una recomendación automática funciona o falla. Sobre ella se deben desarrollar habilidades de Linux, IaC, identidad, observabilidad, pruebas de restauración y medición de costos. La experiencia con ARM y x86 ayuda a evaluar compatibilidad, y el conocimiento de contenedores facilita desplegar el mismo servicio en arquitecturas diferentes. También hará falta comunicar decisiones. Una buena explicación técnica debe relacionar los cambios de infraestructura con su efecto en el tiempo de respuesta, el costo y el riesgo.

Entiendo la infraestructura autónoma como una delegación gradual de tareas medibles. Una organización puede usar IA para detectar anomalías y ahorrar trabajo, mientras conserva la responsabilidad sobre objetivos, datos y recuperación. La práctica de desplegar, aislar y restaurar una VM sigue siendo relevante para este futuro. Permite comprender qué recursos están bajo control, obtener evidencias reproducibles y verificar el resultado de una decisión. Esa combinación de fundamentos técnicos y capacidad de evaluación será especialmente valiosa en México, donde la expansión regional abre oportunidades para construir servicios cercanos, operables y sujetos a reglas claras.

## Conclusiones

La comunicación privada entre las dos arquitecturas se comprobó con ping, SSH y una consulta al servicio de datos. La AMI conservó la configuración de nginx y permitió recuperar el servicio en una tercera máquina. La verificación SHA-256 confirmó que el archivo recuperado de S3 coincidía con el original. La asignación de la política automática de respaldo queda pendiente.

## Uso de inteligencia artificial
Durante el desarrollo de la práctica se utilizó ChatGPT como apoyo para adaptar las instrucciones de Oracle Cloud a AWS y revisar los comandos de verificación. También se empleó para organizar las capturas y redactar las explicaciones del reporte.

#### Referencias

1. OpenTofu. (2024). *OpenTofu is going GA*. [Publicación oficial](https://opentofu.org/blog/opentofu-is-going-ga/).
2. CoreWeave. (2026). *Annual report, fiscal year ended December 31, 2025*. [Formulario 10-K en SEC](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000104/crwv-20251231.htm).
3. Synergy Research Group. (2026). *GenAI Helps Drive Quarterly Cloud Revenues to $119 Billion*. [Informe de mercado](https://www.srgresearch.com/articles/genai-helps-drive-quarterly-cloud-revenues-to-119-billion-as-growth-rate-jumped-yet-again-in-q4).
4. Amazon Web Services. (2025). *How potential performance upside with AWS Graviton helps reduce your costs further*. [AWS Compute Blog](https://aws.amazon.com/blogs/compute/how-potential-performance-upside-with-aws-graviton-helps-reduce-your-costs-further/) · [AWS Compute Optimizer, métricas de ajuste](https://docs.aws.amazon.com/compute-optimizer/latest/ug/external-metrics-ingestion.html).
5. FinOps Foundation. (2025). *The State of FinOps Report 2025*. [Informe](https://data.finops.org/2025-report/).
6. Cámara de Diputados del H. Congreso de la Unión. (2025). *Ley Federal de Protección de Datos Personales en Posesión de los Particulares*. [Texto vigente](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf).
7. Google Cloud. (2024). *Google Cloud announces 41st cloud region in Mexico*. [Anuncio oficial](https://cloud.google.com/blog/products/infrastructure/google-cloud-announces-41st-cloud-region-in-mexico).
8. Amazon. (2025). *AWS Launches Infrastructure Region in Mexico*. [Comunicado](https://press.aboutamazon.com/2025/1/aws-launches-infrastructure-region-in-mexico).
