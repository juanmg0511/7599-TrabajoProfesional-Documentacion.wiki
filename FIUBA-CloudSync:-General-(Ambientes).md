La plataforma cuenta con 2 ambientes deployados en la nube:

- QA: utilizado para pruebas integrales y validación final.
- PROD: ambiente productivo.

Se decidió utilizar los *free tiers* de todos los servicios utilizados, por lo que para el caso del ambiente productivo las apps de Heroku fueron deshabilitadas con las opción "Offline for maintenance".

En el caso de un deploy real en un ambiente para uso productivo, será necesario dimensionar y aprovisionar adecuadamente los recursos a utilizar.