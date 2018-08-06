1. Antes de instalar Tomcat
  * [JDK y variables de entorno](https://github.com/Atlantidajas/entornoJava/wiki/JDK-en-Linux)
2. Crear un grupo tomcat
  * `sudo groupadd tomcat`
3. Añadir usuario al grupo
  * `usermod -a -G tomcat nombreUsuarioQueAñadimos` (Aquí añadiré el de mi sistema)
4. Instalación de Tomcat (Descargando la versión binaria y configurando paso a paso)
  * Buscar última versión de Tomcat 8 en web de descargas Tomcat. En sección distribuciones binarias, en la lista núcleo, copiar enlace tar.gz.
  * Ahora cambiar al directorio para archivos temporales, ya que procederemos con la descarga para luego extraerlo a su directorio final.
    * cd /tmp
    * sudo curl -O http://apache.mirrors.ionfish.org/tomcat/tomcat-8/v8.5.5/bin/apache-tomcat-8.5.5.tar.gz
    * cd ..
    * Creo el directorio donde alojaré mi Tomcat
      * `sudo mkdir /opt/tomcat `
    * Extraigo el archivo descargado anterior para ubicarlo en el directorio que cree para alojarlo
      * `sudo tar xzvf apache-tomcat-8*tar.gz -C /opt/tomcat --strip-components=1`
5. Configuración de permisos para el usuario Tomcat
  * El usuario que hemos escogido necesita permisos adecuados para la instalción
    * `cd /opt/tomcat`
    * Le asigno a grupo tomcat los permisos
      * `sudo chgrp -R tomcat /opt/tomcat`
    * Otorgo al grupo Tomacat acceso de lectura al directorio conf y sus contenidos, y ejecute el acceso al directorio,
      * sudo chmod -R g+r conf
      * sudo chmod g+x conf


