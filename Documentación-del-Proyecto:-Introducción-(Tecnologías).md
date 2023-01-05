# Tecnologías

En esta sección discutiremos las principales tecnologías que formarán parte de este Trabajo Profesional. Como premisa, el juego se desarrollará para la plataforma de PC debido a que es la que a nuestro criterio cuenta con menores limitaciones de performance a comparación de otras, como por ejemplo mobile.

## Unity

Para la implementación del juego, utilizaremos el motor Unity1​, que actualmente representa no sólo el estado del arte en creación de videojuegos, si no que se trata además de uno de los más populares del mercado.

Unity es un motor de videojuego multiplataforma creado por Unity Technologies. Unity está disponible como plataforma de desarrollo para Microsoft Windows, macOS y Linux.

El éxito de Unity ha llegado en parte debido al enfoque en las necesidades de los desarrolladores independientes que no pueden crear ni su propio motor del juego ni las herramientas necesarias o adquirir licencias para utilizar plenamente las opciones que aparecen disponibles. El enfoque de la compañía es "democratizar el desarrollo de juegos", y hacer el desarrollo de contenidos interactivos en 2D y 3D lo más accesible posible a tantas personas en todo el mundo como sea posible.

El motor gráfico utiliza OpenGL (en Windows, Mac y Linux), Direct3D (solo en Windows), OpenGL ES (en Android y iOS), e interfaces propietarias (Wii). El scripting se basa en Mono, la implementación de código abierto de .NET Framework. Los programadores pueden utilizar UnityScript (un lenguaje personalizado inspirado en la sintaxis ECMAScript), C# o Boo (que tiene una sintaxis inspirada en Python).

## FIUBA CloudSync

A fin de implementar la funcionalidad descripta​, se desplegará un servicio de sincronización de puntaje en la nube, realizado en forma *​custom*​.

El mismo estará provisto de una API REST, que permitirá la interacción con la aplicación. La implementación del server será utilizando Python sobre Gunicorn, montado en Docker. El hosting está a cargo de Heroku.

Si bien para el Trabajo Profesional este servicio se desplegará utilizando los ​free tiers de estas aplicaciones, se contemplará y diseñará la infraestructura para una fácil migración a un uso productivo.

## Herramientas y otras tecnologías

Presentamos en la siguiente tabla las herramientas y tecnologías que utilizaremos para la concreción del trabajo:

| Categoría | Herramientas |
| --- | --- |
| Lenguajes de programación | C#, Python |
| Motor de Base de Datos | MongoDB |
| Entorno de desarrollo | MS Visual Studio, Unity Development Platform |
| Implementación de servers | Docker |
| Hosting de servicios en la nube | Heroku |
| Control de versiones | Git |
| Administración y gestión del proyecto | Notion, Trello |
