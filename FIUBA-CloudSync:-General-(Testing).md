Para encarar el testing de la solución se utilizó la siguiente estrategia:

- Test unitarios en cada componente.
- Colecciones de [Postman](https://www.postman.com/) completas para ambos servidores.
- Pruebas de integración con el juego, al momento de su desarrollo.
- Pruebas integrales y de performance general con volumen de datos.

Para esta última fase, se *mockearon* datos mediante la herramienta [Mockaroo](https://www.mockaroo.com/), generando:

- 1000 Usuarios.
- 500 Registros de Game Progress.
- 500 HighScores.

Estos datos fueron *mockeados* seleccionando tipos de datos adecuados y coherentes, incluyendo por ejemplo avatars y respetando ciertas reglas de negocio. Las cantidades responden a la cantidad máxima que permite generar la herramienta en forma gratuita. Adicionalmente se generaron 5 usuarios administradores, uno para cada miembro del equipo, uno para el tutor del trabajo y dos para *testing*.

Se destaca que las pruebas aquí mencionadas fueron realizadas únicamente por los desarrolladores del proyecto, y que se invirtió una cantidad considerable de tiempo en el testing de integración con el juego, al momento de implementar la comunicación, lo que permitió detectar errores y la necesidad de efectuar ajustes a la funcionalidad.

Se considera el esfuerzo realizado como suficiente para una implementación inicial, no productiva, resultado de un trabajo práctico.
