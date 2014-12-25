Un host virtual, o VirtualHost, en Apache nos permite mantener múltiples nombres de host en nuestro servidor.
Nos permite usar el nombre del dominio real aunque estemos trabajando en local. Así podríamos hacer usar lo siguiente:

* http://www.holatoledo.com en lugar de http://localhost/holatoledo ,

* http://willy.toledo.com en lugar de http://localhost/willyblog , o

* http://www.tiendabene.com en lugar de http://localhost/tiendabene
## Pasos

 1. Editar el archivo C:\wamp\bin\apache\Apache2.4.4\conf\httpd.conf. Descomentamos la Linea Include conf/extra/httpd-vhosts.conf, quitandole el #. En este archivo configuraremos los host virtuales. Aproximadamente en la línea 499

`# Virtual hosts`
`Include conf/extra/httpd-vhosts.conf`

2. Luego agregamos al final del archivo C:\wamp\bin\apache\Apache2.4.4\conf\extra\httpd-vhosts.conf , las siguientes lineas:

    `<VirtualHost *:80>`

    `ServerAdmin webmaster@localhost`

    `DocumentRoot "c:/wamp/www"`

    `ServerName localhost`

    `ErrorLog "logs/localhost-error.log"`

    `CustomLog "logs/localhost-access.log" common`

    `</VirtualHost>`

    `<VirtualHost *:80>`

    `ServerAdmin webmaster@midominio.com`

    `DocumentRoot "c:/wamp/www/midominio.com"`

    `ServerName www.midominio.com`

    `ErrorLog "logs/midominio.com-error.log"`

    `CustomLog "logs/midominio.com-access.log" common`

     `</VirtualHost>`

El primer host es para el Servidor por defecto localhost, luego agregamos el dominio midominio.com, éste nombre de dominio funcionará solo de manera local.

3. Ahora creamos la carpeta midominio.com en c:/wamp/www/ , para el host virtual que creamos.
4. Y por último editamos el archivo C:\WINDOWS\system32\drivers\etc\hosts , agregando lo siguiente:

`127.0.0.1		www.midominio.com`

5.  Comprobamos que todo ha ido bien yendo a la url http://www.midominio.com/

Fuente [tutorial](http://desarrollowebtutorial.com/crear-host-virtual-en-wampserver/)