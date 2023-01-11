# Descripción del Problema

Generalmente para realizar niveles u otros aspectos dentro de un videojuego, es necesario contar con los recursos humanos adecuados y capacitados para tales tareas. Esto implica que detrás de cada decisión de diseño debe haber una o varias personas responsables de dichas decisiones acarreando los costos de tiempo y dinero asociados. Sumado a lo anteriormente mencionado, existe un límite previamente establecido por el equipo de desarrollo en cuanto al contenido desarrollado. Esto significa que por ejemplo un determinado videojuego contará con exactamente una cantidad de niveles que serán iguales cada vez que se juegue.

Con PCG podemos atacar ambos problemas ya que ciertos componentes se crearán algorítmicamente en el momento previo a ser utilizados brindando menor necesidad de recursos humanos para crear estos componentes y además brindar una experiencia similar pero de ninguna manera igual cada vez que se juegue al título.

## Características de un juego *roguelike*

Dentro de los tipos de juegos que utilizan PCG como base, se encuentran los juegos *roguelike*.​ Una definición simple es que se trata de cualquier juego que haya sido inspirado, en forma directa o indirecta, por el juego ​*Rogue*<sup>1</sup>​, lanzado en el año 1980. En forma más específica, se trata de un sub-género de juegos del tipo Role Playing Game (RPG<sup>2</sup>) que comparten ciertas características con dicho juego, como ser la muerte permanente del jugador (conocido en el ambiente como ​*perma-death​*), el uso de PCG para la creación de niveles, enemigos y tesoros, entre otros elementos, y la dinámica de juego por turnos.

Tomando como premisa esta definición básica, han existido a lo largo de los años diversos intentos por definir el género en forma más estricta. Una de las más populares es la “Interpretación de Berlín”​​<sup>3</sup>, surgida de la ​*Roguelike Development Conference* del año 2008. En dicho evento, se consensuaron ciertas características ​core que hacen al género, clasificadas como “deseables de alto valor” o “deseables de bajo valor”.

Entre las características deseables de alto valor, se incluyen:
* **Generación de entorno en forma aleatoria**: ​el mundo del juego debe ser generado en forma aleatoria (o procedural), de una forma que incentive la re-jugabilidad.
* **Perma-death**: no se espera que el jugador pueda ganar en su primera partida. El juego recomienza desde el principio al morir (se pueden salvar *​check-points*​, pero se pierden al finalizar la partida). El juego debe hacer que esto sea disfrutable, en vez de un castigo.
* **Basado en turnos**: ​el juego debe ser basado en turnos, y cada turno representa una acción.
* **Basado en grilla**: el mundo se divide en una grilla uniforme de cuadrados, o tiles. El jugador y los enemigos ocupan 1 cuadrado, independientemente de su tamaño.
* **No modal**: el movimiento del jugador, las batallas y otras acciones tienen lugar en el mismo modo.
* **Complejo**: el juego debe ser lo suficientemente complejo como para permitir que exista más de una solución a una situación dada.
* **Administración de recursos**: el jugador deberá administrar en forma adecuada recursos limitados (comida, pociones, etc.) para poder finalizar el juego.
* **Hack’n’slash**: si bien el juego puede incluir muchas más cosas, matar muchos monstruos es una parte muy importante de un juego *​roguelike*​. El juego es “jugador vs. mundo”. No existen alianzas, diplomacia u otras ayudas similares.
* **Exploración y descubrimiento**: el juego requiere una exploración minuciosa de los niveles y el descubrimiento (y posterior uso) de diversos elementos.

Entre las características deseables de bajo valor, se incluyen:
* **Un solo jugador**: el jugador controla un solo personaje. El juego es está centrado en el jugador, y el mundo es visto a través de dicho personaje. La muerte del jugador significa el fin de la partida.
* **Enemigos similares al jugador**: las reglas que aplican a los jugadores, también aplican a los enemigos. Tienen inventarios, equipamiento, pueden usar hechizos, etc.
* **Desafío táctico**: el jugador debe aprender las tácticas del juego antes de poder lograr un progreso importante en el juego. Este proceso se repite a medida que progresa la partida (las tácticas de un nivel más avanzado deben ser distintas a la de un nivel inferior).
* **Gráficos ASCII**: la forma tradicional de representar un juego *​roguelike* es a través de una interfaz basada en texto, usando el set de caracteres ASCII.
* **Calabozos**: los juegos ​*roguelike* contienen calabozos, definidos como niveles compuestos por habitaciones y pasillos.
* **Números**: los números utilizados para describir al personaje (salud, atributos, etc.) se muestran deliberadamente.

Esta definición, si bien es popular y resulta aceptada en el ambiente, ha generado cierta polémica dada algunas de las características, tal como menciona el reconocido desarrollador *​roguelike* Darren Grey en su blog<sup>4</sup>​. Por ejemplo, podemos citar el uso de caracteres ASCII para la representación gráfica o la necesidad de incluir calabozos.

En base a este tipo de críticas, en la comunidad se ha adoptado esta definición en forma parcial, y el término ​roguelike ha pasado a ser sinónimo de “juego con elementos o características ​*roguelike*​”, en vez de adoptar la definición en forma exacta.

---

<sup>1</sup> Rogue (video game). Wikipedia: ​https://en.wikipedia.org/wiki/Rogue_(video_game)​.  
<sup>2</sup> Role-playing Game. Cambridge Dictionary: https://dictionary.cambridge.org/dictionary/english/role-playing-game.  
<sup>3</sup> Berlin Interpretation. Roguebasin: http://roguebasin.roguelikedevelopment.org/index.php?title=Berlin_Interpretation​.  
<sup>4</sup> Screw the Berlin Interpretation! Games of Grey. Blog personal de Darren Grey: http://www.gamesofgrey.com/blog/?p=403​.
