Virtualizar ambiente de desarrollo en Ubuntu 16.04/LinuxMint 18.0

Paso 1

Instalar VirtualBox 5.1

 Configuración de repositorio
-Modificamos nuestro sources.list agregando el repositorio de Virtualbox
### sudo nano /etc/apt/sources.list
deb http://download.virtualbox.org/virtualbox/debian xenial contrib

-Descargamos e instalamos la llave publica
wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -

Instalación de Virtualbox

-Actualizamos repositorios e instalamos Virtualbox en su versión 5.1 (ultima en este momento)
### sudo apt update
### sudo apt install virtualbox-5.1








