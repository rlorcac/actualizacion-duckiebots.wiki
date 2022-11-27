# Requisitos


# Sistema Operativo
Empezaremos con una instalación en blanco de Ubuntu Server 22.04.1 en 64 bits.
La elección de sistema operativo es porque esta es la versión más reciente de Ubuntu Server al cierre de esta edición, y la arquitectura es ya que en particular 
## Flashear la SD

# Packages útiles
Ahora vamos a instalar (o asegurarnos de que estén instalados) algunos packages útiles: `vim` ([Docs](https://vimhelp.org/), a nuestra preferencia es mejor que `nano`), `byoubu` ([Docs](https://www.byobu.org/documentation), permite tener múltiples pestañas de consola), `git` ([Manual de referencia](https://git-scm.com/docs), sistema de control de versiones)
Entonces, actualizamos la lista de packages de `apt`:

`$ sudo apt update`

Instalamos los packages ya mencionados:

`$ sudo apt install vim byobu git -y`

(el `-y` es opcional, significa que queremos instalar todos los requisitos y no importa cuanto espacio tomen)

Actualizamos todos los packages:

`$ sudo apt upgrade -y`

(de nuevo, el `-y` es porque queremos actualizar todo lo que sea necesario)

# Instalación de ROS

## Agregar sources

Para este paso es conveniente [conectarse por `ssh`](# Conexión por `ssh`)


# Conexión por `ssh`


# Troubleshooting