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


## Instalaciones 

***

## Windows
### Instalación Java y Maven
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Debemos abrir la CMD y escribir lo siguiente: ``` java -version ```

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo descargando desde el siguiente [enlace](https://www.oracle.com/java/technologies/java-se-glance.html) la versión deseada. Tras completar los pasos del instalador comprobamos que se haya instalado correctamente realizamos el comando anterior.

Luego revisaremos si tenemos Maven instalado:

`mvn -version`

Si no lo tenemos o su versión es inferior a la requerida podemos descargarnos desde el siguiente [enlace](https://maven.apache.org/download.cgi) la versión deseada que sea compatible con nuestro sistema operativo. Una vez descargado solo deberemos descomprimir el archivo y deberemos añadirlo a las variables de entorno PATH con lo siguiente: C:\"Archivos de Programa"\Maven\apache-maven-X.X.X\bin, y creamos una variable del sistema con nombre MAVEN_HOME y con valor C:\"Archivos de Programa"\Maven\apache-maven-X.X.X., dónde las X representarán la versión que tengamos. Una vez hecho lo anterior abrimos CMD y comprobamos que funciona correctamente con: 

`mvn -version`



## MAC OS
### Instalación Java y Maven
En primer lugar comprobamos si tenemos Java instalado y cual es su versión. Para ello debemos abrir una terminal y escribir lo siguiente: ``` java -version ```

Si no lo tenemos instalado o su versión es inferior a la requerida podemos instalarlo descargando desde el siguiente [enlace](https://www.oracle.com/java/technologies/java-se-glance.html) la versión deseada.Cuando haya finalizado la instalación comprobamos que se haya instalado correctamente abriendo una nueva terminal y ejecutando el comando siguiente:

`java -version`

Luego revisaremos si tenemos Maven instalado:

`mvn -version`


Si no lo tenemos o su versión es inferior a la requerida podemos descargarnos desde el siguiente [enlace](https://maven.apache.org/download.cgi) la versión deseada. Una vez hecho esto deberemos cambiar sus permisos en la terminal con el comando: chown -R root:NombreDeUsuario ruta/apache-maven*. Una vez hecho esto movemos el directorio a "/opt". Abrimos con un editor el fichero .profile, y añadimos lo siguiente:export PATH=$PATH:/opt/apache-maven/bin, guardamos y cerramos el archivo. Una vez hecho lo anterior abrimos una nueva terminal y comprobamos que funciona correctamente con:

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
