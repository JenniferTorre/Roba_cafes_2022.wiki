# [LINUX](#Indice-Linux)
# [WINDOWS](#Indice-Windows)


# Índice-Linux
---------------------------------------------------------------------------------------------------------------------------------------------
[1.Información del sistema](#información-del-sistema) 

[2.Apagar (Reiniciar Sistema o Cerrar Sesión)](#apagar-reiniciar-sistema-o-cerrar-sesión)

[3.Archivos y Directorios](#archivos-y-directorios)

[4.Encontrar archivos](#encontrar-archivos)

[5.Montando un sistema de ficheros](#montando-un-sistema-de-ficheros)

[6.Espacio de Disco](#espacio-de-disco)

[7.Usuarios y Grupos](#usuarios-y-grupos)

[8.Permisos en Ficheros](#permisos-en-ficheros)

[9.Atributos especiales en ficheros](#atributos-especiales-en-ficheros-usa--para-colocar-permisos-y---para-eliminar)

[10.Archivos y Ficheros comprimidos](#archivos-y-ficheros-comprimidos)

[11.Paquetes RPM](#paquetes-rpm-red-hat-fedora-y-similares)

[12.Actualizador de paquetes YUM](#actualizador-de-paquetes-yum-red-hat-fedora-y-similares)

[13.Paquetes Deb](#paquetes-deb-debian-ubuntu-y-derivados)

[14.Actualizador de paquetes APT](#actualizador-de-paquetes-apt-debian-ubuntu-y-derivados)

[15.Ver el contenido de un fichero](#ver-el-contenido-de-un-fichero)

[16.Manipulación de texto](#manipulación-de-texto)

[17.Establecer caracter y conversión de ficheros](#establecer-caracter-y-conversi%C3%B3n-de-ficheros)

[18.Análisis del sistema de ficheros](#an%C3%A1lisis-del-sistema-de-ficheros)

[19.Formatear un sistema de ficheros](#formatear-un-sistema-de-ficheros)

[20.Trabajo con la SWAP](#trabajo-con-la-swap)

[21.Salvas (Backup)](#salvas-backup)

[22.CD-ROM](#cd-rom)

[23.Trabajo con la RED](#trabajo-con-la-red-lany-wi-fi)

[24.Redes de Microsoft Windows](#redes-de-microsoft-windows-samba)

[25.Tablas IP (CORTAFUEGOS)](#tablas-ip-cortafuegos)

[26.Monitoreando y depurando](#monitoreando-y-depurando)

[27.Otros comandos útiles](#otros-comandos-útiles)

[28.COMANDO EXPLICACIÓN](#comando-explicación)

-------------------------------------------------------------------------------------------------------------------------------------------------




## Información del sistema

arch: mostrar la arquitectura de la máquina (1).

uname -m: mostrar la arquitectura de la máquina (2).

uname -r: mostrar la versión del kernel usado.

dmidecode -q: mostrar los componentes (hardware) del sistema.

hdparm -i /dev/hda: mostrar las características de un disco duro.

hdparm -tT /dev/sda: realizar prueba de lectura en un disco duro.

cat /proc/cpuinfo: mostrar información de la CPU.

cat /proc/interrupts: mostrar las interrupciones.

cat /proc/meminfo: verificar el uso de memoria.

cat /proc/swaps: mostrar ficheros swap.

cat /proc/version: mostrar la versión del kernel.

cat /proc/net/dev: mostrar adaptadores de red y estadísticas.

cat /proc/mounts: mostrar el sistema de ficheros montado.

lspci -tv: mostrar los dispositivos PCI.

lsusb -tv: mostrar los dispositivos USB.

date: mostrar la fecha del sistema.

cal 2011: mostrar el almanaque de 2011.

cal 07 2011: mostrar el almanaque para el mes julio de 2011.

date 041217002011.00: colocar (declarar, ajustar) fecha y hora.

clock -w: guardar los cambios de fecha en la BIOS.


## Apagar (Reiniciar Sistema o Cerrar Sesión)

shutdown -h now: apagar el sistema (1).

init 0: apagar el sistema (2).

telinit 0: apagar el sistema (3).

halt: apagar el sistema (4).

shutdown -h hours:minutes &: apagado planificado del sistema.

shutdown -c: cancelar un apagado planificado del sistema.

shutdown -r now: reiniciar (1).

reboot: reiniciar (2).


## Archivos y Directorios

cd /home: entrar en el directorio “home”.

cd ..: retroceder un nivel.

cd ../..: retroceder 2 niveles.

cd: ir al directorio raíz.

cd ~user1: ir al directorio user1.

cd –: ir (regresar) al directorio anterior.

pwd: mostrar el camino del directorio de trabajo.

ls: ver los ficheros de un directorio.

ls -F: ver los ficheros de un directorio.

ls -l: mostrar los detalles de ficheros y carpetas de un directorio.

ls -a: mostrar los ficheros ocultos.

ls *[0-9]*: mostrar los ficheros y carpetas que contienen números.

tree: mostrar los ficheros y carpetas en forma de árbol comenzando por la raíz.(1)

lstree: mostrar los ficheros y carpetas en forma de árbol comenzando por la raíz.(2)

mkdir dir1: crear una carpeta o directorio con nombre ‘dir1’.

mkdir dir1 dir2: crear dos carpetas o directorios simultáneamente (Crear dos directorios a la vez).

mkdir -p /tmp/dir1/dir2: crear un árbol de directorios.

rm -f file1: borrar el fichero llamado ‘file1’.

rmdir dir1: borrar la carpeta llamada ‘dir1’.

rm -rf dir1: eliminar una carpeta llamada ‘dir1’ con su contenido de forma recursiva. (Si lo borro recursivo estoy diciendo que es con su contenido).

rm -rf dir1 dir2: borrar dos carpetas (directorios) con su contenido de forma recursiva.

mv dir1 new_dir: renombrar o mover un fichero o carpeta (directorio).

cp file1: copiar un fichero.

cp file1 file2: copiar dos ficheros al unísono.

cp dir /* .: copiar todos los ficheros de un directorio dentro del directorio de trabajo actual.

cp -a /tmp/dir1 .: copiar un directorio dentro del directorio actual de trabajo.

cp -a dir1: copiar un directorio.

cp -a dir1 dir2: copiar dos directorio al unísono.

ln -s file1 lnk1: crear un enlace simbólico al fichero o directorio.

ln file1 lnk1: crear un enlace físico al fichero o directorio.

touch -t 0712250000 file1: modificar el tiempo real (tiempo de creación) de un fichero o directorio.

file file1: salida (volcado en pantalla) del tipo mime de un fichero texto.

iconv -l: listas de cifrados conocidos.

iconv -f fromEncoding -t toEncoding inputFile >outputFile: crea una nueva forma del fichero de entrada asumiendo que está codificado en fromEncoding y convirtiéndolo a ToEncoding.

find . -maxdepth 1 -name *.jpg -print -exec convert ”{}” -resize 80×60 “thumbs/{}” \;: agrupar ficheros redimensionados en el directorio actual y enviarlos a directorios en vistas de miniaturas (requiere convertir desde ImagemagicK).


## Encontrar archivos

find / -name file1: buscar fichero y directorio a partir de la raíz del sistema.

find / -user user1: buscar ficheros y directorios pertenecientes al usuario ‘user1’.

find /home/user1 -name \*.bin: buscar ficheros con extensión ‘. bin’ dentro del directorio ‘/ home/user1’.

find /usr/bin -type f -atime +100: buscar ficheros binarios no usados en los últimos 100 días.

find /usr/bin -type f -mtime -10: buscar ficheros creados o cambiados dentro de los últimos 10 días.

find / -name \*.rpm -exec chmod 755 ‘{}’ \;: buscar ficheros con extensión ‘.rpm’ y modificar permisos.

find / -xdev -name \*.rpm: Buscar ficheros con extensión ‘.rpm’ ignorando los dispositivos removibles como cdrom, pen-drive, etc.…

locate \*.ps: encuentra ficheros con extensión ‘.ps’ ejecutados primeramente con el command ‘updatedb’.

whereis halt: mostrar la ubicación de un fichero binario, de ayuda o fuente. En este caso pregunta dónde está el comando ‘halt’.

which halt: mostrar la senda completa (el camino completo) a un binario / ejecutable.


## Montando un sistema de ficheros

mount /dev/hda2 /mnt/hda2: montar un disco llamado hda2. Verifique primero la existencia del directorio ‘/ mnt/hda2’; si no está, debe crearlo.

umount /dev/hda2: desmontar un disco llamado hda2. Salir primero desde el punto ‘/ mnt/hda2.

fuser -km /mnt/hda2: forzar el desmontaje cuando el dispositivo está ocupado.

umount -n /mnt/hda2: correr el desmontaje sin leer el fichero /etc/mtab. Útil cuando el fichero es de solo lectura o el disco duro está lleno.

mount /dev/fd0 /mnt/floppy: montar un disco flexible (floppy).

mount /dev/cdrom /mnt/cdrom: montar un cdrom / dvdrom.

mount /dev/hdc /mnt/cdrecorder: montar un cd regrabable o un dvdrom.

mount /dev/hdb /mnt/cdrecorder: montar un cd regrabable / dvdrom (un dvd).

mount -o loop file.iso /mnt/cdrom: montar un fichero o una imagen iso.

mount -t vfat /dev/hda5 /mnt/hda5: montar un sistema de ficheros FAT32.

mount /dev/sda1 /mnt/usbdisk: montar un usb pen-drive o una memoria (sin especificar el tipo de sistema de ficheros).


## Espacio de Disco

df -h: mostrar una lista de las particiones montadas.

ls -lSr |more: mostrar el tamaño de los ficheros y directorios ordenados por tamaño.

du -sh dir1: Estimar el espacio usado por el directorio ‘dir1’.

du -sk * | sort -rn: mostrar el tamaño de los ficheros y directorios ordenados por tamaño.

rpm -q -a –qf ‘%10{SIZE}t%{NAME}n’ | sort -k1,1n: mostrar el espacio usado por los paquetes rpm instalados organizados por tamaño (Fedora, Redhat y otros).

dpkg-query -W -f=’${Installed-Size;10}t${Package}n’ | sort -k1,1n: mostrar el espacio usado por los paquetes instalados, organizados por tamaño (Ubuntu, Debian y otros).


## Usuarios y Grupos

groupadd nombre_del_grupo: crear un nuevo grupo.

groupdel nombre_del_grupo: borrar un grupo.

groupmod -n nuevo_nombre_del_grupo viejo_nombre_del_grupo: renombrar un grupo.

useradd -c “Name Surname ” -g admin -d /home/user1 -s /bin/bash user1: Crear un nuevo usuario perteneciente al grupo “admin”.
useradd user1: crear un nuevo usuario.

userdel -r user1: borrar un usuario (‘-r’ elimina el directorio Home).

usermod -c “User FTP” -g system -d /ftp/user1 -s /bin/nologin user1: cambiar los atributos del usuario.
passwd: cambiar contraseña.

passwd user1: cambiar la contraseña de un usuario (solamente por root).

Chage: El comando chage nos permite configurar el vencimiento de la contraseña de un usuario, así como establecer la caducidad de la cueenta de un usuario. El sistema utiliza esta infrmación para determinar cuándo un usuario debe cambiar su contraseña
    
    La sintáxis es CHAGE [opciones] [usuario]
    
    Opciones de Chage:

    -E [AAAA-(M)M-DD] -> Establece la fecha de caducidad de la cuenta a la fecha introducida
    -d [AAAA-(M)M-DD] -> Días desde el 1 de Enero de 1970 que se cambió la contraseña
    -W [DD]           -> Establecer días de aviso antes de la expiración
    -m [DD]           -> El numero mínimo de días entre el cambio de contraseñas 
    -M [DD]           -> Indica el número de días que la contraseña es válida
    -I [DD]           -> Días desde que expiró la contraseña hasta que la cuenta se bloquee si no 
                         se renueva la contraseña. El valor -1 desactiva esta función

    -Funciones Extras del comando CHAGE:
        - Chage -E -1 -> Deshabilita el vencimiento de la cuenta
        - Chage -m X -M X -> Se cambia la contraseña cada X días
        - Chage -d 0 -> Obligar a cambiar al clave en el próximo acceso
        - Chage -m 0 -M 99999 -I -1 -E -1 -> Deshabilitar por completo la caducidad de la contraseña

pwck: chequear la sintaxis correcta el formato de fichero de ‘/etc/passwd’ y la existencia de usuarios.

grpck: chequear la sintaxis correcta y el formato del fichero ‘/etc/group’ y la existencia de grupos.

newgrp group_name: registra a un nuevo grupo para cambiar el grupo predeterminado de los ficheros creados recientemente.


## Permisos en Ficheros

(Usa ”+” para colocar permisos y ”-” para eliminar)

ls -lh: Mostrar permisos.

ls /tmp | pr -T5 -W$COLUMNS: dividir la terminal en 5 columnas.

chmod ugo+rwx directory1: colocar permisos de lectura ®, escritura (w) y ejecución(x) al propietario (u), al grupo (g) y a otros (o) sobre el directorio ‘directory1’.

chmod go-rwx directory1: quitar permiso de lectura ®, escritura (w) y (x) ejecución al grupo (g) y otros (o) sobre el directorio ‘directory1’.
chown user1 file1: cambiar el dueño de un fichero.

chown -R user1 directory1: cambiar el propietario de un directorio y de todos los ficheros y directorios contenidos dentro.
chgrp group1 file1: cambiar grupo de ficheros.

chown user1:group1 file1: cambiar usuario y el grupo propietario de un fichero.

find / -perm -u+s: visualizar todos los ficheros del sistema con SUID configurado.

chmod u+s /bin/file1: colocar el bit SUID en un fichero binario. El usuario que corriendo ese fichero adquiere los mismos privilegios como dueño.
chmod u-s /bin/file1: deshabilitar el bit SUID en un fichero binario.

chmod g+s /home/public: colocar un bit SGID en un directorio –similar al SUID pero por directorio.

chmod g-s /home/public: desabilitar un bit SGID en un directorio.

chmod o+t /home/public: colocar un bit STIKY en un directorio. Permite el borrado de ficheros solamente a los dueños legítimos.

chmod o-t /home/public: desabilitar un bit STIKY en un directorio.

	
## Atributos especiales en ficheros (Usa ”+” para colocar permisos y ”-” para eliminar)


chattr +a file1: permite escribir abriendo un fichero solamente modo append.

chattr +c file1: permite que un fichero sea comprimido / descomprimido automaticamente.

chattr +d file1: asegura que el programa ignore borrar los ficheros durante la copia de seguridad.

chattr +i file1: convierte el fichero en invariable, por lo que no puede ser eliminado, alterado, renombrado, ni enlazado.

chattr +s file1: permite que un fichero sea borrado de forma segura.

chattr +S file1: asegura que un fichero sea modificado, los cambios son escritos en modo synchronous como con sync.

chattr +u file1: te permite recuperar el contenido de un fichero aún si este está cancelado.

lsattr: mostrar atributos especiales.


## Archivos y Ficheros comprimidos

bunzip2 file1.bz2: descomprime in fichero llamado ‘file1.bz2’.

bzip2 file1: comprime un fichero llamado ‘file1’.

gunzip file1.gz: descomprime un fichero llamado ‘file1.gz’.

gzip file1: comprime un fichero llamado ‘file1’.

gzip -9 file1: comprime con compresión máxima.

rar a file1.rar test_file: crear un fichero rar llamado ‘file1.rar’.

rar a file1.rar file1 file2 dir1: comprimir ‘file1’, ‘file2’ y ‘dir1’ simultáneamente.

rar x file1.rar: descomprimir archivo rar.

unrar x file1.rar: descomprimir archivo rar.

tar -cvf archive.tar file1: crear un tarball descomprimido.

tar -cvf archive.tar file1 file2 dir1: crear un archivo conteniendo ‘file1’, ‘file2′ y’dir1’.

tar -tf archive.tar: mostrar los contenidos de un archivo.

tar -xvf archive.tar: extraer un tarball.

tar -xvf archive.tar -C /tmp: extraer un tarball en / tmp.

tar -cvfj archive.tar.bz2 dir1: crear un tarball comprimido dentro de bzip2.

tar -xvfj archive.tar.bz2: descomprimir un archivo tar comprimido en bzip2

tar -cvfz archive.tar.gz dir1: crear un tarball comprimido en gzip.

tar -xvfz archive.tar.gz: descomprimir un archive tar comprimido en gzip.

zip file1.zip file1: crear un archivo comprimido en zip.

zip -r file1.zip file1 file2 dir1: comprimir, en zip, varios archivos y directorios de forma simultánea.

unzip file1.zip: descomprimir un archivo zip.


## Paquetes RPM (Red Hat, Fedora y similares)

rpm -ivh package.rpm: instalar un paquete rpm.

rpm -ivh –nodeeps package.rpm: instalar un paquete rpm ignorando las peticiones de dependencias.

rpm -U package.rpm: actualizar un paquete rpm sin cambiar la configuración de los ficheros.

rpm -F package.rpm: actualizar un paquete rpm solamente si este está instalado.

rpm -e package_name.rpm: eliminar un paquete rpm.

rpm -qa: mostrar todos los paquetes rpm instalados en el sistema.

rpm -qa | grep httpd: mostrar todos los paquetes rpm con el nombre “httpd”.

rpm -qi package_name: obtener información en un paquete específico instalado.

rpm -qg “System Environment/Daemons”: mostar los paquetes rpm de un grupo software.

rpm -ql package_name: mostrar lista de ficheros dados por un paquete rpm instalado.

rpm -qc package_name: mostrar lista de configuración de ficheros dados por un paquete rpm instalado.

rpm -q package_name –whatrequires: mostrar lista de dependencias solicitada para un paquete rpm.

rpm -q package_name –whatprovides: mostar la capacidad dada por un paquete rpm.

rpm -q package_name –scripts: mostrar los scripts comenzados durante la instalación /eliminación.

rpm -q package_name –changelog: mostar el historial de revisions de un paquete rpm.

rpm -qf /etc/httpd/conf/httpd.conf: verificar cuál paquete rpm pertenece a un fichero dado.

rpm -qp package.rpm -l: mostrar lista de ficheros dados por un paquete rpm que aún no ha sido instalado.

rpm –import /media/cdrom/RPM-GPG-KEY: importar la firma digital de la llave pública.

rpm –checksig package.rpm: verificar la integridad de un paquete rpm.

rpm -qa gpg-pubkey: verificar la integridad de todos los paquetes rpm instalados.

rpm -V package_name: chequear el tamaño del fichero, licencias, tipos, dueño, grupo, chequeo de resumen de MD5 y última modificación.

rpm -Va: chequear todos los paquetes rpm instalados en el sistema. Usar con cuidado.

rpm -Vp package.rpm: verificar un paquete rpm no instalado todavía.

rpm2cpio package.rpm | cpio –extract –make-directories *bin*: extraer fichero ejecutable desde un paquete rpm.

rpm -ivh /usr/src/redhat/RPMS/`arch`/package.rpm: instalar un paquete construido desde una fuente rpm.

rpmbuild –rebuild package_name.src.rpm: construir un paquete rpm desde una fuente rpm.


## Actualizador de paquetes YUM (Red Hat, Fedora y similares)

yum install package_name: descargar e instalar un paquete rpm.

yum localinstall package_name.rpm: este instalará un RPM y tratará de resolver todas las dependencies para ti, usando tus repositorios.

yum update package_name.rpm: actualizar todos los paquetes rpm instalados en el sistema.

yum update package_name: modernizar / actualizar un paquete rpm.

yum remove package_name: eliminar un paquete rpm.

yum list: listar todos los paquetes instalados en el sistema.

yum search package_name: Encontrar un paquete en repositorio rpm.

yum clean packages: limpiar un caché rpm borrando los paquetes descargados.

yum clean headers: eliminar todos los ficheros de encabezamiento que el sistema usa para resolver la dependencia.

yum clean all: eliminar desde los paquetes caché y ficheros de encabezado.


## Paquetes Deb (Debian, Ubuntu y derivados)

dpkg -i package.deb: instalar / actualizar un paquete deb.

dpkg -r package_name: eliminar un paquete deb del sistema.

dpkg -l: mostrar todos los paquetes deb instalados en el sistema.

dpkg -l | grep httpd: mostrar todos los paquetes deb con el nombre “httpd”.

dpkg -s package_name: obtener información en un paquete específico instalado en el sistema.

dpkg -L package_name: mostar lista de ficheros dados por un paquete instalado en el sistema.

dpkg –contents package.deb: mostrar lista de ficheros dados por un paquete no instalado todavía.

dpkg -S /bin/ping: verificar cuál paquete pertenece a un fichero dado.


## Actualizador de paquetes APT (Debian, Ubuntu y derivados)

apt-get install package_name: instalar / actualizar un paquete deb.

apt-cdrom install package_name: instalar / actualizar un paquete deb desde un cdrom.

apt-get update: actualizar la lista de paquetes.

apt-get upgrade: actualizar todos los paquetes instalados.

apt-get remove package_name: eliminar un paquete deb del sistema.

apt-get check: verificar la correcta resolución de las dependencias.

apt-get clean: limpiar cache desde los paquetes descargados.

apt-cache search searched-package: retorna lista de paquetes que corresponde a la serie «paquetes buscados».


## Ver el contenido de un fichero

cat file1: ver los contenidos de un fichero comenzando desde la primera hilera.

tac file1: ver los contenidos de un fichero comenzando desde la última línea.

more file1: ver el contenido a lo largo de un fichero.

less file1: parecido al commando ‘more’ pero permite salvar el movimiento en el fichero así como el movimiento hacia atrás.

head -2 file1: ver las dos primeras líneas de un fichero.

tail -2 file1: ver las dos últimas líneas de un fichero.

tail -f /var/log/messages: ver en tiempo real qué ha sido añadido al fichero.


## Manipulación de texto

cat file1 file2 .. | command <>file1_in.txt_or_file1_out.txt: sintaxis general para la manipulación de texto utilizando PIPE, STDIN y STDOUT.

cat file1 | command( sed, grep, awk, grep, etc…) >result.txt: sintaxis general para manipular un texto de un fichero y escribir el resultado en un fichero nuevo.

cat file1 | command( sed, grep, awk, grep, etc…) » result.txt: sintaxis general para manipular un texto de un fichero y añadir resultado en un fichero existente.

grep Aug /var/log/messages: buscar palabras “Aug” en el fichero ‘/var/log/messages’.

grep ^Aug /var/log/messages: buscar palabras que comienzan con “Aug” en fichero ‘/var/log/messages’

grep [0-9] /var/log/messages: seleccionar todas las líneas del fichero ‘/var/log/messages’ que contienen números.

grep Aug -R /var/log/*: buscar la cadena “Aug” en el directorio ‘/var/log’ y debajo.

sed ‘s/stringa1/stringa2/g’ example.txt: reubicar “string1” con “string2” en ejemplo.txt

sed ‘/^$/d’ example.txt: eliminar todas las líneas en blanco desde el ejemplo.txt

sed ‘/ *#/d; /^$/d’ example.txt: eliminar comentarios y líneas en blanco de ejemplo.txt

echo ‘esempio’ | tr ‘[:lower:]’ ‘[:upper:]’: convertir minúsculas en mayúsculas.

sed -e ‘1d’ result.txt: elimina la primera línea del fichero ejemplo.txt

sed -n ‘/stringa1/p’: visualizar solamente las líneas que contienen la palabra “string1”.


## Establecer caracter y conversión de ficheros

dos2unix filedos.txt fileunix.txt: convertir un formato de fichero texto desde MSDOS a UNIX.

unix2dos fileunix.txt filedos.txt: convertir un formato de fichero de texto desde UNIX a MSDOS.

recode ..HTML <page.txt >page.html: convertir un fichero de texto en html.

recode -l | more: mostrar todas las conversiones de formato disponibles.



## Análisis del sistema de ficheros

badblocks -v /dev/hda1: Chequear los bloques defectuosos en el disco hda1.

fsck /dev/hda1: reparar / chequear la integridad del fichero del sistema Linux en el disco hda1.

fsck.ext2 /dev/hda1: reparar / chequear la integridad del fichero del sistema ext 2 en el disco hda1.

e2fsck /dev/hda1: reparar / chequear la integridad del fichero del sistema ext 2 en el disco hda1.

e2fsck -j /dev/hda1: reparar / chequear la integridad del fichero del sistema ext 3 en el disco hda1.

fsck.ext3 /dev/hda1: reparar / chequear la integridad del fichero del sistema ext 3 en el disco hda1.

fsck.vfat /dev/hda1: reparar / chequear la integridad del fichero sistema fat en el disco hda1.

fsck.msdos /dev/hda1: reparar / chequear la integridad de un fichero del sistema dos en el disco hda1.

dosfsck /dev/hda1: reparar / chequear la integridad de un fichero del sistema dos en el disco hda1.


## Formatear un sistema de ficheros

mkfs /dev/hda1: crear un fichero de sistema tipo Linux en la partición hda1.

mke2fs /dev/hda1: crear un fichero de sistema tipo Linux ext 2 en hda1.

mke2fs -j /dev/hda1: crear un fichero de sistema tipo Linux ext3 (periódico) en la partición hda1.

mkfs -t vfat 32 -F /dev/hda1: crear un fichero de sistema FAT32 en hda1.

fdformat -n /dev/fd0: formatear un disco flooply.

mkswap /dev/hda3: crear un fichero de sistema swap.


## Trabajo con la SWAP

mkswap /dev/hda3: crear fichero de sistema swap.

swapon /dev/hda3: activando una nueva partición swap.

swapon /dev/hda2 /dev/hdb3: activar dos particiones swap.


## Salvas (Backup)

dump -0aj -f /tmp/home0.bak /home: hacer una salva completa del directorio ‘/home’.

dump -1aj -f /tmp/home0.bak /home: hacer una salva incremental del directorio ‘/home’.

restore -if /tmp/home0.bak: restaurando una salva interactivamente.

rsync -rogpav –delete /home /tmp: sincronización entre directorios.

rsync -rogpav -e ssh –delete /home ip_address:/tmp: rsync a través del túnel SSH.

rsync -az -e ssh –delete ip_addr:/home/public /home/local: sincronizar un directorio local con un directorio remoto a través de ssh y de compresión.

rsync -az -e ssh –delete /home/local ip_addr:/home/public: sincronizar un directorio remoto con un directorio local a través de ssh y de compresión.

dd bs=1M if=/dev/hda | gzip | ssh user@ip_addr ‘dd of=hda.gz’: hacer una salva de un disco duro en un host remoto a través de ssh.

dd if=/dev/sda of=/tmp/file1: salvar el contenido de un disco duro a un fichero. (En este caso el disco duro es “sda” y el fichero “file1”).

tar -Puf backup.tar /home/user: hacer una salva incremental del directorio ‘/home/user’.

( cd /tmp/local/ &&tar c . ) | ssh -C user@ip_addr ‘cd /home/share/ &&tar x -p’: copiar el contenido de un directorio en un directorio remoto a través de ssh.

( tar c /home ) | ssh -C user@ip_addr ‘cd /home/backup-home &&tar x -p’: copiar un directorio local en un directorio remoto a través de ssh.

tar cf – . | (cd /tmp/backup ; tar xf – ): copia local conservando las licencias y enlaces desde un directorio a otro.

find /home/user1 -name ‘*.txt’ | xargs cp -av –target-directory=/home/backup/ –parents: encontrar y copiar todos los ficheros con extensión ‘.txt’ de un directorio a otro.

find /var/log -name ‘*.log’ | tar cv –files-from=- | bzip2 >log.tar.bz2: encontrar todos los ficheros con extensión ‘.log’ y hacer un archivo bzip.

dd if=/dev/hda of=/dev/fd0 bs=512 count=1: hacer una copia del MRB (Master Boot Record) a un disco floppy.

dd if=/dev/fd0 of=/dev/hda bs=512 count=1: restaurar la copia del MBR (Master Boot Record) salvada en un floppy.


## CD-ROM

cdrecord -v gracetime=2 dev=/dev/cdrom -eject blank=fast -force: limpiar o borrar un cd regrabable.

mkisofs /dev/cdrom >cd.iso: crear una imagen iso de cdrom en disco.

mkisofs /dev/cdrom | gzip >cd_iso.gz: crear una imagen comprimida iso de cdrom en disco.

mkisofs -J -allow-leading-dots -R -V “Label CD” -iso-level 4 -o ./cd.iso data_cd: crear una imagen iso de un directorio.

cdrecord -v dev=/dev/cdrom cd.iso: quemar una imagen iso.

gzip -dc cd_iso.gz | cdrecord dev=/dev/cdrom –: quemar una imagen iso comprimida.

mount -o loop cd.iso /mnt/iso: montar una imagen iso.

cd-paranoia -B: llevar canciones de un cd a ficheros wav.

cd-paranoia – ”-3”: llevar las 3 primeras canciones de un cd a ficheros wav.

cdrecord –scanbus: escanear bus para identificar el canal scsi.

dd if=/dev/hdc | md5sum: hacer funcionar un md5sum en un dispositivo, como un CD.


## Trabajo con la RED ( LAN y Wi-Fi)

ifconfig eth0: mostrar la configuración de una tarjeta de red Ethernet.

ifup eth0: activar una interface ‘eth0’.

ifdown eth0: deshabilitar una interface ‘eth0’.

ifconfig eth0 192.168.1.1 netmask 255.255.255.0: configurar una dirección IP.

ifconfig eth0 promisc: configurar ‘eth0’en modo común para obtener los paquetes (sniffing).

dhclient eth0: activar la interface ‘eth0’ en modo dhcp.

route -n: mostrar mesa de recorrido.

route add -net 0/0 gw IP_Gateway: configurar entrada predeterminada.

route add -net 192.168.0.0 netmask 255.255.0.0 gw 192.168.1.1: configurar ruta estática para buscar la red ‘192.168.0.0/16’.

route del 0/0 gw IP_gateway: eliminar la ruta estática.

echo “1” >/proc/sys/net/ipv4/ip_forward: activar el recorrido ip.

hostname: mostrar el nombre del host del sistema.

host www.example.com: buscar el nombre del host para resolver el nombre a una dirección ip(1).

nslookup www.example.com: buscar el nombre del host para resolver el nombre a una direccióm ip y viceversa(2).

ip link show: mostar el estado de enlace de todas las interfaces.

mii-tool eth0: mostar el estado de enlace de ‘eth0’.

ethtool eth0: mostrar las estadísticas de tarjeta de red ‘eth0’.

netstat -tup: mostrar todas las conexiones de red activas y sus PID.

netstat -tupl: mostrar todos los servicios de escucha de red en el sistema y sus PID.

tcpdump tcp port 80: mostrar todo el tráfico HTTP.

iwlist scan: mostrar las redes inalámbricas.

iwconfig eth1: mostrar la configuración de una tarjeta de red inalámbrica.

whois www.example.com: buscar en base de datos Whois.


## Redes de Microsoft Windows (SAMBA)

nbtscan ip_addr: resolución de nombre de red bios.

nmblookup -A ip_addr: resolución de nombre de red bios.

smbclient -L ip_addr/hostname: mostrar acciones remotas de un host en windows.


## Tablas IP (CORTAFUEGOS)

iptables -t filter -L: mostrar todas las cadenas de la tabla de filtro.

iptables -t nat -L: mostrar todas las cadenas de la tabla nat.

iptables -t filter -F: limpiar todas las reglas de la tabla de filtro.

iptables -t nat -F: limpiar todas las reglas de la tabla nat.

iptables -t filter -X: borrar cualquier cadena creada por el usuario.

iptables -t filter -A INPUT -p tcp –dport telnet -j ACCEPT: permitir las conexiones telnet para entar.

iptables -t filter -A OUTPUT -p tcp –dport http -j DROP: bloquear las conexiones HTTP para salir.

iptables -t filter -A FORWARD -p tcp –dport pop3 -j ACCEPT: permitir las conexiones POP a una cadena delantera.

iptables -t filter -A INPUT -j LOG –log-prefix “DROP INPUT”: registrando una cadena de entrada.

iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE: configurar un PAT (Puerto de traducción de dirección) en eth0, ocultando los paquetes de salida forzada.

iptables -t nat -A PREROUTING -d 192.168.0.1 -p tcp -m tcp –dport 22 -j DNAT –to-destination 10.0.0.2:22: redireccionar los paquetes diriguidos de un host a otro.


## Monitoreando y depurando

top: mostrar las tareas de linux usando la mayoría cpu.

ps -eafw: muestra las tareas Linux.

ps -e -o pid,args –forest: muestra las tareas Linux en un modo jerárquico.

pstree: mostrar un árbol sistema de procesos.

kill -9 ID_Processo: forzar el cierre de un proceso y terminarlo.

kill -1 ID_Processo: forzar un proceso para recargar la configuración.

lsof -p $$: mostrar una lista de ficheros abiertos por procesos.

lsof /home/user1: muestra una lista de ficheros abiertos en un camino dado del sistema.

strace -c ls >/dev/null: mostrar las llamadas del sistema hechas y recibidas por un proceso.

strace -f -e open ls >/dev/null: mostrar las llamadas a la biblioteca.

watch -n1 ‘cat /proc/interrupts’: mostrar interrupciones en tiempo real.

last reboot: mostrar historial de reinicio.

lsmod: mostrar el kernel cargado.

free -m: muestra el estado de la RAM en megabytes.

smartctl -A /dev/hda: monitorear la fiabilidad de un disco duro a través de SMART.

smartctl -i /dev/hda: chequear si SMART está activado en un disco duro.

tail /var/log/dmesg: mostrar eventos inherentes al proceso de carga del kernel.

tail /var/log/messages: mostrar los eventos del sistema.,


## Otros comandos útiles

apropos …keyword: mostrar una lista de comandos que pertenecen a las palabras claves de un programa; son útiles cuando tú sabes qué hace tu programa, pero de sconoces el nombre del comando.

man ping: mostrar las páginas del manual on-line; por ejemplo, en un comando ping, usar la opción ‘-k’ para encontrar cualquier comando relacionado.

whatis …keyword: muestra la descripción de lo que hace el programa.

mkbootdisk –device /dev/fd0 `uname -r`: crear un floppy boteable.

gpg -c file1: codificar un fichero con guardia de seguridad GNU.

gpg file1.gpg: decodificar un fichero con Guardia de seguridad GNU.

wget -r www.example.com: descargar un sitio web completo.

wget -c www.example.com/file.iso: descargar un fichero con la posibilidad de parar la descargar y reanudar más tarde.

echo ‘wget -c www.example.com/files.iso‘ | at 09:00: Comenzar una descarga a cualquier hora. En este caso empezaría a las 9 horas.

ldd /usr/bin/ssh: mostrar las bibliotecas compartidas requeridas por el programa ssh.

alias hh=’history’: colocar un alias para un commando –hh= Historial.

chsh: cambiar el comando Shell.

chsh –list-shells: es un comando adecuado para saber si tienes que hacer remoto en otra terminal.

who -a: mostrar quien está registrado, e imprimir hora del último sistema de importación, procesos muertos, procesos de registro de sistema, procesos activos producidos por init, funcionamiento actual y últimos cambios del reloj del sistema.

**pg_dump -U** "usuario" : extrae una base de datos PostgreSQL en un archivo de script u otro archivo de almacenamiento.

**keytool** **-import** **-trustcacerts** **-file** " " **-alias** " " **-keystore** " ": utilidad de administración de claves y certificados. Permite a los usuarios administrar sus propios pares de claves pública/privada y los certificados asociados para su uso en la autenticación automática o servicios de autenticación e integridad de datos, utilizando firmas digitales.


## COMANDO EXPLICACIÓN

### EJEMPLO
locate -i archivo	-i  no distingue entre mayúsculas y minúsculas.

locate -i escuela*nota

**Buscará cualquier archivo que contenga la palabra escuela y nota.**


find . -name nombre archivo.txt

/ -type d -name nombre archivo.txt	Buscar archivos y directorios con find.

Busca archivos en el directorio actual

Busca directorios	find . -name notas.txt

/ -type d -name notes.txt
grep palabra a buscar nombre archivo.txt	Buscar dentro de un archivo texto	grep azul notepad.txt

df

df -m	Obtener información sobre el uso del espacio en disco del sistema.

Muestra en % y KB

Muestra en Megabytes	df

df -m

du

du -h	Verificar cuánto espacio ocupa un archivo o un directorio 

En bytes, kilobytes y megabytes	du

du -h

head -n 5 nombredearchivo.txt

tail -n nombredearchivo.txt	head ver primeras líneas

tail ver ultimas líneas	

diff archivo1.txt archivo2.txt	diff compara el contenido de dos archivos línea por línea.
	
Jobs	Muestra todos los trabajos actuales junto con el estados.	

kill [identificación del proceso] PID

ps ux si no se conoce el PID ejecutar 

sigterm (15)

sigkill (9)	Mata procesos	

wget	descarga de archivos	wget enlace de descarga

top	lista de procesos en ejecución	



# Indice-Windows

Para obtener lista de comandos, “Get-Command” seguido de un parámetro específico, con el que se obtendrá información del cmdlet en cuestión. 
Por ejemplo, si escribimos en Powershell “Get-Command *-help*”, vamos a ver una serie de comandos que aceptan el parámetro «-help».
Si le añades, como hemos hecho en el ejemplo, un asterisco a cada lado del parámetro, obtendrás todas las posibles combinaciones que utiliza el cmdlet Get-Command cuando va acompañado de «-help».

«Get-Command -Name <nombre>»: obtenemos un conjunto de comandos que incluyen ese nombre en específico. 

Get-Host: se obtiene la versión de Windows PowerShell que está usando el sistema.

Get-History: se obtiene un historial de todos los comandos que se ejecutaron bajo una sesión de PowerShell y que actualmente se encuentran ejecutándose.

Get-Random: se obtiene un número aleatorio entre 0 y 2.147.483.646.

Get-Service: qué servicios se instalaron en el sistema, para lo que se puede usar el comando que brindará información acerca de los servicios que se están ejecutando y los que ya fueron detenidos.


Get-Service | Where-Object {$_.Status -eq "Running"}
Con esto se logra que se ejecuten los servicios en el sistema. En caso de que se ejecute este comando sin ningún parámetro, se presentará una lista de todos los servicios con sus respectivos estados (“Ejecutándose o “Detenido”, por ejemplo).

Si ya se sabe con exactitud sobre qué comando se desea obtener información, usar Get-Service es bastante más práctico que dirigirse al Panel de Control de Windows y trabajar desde la GUI (interfaz gráfica de usuario) de Windows.

Get-Help
Especialmente muy útil para usuarios novatos en el uso de Powershell, este comando presenta una ayuda básica para conocer más acerca de los cmdlets y sus funciones.

En caso de que estés usando PowerShell desde hace poco tiempo, es muy factible que te encuentres desorientado y con algunas dificultades; en dichas circunstancias, Get-Help va a convertirse en tu guía, puesto que este comando aporta la documentación imprescindible acerca de cmdlets, funciones, comandos y scripts.

De igual forma, su uso no es nada complicado: tan solo hay que escribir «Get-Help» acompañado del cmdlet del que se desean conocer más detalles. Para ejemplificar su uso, podríamos estar buscando más información del cmdlet «Get-Process», en cuyo caso sería suficiente con escribir «Get-Help Get-Process».

Para tener una idea más clara acerca del funcionamiento de Get-Help en Windows PowerShell, con solo ejecutar este comando vamos a ver una descripción junto a una breve explicación sobre cómo utilizarlo.

Get-Date
Para saber de una forma rápida qué día fue en una determinada fecha del pasado, usando este comando se obtendrá el día exacto. Por ejemplo, para saber qué día fue el 20 de mayo de 2009, habría que escribir en Powershell:

“Get-Date 20.05.2009”, ingresando la fecha en formato “dd.mm.aa”. En caso de ejecutar Get-Date solo, nos brindará la fecha y hora actuales.

PS C:\Users\MiguePR> Get-Date
sábado, 27 de julio de 2019 12:00:40
Copy-Item
Con este comando se pueden copiar carpetas o archivos.


Si estás buscando hacer una copia de archivos y directorios en tu unidad de almacenamiento, o si necesitas copiar claves o entradas del registro, Copy-Item es el cmdlet indicado. Tiene un funcionamiento muy parecido al comando «cp» que se incluye en el Símbolo del Sistema, aunque es bastante mejor.

Para esto, se debe usar el comando Copy-Item para copiar y modificar el nombre de elementos usando el mismo comando, con el que se puede establecer un nuevo nombre para dicho elemento. En el caso de que quieras copiar y renombrar el archivo «ProfesionalReview.htm» a «Proyectitosbuenos.txt», escribe:

Copy-Item "C:\Proyectos.htm" -Destination "C:\MyData\Proyectos.txt".
Invoke-Command
En el momento en que quieras ejecutar un script o un comando PowerShell (de forma local o remota, en uno o varios ordenadores), «Invoke-Command» va a ser tu mejor opción. Es simple de utilizar y te ayudará a gestionar ordenadores por lotes.

Es necesario tipear Invoke-Command junto al script o comando con su localización exacta.

Invoke-Expression
Con Invoke-Expression se ejecuta otra expresión o comando. Si te encuentras ingresando una cadena de entrada o una expresión, en primer lugar este comando la va a analizar y a continuación la ejecutará. Sin este comando, la cadena no devuelve ninguna acción. Invoke-Expression solo trabaja a nivel local, a diferencia de Invoke-Command.

Para usar este comando, se debe escribir Invoke-Expression junto con una expresión o comando. Por ejemplo, se podría fijar una variable «$Command» con una orden que señale el cmdlet «Get-Process». Mediante la ejecución del comando “Invoke-Expression $Command”, “Get-Process” va a actuar del mismo modo que un cmdlet en el equipo local.

Del mismo modo, se puede ejecutar una función en un script con el uso de una variable, lo que resulta muy útil si se trabaja con scripts dinámicos.

Invoke-WebRequest
A través de este cmdlet, similar a cURL en Linux, se puede hacer un inicio de sesión, un scraping y la descarga de información relacionada a servicios y páginas web, mientras se trabaja desde la interfaz de PowerShell haciendo el monitoreo de algún sitio web del que se desee obtener esta información.

Para llevar a cabo estas tareas, hay que utilizarlo como Invoke-WebRequest junto a sus parámetros. Con esto, es posible conseguir los enlaces que tiene un sitio web específico con la siguiente sintaxis de ejemplo:



(Invoke-WebRequest –Uri ‘https://wwww.ebay.com’).Links
En este caso, se obtendrían los enlaces del sitio eBay.

Set-ExecutionPolicy
Si bien podemos crear e iniciar scripts (.ps1) desde PowerShell, vamos a encontrarnos limitados debido a cuestiones de seguridad. Sin embargo, esto puede ser modificado a través de la categoría de seguridad empleando el cmdlet Set-ExecutionPolicy.

Solo es necesario tipear Set-ExecutionPolicy junto a una de las cuatro opciones de seguridad para hacer los cambios que se requieren:

Restricted
All Signed
Remote Signed
Unrestricted
Por ejemplo, si queremos establecer el nivel de seguridad restringida, tendríamos que usar:

Set-ExecutionPolicy -ExecutionPolicy Restricted
Get-Item
En caso de que estés buscando información acerca de un elemento con una ubicación concreta, como podría ser un directorio en el disco duro, el comando Get-Item resulta el indicado para esta tarea.

Hay que aclarar que no se obtiene el contenido mismo del elemento, tal como subdirectorios y archivos en una carpeta específica, a no ser que lo solicites de manera explícita.

Del otro lado a Get-Item nos encontramos con el cmdlet Remove-Item, que permite eliminar el elemento especificado.

Remove-Item
En caso de que desees borrar elementos como carpetas, archivos, funciones y variables y claves del registro, Remove-Item será el mejor cmdlet. Lo importante es que ofrece parámetros para introducir y expulsar elementos.

Con el cmdlet Remove-Item puedes remover elementos de localizaciones específicas con el uso de ciertos parámetros. A modo de ejemplo, es posible remover el archivo «Finanzas.txt» empleando el comando siguiente:



Remove-Item "C:\MyData\Finanzas.txt"
Get-Content
Cuando necesites todo lo que incluye en cuanto a contenido un archivo de texto en una ruta concreta, ábrelo y léelo utilizando un editor de textos como el Bloc de Notas. Mediante Windows PowerShell se puede utilizar el comando Get-Content para examinar lo que contiene un archivo sin necesidad de abrirlo.

Por ejemplo, es posible obtener 20 líneas de texto incluidas en el archivo «Proyectos.htm», para lo que puedes escribir:

Get-Content "C:\Proyectos.htm" -TotalCount 20
Este cmdlet es similar al cmdlet Get-Item anterior, pero con el cual podemos obtener lo que incluye el archivo que has indicado. Si ejecutas este comando para un archivo de extensión txt, te revelará íntegramente el texto que incluye dicho archivo. Si lo utilizas en un archivo de imagen png, vas a obtener gran cantidad de datos binarios ilegibles y sin sentido.

Si se utiliza solo, Get-Content no ofrece mucha utilidad. Pero se puede mezclar con cmdlets más específicos con el objetivo de obtener resultados más precisos.

Set-Content
Con este cmdlet es posible almacenar texto en un archivo, algo parecido a lo que se puede hacer con «echo» en el Bash. Si se usa en combinación con el cmdlet Get-Content, se puede ver primero qué es lo que contiene un determinado archivo para posteriormente hacer la copia a otro archivo a través de Set-Content.

Por ejemplo, se puede usar el cmdlet Set-Content para añadir o sustituir lo que contiene un archivo por otro contenido. Por último, se puede combinar con el comando antes mencionado para guardarlo con un nuevo nombre (ejemplo.txt) de la siguiente manera:

Get-Content "C:\Proyectos.htm" -TotalCount 30 | Set-Content "Ejemplo.txt"
Get-Variable
Si estás en PowerShell tratando de utilizar variables, esto podrá ser hecho con el cmdlet Get-Variable, con el que vas a poder visualizar dichos valores. Este comando muestra los valores en una tabla, desde donde se pueden utilizar, incluir y excluir comodines.

Para utilizarlo solo debes escribir “Get-Variable” acompañado de sus parámetros y demás opciones. Por ejemplo, si te gustaría conocer el valor de la variable «descuento» escribe lo siguiente:



Get-Variable -Name "descuento"
Set-Variable
El valor de una variable puede ser establecido, modificado o reinicializado con este cmdlet. Para fijar el valor de la variable del caso anterior, habría que escribir lo siguiente:

Set-Variable -Name "descuento" -Value "Aquí se fija el valor"
Get-Process
A menudo, utilizamos el Administrador de Tareas con el fin de descubrir exactamente qué procesos se están ejecutando en nuestro PC. En PowerShell, cualquier usuario puede saber esto ejecutando este cmdlet, con el que obtendrá la lista de procesos activos en ese momento.

El cmdlet Get-Process tiene cierta semejanza con Get-Service, aunque en este caso ofrece información acerca de los procesos.

Start-Process
Con este cmdlet, Windows PowerShell hace que sea mucho más fácil ejecutar procesos en el equipo.

Por ejemplo, si necesitas usar la calculadora, la podrás abrir de forma rápida y sencilla tipeando lo siguiente:

Start-Process -FilePath “calc” –Verb

Stop-Process
Con este cmdlet puedes detener un proceso, ya sea que haya sido iniciado por ti o por otro usuario.

Siguiendo con el ejemplo de la Calculadora, si deseas interrumpir íntegramente sus procesos en ejecución, escribe lo indicado abajo en PowerShell:

Stop-Process -Name «calc»

Start-Service
Si necesitas comenzar un servicio en el PC, el cmdlet Start-Service es el indicado en este caso, sirviendo de igual modo aunque dicho servicio esté deshabilitado en el PC.

Para iniciar el servicio Windows Search, se usa esta sintaxis:


Start-Service -Name "WSearch"
Stop-Service

Con este comando detienes los servicios que se encuentran en ejecución en el equipo.

Stop-Service -Name "Wsearch"
Con esta orden detendrás el servicio «Windows Search».

Exit

Puedes salir de PowerShell utilizando el comando Exit.

Conclusión acerca de Windows PowerShell
Tal vez parezca que algunos de estos comandos no sirven para mucho, aunque eso ocurre porque son comandos que no se destacan hasta que no se introducen otros parámetros que efectivamente hacen que el PowerShell muestre toda su potencia.

Estos parámetros resultan útiles cuando estás escribiendo tus propios Cmdlets o Scripts light, lo que representa una buena manera de obtener el mayor beneficio de las funciones de PowerShell.

[irp]
Aunque sean comandos a los que recurras esporádicamente, saber cómo funcionan y para qué sirven tiene sus ventajas, teniendo en cuenta que actualmente Microsoft está enfocado en PowerShell más que nunca antes.

Al fin y al cabo, los cmdlets son comandos esenciales que debes conocer si quieres sacar el mayor provecho de Windows PowerShell.

