En esta sección repasaremos nuestra deuda técnica, basándonos en la definición original de Ward Cunningham<sup>1</sup>, que podemos resumir como:

<p align="center" ><i>El costo del retrabajo adicional causado por la elección de la solución más rápida en lugar de la más efectiva</i></p>

Clasificaremos asimismo los puntos citados, entre corchetes, según el cuadrante planteado por Martin Fowler<sup>2</sup> para la deuda técnica, a saber:

| | **Imprudente** | **Prudente** |
| --- | --- | --- |
| **Deliberado** | _No tenemos tiempo para diseñar_ | _Tenemos que entregar ahora y lidiar con las consecuencias_ |
| **Inadvertido** | _¿Qué es un diseño por capas?_ | _Ahora sabemos como deberíamos haberlo hecho_ | 

Un tema no menor es que si clasificamos la mayoría de estos casos estaríamos en el caso **Prudente/Inadvertido**. Esto se debe principalmente a que no teníamos experiencia previa con muchas de las cosas que construimos. Tratamos de evitar en todo momento caer en ambos casos del tipo **Imprudente**, y consideramos que no hemos incurrido en ellos, dedicando suficiente tiempo a estudio previo e investigación. Luego de acordada con el tutor la fecha límite para entregar el trabajo, si consensuamos con él dejar algunas funcionalidades fuera de alcance, lo que consideramos incurre en un caso **Prudente/Deliberado**.

A fin de tener una mejor granularidad, dividiremos estos puntos por componente.

## FIUBA CloudSync

### AuthServer
* [PI] No uso de feature branches + PR en el repositorio.
* [PI] Algunos métodos quedaron muy largos y complejos:
  * Código más difícil de mantener.
  * Código menos legible.
* [PI] Uso de **Marshmallow** y _schemas_ en vez de **reqparse**:
  * Repetición de código evitable.
* [PD] Funcionalidad de "Sign In with Google" implementada pero sin uso.

### AppServer
* [PI] No uso de feature branches + PR en el repositorio.
* [PI] Uso de **Marshmallow** y _schemas_ en vez de **reqparse**:
  * Repetición de código evitable.

### WebAdmin
* [PI] Algunas funcionalidades complejas, basadas en múltiples componentes, se podrían haber construidos como componentes:
  * Código más difícil de mantener.
  * Código menos legible.
  * Repetición de código evitable.  
* [PD] Configuración de pipeline CI/CD:
  * Falta de test unitarios.

## Juego
* [PI] Separación de responsabilidades entre GameManager y APIRequestHandler:
  * Código más difícil de mantener.
  * Código menos legible.
  * Repetición de código evitable.
* [PD] No se implementó la funcionalidad de "Sign In with Google".
* [PD] No se implementó la funcionalidad de "visualización y cambio de avatar".
* [PD] No se implementaron las funcionalidades identificadas como "nice to have" en nuestro tablero de [Trello](https://trello.com/b/jpnfDYNv/escape-from-nodnol):
  * Arte para niveles y hechizos.
  * Agregar más música y mejores SFX.
  * Nivel tutorial.
  * Pathfinding para los enemigos.
* [PD] Falta de test automatizados.

---

<sup>1</sup> Jean-Louis Letouzey, Declan Whelan. [Introduction to the Technical Debt Concept](https://www.agilealliance.org/wp-content/uploads/2016/05/IntroductiontotheTechnicalDebtConcept-V-02.pdf). Agile Alliance [S/D Año].  
<sup>2</sup> Martin Fowler. [Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html).