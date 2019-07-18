**Cohortes** es un proyecto basado en Node.js que utiliza Loopback 4 como framework para exponer una API que sirve los datos de una base de datos MySQL.

***

**Instalar Node y npm**

Se gestiona los repositorios de la página Node oficial

$ sudo apt-get install curl software-properties-common
**
$ curl -sL https://deb.nodesource.com/setup_12.x | sudo bash -

Luego se realiza la instalación
</br>
$ sudo apt-get install nodejs

Verificamos las versiones
$ node -v
</br>
$ npm -v

Creación de carpetas para clonar proyecto de Github
$ sudo mkdir /var/www/html/site.loopback.udea.edu.co/

Clonar proyecto 

$ cd /var/www/html/site.loopback.udea.edu.co/
</br>
$ git clone https://github.com/ealejandro101/cohortes.git
</br>
$ npm run build # hace las construcciones necesarias al proyecto
</br>
$ npm run migrate # hace la migración de los repositorios basados en los modelos que hay en LoopBack hacia la base de datos

Comprobar acceso

$ npm run start

entrar a enlace

http://loopback.udea.edu.co:3000

y con este verificar que todo esté bien.

