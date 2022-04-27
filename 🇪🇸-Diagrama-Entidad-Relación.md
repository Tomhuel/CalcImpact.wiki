<div align="justify">


<img src="https://github.com/Tomhuel/proyecto-ets-daw/blob/main/Imgs/Diagrama%20Entidad-Relacion.drawio.png">

## Tablas

### Tabla Pasiva_Pjs
| Campo | Tipo de campo | ¿Qué se almacena? |
| ------------- | ------------- | ------------- |
| Codigo | SMALLINT AUTO_INCREMENT PRIMARY KEY | Se asigna el código a cada pasiva |
| Nombre | VARCHAR(35) | Nombre de la pasiva |
| Descripción | VARCHAR(2000) | Descripción de la pasiva |
| Potenciador | DECIMAL(4,2) | Potenciador de la pasiva (si es que hay) |

### Tabla Personajes
| Campo | Tipo de campo | ¿Qué se almacena? |
| ------------- | ------------- | ------------- |
| Codigo | SMALLINT AUTO_INCREMENT PRIMARY KEY | Se asigna el código a cada personaje |
| Nombre | VARCHAR(20) | Nombre del personaje |
| Elemento | VARCHAR(7) | Elemento del personaje |
| VidaBase | INT(6) | Vida base del personaje |
| AtaqueBase | INT(4) | Ataque base del personaje |
| DefensaBase | INT(5) | Defensa base del personaje |
| Vida% | DECIMAL(4,2) | Vida adicional del propio personaje |
| Ataque% | DECIMAL(4,2) | Ataque adicional del propio personaje |
| Defensa% | DECIMAL(4,2) | Defensa adicional del propio personaje |
| MaestriaElemental | INT(5) | Maestría Elemental del personaje |
| RecargaEnergia | DECIMAL(4,2) | Recarga de energía del personaje |
| BnElemental | DECIMAL(4,2) | Bono de daño elemental del personaje |
| BnFisico | DECIMAL(4,2) | Bono de daño físico del personaje |
| BnCuracion | DECIMAL(4,2) | Bono de curación del personaje |
| ProbCrit | DECIMAL(4,2) | Probabilidad de crítico del personaje |
| DnCrit | DECIMAL(5,2) | Daño crítico del personaje |
| Pasiva1 | FOREIGN KEY Pasiva_Pjs | Primera pasiva del personaje |
| Pasiva2 | FOREIGN KEY Pasiva_Pjs | Segunda pasiva del personaje |
| Pasiva3 | FOREIGN KEY Pasiva_Pjs | Tercera pasiva del personaje |
| Recurso1 | FOREIGN KEY Recursos | Primer recurso que usa el personaje |
| Recurso2 | FOREIGN KEY Recursos | Segundo recurso que usa el personaje |
| Recurso3 | FOREIGN KEY Recursos | Tercer recurso que usa el personaje |
| Recurso4 | FOREIGN KEY Recursos | Cuarto recurso que usa el personaje |

### Tabla Recursos
| Campo | Tipo de campo | ¿Qué se almacena? |
| ------------- | ------------- | ------------- |
| Codigo | SMALLINT AUTO_INCREMENT PRIMARY KEY | Se asigna el código de cada recurso |
| Calidad1 | VARCHAR(15) | Nombre del recurso con calidad de 1 estrella |
| Calidad2 | VARCHAR(15) | Nombre del recurso con calidad de 2 estrellas |
| Calidad3 | VARCHAR(15) | Nombre del recurso con calidad de 3 estrellas |
| Calidad4 | VARCHAR(15) | Nombre del recurso con calidad de 4 estrellas |
| Calidad5 | VARCHAR(15) | Nombre del recurso con calidad de 5 estrellas |
| Enemigo | FOREIGN KEY Enemigos | Enemigo que puede soltar el recurso |

### Tabla Pasiva_Arma
| Campo | Tipo de campo | ¿Qué se almacena? |
| ------------- | ------------- | ------------- |
| Codigo | SMALLINT AUTO_INCREMENT PRIMARY KEY | Se asigna el código a cada pasiva |
| Nombre | VARCHAR(35) | Nombre de la pasiva |
| Descripción | VARCHAR(2000) | Descripción de la pasiva |
| Potenciador | DECIMAL(4,2) | Potenciador de la pasiva (si es que hay) |

### Tabla Armas
| Campo | Tipo de campo | ¿Qué se almacena? |
| ------------- | ------------- | ------------- |
| Codigo | SMALLINT AUTO_INCREMENT PRIMARY KEY | Se asigna el código a cada arma |
| Nombre | VARCHAR(35) | Nombre del arma |
| AtqBase | INT(5) | Ataque base del arma |
| Substat | DECIMAL(4,2) | Subestadística del arma |
| Pasiva | FOREIGN KEY Pasiva_Arma | Pasiva del arma |
| Recurso1 | FOREIGN KEY Recursos | Primer recurso que usa el arma |
| Recurso2 | FOREIGN KEY Recursos | Segundo recurso que usa el arma |
| Recurso3 | FOREIGN KEY Recursos | Tercer recurso que usa el arma |

### Tabla Artefactos
| Campo | Tipo de campo | ¿Qué se almacena? |
| ------------- | ------------- | ------------- |
| Codigo | SMALLINT AUTO_INCREMENT PRIMARY KEY | Se asigna el código del conjunto de artefactos |
| Nombre | VARCHAR(40) | Nombre del conjunto de artefactos |
| Pasiva1 | VARCHAR(2000) | Pasiva del conjunto de 2 piezas del conjunto de artefactos |
| Pasiva2 | VARCHAR(2000) | Pasiva del conjunto de 4 piezas del conjunto de artefactos |

### Tabla Enemigos
| Campo | Tipo de campo | ¿Qué se almacena? |
| ------------- | ------------- | ------------- |
| Codigo | SMALLINT AUTO_INCREMENT PRIMARY KEY | Se asigna el código del enemigo |
| Nombre | VARCHAR(40) | Nombre del enemigo |
| Recursos | FOREIGN KEY Recursos | Recursos que suelta el enemigo |

___

## Relaciones

| Entidades | Explicación |
| ------------- | ------------- |
| Recursos - Enemigos | Los enemigos pueden soltar uno o varios recursos. Y un recurso puede provenir de uno o varios enemigos distintos |
| Recursos - Personajes | Los personajes usan 4 recursos para subir de nivel. Y estos recursos los utilizan uno o varios personajes |
| Recursos - Arma | Las armas usan 4 recursos para subir de nivel. Y estos recursos los utilizan uno o varias armas |
| Recursos - Localizaciones | Los recursos se encuentran en una o varias localizaciones. Y estas localizaciones tienen uno o varios recursos |
| Personajes - Pasiva_Pjs | Cada personaje tiene obligatoriamente 3 pasivas. Y estas pasivas se pueden repetir en distintos personajes |
| Localizaciones - Artefactos | En algunas localizaciones podemos conseguir artefactos de 1 o varios conjuntos. Y estos artefactos pertenecen a una sola localización |
| Arma - Pasiva_Arma | Cada arma tiene una pasiva, y una pasiva puede pertenecer a 1 o varias armas distintas |
| Localizaciones - Enemigos | Los enemigos se pueden encontrar en 1 o varias localizaciones, y en una localización hay 1 o varios enemigos |
  
  
___

</div>