<div align="justify">

<img src="https://github.com/Tomhuel/proyecto-ets-daw/blob/main/Imgs/entidadrelacion_eng.png">

<img src="https://github.com/Tomhuel/proyecto-ets-daw/blob/main/Imgs/Diagram%20Entity-Relation.png">

## Tables

### Table Chrts_Passive
| Field | Type of Field | ¿What's storaged? |
| ------------- | ------------- | ------------- |
| Code | SMALLINT AUTO_INCREMENT PRIMARY KEY | A code is asigned to each passive |
| Name | VARCHAR(35) | Passive's name |
| Description | VARCHAR(2000) | Passive's description |
| Power_up | DECIMAL(4,2) | Passive's power-up |

### Table Characters
| Field | Type of Field | ¿What's storaged? |
| ------------- | ------------- | ------------- |
| Code | SMALLINT AUTO_INCREMENT PRIMARY KEY | A code is asigned to each character |
| Name | VARCHAR(20) | Character's name |
| Element | VARCHAR(7) | Character's element |
| BaseHp | INT(6) | Character's base health |
| BaseAtk | INT(4) | Character's base attack |
| BaseDef | INT(5) | Character's base defense |
| Hp% | DECIMAL(4,2) | Character's aditional health |
| Atk% | DECIMAL(4,2) | Character's aditional attack |
| Def% | DECIMAL(4,2) | Character's aditional defense |
| Elemental_Mastery | INT(5) | Character's elemental mastery |
| Energy_Recharge | DECIMAL(4,2) | Character's energy recharge |
| Elemental_Bonus | DECIMAL(4,2) | Character's elemental bonus |
| Physical_Bonus | DECIMAL(4,2) | Character's physical damage bonus |
| Curation_Bonus | DECIMAL(4,2) | Character's curation bonus |
| Crit_Rate | DECIMAL(4,2) | Character's critical rate |
| Crit_Dmg | DECIMAL(5,2) | Character's critical damage |
| Passive1 | FOREIGN KEY Pasiva_Pjs | Character's first passive |
| Passive2 | FOREIGN KEY Pasiva_Pjs | Character's second passive |
| Passive3 | FOREIGN KEY Pasiva_Pjs | Character's third passive |
| Resource1 | FOREIGN KEY Recursos | Character's first resource |
| Resource2 | FOREIGN KEY Recursos | Character's second resource |
| Resource3 | FOREIGN KEY Recursos | Character's third resource |
| Resource4 | FOREIGN KEY Recursos | Character's fourth resource |

### Table Resources
| Field | Type of Field | ¿What's storaged? |
| ------------- | ------------- | ------------- |
| Code | SMALLINT AUTO_INCREMENT PRIMARY KEY | A code is asigned to each resource |
| Quality1 | VARCHAR(15) | Resource's name with quality 1 star |
| Quality2 | VARCHAR(15) | Resource's name with quality 2 star |
| Quality3 | VARCHAR(15) | Resource's name with quality 3 star |
| Quality4 | VARCHAR(15) | Resource's name with quality 4 star |
| Quality5 | VARCHAR(15) | Resource's name with quality 5 star |
| Enemy | FOREIGN KEY Enemigos | Enemy that can drop the resource |

### Table Wpn_Passive
| Field | Type of Field | ¿What's storaged? |
| ------------- | ------------- | ------------- |
| Code | SMALLINT AUTO_INCREMENT PRIMARY KEY | A code is asigned to each passive |
| Name | VARCHAR(35) | Passive's name |
| Description | VARCHAR(2000) | Passive's description |
| Power_up | DECIMAL(4,2) | Passive's power-up |

### Table Weapon
| Field | Type of Field | ¿What's storaged? |
| ------------- | ------------- | ------------- |
| Code | SMALLINT AUTO_INCREMENT PRIMARY KEY | A code is asigned to each weapon |
| Name | VARCHAR(35) | Weapon's name |
| BaseAtk | INT(5) | Weapon's base attack |
| Substat type | VARCHAR(15) | Weapon's substatistic |
| Substat | DECIMAL(4,2) | Weapon's substatistic value |
| Passive | FOREIGN KEY Pasiva_Arma | Weapon's passive |
| Resource1 | FOREIGN KEY Recursos | Weapon's first resource |
| Resource2 | FOREIGN KEY Recursos | Weapon's second resource |
| Resource3 | FOREIGN KEY Recursos | Weapon's third resource |

### Table Artifacts
| Field | Type of Field | ¿What's storaged? |
| ------------- | ------------- | ------------- |
| Code | SMALLINT AUTO_INCREMENT PRIMARY KEY | A code is asigned to each artifact set |
| Name | VARCHAR(40) | Artifact's set name |
| Passive1 | VARCHAR(2000) | Artifact's set passive of 2 pieces |
| Passive2 | VARCHAR(2000) | Artifact's set passive of 4 pieces |

### Table Enemies
| Field | Type of Field | ¿What's storaged? |
| ------------- | ------------- | ------------- |
| Code | SMALLINT AUTO_INCREMENT PRIMARY KEY | A code is asigned to each enemy |
| Name | VARCHAR(40) | Enemy's name |
| Resource | FOREIGN KEY Recursos | Enemy's resources |

___

## Relations

| Entitys | Explanation |
| ------------- | ------------- |
| Resources - Enemies | The enemies can drop some resources. A resource can be dropped by one or various enemies. |
| Resources - Characters | The characters uses 4 resources to level up. And those resources are used by different characters |
| Resources - Weapon | The weapons uses 3 resources to level up. And those resources are used by different weapons |
| Characters - Chrts_Passive | Each character has 3 passives. And those passives can be repeated on different characters |
| Weapon - Wpn_Passive | Each weapon has one passive, and a passive can be belong from various different weapons |
| Characters - Artifacts | Each character can use 5 artifacts as maximum. And an artifact just can be used by one character |
  
  
___

</div>