
1. Vamos a configuración de Windows.**

2. Abrir el panel de configuración -> Aplicaciones.**

4. Clicar sobre la opción Administrar funciones opcionales.

5. Se verán todas las características adicionales de Windows que tienen instaladas.

6. Agregamos características:
  * Servidor OpenSSH. ( **Instalamos **).
  * cliente OpenSSH. ( **Instalamos** ). ( para que terceras personas puedan acceder a nuestro ordenador ).
> 7. Configurar el servidor SSH para que arranque al iniciar Windows:
>  7-1. Vamos a ejecutador y escribimos: `services.msc`
>  7-2. Localizaremos los servicios **OpenSSH SSH Server** lo marcamos en azul y le damos botón derecho -> propiedades -> Tipo de inicio -> Automático.
>  7-3. Localizaremos los servicios **OpenSSH Authentication Agent** lo marcamos en azul y le damos botón derecho -> propiedades -> Tipo de inicio -> Automático.

8. Comprobar si cliente y servidor están activos:
 * `Get-Service -Name *ssh*`
 
  Aparecerá algo como esto:
> Status      Name           DisplayName
> Running ssh-agent       OpenSSH Authentication Agent
> Running sshd                 OpenSSH SSH Server

9. Configuración estandar de SSH Windows:
  > Se encuentra en la ruta:
>    * C:\ProgramData\ssh\sshd_config 
  Aquí se puede descomentar la linea referente al puerto y asignarle el puerto deseado.
  

10.Configuración del Firewall de Windows:
  > Para tener acceso a nuestro equipo a través de SSH  hay que configurar el Firewall.
 10-1. Abrimos una powershell **como administrador**:
  *  `netsh advfirewall firewall add rule name="SSHD Port" dir=in action=allow protocol=TCP localport=númeroPuertoQueConfiguremos`
  * Borrar la regla del firewall que permitía el tráfico en el puerto 22. Para ello ejecutamos el siguiente comando en la powershell: `netsh advfirewall firewall delete rule name="SSHD Port"`


11. Comprobar por el puerto que escucha SSH:
  * netstat -bano | more
 






