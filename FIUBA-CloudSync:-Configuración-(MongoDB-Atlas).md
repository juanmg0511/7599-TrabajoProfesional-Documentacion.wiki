El hosting de las bases de datos se resolvieron mediante [MongoDB Atlas](https://www.mongodb.com/home). Se creó la organización `7599-FIUBA-CloudSync`, se configuró el acceso para los desarrolladores y se invitó al tutor.

Esta organización cuenta con dos proyectos, uno por ambiente:

- pr-cloudsync
- qa-cloudsync

Estos proyectos son del tipo **M0 Sandbox (General)**, que representa el *free tier* de este servicio. En cada uno de ellos podrán encontrase cuatro bases de datos, correspondientes al AuthServer y AppServer de cada ambiente. Por ejemplo, para el ambiente de QA se puede encontrar:

- qa-auth-server-db
- qa-auth-server-log
- qa-app-server-db
- qa-app-server-log

Las limitaciones del *tier* utilizado se pueden consultar en la fuente:  
https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/

Para que los servidores puedan tener acceso a estas bases se generaron usuarios específicos, y se los dotó de *custom roles* siguiendo el principio del mínimo privilegio para limitar su accionar. Asi tenemos, por ejemplo, para el caso del AuthServer del ambiente de QA:

| Role Name | Granted Actions and Roles |
| --- | --- |
| auth-serveruser | **find** @qa-auth-server-db(all collections), @qa-auth-server-log(all collections)
| auth-serveruser | **insert** @qa-auth-server-db(all collections), @qa-auth-server-log(all collections)
| auth-serveruser | **remove** @qa-auth-server-db(all collections), @qa-auth-server-log(all collections)
| auth-serveruser | **update** @qa-auth-server-db(all collections), @qa-auth-server-log(all collections)
