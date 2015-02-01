## Para qué sirve _un  alias
Los **Alias** de Directorios Virtuales Apache nos permiten mapear directorios URL´s que se encuentran en un directorio distinto.

[Tutorial externo](http://www.desarrolloweb.com/articulos/1152.php)

Los alias permiten que el contenido que no está directamente bajo el DocumentRoot sirve como parte de la estructura del documento web.

Es decir, si tenemos el directorio “/var/www/sitio5″ , podemos hacerlo accesible en un alias que nosotros deseemos, con el nombre que deseemos. Por ejemplo en “misitio.com/Administracion“. 

La directiva Alias se encuentra dentro del archivo de configuración httpd.conf 
## Pasos
1.   Una vez encendido el wampserver vamos a Apache>Directorios Alias>Crear un Alias
2.   Se nos abrirá la consola con un ejemplo
3.   Colocaremos el nombre del alias+Intro. Si ponemos directorio de nos abrirá en localhost/directorio/ 
4.   Ponemos la url local del directorio que queremos+Intro. Ejemplo:C:\Users\Jose\Dropbox\Public\manualenweb/
5.   **Reiniciamos** los servicios del wampserver
6.   Accedemos a la URL especificada. Ej:http://localhost/directorio/ 
7.   Si vamos al directorio alias dentro de wamp, veremos el archivo de configuración

> En caso de error podemos modificar el alias desde el mismo menú contextual que el alias.O también ir directamente al archivo de configuración como hemos indicado en el punto 7. 

![crear alias](http://www.aulaclic.es/dreamweaver-cs4/graficos/wamp_apache_crearalias.gif)