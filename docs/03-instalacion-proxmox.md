# 03-instalacion-proxmox

## Objetivo
### Fase 3. Instalación de Proxmox


El objetivo de esta sesion ha sido instalar Proxmox en una maquina Virtual de VirtualBox configurando la Ram, CPU y espacio de disco correctamente y los adaptadores necesarios para la practica (Red Nat y Solo anfitrion). Al instalarlo he tenido que configurar el fichero de interfaces para posteriormente conectarme via web a proxmox.

### Fase 4. Configuración base del nodo 

El objetivo de esta sesion ha sido comprobar que Proxmox tiene una base estable y funcional antes de crear las maquina. He comprobado ver donde se guarda cada cosa, preparar el destino de las copias, comprobar la red, revisar las cuentas y ajustar el reparto de recursos.


## Procedimiento

### Fase 3. Instalación de Proxmox

Paso 1 - Lo primero que he hecho ha sido crear la maquina virtual pve-selva con la iso de Proxmox, configurando 8 GB de RAM, 2CPUs y un disco duro de 80 Gib. Una vez creada he activado la opcion Nested VT-x/AMD-V para permitir la virtualizacion anidada, en paravirtualization interface lo tengo puesto en KVM y el controlador SATA conectado al disco lo he puesto de tipo virtio-scsi.

Paso 2 - En este paso he configurado los dos adaptadores de red, el adaptador 1 es Red NAT (modo promiscuo y dhcp desactivado) para la salida a internet y el adaptador 2 he creado un adaptador de red solo anfitrion (modo promiscuo) con la ip 192.168.56.1. Por ultimo los he activado en la maquina de Proxmox en Virtualbox

Paso 3 - Una vez hecho todo lo anterior, he iniciado la instalacion de Proxmox configurando el hostname, la direccion IP de gestion (En este momento ha sido la de Red NAT para poder instalarlo, mas adelante lo cambio), la puerta de enlace y el servidor DNS.

Paso 4 - Una vez finalizada la instalacion he entrado en el fichero '/etc/network/interfaces' para configurar los bridges vmbr0 y vmbr1, enlazandolos con los adaptadores Red Nat (vmbr0) y solo anfitrion (vmbr1).

Paso 5 - Al aplicar la configuracion anterior, lo ultimo que he hecho ha sido cambiar la IP de gestion a la 192.168.56.5 en el fichero /etc/hosts, ya que antes estaba puesta la ip 10.0.2.15 por la instalacion.

Paso 6 - En este paso poniendo https://192.168.56.5:8006 en el navegador he entrado a mi panel de Proxmox.

### Fase 4. Configuración base del nodo
####  1. Revisa dónde se guardará cada cosa
##### Identifica los discos del nodo
Desde la consola del nodo he ejecutado lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS, findmnt /, pvesm status y df -h para ver donde esta instalado Proxmox. Como la instalacion usa LVM, tambien he ejecutado pvs, vgs y lvs -o lv_name,vg_name,lv_size,segtype,data_percent,metadata_percent para localizar el volumen del sistema y el thin pool.

Dentro de Proxmox el disco es sda de 80 GiB, pero en realidad es el VDI de 80 GiB que es el disco que crea VirtualBox que ocupa espacio en el disco fisico de mi ordenador anfitrion.

Con lsblk y findmnt / veo que sda3 (79,5G) es de LVM y contiene pve-swap (7,7 GiB), pve-root (29,9 GiB, montado en /) y el pool pve-data (29,95 GiB). 

findmnt / muestra /dev/mapper/pve-root, que esta dentro de sda3. 

df -h solo enseña lo montado, no el pool.

Con pvs, vgs y lvs veo un solo volumen fisico en el grupo pve, con 9,88 GiB sin asignar. El Data% (0,00) y Meta% (1,58) del pool es su uso, no el espacio libre. 

| Dispositivo | Tamaño | Particiones o volumenes | Uso | VDI |
|---|---|---|---|---|
| sda | 80 GiB | sda1 (1007K), sda2 (512M, /boot/efi), sda3 (79,5G, LVM) | sda3 es el unico volumen fisico del grupo pve, con 9,88 GiB sin asignar | VDI de 80 GiB de la maquina  |
| pve-root | 29,9 GiB | Volumen ext4 montado en / | 4,2 GiB usados  | VDI de 80 GiB de la maquina  |
| pve-swap | 7,7 GiB | Volumen swap | Swap  | VDI de 80 GiB de la maquina  |
| pve-data | 29,95 GiB | Thin pool | Data% 0,00, Meta% 1,58 | VDI de 80 GiB de la maquina 

##### Relaciona cada almacenamiento con su contenido
En Datacenter → Storage he mirado cada almacenamiento, observando tipo, contenido y
ruta o pool

| Almacenamiento | Backend | Ruta o pool real | Disco que lo sostiene | Contenido habilitado | Espacio disponible |
|---|---|---|---|---|---|
| local | Directory | /var/lib/vz | pve-root (sda3) | Backup, Import, ISO image, Container template | 21,6 GiB libres de 29,3 GiB |
| local-lvm | LVM-thin | Grupo pve, pool data | pve-data (sda3) | Disk image, Container | 29,95 GiB de 29,95 GiB |
| Destino de copias (copias-pi) | Directory | /var/lib/pi-backups | pve-root (sda3), el mismo que local | Backup | 21,6 GiB libres de 29,3 GiB (compartidos con local) |
| copias-disco (disco nuevo) | Directory | /mnt/pve/copias-disco | Disco nuevo sdb (particion sdb1, ext4) | Backup | 18,5 GiB libres de 19,5 GiB |


Los nombres no garantizan el contenido, asi que lo he comprobado, local guarda ISO, plantillas de contenedor y copias, y local-lvm guarda discos de maquinas y contenedores. Que haya dos almacenamientos no significa que haya dos discos: los dos estan en sda3, en el mismo VDI. 

He probado a subir una ISO a el almacenamiento local que lo permite y se puede ver en las capturas que me deja subirla correctamente.

Un pool LVM-thin no sirve para guardar una ISO porque es un almacenamiento de bloques dividido en volumenes que actuan como discos de las maquinas virtuales, no un sistema de archivos con carpetas. Una ISO es un archivo y necesita una ruta.


##### Prepara el destino de las copias
local ya admite copias (Backup), pero esta en pve-root, el mismo volumen que el sistema y las ISO, asi que he preferido crear otra carpeta para las copias. He creado /var/lib/pi-backups porque no existia y con findmnt -T y df -h he comprobado que esta en /dev/mapper/pve-root (el mismo volumen que local). La he registrado en Datacenter → Storage → Add → Directory como copias-pi, con contenido respaldo, solo en mi nodo y sin Shared.

Se puede comprobar en las capturas

Espacio libre del anfitrion: 90 GB. 

He comprobado que tengo suficiente espacio en el disco de mi ordenador, ya que aunque en Proxmox nos diga que el disco (VDI) tiene 80GB no significa que pueda ocupar hasta esa cantidad si el equipo anfitrion no tiene ese espacio disponible en su disco duro fisico, si ocurre esto nuestro sistema pueda caer y es un riesgo muy importante.

Tambien hay que tener en cuenta que si las copias de seguridad se guardan en el mismo disco duro que usamos para nuestro laboratorio, un fallo en el disco provoca que perdamos los discos de nuestras maquinas virtuales y las copias de seguridad.
Por eso es recomendable realizar las copias de seguridad en otro disco duro distinto.

##### Ampliación: añade un segundo disco virtual
He guardado la salida inicial de lsblk, he apagado Proxmox de forma ordenada y he comprobado en VirtualBox que la VM estaba apagada. En Configuracion → Almacenamiento he dejado el VDI de instalacion y he añadido un disco nuevo: pve-datos.vdi de 20 GB.
Se puede comprobar en las capturas que esta añadido.

He arrancado Proxmox y he repetido lsblk. Comparando las dos salidas, el disco nuevo es sdb de 20 GB, lo he identificado por su tamaño. 

En Nodo → Discos he comprobado que aparece sin usar y que no es el del sistema.

En Discos → Directory → Create: Directory he seleccionado solo el disco nuevo sdb, con sistema de archivos ext4, el nombre copias-disco y Add Storage activado. Este paso borra el contenido del disco elegido y crea el sistema de archivos.

Despues, en Datacenter → Storage, he editado copias-disco para que admita backup, limitado a mi nodo y sin Shared.

He comprobado el montaje con lsblk -f, findmnt --mountpoint /mnt/pve/copias-disco, df -h /mnt/pve/copias-disco y pvesm status, /dev/sdb1 (ext4) esta montado en /mnt/pve/copias-disco con 18,5 GiB libres y copias-disco aparece activo. Despues he reiniciado el nodo de forma limpia y he repetido las comprobaciones, se puede comprobar que /dev/sdb1 sigue montado en /mnt/pve/copias-disco y copias-disco sigue activo en pvesm status.

Todo esto se puede comprobar en las capturas.

#### 2. Relaciona las interfaces con tu diseño
Con lo observado en Nodo → System → Network, ip -br addr e ip route he comparado el nodo con mi diagrama. 

Tengo vmbr0 (adaptador Red NAT) con 10.0.2.15/24 y gateway 10.0.2.1, vmbr1 (adaptador solo anfitrion) con 192.168.56.5/24 y DNS 10.0.2.3. 

En el panel veo nic0 (enlazado con vmbr0) y nic1 (enlazado con vmbr1), los dos activos, vmbr0 tiene 10.0.2.15/24 con gateway 10.0.2.1 y vmbr1 tiene 192.168.56.5/24 sin gateway. 

ip -br addr muestra las mismas IP, y ip route muestra la ruta por defecto por 10.0.2.1 en vmbr0 y las redes 10.0.2.0/24 (vmbr0) y 192.168.56.0/24 (vmbr1). 

En mi caso  nic0 es el adaptador 1 (Red NAT) y nic1 es el adaptador 2 (solo anfitrion).

He abierto el panel desde el anfitrion y desde el nodo he ejecutado apt update. Con eso compruebo que el nodo resuelve nombres y tiene salida a internet, porque descarga sin problema de los repositorios de Debian.

Todo esto se puede comprobar en las capturas.


#### 3. Revisa quién puede administrar el nodo
En Datacenter → Permisos he revisado usuarios, grupos y permisos.
 

En mi caso de momento solo uso la cuenta root@pam, que no es una cuenta limitada ya que  tiene administracion completa sobre todo el nodo. No he creado ninguna otra cuenta ni he cambiado sus permisos de momento. Solo se ha creado la cuenta de prueba en el ejericio guiado para comprobar como funcionan los roles y privilegios.

| Cuenta | Donde se utiliza | Rol o permisos | Ambito | Para que la necesito |
|---|---|---|---|---|
| root@pam | Panel de Proxmox | Administracion completa | Instalacion de Proxmox | Preparacion y recuperacion del nodo |
| alumno-lectura@pve | Panel de Proxmox | Ninguno porque le he desasigando el rol al final del ejercicio guiado | Comprobacion de permisos en el ejercicio guiado | Ejercicio de acceso limitado que se ha hecho a continuacion |


##### Ejercicio guiado: crear y probar un acceso limitado
Antes de empezar he dejado abierta mi sesion de administrador, he comprobado que puedo entrar por la consola de VirtualBox y voy a usar una ventana privada para el usuario nuevo.

1. Desde la sesion de administrador he creado la cuenta en Datacenter → Permisos → Usuarios → Añadir. Se llama alumno-lectura, es del dominio Proxmox VE authentication server (pve), tiene una contraseña de laboratorio, esta habilitada y no tiene grupos. Sin darle ningun rol, he iniciado sesion con ella en la ventana privada. Y he comprobado que puede entrar, pero todavia no puede consultar el estado del nodo

2. Despues he creado el rol AulaLectura en Datacenter → Permisos → Roles → Crear, seleccionando solo el privilegio Sys.Audit.

3. He asignado el rol en Datacenter → Permisos → Añadir → Permiso de usuario, con la ruta /nodes/pve-selva, el usuario alumno-lectura@pve, el rol AulaLectura y Propagar desmarcado. No he usado / como ruta para que el permiso afecte solo a mi nodo. Despues en la ventana privada he recargado la pagina, y ahora en Resumen del nodo puedo ver su estado.

4. Para comprobar una operacion permitida y otra denegada, he abierto en dos pestañas de la ventana privada https://192.168.56.5:8006/api2/json/nodes/pve-selva/status y https://192.168.56.5:8006/api2/json/nodes/pve-selva/syslog?limit=1. La primera me devuelve datos del estado del nodo en JSON  y la segunda no devuelve nada porque el rol no tiene Sys.Syslog.

5. Despues he eliminado solo la asignacion de AulaLectura a alumno-lectura, y he recargado la ventana donde he puesto el primer enlace (status). Compruebo que no tiene permisos y ahora no devuelve nada, la cuenta sigue existiendo y puede iniciar sesion, pero ya no esta autorizada para consultar el nodo.

| Cuenta y situacion | Prueba | Resultado previsto | Resultado obtenido y explicacion |
|---|---|---|---|
| alumno-lectura@pve, sin ACL | Iniciar sesion | Permitido, sin acceso al estado del nodo | Permitido. Puedo entrar con la cuenta, pero no puedo consultar el estado del nodo porque todavia no tiene ningun rol asignado. |
| Con AulaLectura en el nodo | Consultar status | Permitido | Permitido. Devuelve los datos del estado del nodo en JSON y en Resumen del nodo veo su estado, porque el rol tiene Sys.Audit en /nodes/pve-selva. |
| Con AulaLectura en el nodo | Consultar syslog | Denegado, HTTP 403 | Denegado. No devuelve nada porque el rol no tiene Sys.Syslog. |
| Tras retirar la asignacion | Consultar status | Denegado, HTTP 403 | Denegado. No devuelve nada porque la cuenta ya no tiene ningun permiso sobre el nodo. |

Esta es la configuracion que he dejado: la cuenta alumno-lectura@pve sigue existiendo, esta habilitada, no tiene grupos y no tiene ninguna asignacion de permisos, asi que puede iniciar sesion pero no puede consultar nada del nodo. El rol AulaLectura (solo Sys.Audit) sigue creado, pero sin asignar a nadie.

#### 4. Ajusta el reparto de recursos
Mi maquina virtual tiene 8 GB de RAM, 2 CPU y 80 GiB. Las maquinas y la plantilla van en local-lvm (29,95 GiB libres), las ISO en local (21,6 GiB libres) y las copias en copias-disco (19,5 GiB, en el disco nuevo).
 
| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | 2 CPU  | 2,0 GiB | 6,2 GiB usados de pve-root | Requsitos minimos recomendados |
| srv-aso | 1 CPU | 1,0 GiB | 8 GiB | Linux sin entorno grafico no consume mucho |
| cli-linux | 2 CPU | 2,0 GiB | 12 GiB | Cliente con entorno grafico consume mas y por eso tiene le he puesto mas recursos |
| Plantillas, ISO, copias y margen | No aplica | 3,0 GiB de margen | Plantilla 6 GiB en local-lvm, ISO 10 GiB en local y copias 15 GiB en copias-disco | He establecido el tamaño segun el espacio que queda, dejando un poco de margen |



## Comandos usados

### Fase 3. Instalación de Proxmox

```bash
ip -br link
ip -br addr

nano /etc/network/interfaces
ifreload -a

nano /etc/hosts

hostnamectl
pveversion
df -h

ip route replace default via 10.0.2.1 dev vmbr0
nano /etc/network/interfaces
ifreload -a
```
### Fase 4. Configuración base del nodo
```bash

lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
pvesm status
df -h
pvs
vgs
lvs -o lv_name,vg_name,lv_size,segtype,data_percent,metadata_percent

mkdir -p /var/lib/pi-backups
findmnt -T /var/lib/pi-backups
df -h /var/lib/pi-backups

## antes del reinicio
lsblk -f
findmnt --mountpoint /mnt/pve/copias-disco
df -h /mnt/pve/copias-disco
pvesm status

## despues de el reincio
lsblk -f
findmnt --mountpoint /mnt/pve/copias-disco
df -h /mnt/pve/copias-disco
pvesm status
```

## Evidencias

### Fase 3. Instalación de Proxmox

Captura de el panel de Proxmox:

![Panel Proxmox](/evidencias/capturas-o-salidas/s03-panel-proxmox.png)


Captura de recursos RAM, almacenamiento, CPUs, opcion Nested VT-x/AMD-V activada y KVM :

![Ram](/evidencias/capturas-o-salidas/s03-ram.png)

![CPUs](/evidencias/capturas-o-salidas/s03-CPUs.png)

![Almacenamiento](/evidencias/capturas-o-salidas/s03-almacenamiento.png)

![KVM](/evidencias/capturas-o-salidas/S03-KVM.png)


Captura de adaptadores y su configuracion:

![Adaptadores Red](/evidencias/capturas-o-salidas/s03-adaptadores-red.png)

![Configuracion Red](/evidencias/capturas-o-salidas/s03-configuracion-red.png)


Salida de comandos pedidos:

![Salida Comandos](/evidencias/capturas-o-salidas/s03-salida-comandos.png)

### Fase 4. Configuración base del nodo
####  1. Revisa dónde se guardará cada cosa
##### Identifica los discos del nodo
Salida del comando lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS:

![Salida lsblk](/evidencias/capturas-o-salidas/s04-lsblk.png)

Salida del comando findmnt /:

![Salida findmnt](/evidencias/capturas-o-salidas/s04-findmnt.png)

Salida del comando pvesm status:

![Salida pvesm](/evidencias/capturas-o-salidas/s04-salida-pvesm.png)

Salida del comando df -h:

![Salida df -h](/evidencias/capturas-o-salidas/s04-salida-df.png)

Salida del comando pvs:

![Salida pvs](/evidencias/capturas-o-salidas/s04-pvs.png)

Salida del comando vgs:

![Salida vgs](/evidencias/capturas-o-salidas/s04-vgs.png)

Salida del comando lvs -o lv_name,vg_name,lv_size,segtype,data_percent,metadata_percent:

![Salida lvs](/evidencias/capturas-o-salidas/s04-lvs.png)


##### Relaciona cada almacenamiento con su contenido

Comprobacion de que puedo subir una ISO en el almacemamiento local, que es el qeu lo admite:

![Subida ISO](/evidencias/capturas-o-salidas/s04-subida-iso.png)

##### Prepara el destino de las copias

Aqui te muestro una captura de la creacion de la carpeta que va a almacenar las copias de seguridad y sus comprobaciones:

![Carpeta Copia](/evidencias/capturas-o-salidas/s04-carpeta-copia.png)

Añado la carpeta al almacenamiento:

![Añadir Copia](/evidencias/capturas-o-salidas/s04-añadir-carpeta.png)

![Añadir Copia-pi](/evidencias/capturas-o-salidas/s04-copia-pi-añadida.png)

Comprobacion pvesm status para ver que la carpeta de la copia esta activa:

![pvesm Copia-pi](/evidencias/capturas-o-salidas/s04-pvesm-copia.png)


##### Ampliación: añade un segundo disco virtual

Te muestro una captura de el comando lsblk inicial y de que he añadido un segundo disco con 20 GB:

![lsblk inicial](/evidencias/capturas-o-salidas/s04-lsblk-segundo-disco.png)

![disco añadido](/evidencias/capturas-o-salidas/s04-disco-añadido.png)

Captura del comando lsblk despues de añadir el disco:

![lsblk disco añadido](/evidencias/capturas-o-salidas/s04-lsblk-despues-disco.png)

Captura de que aparece sdb sin usar en el almacenamiento del nodo:

![sdb nodo](/evidencias/capturas-o-salidas/s04-disco-añadido-panel.png)

Captura de la la creacion de el sistema de archivos en sdb:

![sistema archivos sdb](/evidencias/capturas-o-salidas/s04-crear-directorio.png)

En Datacenter → Storage reviso la entrada creada y  su ruta es /mnt/pve/copias-disco:

![Entrada nuevo disco](/evidencias/capturas-o-salidas/s04-entrada-segundo-disco.png)

Captura de que he editado copias-disco para que admita backup, limitado a mi nodo y sin Shared:

![Edito copia-disco](/evidencias/capturas-o-salidas/s04-edito-backup-2disco.png)


Compruebo que el montaje ha sido correcto con los siguientes comandos:

![salida comandos antes reinicio](/evidencias/capturas-o-salidas/s04-comandos-comprobaciones-antes-reinicio.png)


Compruebo que el montaje ha sido correcto con los siguientes comandos despues de el reinicio:

![salida comandos despues reinicio](/evidencias/capturas-o-salidas/s04-comprobaciones-despues-reinicio.png)

#### 2. Relaciona las interfaces con tu diseño
Captura de  Nodo > System > Network:

![apartado de red panel](/evidencias/capturas-o-salidas/s04-red-panel.png)

Captura de los comandos de red ejecutados:

![salidas comandos de red](/evidencias/capturas-o-salidas/s04-comados-red.png)

Compruebo que el nodo resuelve nombres y accede al repositorio de paquetes autorizado. Se puede ver en la captura que los errores se dan en los paquetes que son de pago, los demas se actualizan correctamente:

![comprobacion de red](/evidencias/capturas-o-salidas/s04-comprobacion-red.png)

#### 3. Revisa quién puede administrar el nodo
Creacion de el usuario alumno-lectura:

![creacion usuario](/evidencias/capturas-o-salidas/s04-agregar-usuario.png)

Inicio sesion con el usuario alumno-lectura en una ventana privada y compruebo que no puede consultar el estado del nodo:

![sesion iniciada](/evidencias/capturas-o-salidas/s04-sesion-iniciada-usuario-lectura.png)

Ahora te muestro la captura de la creacion de el rol solo con privilegio sys.Audit:

![creacion del rol](/evidencias/capturas-o-salidas/s04-creacion-rol.png)

En esta captura te muestro que le añado el rol al usuario en la ruta /nodes/pve-selva:

![asignacion rol](/evidencias/capturas-o-salidas/s04-asignacion-rol.png)

En esta captura compruebo que el usuario ahora puede ver el estado del nodo:

![comprobacion estado](/evidencias/capturas-o-salidas/s04-comprobacion-estado-nodo.png)

En esta captura compruebo que el primer enlace si que me lo abre y se pueden ver los datos en JSON porque tiene permisos de sys.Audit:

![comprobacion permiso sys.audit](/evidencias/capturas-o-salidas/s04-comprobacion-sysaudit.png)

En esta captura compruebo que el segundo enlace no me muestra ningun dato, porque como se puede observar no tiene el privilegio sys.Syslog:

![comprobacion permiso sys.syslog](/evidencias/capturas-o-salidas/s04-comprobacion-syslog.png)

Una vez quitada la asignacion de el rol AulaLectura al usuario, compruebo que en la ventana donde he puesto el primer enlace con status, que ahora no tiene permisos porque se lo he desasignado:

![comprobacion permiso fallido](/evidencias/capturas-o-salidas/s04-fallo-permisos-sysaudit.png)





## Incidencias
### Fase 3. Instalación de Proxmox

En esta sesion he tenido un problema y es que teniendo toda la red configurada correctamente, mi nodo Proxmox no tenia conexion a internet. 
Me he dado cuenta de el fallo y lo que pasaba es que el gateway de la Red Nat estaba mal configurado. Lo tenia puesto en la 10.0.2.2 y he tenido que poner la 10.0.2.1, una vez puesta la gateway correcta he comprobado que ya tenia conexion a internet. Se puede ver en los ultimos conmandos utilizados lo que he hecho para cambiarla, en nano /etc/network/interfaces he cambiado 10.0.2.2 en gateway de vmbr0 por 10.0.2.1
Tambien he actualizado la captura de /etc/network/interfaces ya con la gateway configurada correctamente.

### Fase 4. Configuración base del nodo
Durante esta fase no he tenido ninguna incidencia

## Conclusion
### Fase 3. Instalación de Proxmox

En esta sesion he dejado instalado Proxmox en una maquina virtual en Virtualbox con la asignacion de recursos y adaptadores de red correspondientes para su funcionamiento. Por ultimo, he comprobado que se puede acceder al panel web de gestion de Proxmox.

### Fase 4. Configuración base del nodo
En esta sesión he dejado el nodo Proxmox revisado y listo para empezar a crear máquinas virtuales. He comprobado dónde se guarda cada cosa, he añadido un segundo disco solo para las copias de seguridad, he verificado que la red tiene salida a internet y he probado cómo funcionan los permisos y el reparto de recursos.


[Volver al indice](../README.md)
