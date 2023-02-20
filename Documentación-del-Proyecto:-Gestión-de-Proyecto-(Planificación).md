## Estimación inicial

En esta sección mostramos el listado de iteraciones que fueron definidas para completar toda la funcionalidad planificada. Adicionalmente, se incluyen otras etapas y actividades que son relevantes al proyecto.

Cada tarea lleva asociada una estimación en horas, junto con la cantidad de recursos asignados, que puede en este caso ser de 1 o 2 desarrolladores.

| Iteración | Descripción | Recursos | Esfuerzo | Total |
| :-: | --- | :-: | :-: | :-: |
| - | _Pre-Propuestas_<br>_Investigación previa_<br>_Propuesta_ | 2<br>2<br>2 | 5<br>5<br>15 | 10<br>10<br>30 |
| 1 | **Inicial: Juego RPG**<br><br>_Diseño general y reglas_<br>_Diseño funcional_<br>_Armado de ambientes_<br>_Construcción de aplicación básica en Unity para tomar de base_<br>_Documentación inicial_ | <br><br>2<br>2<br>1<br>1<br>2 | <br><br>5<br>5<br>10<br>20<br>5 | <br><br>10<br>10<br>10<br>20<br>10 |
| 2 | **PCG: Generación de niveles/enemigos**<br><br>_Investigación_<br>_Diseño_<br>_Construcción_<br>_Testing/Rework_<br>_Documentación_ | <br><br>2<br>2<br>2<br>2<br>2 | <br><br>15<br>25<br>45<br>10<br>10 | <br><br>30<br>50<br>90<br>20<br>20 |
| 3 | **DDA: Dificultad Adaptativa**<br><br>_Investigación_<br>_Diseño_<br>_Construcción_<br>_Testing/Rework_<br>_Documentación_ | <br><br>2<br>2<br>2<br>2<br>2 | <br><br>10<br>10<br>30<br>5<br>5 | <br><br>20<br>20<br>60<br>10<br>10 |
| 4 | **Integración: Juego RPG**<br><br>_Integración de PCG y DDA_<br>_Testing/Rework_ | <br><br>2<br>2 | <br><br>15<br>5 | <br><br>30<br>10 |
| 5 | **UI y Ajustes: Juego RPG**<br><br>_Aprovisionamiento/generación de Assets_<br>_Construcción de UI y Ajustes_<br>_Testing/Rework_<br>_Documentación_ | <br><br>2<br>1<br>2<br>2 | <br><br>5<br>40<br>5<br>5 | <br><br>10<br>40<br>10<br>10 |
| 6 | **Construcción: CloudSync**<br><br>_Armado de ambientes_<br>_Diseño API REST_<br>_Construcción_<br>_Testing/Rework_<br>_Documentación_ | <br><br>1<br>1<br>1<br>2<br>1 | <br><br>5<br>10<br>20<br>5<br>5 | <br><br>5<br>10<br>20<br>10<br>5 |
| 7 | **Integración: Juego RPG y CloudSync**<br><br>_Deploy CloudSync en Internet_<br>_Configuración CloudSync en Internet_<br>_Testing/Rework solución completa_<br>_Documentación definitiva_ | <br><br>1<br>1<br>2<br>2 | <br><br>3<br>2<br>20<br>10 | <br><br>3<br>2<br>40<br>20 |
| - | _Reuniones_ | 2 | 10 | 20 |
| - | _Presentación_ | 2 | 15 | 30 |

Junto con la estimación precedente, debemos contabilizar un 10% adicional al total de horas presentado, en concepto de administración/gestión de proyecto. En consecuencia, la estimación final en horas, en forma consolidada, resulta:

| Descripción | Esfuerzo |
| --- | --: |
| **Iteración 1**<br>_Inicial: Juego RPG_ | 60 |
| **Iteración 2**<br>_PCG: Generación de niveles/enemigos_ | 210 |
| **Iteración 3**<br>_DDA: Dificultad Adaptativa_ | 120 |
| **Iteración 4**<br>_Integración: Juego RPG_ | 40 |
| **Iteración 5**<br>_UI y Ajustes: Juego RPG_ | 70 |
| **Iteración 6**<br>_Construcción: CloudSync_ | 50 |
| **Iteración 7**<br>_Integración: Juego RPG y CloudSync_ | 65 |
| _Otros_ | 100 |
| _Gestión de proyecto_ | 72 |
| **Total** | **787** |

El total de horas se calculó de acuerdo al requerimiento de la facultad de que el trabajo debe realizarse en el transcurso de 2 cuatrimestres de 16 semanas cada uno. Al entregar esta actividad 12 créditos por alumno (equivalentes a 12 horas semanales de cursada), las horas totales esperadas para este desarrollo, hecho de a 2, es:

$$12 * 16 * 2 * 2 = 768$$

## Estructura de las iteraciones

En base a la [metodología](https://github.com/juanmg0511/7599-TrabajoProfesional-Documentacion/wiki/Documentaci%C3%B3n-del-Proyecto:-Gesti%C3%B3n-de-Proyecto-(Organizaci%C3%B3n)#metodolog%C3%ADa-de-trabajo) de trabajo elegida, se definió la estructura de cada una de las iteraciones. Por lo general se intentó seguir la misma secuencia de actividades, a saber:

* Investigación
* Diseño
* Construcción
* Testing/Rework
* Documentación

Esto se debe a que por lo general necesitamos de varias sesiones de aprendizaje/investigación sobre los temas a desarrollar, dado que no teníamos experiencia previa. Esto ha sido sobre de temas amplios y abstractos como PCG o sobre tecnologías en particular, como el motor Unity o el _framework_ REACT.JS. Debido a esta situación, fue natural encarar el trabajo en el orden que se describe, para la mayoría de la iteraciones definidas.

## Seguimiento de avance

El seguimiento del avance en el trabajo se realizó mediante las reuniones de avance con el tutor, documentándolo en un tablero en la plataforma [Notion](https://www.notion.so/cea066352ad74042b1a85bb06ed246f1?v=df5f64da06df47daa2f3477a10fa6628), y a nivel _macro_ se llevó la planificación en forma de diagrama de Gantt.

Se adjunta a continuación el cronograma del proyecto terminado:

![alt text](
https://raw.githubusercontent.com/juanmg0511/7599-TrabajoProfesional-Documentacion/main/Documentos/Proyecto/Diagramas/Cronograma%20Macro%2075.99%20v3.png "Planificación del proyecto con seguimiento")

En el diagrama se puede apreciar el desarrollo del proyecto, cada columna representa la semana que comienza con el número que se muestra en el encabezado:

* Se comenzó con el desarrollo la semana del 24 de Mayo del 2021, luego de la aprobación de la propuesta:
  * Como esto fue durante el transcurso de un cuatrimestre, se realizaron tareas de planificación y organización general, una vez por semana.
  * La pausa en el verano del 2022 se debió a que nos encontrábamos cursando materias y fue necesario rendir los finales correspondientes.

Hechas estas aclaraciones, consideramos que pudimos seguir la planificación, en líneas generales, sin grandes desvíos. Sin embargo, en algunas oportunidades fue necesario suspender alguna tarea para poder avanzar con otros aspectos del proyecto: esto se puede ver en marcado en gris en el diagrama.

Donde si tuvimos un desvío grande fue en el tiempo empleado, no tanto en cuanto al esfuerzo (horas), si no en la extensión del proyecto. La facultad estima que el proyecto debe finalizarse en aproximadamente 1 año, mientras que en nuestro caso ese tiempo fue de aproximadamente un año y medio (sin contar las pausas).
