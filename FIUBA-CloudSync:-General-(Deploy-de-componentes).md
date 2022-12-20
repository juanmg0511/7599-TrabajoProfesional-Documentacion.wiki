Para el deploy de los componentes en la nube, se utilizó [Heroku](https://www.heroku.com/). Se utilizaron 6 aplicaciones, una por cada uno de los componentes, para los ambientes de QA y PROD.

Estas aplicaciones se encuentran todas configuradas con el stack **container**, y se cuenta con los servicios de [Travis CI](https://www.travis-ci.com/) para la implementación de un pipeline que permite realizar el deploy en forma totalmente automatizada. De esta forma, los 3 componentes que conforman la solución ejecutan en la nube dentro de containers de Docker. 

Cada repositorio en GitHub cuenta con 3 *branches*, con la siguiente configuración:

- **Develop**: es el branch por default, no tiene acciones de CI configuradas.
- **QA**: deploy a Heroku, ambiente de QA.
- **Main**: deploy a Heroku, ambiente PROD.

![alt text](https://github.com/juanmg0511/7599-TrabajoProfesional-Documentacion/blob/main/Documentos/FIUBA%20CloudSync/Diagramas/CloudSync.Deploy.v1.00.diagram.drawio.png
 "Pipeline CI FIUBA CloudSync")

En este contexto, ante un *push* en los repositorios, se realizan las siguientes que se describe a continuación:

- Ejecución de tests unitarios.
- Submit de los resultados a **Coveralls**.
- Build de las imágenes de **Docker**.
- Publicación de las imágenes en **DockerHub**
- Deploy en **Heroku**.

El fallo de alguna de estas etapas del *pipeline* aborta el deploy, y debe corregirse el problema.



