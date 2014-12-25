Un host virtual, o VirtualHost, en Apache nos permite mantener múltiples nombres de host en nuestro servidor.
Nos usar el nombre del dominio real aunque estemos trabajando en local. Así podríamos hacer usar lo siguiente:

* http://www.holatoledo.com en lugar de http://localhost/holatoledo ,

* http://willy.toledo.com en lugar de http://localhost/willyblog , o

* http://www.tiendabene.com en lugar de http://localhost/tiendabene
## Pasos

 1. Editar el archivo C:\wamp\bin\apache\Apache2.2.21\conf\httpd.conf
`#localhost`

`127.0.0.1 localhost `

`#TIPeru COM SAC (Mi empresa de hosting) `

`127.0.0.1 www.tiperu.com `

`#Mi blog `

`127.0.01 willy.tiperu.com `

`#BazarPeru (Tienda Virtual)`

`127.0.0.1 www.bazarperu.com `

