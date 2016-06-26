# Boostrap 

### Navegacion

Boostrap tiene un bug con **bootstrap.js** esto se debe a que la importación de sus librerías. Para un uso correcto siga el siguiente orden.

        <!-- Importaciones de bootstrap, la referencias de Jquery tiene que estan antes que 
        la de bootstrap -->
        <link rel="stylesheet" type="text/css" href="bower_components/bootstrap/dist/css/bootstrap.css">
        <script src="bower_components/jquery/dist/jquery.js"></script>  
        <script src="bower_components/bootstrap/dist/js/bootstrap.js"></script>              

