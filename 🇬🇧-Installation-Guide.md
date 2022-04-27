# The requirements of the installation of CalcImpact

## Hardware requirements

| Name | Description |
| ------------ | ------------ |
| CPU | Intel Core i3 or higher, double core minimum at 1 GHz |
| RAM | 2GB |
| Size | ~1GB |
| Internet | Needed |


## Software requirements

| Name | Description |
| ------------ | ------------ |
| Operative System | Windows, Mac, Linux |
| Java | JDK 1.8 |


## Installations 

***

## Windows
### Java and Maven installation
First of all we check if we have Java installed in our computer and what version is it. You must open a CMD and write the next command:

` java -version `

If we don't have it in our computer or the version lower that we recommend, install it by going here and download the version that you want. When you complete the installation, check if you installed it correctly with: 

` java -version `


Luego revisaremos si tenemos Maven instalado:

`mvn -version`

Si no lo tenemos o su versión es inferior a la requerida podemos descargarnos desde el siguiente enlace la versión deseada que sea compatible con nuestro sistema operativo. Una vez descargado solo deberemos descomprimir el archivo y deberemos añadirlo a las variables de entorno PATH con lo siguiente: C:\"Archivos de Programa"\Maven\apache-maven-X.X.X\bin, y creamos una variable del sistema con nombre MAVEN_HOME y con valor C:\"Archivos de Programa"\Maven\apache-maven-X.X.X., dónde las X representarán la versión que tengamos. Una vez hecho lo anterior abrimos CMD y comprobamos que funciona correctamente con: 

`mvn -version`



## MAC OS
### Instalación Java y Maven
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Para ello debemos abrir una terminal y escribir lo siguiente: ``` java -version ```

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo descargando desde el siguiente enlace la versión deseada que sea compatible con nuestro sistema operativo.Cuando haya finalizado la instalación comprobamos que se haya instalado correctamente abriendo una nueva terminal y ejecutando el comando siguiente:

`java -version`

Luego revisaremos si tenemos Maven instalado:

`mvn -version`

Si no lo tenemos o su versión es inferior a la requerida podemos descargarnos desde el siguiente enlace la versión deseada. Una vez hecho esto deberemos cambiar sus permisos en la terminal con el comando: chown -R root:NombreDeUsuario ruta/apache-maven*. Una vez hecho esto movemos el directorio a "/opt". Abrimos con un editor el fichero .profile, y añadimos lo siguiente:export PATH=$PATH:/opt/apache-maven/bin, guardamos y cerramos el archivo. Una vez hecho lo anterior abrimos una nueva terminal y comprobamos que funciona correctamente con:

`mvn -version`

## Linux
### Instalación Java y Maven
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Para ello debemos abrir una terminal y escribir lo siguiente: ``` java -version ```

Si no lo tenemos o su versión es inferior a la recomendada lo instalaremos. Reemplaza los % por la versión de JDK que quieras instalar

` apt update `
` apt install openjdk-%%-jdk ` 

Cuando la instalación haya finalizado comprobamos que se haya instalado correctamente: 

` java -version `

Luego revisaremos si tenemos Maven instalado:

` mvn -version `

Si no lo tenemos o su versión es inferior a la recomendada lo instalaremos mediante el siguiente comando:

` apt update `
` apt install maven `

Cuando la instalación haya finalizado comprobamos si tenemos Maven instalado:

` mvn-version `
