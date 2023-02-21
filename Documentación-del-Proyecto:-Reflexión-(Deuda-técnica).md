En esta sección repasaremos nuestra deuda técnica, basándonos en la definición original de Ward Cunningham, que podemos resumir como:

<p align="center" ><i>El costo del retrabajo adicional causado por la elección de la solución más rápida en lugar de la más efectiva</i></p>

Clasificaremos asimismo los puntos citados, entre corchetes, según el cuadrante planteado por Martin Fowler para la deuda técnica, a saber:

| | **Imprudente** | **Prudente** |
| --- | --- | --- |
| **Deliberado** | _no tenemos tiempo para diseñar_ | _tenemos que entregar ahora y lidiar con las consecuencias_ |
| **Inadvertido** | _¿Qué es un diseño por capas?_ | _Ahora sabemos como deberíamos haberlo hecho_ | 

Un tema no menor es que si clasificamos la mayoría de estos casos según, estaríamos en el caso **Prudente/Inadvertido**. Esto se debe principalmente a que no teníamos experiencia previa con muchas de las cosas que construimos. Tratamos de evitar en todo momento caer en ambos casos del tipo **Imprudente**, y consideramos que no hemos incurrido en ellos, dedicando suficiente tiempo a estudio previo e investigación. Luego de acordada con el tutor la fecha límite para entregar el trabajo, si consensuamos con él dejar algunas funcionalidades como fuera de alcance, lo que consideramos incurre en un caso **Prudente/Deliberado**.

A fin de tener una mejor granularidad, dividiremos estos puntos por componente.

## FIUBA CloudSync

### AuthServer
* No uso de feature branches + PR en el repositorio.
* Algunos métodos quedaron muy largos y complejos:
  * Código más difícil de mantener.
  * Código menos legible.
* Uso de **Marshmallow** y _schemas_ en vez de **reqparse**:
  * Repetición de código evitable.
* Funcionalidad de "Sign In with Google" implementada pero sin uso.

### AppServer
* No uso de feature branches + PR en el repositorio.
* Uso de **Marshmallow** y _schemas_ en vez de **reqparse**:
  * Repetición de código evitable.

### WebAdmin
* Algunas funcionalidades complejas, basadas en múltiples componentes, se podrían haber construidos como componentes:
  * Código más difícil de mantener.
  * Código menos legible.
  * Repetición de código evitable.  
* Configuración de pipeline CI/CD:
  * Falta de test unitarios.

## Juego
* Separación de responsabilidades entre GameManager y APIRequestHandler:
  * Código más difícil de mantener.
  * Código menos legible.
  * Repetición de código evitable.
* No se implementó la funcionalidad de "Sign In with Google".
* No se implementó la funcionalidad de "visualización y cambio de avatar".
* No se implementaron las funcionalidades identificadas como "nice to have".
* Falta de test automatizados.
