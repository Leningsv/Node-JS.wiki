## Requisistos

Tener instalado Node. O descargarlo del siguiente link:  https://nodejs.org/en/

### Version de paquetes instalados

npm --version

express -- version

### Actualizar Paquetes

Para actualizar node, express y npm siga las instrucciones del siguiente link: http://awebfactory.com.ar/node/482

npm update express -g

npm update -g

**Actualizar Node** https://quizzpot.com/blog/como-actualizar-node-js

# Express Mas Routing

Para la implementacion de xpress mas angular se utilizara el siguiente tutorial:

https://www.uno-de-piera.com/nodejs-express-4-y-angularjs/

## Creacion Proyeto Express mas angular y routing

### Creacion de un proyecto express.

Creación del proyecto y sus dependencias

   express NombreProyecto
   npm install

Instalacion ejs para poder utilizar paginas **html** en lugar de **jade**

    npm install ejs --save

Una ves creado el proyecto deben al nuevo directorio.

    cd NombreProyecto

Una ves ahi se debe modificar el app.js. esto se da ya que inicialmente ya que el engine en express apunta por defecto a paginas .jade y nosotros tenemos que utilizar **html**

A este tutorial se realizara modificación. Para la instalación del Bootstrap y el angular con bower. Se debe acceder al directorio public.  `cd public`. Una ves en este directorio  ejecutar los comandos:

    bower install angular
    bower install angular-route
    bower install bootstrap