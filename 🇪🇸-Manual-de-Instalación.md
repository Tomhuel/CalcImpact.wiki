# Requisitos de la instalación de CalcImpact

## Requisitos hardware

| Nombre | Descripción |
| ------------ | ------------ |
| Procesador | Intel Core i3 o superior, mínimo doble núcleo a 1 GHz |
| RAM | 2GB |
| Espacio en disco duro | ~1GB |
| Conexión a Internet | Necesaria |


## Requisitos Software

| Nombre | Descripción |
| ------------ | ------------ |
| Sistema Operativo | Windows, Mac, Linux |
| Java | JDK 1.8 |


## Instalación
A continuación se detallará la forma de instalar el programa o programas necesarios para el despliegue de la aplicación dependiendo de tu sistema operativo.

## Windows
### Instalación Java y Maven
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Debemos abrir la CMD y escribir lo siguiente: ``` java -version ```

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo descargando desde el siguiente enlace la versión deseada. Una vez descargado procederemos a ejecutar el archivo y comenzar la instalación siguiendo los pasos del instalador. Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente realizamos el paso anterior.

Haremos lo mismo con Maven, comprobaremos en el CMD si ya lo tenemos y cual es su versión con:

`mvn -version`

Si no lo tenemos o su versión es inferior a la requerida podemos descargarnos desde el siguiente enlace la versión deseada que sea compatible con nuestro sistema operativo. Una vez descargado solo deberemos descomprimir el archivo y situarlo donde queramos, en mi caso por ejemplo lo he colocado en "C:/Archivos de Programa/Maven" . Una vez hecho esto deberemos añadirlo a las variables de entorno PATH con lo siguiente: C:\"Archivos de Programa"\Maven\apache-maven-X.X.X\bin, y creamos una variable del sistema con nombre MAVEN_HOME y con valor C:\"Archivos de Programa"\Maven\apache-maven-X.X.X., dónde las X representarán la versión que tengamos. Una vez hecho lo anterior abrimos CMD y comprobamos que funciona correctamente con mvn -version.



## MAC
### Instalación Java y Maven
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Para ello debemos abrir una terminal y escribir lo siguiente: ``` java -version ```

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo descargando desde el siguiente enlace la versión deseada que sea compatible con nuestro sistema operativo. Una vez descargado procederemos a ejecutar el archivo y comenzar la instalación siguiendo los pasos del instalador. Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente abriendo una nueva terminal y ejecutando el comando siguiente:

`java -version`

Haremos lo mismo con Maven, comprobaremos en la terminal si ya lo tenemos y cual es su versión con:

`mvn -version`

Si no lo tenemos o su versión es inferior a la requerida podemos descargarnos desde el siguiente enlace la versión deseada. Una vez descargado solo deberemos descomprimir el archivo y situarlo donde queramos, en mi caso por ejemplo lo he colocado en "Descargas" . Una vez hecho esto deberemos cambiar sus permisos en la terminal con el comando: chown -R root:NombreDeUsuario Downloads/apache-maven*. Una vez hecho esto movemos el directorio a "/opt". Abrimos con un editor el fichero .profile, y añadimos lo siguiente:export PATH=$PATH:/opt/apache-maven/bin, guardamos y cerramos el archivo. Una vez hecho lo anterior abrimos una nueva terminal y comprobamos que funciona correctamente con:

`mvn -version`

## Linux
### Instalación Java y Maven
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Para ello debemos abrir una terminal y escribir lo siguiente: ``` java -version ```

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo desde repositorios. Para ello procederemos a actualizar los repositorios, e instalar el Java OpenJDK en la versión que queramos, bastará con cambiar la palabra XX por la versión que deseemos:

` apt update `
` apt install openjdk-XX-jdk ` 

Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente abriendo la terminal y ejecutando el siguiente comando:

` java -version `

Haremos lo mismo con Maven, comprobaremos en la terminal si ya lo tenemos y cual es su versión con:

` mvn -version `

Si no lo tenemos o su versión es inferior a la requerida podemos descargarlo desde repositorios. Para ello procederemos a actualizar los repositorios, e instalar el Maven en su versión por defecto:

` apt update `
` apt install maven `

Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente abriendo la terminal y ejecutando el siguiente comando:

` mvn-version `
