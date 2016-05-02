## Heroku
* Múltiples errores al hacer el deploy a Heroku que nos han ralentizado mucho, teniendo que crear de nuevo otro proyecto en un nuevo repositorio.
* No se mostraba la página principal con todas las contribuciones y salía el siguiente error: "We're sorry, but something went wrong."
* Cuando se crea una nueva contribución aparece el error: "An error occurred in the application and your page could not be served. Please try again in a few moments. If you are the application owner, check your logs for details."


## Asks
Hemos tenido problemas a la hora de implementar las asks (herencia, un modelo aparte, ...)

## Threads
La tema de los threads no está muy bien explicado y hemos perdido bastante tiempo intentando descifrar su funcionalidad.

## Log in & Log out
Al limpiar la base de datos sin haber hecho Log out e intentar volver a lanzar la aplicación surgía un error de que el usuario con id = X no existía debido a que se guardaba las cookies de la session. Por lo tanto hemos tenido que modificar la key para que todos los usuarios que había sin hacer log out lo hagan al no tener una key valida.

## Otros
Debido al gran numero de problemas que hemos tenido con heroku, hemos hecho este repositorio nuevo para intentar que funcione y así intentar solucionar los problemas que teníamos en el repositorio anterior. Al parecer los problemas era causados por incoherencia en la base de datos que no hemos sido capaces de solucionar sin crear otros repositorios.