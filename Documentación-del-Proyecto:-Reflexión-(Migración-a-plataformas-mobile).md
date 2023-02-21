Unity es un motor que permite _buildear_ para múltiples plataformas en forma sencilla. Analizaremos en esta sección los pasos necesarios para realizar la migración a plataformas _mobile_ de nuestro proyecto. Podemos dividir este análisis en la parte técnica y la parte funcional, es decir de jugabilidad.

## Parte técnica
Esta sección está relacionada a las configuraciones necesarias para poder realizar el _build_ para los sistemas operativos Android en iOS. Unity permite tener el proyecto asociado a una "plataforma", en nuestro caso está en modo Windows, Mac & Linux. Sólo se puede tener el proyecto en una plataforma, por lo que pasaríamos a tener el proyecto en 3 "plataformas":

* Windows, Mac & Linux 
* Android
* iOS

Esto se puede organizar a nivel repositorio creando _branches_ o directamente _forks_ del proyecto actual, uno por plataforma. No incluimos en estos pasos la publicación del juego al _store_ correspondiente (Play/App stores).

### Android

Los pasos para producir el _build_ son los siguientes:

* Instalación de "Android Build Support" en la instalación de Unity.
* Hacer el switch de plataforma a Android en los "Build settings".
* Al hacer _build_, se generará un archivo APK, que podrá ser instalado en un teléfono Android.

### iOS

Para el sistema operativo iOS, los pasos son un poco más complicados, se necesita como pre-requisitos contar con una Mac, Xcode y ser parte del [Apple Developer Program](https://developer.apple.com/programs/).

* Instalación de "iOS Build Support" en la instalación de Unity.
* Hacer el switch de plataforma a iOS en los "Build settings".
* Al hacer _build_, se generará un un proyecto de Xcode, que debe ser abierto con esta herramienta.
* Configurar _metadata_ del proyecto en Xcode.
* Hacer _build_ and _deploy_ del proyecto de Xcode, lo que instala el juego en el teléfono.

## Parte funcional

Un tema no menor a la hora de encarar una migración de este tipo es resolver los aspectos funcionales de la aplicación. En nuestro caso este problema tiene 2 grandes aristas:

* **UI:** el juego se encuentra optimizado para pantallas de PC, con proporción de imagen 16:9 (aunque se adapta bien a otras proporciones).
* **Controles:*** el juego está configurado para controlarse mediante un teclado y un mouse.

### Adaptación de UI

La adaptación de la UI debe contemplar las distintas pantallas de los teléfonos móviles, tanto en los menús como en el juego mismo. Para ello será necesario editar las escenas correspondientes:

* **Start Screen:** fácil adaptación, no tiene muchos componentes.
* **Menu:** esta modificación concentraría la mayor cantidad del esfuerzo requerido, debiendo repensarse todas las pantallas y su forma de navegación.
* **GameLoop:** sólo sería necesario modificar el HUD, por lo que no revestiría un esfuerzo muy grande.

### Adaptación de Controles

Para adaptar los controles, se puede o bien mostrar imágenes en la pantalla que representen un _gamepad_, con los botones necesarios, o bien diseñar un esquema de control nativo, utilizando características nativas _mobile_, como por ejemplo el acelerómetro. 