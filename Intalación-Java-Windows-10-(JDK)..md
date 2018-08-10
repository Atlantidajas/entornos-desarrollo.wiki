# Intalación Java (JDK).

Java Development Kit (JDK) Softwere Desarrollo Java.
Aunque es posible instalar la JRE (Java Ejecución Entorno) al tratarse de entorno desarrollo me decanto por el Kit JDK.

## 1. Descargar versión adecuada a sistema operativo desde página oficial Oracle.
- Java SE Development Kit 8 Downloads (Por ser Windows en este caso .exe)
- Aceptamos términos
- Java SE Development Kit 8 Downloads -> En este caso que me ocupa procedo con Windows 64 Bits -> jdk-8u181-windows-x64.exe


## 2. Ejecutamos para proceder instalación de la JDK
- Ejecutable siguiente -> siguiente.
- Podemos ver como se realizó la instalación en el directorio por defecto c:\Program Files\java\jre???(versión).

## 3. Configurar variable entorno JAVA_HOME
( Es una variable de entorno del sistema que le dice al sistema operativo la ruta en la que se encuentra instalado Java. )
- En Windows -> Configuración -> escribo en el buscador Editar variables entorno del sistema -> hacer click variables entorno.
- En variables del sistema creamos la variables JAVA_HOME (Importante NO en variables de usuario).
- Le damos la ruta de nuestra **JDK **( Aunque disponemos de un input para explorar, debemos copiar la ruta de la JDK, ya que es lo que queremos para este caso en concreto. El explorador, no me permite escogerla por defecto, este entiende que debería ser JRE). ejemplo como quedaría la ruta `C:\Program Files\Java\jdk1.8.0_181.`

## 4. Configurar variable entorno PATH
( es una variable de entorno del sistema. Esta informa al mismo sobre la ruta de directorios esenciales para el funcionamiento. Añadiré al contenido de esta variable el lugar donde se encuentran los ficheros ejecutables de Java para su ejecución.
- En variables del sistema, si esta no existiera creamos la variables PATH en caso contrario editaremos (Importante NO en variables de usuario).
- Dentro de la misma al final de todo contenido añadiremos  `%JAVA_HOME%\bin`.

## 5.  Comprobar versión de Java instalada
- En símbolo sistema escribir comando `java -version`
