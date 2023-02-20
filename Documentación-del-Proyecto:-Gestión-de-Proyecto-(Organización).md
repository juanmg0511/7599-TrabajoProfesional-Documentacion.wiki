## Composición del equipo
El equipo de trabajo estuvo compuesto por:

* **Tutor:**
  * Leandro Ferrigno
* **Desarrolladores:**
  * Juan Manuel Gonzalez
  * Diego Martins Forgan

Ambos estudiantes de la carrera de Ingeniería en Informática de la Universidad de Buenos Aires.

## Reuniones de trabajo
La organización y coordinación del equipo de trabajo se basó en la realización de reuniones. Principalmente se realizaron dos tipos de reuniones:

* **De trabajo**: con frecuencia semanal, entre los desarrolladores, para determinar los pasos a seguir en la semana siguiente, asignar tareas, y rever status.
* **De seguimiento**: con frecuencia mensual, entre los desarrolladores y el tutor, a fin mostrar avance, recibir feedback y determinar el rumbo del desarrollo.

Estas reuniones fueron documentadas en [minutas](https://github.com/juanmg0511/7599-TrabajoProfesional-Documentacion/tree/main/Minutas), disponibles en el repositorio de Documentación del proyecto.

Una mención especial merecen también las reuniones que fueron realizadas para el diseño del juego, en lo que respecta a los aspectos funcionales:

* Nombre del juego, personajes e historia.
* Reglas y modo de juego.
* Selección de _assets_ gráficos y de sonido.

Para encarar estas tareas se realizaron 4 jornadas presenciales, de aproximadamente 6 horas de duración, en las que se encaró cada uno de estos temas. Como resultado se generó un [documento](https://github.com/juanmg0511/7599-TrabajoProfesional-Documentacion/blob/main/Documentos/Juego/Game%20Design%20Document.pdf) de diseño del juego, que puede consultarse en el repositorio.

## Metodología de trabajo
En cuanto a la metodología de trabajo, se pueden destacar varios aspectos:

Inicialmente se realizó una estimación de esfuerzo, que fue dividido en distintas iteraciones, por funcionalidad _core_. Esta lista resultó ser:

* **Iteración 1:** Inicial
* **Iteración 2:** PCG
* **Iteración 3:** DDA
* **Iteración 4:** Integración
* **Iteración 5:** UI y Ajustes
* **Iteración 6:** FIUBA CloudSync
* **Iteración 7:** Integración

Se planteó como metodología de trabajo utilizar un proceso de desarrollo ágil, basado en scrum. A tal fin se creó un workspace en [Notion](https://www.notion.so/cea066352ad74042b1a85bb06ed246f1?v=df5f64da06df47daa2f3477a10fa6628), que fue utilizado como repositorio central de las actividades del proyecto, con una página de bienvenida con links a los distintos recursos, un calendario de reuniones, las minutas de reunión, y un tablero para la asignación y seguimiento de las distintas tareas.

Dado que el tablero de Notion contenía tarjetas para las iteraciones y tareas _macro_, para el juego en especial se creó un tablero en la herramienta [Trello](https://trello.com/b/jpnfDYNv/escape-from-nodnol), donde se realizó la asignación y seguimiento de las tareas en forma mas detallada, sobre todo durante los últimos 2 meses de proyecto. Dado el scope y la fecha límite definida, las tarjetas fueron a su vez categorizadas, de acuerdo a la siguiente taxonomía:

* **Bug:** error que es necesario corregir.
* **Mandatory:** funcionalidad que debe ser implementada para el fin del trabajo.
* **Nice to have:** funcionalidad importante, pero optativa, dado el alcance del trabajo.

Sobre la tarea de desarrollo en sí, si bien cada uno trabajó por su cuenta en las tareas asignadas, sobre todo al principio del desarrollo hicimos varias sesiones de _pair programming_, una técnica que nos permitió además combinar la programación con el diseño técnico de las funcionalidades que íbamos agregando al proyecto.

Sobre el uso de Github, en la medida de lo posible se trabajó mediante el uso de _feature branches_, y _pull requests_ con pedido de _review_ por el otro desarrollador del equipo. Se tomó como base el _branch_ **develop**.

## Comunicación
En cuanto a la comunicación, se creó un canal privado en el workspace de Slack perteneciente a la materia dictada en la facultad por el tutor del trabajo. Adicionalmente, los desarrolladores utilizaron la aplicación WhatsApp para sus comunicaciones diarias.

