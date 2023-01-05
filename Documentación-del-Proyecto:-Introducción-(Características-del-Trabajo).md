# Características del Trabajo

En esta sección presentaremos las principales características del Trabajo Profesional propuesto.

## Diseño general

A continuación son tratados los aspectos generales que se desprenden del diseño del juego a desarrollar.

### Juego

Proponemos crear un videojuego completo utilizando métodos de PCG dentro del mismo. Este juego será del género RPG con elementos ​*roguelike*​, esto quiere decir que por ejemplo los distintos calabozos o escenarios sobre los cuales se desplazará el personaje y los enemigos serán generados de forma procedural. Cada vez que el jugador comienza una nueva partida, tendrá una experiencia distinta.

Adicionalmente, estos niveles deben cumplir con los requisitos del juego, es decir que el jugador pueda atravesarlo (que a partir de un punto de inicio, sea posible llegar hasta el final del nivel) y que la ubicación de enemigos y objetos sea lógica.

### Gráficos y presentación

El juego será implementado como una aplicación 2D, con una visualización ​*top-down* o​ *birds-eye* del mundo, utilizando sprites NO generados por nosotros ya que entendemos que el apartado gráfico no es el foco del trabajo profesional. Todo el contenido de este tipo será de uso libre. Los assets que puedan ser realizados por nosotros, serán aclarados e informados.

### Efectos de sonido y música
En forma similar, utilizaremos efectos de sonido y música o bien de uso libre o generados por nosotros en forma ​*online*.​

## Generación de contenido en forma procedural
Planteamos como objetivo la implementación de 3 métodos, como mínimo, para la generación de los escenarios, dando la posibilidad al usuario el cambio entre un método u otro en forma de configuración o ​*setting*, a​ntes de iniciar la partida. Por otro lado, también contemplaremos la implementación de al menos un método de PCG para la ubicación de los distintos elementos en el mapa, como por ejemplo enemigos, items, etc.

Dado que existe una gran variedad de estrategias para lograr este objetivo, a continuación citamos algunos ejemplos con los algoritmos más populares:

* Iteración básica.
* Árbol BSP.
* Autómata celular.
* Búsqueda DFS.

## Dificultad adaptativa
En pocas palabras, esta funcionalidad apunta a dotar a los distintos enemigos con una IA competente para que el juego sea “jugable” y mínimamente desafiante.

Para ello, diseñaremos el juego con una curva de dificultad adaptativa (DDA<sup>1</sup>), basada por ejemplo en los conceptos desarrollados para el sistema de DDA Hamlet<sup>2</sup>, es decir que si el juego es superado con facilidad por el usuario, cada nivel generado de manera procedural aumentará su dificultad en función de ciertos parámetros y así también lo harán los enemigos. Para evitar que el juego sea frustrante, sucederá lo contrario si el usuario comienza a perder muchas veces.

## Uso de la nube

Finalmente, se contará con la posibilidad de guardar los puntajes en la nube, sincronizándose en los distintos dispositivos del usuario, y generando ránkings de jugadores. Para lograr esto se desarrollará y desplegará un servicio, denominado FIUBA CloudSync.

---

<sup>1</sup> Mohammad Zohaib, ​*Dynamic Difficulty Adjustment (DDA) in Computer Games: A Review​, Advances in Human-Computer Interaction​*, vol. 2018, Article ID 5681652, 12pages, 2018. https://doi.org/10.1155/2018/5681652​.  
<sup>2</sup> Hunicke, Robin & Chapman, Vernell. ​*AI for dynamic difficulty adjustment in games. Challenges in game artificial intelligence AAAI workshop 2*.​ 2004. https://www.researchgate.net/publication/228889029_AI_for_dynamic_difficulty_adjustment_in_games​.
