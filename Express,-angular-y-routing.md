# Requisistos

Tener instalado Node. O descargarlo del siguiente link:  https://nodejs.org/en/

### Version de paquetes instalados

npm --version

express -- version

### Actualizar Paquetes

Para actualizar node, express y npm siga las instrucciones del siguiente link: http://awebfactory.com.ar/node/482

npm update express -g

npm update -g

**Actualizar Node** https://quizzpot.com/blog/como-actualizar-node-js

# Express, angular y routing

Para la implementacion de express mas angular se utilizara el siguiente tutorial:

https://www.uno-de-piera.com/nodejs-express-4-y-angularjs/

## Creacion Proyeto Express mas angular y routing

### Creacion de un proyecto express.

Creación del proyecto y sus dependencias

    express NombreProyecto
    npm install

Instalación ejs para poder utilizar paginas **html** en lugar de **jade**

    npm install ejs --save

Una ves creado el proyecto deben al nuevo directorio.

    cd NombreProyecto

**Instalación de Dependencias**

Instalcion de Bootstrap y el angular con bower. Se debe acceder al directorio public.  `cd public`. Una ves en este directorio  ejecutar los comandos:

    bower install angular
    bower install angular-route
    bower install bootstrap

Modificar el app.js. esto se da ya que inicialmente el engine de express apunta a paginas .jade y nosotros tenemos que utilizar **html**

Buscar la siguiente linea y replazar por:

    app.set('view engine', 'jade');

Remplazar por:

    app.engine("html", require("ejs").renderFile);
    app.set('view engine', 'html');

Con esto ya se esta diciendo a express que lea paginas html en lugar de jade

Seguido de esto se tiene que modificar las vistas con extencion jade a vistas con extencion html. En el directorio views modificar las siguientes vistas.

Vistas a modificar:

    error.jade         -->          error.html
    index.jade         -->          index.html
    layout.jade        -->          layout.html

**error.html**

    <!DOCTYPE html>
    <html lang="en">
    <head>
        <title></title>
        <meta charset="UTF-8">
        <link href="css/style.css" rel="stylesheet">
    </head>
    <body>
        <h1><%=message%></h1>
        <h2><%=error.status%></h2>
        <div><%=error.stack%></div>
    </body>
    </html>

**index.html**

    <!DOCTYPE html>
    <html lang="en" ng-app="app">
        <head>
            <title><%= title %></title>
            <meta charset="UTF-8">
            <link href="css/style.css" rel="stylesheet">
            <link rel="stylesheet" type="text/css" href="bower_components/bootstrap/dist/css/bootstrap.min.css">
            <script src="bower_components/angular/angular.min.js"></script>
            <script src="bower_components/angular-route/angular-route.min.js"></script>
            <script src="javascripts/app.js"></script>
        </head>
        <body ng-controller="homeCtrl">
            <br>
            <br>
            <div class="container">
                <div ng-view>                
                </div>
            </div>    
        </body>
    </html>

**layout.html**

Cualquier cosa

Ahora tendremos que implementar la funcionalidad de angular para esto dirigirse al siguiente directorio y **public/javascript** y creamos **app.js** o cualquier. esta pagina contiene la programación de angular y debe ser en public ya que express utiliza este directorio para acceder al contenido del proyecto.

###Implementacion Routing

Una ves que tengamos nuestro file **public/javascript/app.js ponemos su contenido.

    var app = angular.module("app", ["ngRoute"]);
    
    app.config(function($routeProvider)
    {
        $routeProvider.when("/", {
            templateUrl : "templates/home.html",
            controller : "homeCtrl"
        })
        .when("/login", {
            templateUrl : "templates/login.html",
            controller : "loginCtrl"
        })
        .when("/profile", {
        templateUrl: "templates/profile.html",
        controller: "profileCtrl"
        })
        .otherwise({ redirectTo : "/" });
    })
    
    app.controller('homeCtrl', ['$scope', function($scope)
    {
    $scope.saludo = "Hola desde la home"; 
    }]);
    
    app.controller('loginCtrl', ['$scope', 'loginService', function($scope, loginService)
    {
    $scope.saludo = "Hola desde login"; 
    $scope.login = function(user)
    {
    loginService.login('email='+user.email+'&password='+user.password).then(function(result)
            {
                alert(JSON.stringify(result));
            });
    }
    }]);
    
    app.controller('profileCtrl', ['$scope', function($scope)
    {
    $scope.saludo = "Hola desde profile"; 
    }]);
    
    app.service('loginService', ['$http', function($http)
    {
        var obj = {};
        $http.defaults.headers.post["Content-Type"] = "application/x-www-form-urlencoded";
        obj.login = function(user)
        {
            return $http.post('/login', user).then(function(results) 
            {
                return results;
            });
        }  
        return obj;
    }]);

Listo ahora se tendra que crear la estructura del routing. Para esto en public creamos la carpeta templates. Quedando de la siguiente manera **public/templates** En este direcctorio se debera crear crear el contenido del routing. 

    home.html
    login.html
    profile.html

Recuerden que el contenido varia en funcion de lo que se desee.


Una ves que se tenga eso. Modificar cada elemento

**home.html**

    <div class="row">
        <p>{{saludo}}</p>
        <a class="btn btn-primary col-md-12" ng-href="#login">Go login</a>
    </div>

**login.html**

    <!--http://bootsnipp.com/snippets/featured/compact-login-form-bs-3-->
    <div class="row">
    <div class="col-md-4 col-md-offset-4">
    <div class="panel panel-default">
        <div class="panel-heading">
        <h3 class="panel-title">Please sign in</h3>
    </div>
        <div class="panel-body">
        <form accept-charset="UTF-8" role="form">
                <fieldset>
            <div class="form-group">
            <input class="form-control" placeholder="E-mail" ng-model="user.email" type="text">
        </div>
        <div class="form-group">
        <input class="form-control" placeholder="Password" ng-model="user.password" 
        type="password">
        </div>
        <div class="checkbox">
            <label>
            <input name="remember" type="checkbox" value="Remember Me"> Remember Me
            </label>
            </div>
        <input class="btn btn-lg btn-success btn-block" type="button" ng-click="login(user)" 
        value="Login">
        </fieldset>
            </form>
        </div>
    </div>
    </div>
    </div>

**profile.html**

    <div class="row">
        <p>{{saludo}}</p>
        <a class="btn btn-primary col-md-12" ng-href="#">Go home</a>
    </div>

ejecutar **npm start** para correr el proyecto

Proyecto subido con nombre **NodeAngular** revisar el git