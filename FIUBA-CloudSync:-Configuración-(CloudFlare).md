Durante el diseño de la arquitectura del servicio de sincronización se decidió utilizar una CDN, o Content Distribution Network, para hacer de intermediario, optando por [CloudFlare](https://www.cloudflare.com). Se trata de una empresa estadounidense líder del mercado, y cuenta además con un *free tier*.

En la siguiente URL se pueden consultar las características de dicho plan:  
https://www.cloudflare.com/plans/free/

El uso de este servicio permitió, entre otras cosas, utilizar un certificado con *wildcard* para sub-dominios de 3er nivel y configurar los DNS con Proxy a través de la red, a fin de contar con las ventajas ofrecidas por CloudFlare.

En el siguiente diagrama se puede ver el rol que cumple la CDN respecto a los otros componentes de la solución:

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-Documentacion/blob/main/Documentos/FIUBA%20CloudSync/Diagramas/CloudSync.CloudFlare.v1.00.diagram.drawio.png "Configuración de CloudFlare FIUBA CloudSync")

## Configuración DNS

La configuración DNS utilizada consistió en la definición de un registro CNAME con el sub-dominio deseado, apuntado a los DNS targets provistos por las apps de Heroku. El root se configuró de la misma forma, utilizando CNAME flattening. Adicionalmente, como ya fue mencionado, se decidió habilitar la opción de proxy, a fin de aprovechar los beneficios de contar con una CDN.

### Ambiente de QA

Para el ambiente de QA fueron definidas las rutas:

| URL | Descripción |
| --- | --- |
| web-qa.7599-fiuba-cs.net | Acceso a WebAdmin. |
| app-qa.7599-fiuba-cs.net | Acceso a AppServer. |
| auth-qa.7599-fiuba-cs.net | Acceso a AuthServer. |

### Ambiende de PROD

Para el ambiente de PROD fueron definidas las rutas:

| URL | Descripción |
| --- | --- |
| 7599-fiuba-cs.net | Acceso a WebAdmin. |
| app.7599-fiuba-cs.net | Acceso a AppServer. |
| auth.7599-fiuba-cs.net | Acceso a AuthServer. |

## SSL

Otro aspecto importante fue la configuración SSL de la plataforma. En principio, se fuerza el uso de HTTPS, y con el certificado provisto quedan cubiertas las necesidades entre los clientes y CloudFlare.

Para la conexión entre la CDN y los servicios, cómo se ve en el diagrama, sólo se pudo configurar el esquema de conexión en modo **Flexible**, que utiliza el protocolo HTTP. Si bien se generaron los *Edge Certificates* correspondientes para habilitar el modo **Full (strict)**, que utiliza encriptación y requiere certificados en los servers, era necesario subir el *tier* en Heroku para poder instalarlos.

Si bien esto representa un problema **importante** en un deploy productivo, se conversó con el tutor y se decidió no elevar el nivel de servicio de Heroku para hacer esta configuración, dado que todos los demás servicios están siendo utilizados en forma gratuita y se encuentra todo preparado para realizarlo de ser necesario.

## Protección y Performance

Un último punto a mencionar está relacionado a la habilitación de los otros servicios provistos por CloudFlare, como la protección contra *bots* o ataques del tipo DDoS, u optimizaciones de performance que permiten mejorar los tiempos de respuesta y ahorrar ancho de banda.

Estos servicios fueron habilitados con su configuración *default*, así como también los *analytics* del sitio, que permiten la visualización de información sobre el tráfico en el sitio.
