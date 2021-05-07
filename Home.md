# INSTALACION DE MOODLE EN LOCAL
## Descarga de moodle
Lo primero es ir a la pagina oficial de moodle y descargar el archivo

Si estamos en windows nos descargaremos el archivo en .zip

Si estamos en linux nos descargaremos el archivo en .tgz

![](https://github.com/cescoxd/instalacion-moodle/blob/main/1.PNG)
_____________________________________________________________________

Una vez tenemos el archivo descargado lo descomprimimos y lo pones en la carpeta ht docs de xamp en mi caso en:D:\Xampp\htdocs(si tu quieres le puedes cambiar el nombre a la carpeta, es opcional) la mia se llama moodel_cesc
![](https://github.com/cescoxd/instalacion-moodle/blob/main/2.PNG)
_____________________________________________________________________

## Configuracion PhpMyAdmin

Ponemos localhost en nuestro buscador despues de haber encendido el apache y el MySQL
![](https://github.com/cescoxd/instalacion-moodle/blob/main/3.PNG)
_____________________________________________________________________

A continuación lo único que hay que hacer es crear la base de datos. Para eso vamos a PhpMyAdmin y una vez dentro vamos a Bases de datos y creamos la nuestra, a poder ser con el mismo nombre que a carpeta que hemos movido a htdocs.
![](https://github.com/cescoxd/instalacion-moodle/blob/main/4.PNG)
_____________________________________________________________________
## Instalación Moodle

Para entrar en la instalación de Moodle, habiendo completado todos los pasos anteriores, vamos al navegador y buscamos localhost/moodle_noel/install.php. A continuación seleccionamos el idioma en el que queremos que esté el Moodle.
![](https://github.com/cescoxd/instalacion-moodle/blob/main/5.PNG)
_____________________________________________________________________

Aquí seleccionamos la ruta de instalación del Moodle, tanto la URL como la ruta en local.
![](https://github.com/cescoxd/instalacion-moodle/blob/main/6.PNG)
_____________________________________________________________________

El siguiente paso sería seleccionar el tipo de base de datos, nosotros al usar XAMPP con PhpMyAdmin seleccionamos MariaDB, aunque se puede seleccionar cualquiera de las que hay disponibles.
![](https://github.com/cescoxd/instalacion-moodle/blob/main/7.PNG)
_____________________________________________________________________

En esta pestaña tocamos lo que son los ajustes de la base de datos, el servidor, el nombre (tiene que ser igual que hemos puesto en el PhpMyAdmin cuando la hemos creado), el nombre de usuario y el prefijo de las tablas.
![](https://github.com/cescoxd/instalacion-moodle/blob/main/8.PNG)
_____________________________________________________________________

Aquí no tenemos que hacer nada, solo tenemos que hacer clic en Continuar.
![](https://github.com/cescoxd/instalacion-moodle/blob/main/9.PNG)
_____________________________________________________________________

En esta pestaña nos mostrará un resumen de lo que hemos instalado.
![](https://github.com/cescoxd/instalacion-moodle/blob/main/10.PNG)
_____________________________________________________________________

Ahora toca configurar tanto el nombre de usuario, como la contraseña y el correo, esto lo hacemos para tener acceso de Administrador al Moodle.
![](https://github.com/cescoxd/instalacion-moodle/blob/main/11.PNG)
_____________________________________________________________________

Una vez acabado todo este proceso nos saldrá esto, ya habremos acabado la instalación.
![](https://github.com/cescoxd/instalacion-moodle/blob/main/12.PNG)