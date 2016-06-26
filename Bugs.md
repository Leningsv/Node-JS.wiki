# Boostrap 

### Navegacion

Boostrap tiene un bug con **bootstrap.js** esto se debe al orden de importación de librerias. Para un uso correcto siga el siguiente orden.

        <!-- Importaciones de bootstrap, la referencias de Jquery tiene que estar antes que 
        la de bootstrap -->
        <link rel="stylesheet" type="text/css" href="bower_components/bootstrap/dist/css/bootstrap.css">
        <script src="bower_components/jquery/dist/jquery.js"></script>  
        <script src="bower_components/bootstrap/dist/js/bootstrap.js"></script>              

