Durante el diseño de la arquitectura del servicio de sincronización se decidió utilizar una CDN, o Content Distribution Network, optando por [CloudFlare](https://www.cloudflare.com). Se trata de una empresa estadounidense que proporciona una red de entrega de contenido, servicios de seguridad de Internet y servicios de servidores de nombres de dominio distribuidos, localizados entre el visitante y el proveedor de *hosting*.

En el siguiente diagrama se puede ver el rol que cumple la CDN 
![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-Documentacion/blob/main/Documentos/FIUBA%20CloudSync/Diagramas/CloudSync.CloudFlare.v1.00.diagram.drawio.png "Configuración de CloudFlare, FIUBA CloudSync")

## Configuración DNS


### Ambiente de QA

| URL | Descripción |
| --- | --- |
| web-qa.7599-fiuba-cs.net | Acceso a WebAdmin. |
| app-qa.7599-fiuba-cs.net | Acceso a AppServer. |
| auth-qa.7599-fiuba-cs.net | Acceso a AuthServer. |

### Ambiende de PROD

| URL | Descripción |
| --- | --- |
| 7599-fiuba-cs.net | Acceso a WebAdmin. |
| app.7599-fiuba-cs.net | Acceso a AppServer. |
| auth.7599-fiuba-cs.net | Acceso a AuthServer. |

## SSL


## Protección y Performance


