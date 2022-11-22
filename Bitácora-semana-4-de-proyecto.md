Continuamos con lo hecho la semana anterior, reflasheamos la SD debido a un error al seguir los pasos en la documentación.

Tuvimos inconvenientes respecto al proceso de setup del duckiebot, los que seguimos tratando de superar. El problema surge con una interfaz de navegador que maneja los contenedores `docker` que se ejecutan en el duckiebot, y por alguna razón no tiene los permisos necesarios para editar las configuraciones del duckiebot.

Dentro de la siguiente semana de trabajo intentaremos destrabar este problema y ponernos de vuelta al día con nuestra planificación.

También encontramos un problema relativamente menor con la conexión al duckiebot mediante `ssh`, donde al existir una llave anterior guardada para el dominio `duckiebot.local` que no coincidía con la del duckiebot nuevo, el comando advertía que se podría tratar de un ataque MITM/DNS spoofing. Un workaround para este problema es simplemente ejecutar el comando usando `sudo`, aunque la solución correcta es eliminar la llave guardada, reconectar, y aceptar la llave nueva.