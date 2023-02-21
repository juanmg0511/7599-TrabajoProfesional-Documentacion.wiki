A lo largo del desarrollo del trabajo hemos debido sortear distintas dificultades, de las cuales elegimos destacar las siguientes:

## Proyecto
* En algunas oportunidades nos costó gestionar el tiempo de dedicación al trabajo junto con cuestiones de la vida (académica o no) que acompañaban el desarrollo: por ejemplo el inicio de un trabajo nuevo, rendir finales, etc.
* En general podemos citar temas de cómo diseñar un componente de la solución sin tener experiencia previa en el tema. Esto aplica tanto a lenguajes y tecnologías como también a temas más de infraestructura, como por ejemplo la configuración de DNS y la CDN utilizadas para el _deploy_ de FIUBA CloudSync.

## FIUBA CloudSync
* Al tener los servicios hosteados en la nube, podemos ver 
* Lograr que el servicio de sincronización funcione utilizando los _free_ tiers de las plataformas utilizadas:
  * Un claro ejemplo de esto fue que el deploy de la Web Admin no se pudo hacer en forma directa sobre Heroku, porque fallaba el build por falta de recursos. Finalmente se deployó containerizado, pero se evaluó migrar a Vercel o Azure esta parte de la Web.
  *    
* Optimizar las configuraciones de los servicios (gunicorn, nginx) para correr en el _free_ tier de Heroku: al principio con la configuración por default se colgaban porque consumían todos los recursos disponibles. Logramos 

## Juego
* Dado que no teníamos conocimiento acerca del game engine, hubo que dedicar un tiempo a aprender cómo se usa, haciendo que algunas funcionalidades demoren más tiempo o que si tuviésemos que implementarlas ahora lo haríamos distinto.
* Trabajar con GitHub y Unity no es lo más cómodo del mundo cuando se trabaja sobre la misma escena. Tuvimos que pagar el precio de solucionar un tema de _merge_ y coordinar mejor cómo trabajar.
* Problemas con el uso de la librería nativa de Unity para el manejo de Web Requests. Es una librería con funcionalidades acotadas o que hay que hacer ciertos "trucos" para que funcione como uno quiere (por ejemplo llamar al método que hace PUT y luego cambiar el verbo programáticaticamente para hacer DELETE o PATCH).
* El serializador y deserializador JSON nativo de Unity no sabe trabajar con objetos "complejos" para traducir entre JSON y modelo. Nos costó tiempo tener que migrar a otra librería cuando esto es algo que debería estar resuelto, sobre todo en esta época en la que REST y JSON se han vuelto prácticamente universales.
