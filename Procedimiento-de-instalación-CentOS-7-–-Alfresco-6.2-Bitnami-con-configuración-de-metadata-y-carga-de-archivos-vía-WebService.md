# Detalles del sistema operativo
* [CentOS 7.9](https://www.osboxes.org/centos/#centos-7-9-info)
* Username: osboxes
* Password: osboxes.org
* Root Account Password: osboxes.org
* VB Guest Additions & VMware Tools: Open-vm-Tools Installed
* Keyboard Layout: US (Qwerty)
* VMware Compatibility: Version 10+


# Instalar la máquina virtual
Se puede generar la máquina virtual en Vmware player o Virtualbox. En ubuntu, usar Virtualbox. Las guías de instalación se encuentran [aquí](https://www.osboxes.org/guide/).

## VMWare
1. Se debe crear una máquina virtual desde cero en VMWare Player, indicando que el OS se instalará posteriormente
2. Se debe escoger el OS CentOS 7, ajustar el disco a 1GB y con único archivo.
3. Una vez creada la máquina virtual se debe eliminar el disco creado y cargar el disco .vmdk del CentOS virtual descargado escogiéndolo como tipo IDE.

## VirtualBox
1. Instalar virtualbox en ubuntu usando
```
sudo apt-get install virtualbox
```
2. Seguir las instrucciones indicadas [aquí](https://www.osboxes.org/guide/). No es necesario utilizar Guest Additions.


# Conexión Modo bridge
Conectar en modo bridge la VM - [How to configure bridge connection](https://www.itzgeek.com/how-tos/mini-howtos/create-a-network-bridge-on-centos-7-rhel-7.html). Esta máquina viene con el bridging module habilitado por defecto.
1. Para configurar la conexión bridge, crear el archivo `/etc/sysconfig/network-scripts/ifcfg-virbr0`. Escribir en él:
```
DEVICE="virbr0"
BOOTPROTO="static"
IPADDR="CENTOS_ADDRESS"
NETMASK="255.255.255.0"
GATEWAY="IP_ROUTER"
DNS1=8.8.8.8
ONBOOT="yes"
TYPE="Bridge"
NM_CONTROLLED="no"
```
   Reemplazar `IP_ROUTER` por la IP del router y `CENTOS_ADDRESS` por la IP estática que desea asignarle.

2. Revisar las conexiones establecidas con `ifconfig`. Para este caso, se detecta una conexión ethernet `enp0s3`. Se reconfigura entonces el archivo  `/etc/sysconfig/network-scripts/ifcfg-enp0s3`:
```
DEVICE=enp0s3
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
NM_CONTROLLED=no
BRIDGE=virbr0
```

3. Finalmente, reiniciar la red:
```
systemctl restart network
```


# Habilitar túnel SSH
[Fuente](https://phoenixnap.com/kb/how-to-enable-ssh-centos-7)
1. Instalar servidor y cleinte SSH:
```
sudo yum –y install openssh-server openssh-clients
```
2. Empezar y añadir el daemon SSH para que arranque con el sistema:
```
sudo systemctl start sshd
sudo systemctl enable sshd
```
3. [Configuración de puerto y firewall](https://phoenixnap.com/kb/how-to-enable-ssh-centos-7) (opcional)


# Detener el actualizador automático
Detener el actualizador automático de CentOs y actualizar manualmente el sistema operativo
Comandos a ejecutar como root:
```
systemctl stop packagekit
yum -y install epel-release
yum -y update
yum install dnf
```


# Instalar Alfresco 5.2e
[La versión de Alfresco community 5.2e es la 201707](https://sourceforge.net/projects/alfresco/files/Alfresco%20201707%20Community/).
1. Como root, descargar la versión 201707:
```
wget -O alfresco-community-installer-201707-linux-x64.bin  'https://sourceforge.net/projects/alfresco/files/Alfresco%20201707%20Community/alfresco-community-installer-201707-linux-x64.bin/download'
```
2. Hacerla ejecutable:
```
chmod +755 alfresco-community-installer-201707-linux-x64.bin
```
3. Ejecutarla:
```
./alfresco-community-installer-201707-linux-x64.bin
```
   * Seleccionar el idioma español
   * Seleccionar la instalación básica
   * Seguir los pasos

4. Una vez finalizada la instalación, se deben limitar los logs de X509ServletFilterBase. Para ello, crear `/opt/alfresco-community/tomcat/shared/classes/alfresco/extension/custom-log4j.properties` y poner dentro:
```
#log4j.logger.org.alfresco.repo.content.transform.TransformerDebug=debug
#log4j.logger.org.alfresco.util.exec.RuntimeExecBootstrapBean=debug
#log4j.logger.org.alfresco.util.exec.RuntimeExec=debug

log4j.logger.org.alfresco.web.scripts.servlet.X509ServletFilterBase=warn
```
Finalmente, reiniciar alfresco:
```
service alfresco restart
```

# Habilitar puertos en firewall
1. Habilitar el puerto 8080 en el firewall:
```
firewall-cmd --zone=public --permanent --add-port=8080/tcp
```
  Más información en este sitio web: ](https://linuxhint.com/open-port-80-centos/)


# Otros
1. Configurar zona horaria para Chile:
```
timedatectl set-timezone America/Santiago
```

# Anexos
7. Aplicar configuracion para aumentar open file limits en SOLR a 65000
```
vim /etc/security/limits.d/498-solr.conf
```
```
solr    hard    nofile  65000
solr    hard    nproc   65000
solr    soft    nofile  65000
solr    soft    nproc   65000
```
8. Descargar desde bitnami el [instalador de Linux para Alfresco Community 201911-15](https://bitnami.com/stack/alfresco/installer)
9. Bajo root, cambiar permisos a 755 al archivo instalador de Alfresco y ejecutar con ./
10. Para aplicar `start/stop/restart` a Alfresco se usa el `ctlscript.sh`:
(en `/opt/alfresco-201911-15` bajo root)

```
./ctlscript.sh (start|stop|restart) – aplica para la plataforma completa
./ctlscript.sh (start|stop|restart) mysql
./ctlscript.sh (start|stop|restart) tomcat
./ctlscript.sh (start|stop|restart) libreoffice
```
* start      - start the service(s)
* stop       - stop  the service(s)
* restart    - restart or start the service(s)

Eso inicia Apache Tomcat y MySQL. Una vez iniciado, se puede ir a la aplicación accediendo a la siguiente URL:
```
http://127.0.0.1/share o http://<ip>/share
```
Se puede ir también desde la página de Bitnami ```http://127.0.0.1 o http://<ip>```

11. Generar el modelo de metadata en Aspecto Model Manager para crear nuevos modelos de metadata (Properties)
* [https://docs.alfresco.com/content-services/community/config/models/](https://docs.alfresco.com/content-services/community/config/models/) 
* [https://docs.alfresco.com/content-services/community/tutorial/model/](https://docs.alfresco.com/content-services/community/tutorial/model/)

12. Configurar SOLR para Cross Language Search https://tfdsimoes.wordpress.com/2017/09/10/solve-alfresco-locale-sensite-on-searches-with-solr6/

13. Eventualmente si se requiere que SOLR se reindexe aplicar los siguientes comandos bajo usuario root (detener ALFRESCO antes de hacer):
```
rm -rf apache-solr/server/solr/alfresco/index.bkp
mv apache-solr/server/solr/alfresco/index apache-solr/server/solr/alfresco/index.bkp
rm -rf apache-solr/server/solr/archive/index.bkp
mv apache-solr/server/solr/archive/index apache-solr/server/solr/archive/index.bkp
rm -rf apache-solr/server/solr/alfrescoModels.bkp/
mv apache-solr/server/solr/alfrescoModels apache-solr/server/solr/alfrescoModels.bkp
rm -rf apache-solr/server/contentstore/_DEFAULT_/db.bkp
mv apache-solr/server/contentstore/_DEFAULT_/db apache-solr/server/contentstore/_DEFAULT_/db.bkp
```

14. Insertar documento con metadata desde la aplicación en Python y verificar si la búsqueda funciona – información con APIs de Alfresco aquí:
* [https://docs.alfresco.com/content-services/community/develop/rest-api-guide/](https://docs.alfresco.com/content-services/community/develop/rest-api-guide/)
* [https://api-explorer.alfresco.com/api-explorer/#/](https://api-explorer.alfresco.com/api-explorer/#/)

15. Para buscar en base a una propiedad custom el formato es con @: ```@ex:CustomProperty6:"Prueba"```

