**Actualizar Api integrando Curaduria**

cd /var/www/html/site.loopback.udea.edu.co/

Clonar desde el repositorio la ultima versión de la Master si no se ha instalado aun la api, con el comando
$ git clone https://github.com/udearroba/cohortes-api

ó

Actualizar desde el repositorio la ultima versión de la Master si ya se encuentra clonado, con el comando
$ git pull git clone https://github.com/udearroba/cohortes-api

Validar que los datos del datasource en /src/datasources/cohortesds.datasource.json estén de la siguiente manera.

{
  "name": "cohortesds",
  "connector": "mysql",
  "url": "mysql://root:123456@localhost/cohortes",
  "host": "localhost",
  "port": 3306,
  "user": "root",
  "password": "123456",
  "database": "cohortes"
}


$ npm run build # hace las construcciones necesarias al proyecto

$ npm run start

entrar a enlace

http://localhost:3000