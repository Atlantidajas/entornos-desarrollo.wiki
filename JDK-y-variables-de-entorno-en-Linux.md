Instalación JDK.
1. Actualizamos el índice de la paquetería
`sudo apt-get update`
2. Comprobar si Java no está instalado previamenta
`java -version`
> Aquí si el comando nos reporta
> ***
> The program java can be found in the following packages
> ***
> Quiere decir que no está instalado
3. Proceder con la instalación JDK (Java Development Kit)
Oracle JDK es el JDK oficial, pero, ya no es más porporcionada por Oracle en el paquete que trae por defecto Ubuntu, esto hace que para poder instalar la JDK usando el comando apt-get, debemos realizar unas acciones previas mediante los siguientes comandos.
* `sudo apt-get install python-software-properties`
* `sudo add-apt-repository ppa:webupd8team/java`
* `sudo apt-get update`
* `sudo apt-get install oracle-java8-installer`
Variable entorno JAVA_HOME
> * `sudo update-alternatives --config java`
> * Copio ruta comando anterior
* `sudo nano /etc/environment`
* > En este archivo, agrega la siguiente línea (remplazando TU_RUTA por la ruta que has copiado y añadir al final de linea/jre):
* > `JAVA_HOME="TU_RUTA/jre"`
> * Ahora recarga este archivo
> `source /etc/environment`
4. Comprobamos configuración variable.
* `echo $JAVA_HOME`
5. Configuración variable entorno PATH 
* PENDIENTE DE SEGUIR ESTE TUTORIAL

