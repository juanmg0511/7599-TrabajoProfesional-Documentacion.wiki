Se trabajó con 6 apps de Heroku, todas ellas con el stack **container**. El listado es:

- **PROD**
  - fiuba-pr-7599-cs-auth-server
  - fiuba-pr-7599-cs-app-server
  - fiuba-pr-7599-cs-app-web-admin

- **QA**
  - fiuba-qa-7599-cs-auth-server
  - fiuba-qa-7599-cs-app-server
  - fiuba-qa-7599-cs-app-web-admin

A nivel configuración, independientemente de las variables de entorno necesarias para cada aplicación en particular, se asignó un EcoDyno a cada una en términos de recursos, siendo esto equivalente al antiguo *free tier* que brindaba la plataforma. Se tiene adicionalmente un límite de 1000 horas mensuales entre todos los EcoDynos, que luego de superado suspende las apps por el mes en curso. Asimismo, se configuraron *custom* domains para poder vincular las apps al dominio utilizado. 

Se destaca que no fue posible configurar los keys y certificados de la CDN CloudFlare para poder encriptar la conexión, dado que para ello es necesario subir de *tier*. Esto fue evaluado por el equipo y se consensuó con el tutor que era carente de sentido visto que el resto de los servicios, como ser la base de datos, seguían operando en modalidad *free*.

Se puede consultar más sobre las limitaciones del plan elegido en la página:  
https://devcenter.heroku.com/articles/eco-dyno-hours

A nivel permisos, cuentan con permisos en las apps los desarrolladores y el tutor.
