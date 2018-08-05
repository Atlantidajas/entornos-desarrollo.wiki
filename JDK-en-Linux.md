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



