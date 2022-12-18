# Requisitos
Para este proceso de instalación necesitaremos:
- Una RaspberryPi 3B
- Un computador con sistema operativo Ubuntu 22.04 y lector SD
- Conexión a internet mediante cable de red (ethernet)
- Un cable ethernet para conectar la RaspberryPi al computador

# Sistema Operativo
Empezaremos con una instalación en blanco de Ubuntu Server 22.04.1 en 64 bits.

La elección de sistema operativo es porque esta es la versión más reciente de Ubuntu Server al cierre de esta edición, y la arquitectura es ya que en particular la arquitectura de 32 bits que utiliza Ubuntu para RaspberryPi (`armhf`) parece no tener packages de ROS2 en `apt`, mientras que la de 64 bits (`arm64`) sí.

## Flashear la SD

Utilizando [RaspberryPi imager](https://github.com/raspberrypi/rpi-imager/releases), nos aseguramos de estar usando el OS y opciones correctas (como se indica abajo), seleccionamos nuestra SD en "CHOOSE STORAGE" y clickeamos "WRITE"

### OS

Ubuntu Server 22.04.1 LTS (64-bit)

![OS: Ubuntu Server 22.04.1 LTS (64-bit)](https://user-images.githubusercontent.com/89880069/204145168-e9202b46-2834-4186-a07b-a8b8abd75908.png)

### Opciones

- Set hostname: `duckiebot.local`

- Enable SSH

  - Use password authentication.

- Set username and password:

  - Username: `duckiebot`

  - Password: `quackquack`

![SSH + Login settings](https://user-images.githubusercontent.com/89880069/204145164-2af5c1b1-3d38-43ef-9cba-946db4e7df78.png)

- Locale settings:

  - Timezone: `America/Santiago` (depende de donde estemos)

  - Keyboard layout: `latam` (depende de cual estamos usando)

![Locale settings](https://user-images.githubusercontent.com/89880069/204145167-d7441d00-4c48-4f18-92a1-d41426990881.png)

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

La mayor parte de esta sección está basada en la [guía de instalación de ROS Humble (en inglés)](http://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html) y se cubre además en la sección de la documentación [Instalación de ROS 2](https://github.com/rlorcac/actualizacion-duckiebots/wiki/Documentaci%C3%B3n#instalaci%C3%B3n-de-ros-2)

Primero, nos aseguramos que el `locale` soporte UTF-8:

`$ locale`

Deberíamos obtener un output del tipo siguiente, lo relevante es que todo termine en `.UTF-8`:

```
LANG=en_US.UTF-8
LANGUAGE=
LC_CTYPE="en_US.UTF-8"
LC_NUMERIC=es_CL.UTF-8
LC_TIME=es_CL.UTF-8
LC_COLLATE="en_US.UTF-8"
LC_MONETARY=es_CL.UTF-8
LC_MESSAGES="en_US.UTF-8"
LC_PAPER=es_CL.UTF-8
LC_NAME=es_CL.UTF-8
LC_ADDRESS=es_CL.UTF-8
LC_TELEPHONE=es_CL.UTF-8
LC_MEASUREMENT=es_CL.UTF-8
LC_IDENTIFICATION=es_CL.UTF-8
LC_ALL=
```

## Agregar sources

Para este paso es conveniente [conectarse por `ssh`](#conexión-por-ssh) porque algunos comandos son bastante largos.


## Instalar `rosdep`

`$ sudo apt install python3-rosdep2 -y`


# Conexión por `ssh`

Primero, conectamos la RaspberryPi al computador mediante cable ethernet

Luego, en el computador, intentamos conectar a la RaspberryPi mediante `ssh`:

`$ ssh duckiebot@duckiebot.local`

Esto nos pedirá la contraseña de `duckiebot@duckiebot.local`, la que configuramos como `quackquack`

Si todo funciona correctamente, veremos que nuestro user cambia de `user@hostname` a `duckiebot@duckiebot`

Si esto no sucede, ver la sección de [troubleshooting para `ssh`](#ssh)

# Troubleshooting

## `ssh`

### `connection refused`

Al parecer sucede si en la instalación del sistema operativo no se activa la opción "Enable SSH"

En la RaspberryPi:

`$ sudo vim /etc/ssh/sshd_config`

Cambiar `PasswordAuthentication` a `yes` y `PubkeyAuthentication` a `no`

Luego de esto reintentar

### `no route to host`

Desde el computador:

Intentamos hacer `ping` al duckiebot, para ver si la conexión existe:

`$ ping duckiebot.local`

En la RaspberryPi:

```
$ sudo ufw allow 22/tcp
$ sudo ufw reload
```

### Advertencia sobre posible Man-in-the-middle/DNS spoofing

Esto ocurre cuando ya tenemos un host registrado para `duckiebot.local` (i.e. cuando ya habíamos estado trabajando en otro duckiebot) y es muy simple de resolver, simplemente borramos la llave pública registrada para el duckiebot anterior. 

En el computador:

`$ ssh-keygen -f "/home/USER/.ssh/known_hosts" -R "duckiebot.local"`

Luego de esto intentamos conectar de nuevo.