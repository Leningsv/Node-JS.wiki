# Instalacion

## Instalacion Express

### Requisitos

Tener instalado Node.js

### Pasos

**Creacion package.json:** `npm init`

**Instalacion Express:** `npm install --save express`

**Instalacion Jade:** `npm install --save jade`

**Html en Express** https://codeforgeek.com/2015/01/render-html-file-expressjs/

## Instalacion Express Generator

**Sintaxis:** `express NombreProyectoExpress`

### Instalacion Bower

**Sintaxis:** `npm install -g bower`

# Primeros Pasos

##Creacion Servidor

    //--------------Creacion Servidor--------------//
    //Imports
    var express= require('express');
    var app= express();
    var path = require('path');
    //Asignacion Puerto
    app.set('port',process.env.PORT || 3000);

    app.get('/',function (req, res) {
        //Envia Una Pagina Html como respuesta
        res.sendFile(path.join(__dirname+'/views/index.html'));
        //Envia un texto como Respuesta
        //res.send('Hollow Word Express');
    });
    app.listen(app.get('port'),function () {
        console.log('Express is ejecuting press Ctrol-C to terminate')
    });

### Respuesta SendFile

Para Enviar una pagina como respuesta se nesesita importar path para esto se utilizara: 

`var path = require('path');`

    app.get('/',function (req, res) {
        //Envia Una Pagina Html como respuesta
        res.sendFile(path.join(__dirname+'/views/index.html'));
    });

### Respuesta Send Message

    app.get('/',function (req, res) {
        //Envia un texto como Respuesta
        res.send('Hollow Word Express');
    });