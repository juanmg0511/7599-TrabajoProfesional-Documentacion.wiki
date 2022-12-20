La plataforma cuenta con dos servidores y una web de administración. Se puede ver en el siguiente diagrama las características generales del servicio, en su deploy en la nube: 

![alt text](
https://github.com/juanmg0511/7599-TrabajoProfesional-Documentacion/blob/main/Documentos/FIUBA%20CloudSync/Diagramas/CloudSync.General.v1.00.diagram.drawio.png "Esquema arquitectura FIUBA CloudSync")

Las responsabilidades de estos componentes son:

- **AuthServer**
  - Generación y checkeo de sesiones.
  - Almacenamiento de datos de usuarios y administradores.
  - Generación y resolución de pedidos de reseteo de contraseñas.

- **AppServer**
  - Almacenamiento de datos de partidas y puntajes.
  - Relay de AuthServer.
  - Frontend de la API.

- **WebAdmin**
  - Visualización de estadísticas.
  - Operaciones CRUD sobre entidades.
  - Consulta de *logs* de los servidores.
  - Formulario de reseteo de contraseñas de usuarios.

Las bases de datos de ambos servidores se hostearon en [MongoDB Atlas](https://www.mongodb.com/home), con el *free tier* M0.