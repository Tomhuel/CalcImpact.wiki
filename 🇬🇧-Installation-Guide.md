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

## Windows
### Java and Maven installation
First of all we check if we have Java installed in our computer and what version is it. You must open a CMD and write the next command:

` java -version `

If we don't have it in our computer or the version is older than we recommend, install it by going [here](https://www.oracle.com/java/technologies/java-se-glance.html) and download the version that you want. When you complete the installation, check if you installed it correctly with: 

` java -version `

Then we check if we have Maven installed with:

`mvn -version`

If we don't have it in our computer or the version is older than we recommend, install it by going [here](https://maven.apache.org/download.cgi) and download the version that you want for Windows. Once you download it just unzip the file and add environment variables PATH with this: `C:\"Program Files"\Maven\apache-maven-X.X.X\bin` and create a new environment variable: MAVEN_HOME with the value `C:\"Program Files"\Maven\apache-maven-X.X.X`. Change the X with the versión that you installed. Then open a console and use:

`mvn -version`



## MAC OS
### Java and Maven installation
First of all we check if we have Java installed in our computer and what version is it. You must open a CMD and write the next command:

` java -version `

If we don't have it in our computer or the version is older than we recommend, install it by going [here](https://www.oracle.com/java/technologies/java-se-glance.html) and download the version that you want. When you complete the installation, check if you installed it correctly with: 

` java -version `

Then we check if we have Maven installed with:

`mvn -version`

If we don't have it in our computer or the version is older than we recommend, install it by going [here](https://maven.apache.org/download.cgi) and download the version that you want for MAC OS. Once you download it you must change the permission with the command: `chown -R root:NombreDeUsuario ruta/apache-maven*` .Then we move to /opt and we open the file .profile with a notepad and add the following instruction: `PATH=$PATH:/opt/apache-maven/bin`. Save and close and then open a console and use:

`mvn -version`

## Linux
### Java and Maven installation
First of all we check if we have Java installed in our computer and what version is it. You must open a CMD and write the next command:

` java -version `

If we don't have it in our computer or the version is older than we recommend, install it with the apt command. When you complete the installation, check if you installed it correctly with  ` java -version `. Replace the % with the version of JDK that we recommend

` apt update `
` apt install openjdk-%%-jdk ` 


Then we check if we have Maven installed with:

` mvn -version `

If we don't have it in our computer or the version is older than we recommend, install it with the apt command:

` apt update `
` apt install maven `

And finally check if you installed it correctly:

` mvn-version `
