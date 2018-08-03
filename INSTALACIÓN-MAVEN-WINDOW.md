# Instalar Maven Windows.
1. https://maven.apache.org/download.cgi
2. Descargar archivo zip  binario
3. Descomprimimos en la unidad C (Se creará un directorio con el contenido **apache-maven-???version**)

# Crear variable de entorno sistema para Maven.
1. En Windows -> Configuración -> escribo en el buscador Editar variables entorno del sistema -> hacer click variables entorno.
2. En variables del sistema creamos la variables `M2_HOME`(Importante NO en variables de usuario). A esta le asignaremos la ruta del directorio donde guardamos el directorio descomprimido con anterioridad maven.

# Configurar variable entorno PATH.
 ( Es una variable de entorno del sistema. Esta informa al mismo sobre la ruta de directorios esenciales para el funcionamiento. Añadiré al contenido de esta variable el lugar donde se encuentran los ficheros ejecutables de MAVEN.
1. En variables del sistema, si esta no existiera creamos la variables PATH en caso contrario editaremos (Importante NO en variables de usuario).
2. Dentro de la misma al final de todo contenido añadiremos `%M2_HOME%\bin`

# Comprobar que se ha realizado la instalación correctamente.
1. Reiniciar Windons.
2. En símbolo de sistema ejecutamos el comando `mvn -version`




