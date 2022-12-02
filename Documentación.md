# INSTALACIÓN DE ROS 2 #


Información extraida de http://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html

## Establacer configuración regional ## 

Asegúrese de tener una configuración regional que admita ___UTF-8.___ Si se encuentra en un entorno mínimo (como un contenedor docker), la configuración regional puede ser algo mínimo como __POSIX__. Probamos con los siguientes ajustes. Sin embargo, debería estar bien si está utilizando una configuración regional compatible con UTF-8 diferente.


```
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```
  

## Fuentes de configuración ##
Deberá agregar el repositorio apt de ROS 2 a su sistema.

Primero asegúrese de que el [repositorio de Ubuntu Universe](https://help.ubuntu.com/community/Repositories/Ubuntu) esté habilitado.

```
sudo apt install software-properties-common
sudo add-apt-repository universe
```

Ahora agregue la clave GPG de ROS 2 con apt.

```
sudo apt update && sudo apt install curl
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

Luego agregue el repositorio a su lista de fuentes.

```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```
## Instalar paquetes ROS 2 ## 
Actualice los cachés de su repositorio apt después de configurar los repositorios.

```
sudo apt update
```

Los paquetes de ROS 2 se basan en sistemas Ubuntu que se actualizan con frecuencia. Siempre se recomienda que se asegure de que su sistema esté actualizado antes de instalar nuevos paquetes.

```
sudo apt upgrate
```


### Advertencia ### 

Debido a las primeras actualizaciones en Ubuntu 22.04, es importante que los paquetes relacionados con **systemd** y **udev** se actualicen antes de instalar ROS 2. La instalación de las dependencias de ROS 2 en un sistema recién instalado sin actualizar puede desencadenar la eliminación de paquetes críticos del sistema .


Consulte [ros2/ros2#1272](https://github.com/ros2/ros2/issues/1272) y [Launchpad #1974196](https://bugs.launchpad.net/ubuntu/+source/systemd/+bug/1974196) para obtener más información.


Instalación de escritorio (recomendada): ROS, RViz, demostraciones, tutoriales.

```
sudo apt install ros-humble-desktop
```

ROS-Base Install (Bare Bones): bibliotecas de comunicación, paquetes de mensajes, herramientas de línea de comandos. Sin herramientas GUI.

```
sudo apt install ros-humble-ros-base
```

Herramientas de desarrollo: Compiladores y otras herramientas para construir paquetes ROS

```
sudo apt install ros-dev-tools
```

## Configuración del entorno ## 
### Obtener el script de configuración ### 
Configure su entorno obteniendo el siguiente archivo.

```
# Replace ".bash" with your shell if you're not using bash
# Possible values are: setup.bash, setup.sh, setup.zsh
source /opt/ros/humble/setup.bash
```

## Pruebe algunos ejemplos ##
### Hablador - oyente ### 
Si instaló **ros-humble-desktop** arriba, puede probar algunos ejemplos.

En una terminal, obtenga el archivo de instalación y luego ejecute un C++ **talker**:

```
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker
```

En otra fuente de terminal, el archivo de instalación y luego ejecute Python **listener**:

```
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_py listener
```

Deberías ver el **talker** dicho que son **Publishing** mensajes y el **listener** dicho esos mensajes. Esto verifica que las API de C++ y Python funcionan correctamente.

## Próximos pasos después de la instalación ## 
Continúe con los [tutoriales y las demostraciones](http://docs.ros.org/en/humble/Tutorials.html) para configurar su entorno, crear su propio espacio de trabajo y paquetes, y aprender los conceptos básicos de ROS 2.

## Usando el puente ROS 1 ## 

El puente ROS 1 puede conectar temas de ROS 1 a ROS 2 y viceversa. [Consulte la documentación](https://github.com/ros2/ros1_bridge/blob/master/README.md) dedicada sobre cómo construir y usar el puente ROS 1.

## Implementaciones adicionales de RMW (opcional) ## 
El middleware predeterminado que usa ROS 2 es , pero el middleware (RMW) se puede reemplazar en tiempo de ejecución. Consulte la [guía](http://docs.ros.org/en/humble/How-To-Guides/Working-with-multiple-RMW-implementations.html) sobre cómo trabajar con múltiples 
```
RMW.Fast DDS
```

## Solución de problemas ## 
Las técnicas de solución de problemas se pueden encontrar [aquí](http://docs.ros.org/en/humble/How-To-Guides/Installation-Troubleshooting.html) 

## Desinstalar ## 
Si necesita desinstalar ROS 2 o cambiar a una instalación basada en fuente una vez que ya haya instalado desde binarios, ejecute el siguiente comando:
```
sudo apt remove ~nros-humble-* && sudo apt autoremove
```
También es posible que desee eliminar el repositorio:

```
sudo rm /etc/apt/sources.list.d/ros2.list
sudo apt update
sudo apt autoremove
# Consider upgrading for packages previously shadowed.
sudo apt upgra
```