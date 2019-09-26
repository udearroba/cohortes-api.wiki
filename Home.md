**Cohortes** es un proyecto basado en Node.js que utiliza Loopback 4 como framework para exponer una API que sirve los datos de una base de datos MySQL.

***

**Instalar Node y npm**

Se gestiona los repositorios de la página Node oficial


$ sudo apt-get install curl software-properties-common


$ curl -sL https://deb.nodesource.com/setup_12.x | sudo bash -

***
Luego se realiza la instalación

$ sudo apt-get install nodejs

***
Verificamos las versiones

$ node -v

$ npm -v

***
Para importar la base de datos utilice el script sql para crear la estructutura DDL ubicado en el directorio /doc/ en el archivo cohortes.sql

https://github.com/udearroba/cohortes-api/blob/master/doc/cohortes.sql

Para crear el formulario de curadurias importe el script sql ubicado en el directorio /doc/ en el archivo volcado_cohortes.sql

https://github.com/udearroba/cohortes-api/blob/master/doc/volcado_cohortes.sql

***
Creación de carpetas para clonar proyecto de Github

$ sudo mkdir /var/www/html/site.loopback.udea.edu.co/

***

**Clonar proyecto **

$ cd /var/www/html/site.loopback.udea.edu.co/

https://github.com/udearroba/cohortes-api.git

$ npm run build # hace las construcciones necesarias al proyecto

$ npm run migrate # hace la migración de los repositorios basados en los modelos que hay en LoopBack hacia la base de datos

**Comprobar acceso**

$ npm run start

**entrar a enlace**

http://localhost:3000

y con este verificar que todo esté bien.

