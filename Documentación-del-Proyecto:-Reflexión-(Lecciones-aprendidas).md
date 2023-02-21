Dedicamos esta sección a las Lecciones Aprendidas durante el desarrollo del proyecto. El PMBOK las define<sup>1</sup> como:

<p align="center"><i>El conocimiento adquirido durante un proyecto, que muestra cómo se trataron los eventos del proyecto o como deberán abordarse en el futuro con el propósito de mejorar el desempeño futuro.</i></p>

En este contexto, destacamos las siguientes Lecciones Aprendidas:

## Proyecto
* Mantener una comunicación fluida, reuniones periódicas y <ins>consistencia</ins> en la comunicación. Esto resulta fundamental para reducir las posibilidades de "dejarse estar" y abandonar el proyecto.
* No desestimar el valor de una adecuada gestión del proyecto, y llevarla al día. En un proyecto prolongado como este, es importantísimo estar ordenados y tener una visión de la planificación macro en todo momento, así como documentar las acciones/decisiones tomadas.
* Tener claro en todo momento objetivo y alcance: es muy fácil salirse de _scope_ y "estirar" el proyecto innecesariamente. Negociar los cambios con el tutor apenas sean detectados.
* Para un proyecto como este, en el que teníamos claro al principio el tema pero no estaba diseñado el producto, y este diseño no salía de un relevamiento, utilizar una metodología ágil, que permita adaptarse a los cambios con el menor impacto posible. Una metodología tradicional hubiese, a nuestro criterio, hubiese traído muchos dolores de cabeza al principio del proyecto en lo que refiere a planificación de tareas y estimación de esfuerzo.
* Documentar bien y <ins>con tiempo</ins>: tanto el código como el proyecto en sí. Esta tarea suele dejarse para el final y consume muchísimo tiempo, y puede hasta comprometer fechas de finalización si no se la ataca adecuadamente.

## Desarrollo
* Utilizar _feature branches_ y _mergear_ con PR+Review por un compañero. Esto mejora la calidad del código sensiblemente y permite al equipo estar al tanto del código aportado.
* Utilizar el plugin de Unity para Git, a fin de resolver los _merge_ en las escenas en forma simple. Esto permite a 2 o más personas colaborar en la misma escena.
* No menospreciar el valor de técnicas colaborativas como _pair programming_. Complementar las sesiones de diseño con _pair programming_ para plantear un punto de partida a un problema, y luego poder asignarlo a un desarrollador encarado.
* Si no se va a contar con los servicios de un artista, alocar una buena cantidad de tiempo a la búsqueda de _assets_, dado que es difícil encontrar elementos de distintos autores que se acoplen bien esteticamente.
* _Tunear_ la jugabilidad de un juego es una tarea sumamente difícil, que debe realizarse preferentemente con un grupo de jugadores experimentados, partiendo de un diseño inicial, y que lleva una cantidad considerable de tiempo.
* _Debuggear_ y _testear_ un juego es mucho más complicado que hacer lo propio con una aplicación convencional. Conviene aprender a usar el _debugger_ y si es necesario herramientas complementarias porque esto ahorrará muchos contratiempos cuando el producto gane complejidad.
* Resulta fundamental contar con escenarios de testing, donde se pueda jugar con reglas especiales y probar las mecánicas desarrolladas, ya que no siempre se puede deducir sencillamente el comportamiento a partir del código.
* En la misma línea que el punto anterior, ayuda mucho a lograr dicho objetivo contar un "developer mode" que permita introducir _cheats_ (como "vida inifinita" o "regenerar dungeon"), a fin de facilitar el testing. Resulta opcional activar esto para los usuarios finales.
* Se debe tener preparado un plan de contingencia para todos los servicios en la nube que son utilizados, a fin de poder afrontar el impacto de cambios disruptivos en las condiciones de dichos servicios.

---

<sup>1</sup>Autores varios. <ins>Guía de los Fundamentos para la Dirección de Proyectos (Guía PMBOK)</ins>, 7<sup>ma</sup> Edición. Project Management Institute [2021].
