# Sommaire #


# Introduction #

Le logiciel Cultibox utilise une base de données gérée par le serveur MySQL.

Dans la suite de cette aide, les commandes sont exécutées à partir de l'invite de commande de MySQL. Pour la lancer :

Depuis windows :

```
c:\cultibox\xampp\mysql\bin\mysql.exe --defaults-extra-file="c:\cultibox\xampp\mysql\bin\my-extra.cnf" -h 127.0.0.1 --port=3891 cultibox
```

## Exporter les données ##

Pour exporter les données présentes dans votre base, vous pouvez utiliser l'utilitaire mysqldump.

Pour sauvegarder toute votre base (Windows), dans un fichier nommé c:/bdd.sql :

```
c:\cultibox\xampp\mysql\bin\mysqldump.exe --defaults-extra-file="c:\cultibox\xampp\mysql\bin\my-extra.cnf" -h 127.0.0.1 --port=3891 cultibox > c:/bdd.sql
```

Pour sauvegarder une table (dans l'exemple la table programs ), dans un fichier nommé c:/bdd.sql :

```
c:\cultibox\xampp\mysql\bin\mysqldump.exe --defaults-extra-file="c:\cultibox\xampp\mysql\bin\my-extra.cnf" -h 127.0.0.1 --port=3891 cultibox programs > c:/bdd.sql
```

# Table #

La base de données est constituée de 9 tables :
  * calendar : sauvegarde les données du calendrier
  * configuration : gère les informations de la configuration
  * informations : données concernant la Cultibox et l'ordinateur utilisé
  * logs : toutes les données climatiques sont enregistrées dans cette table
  * notes: notes affichées sur l'écran de bienvenu
  * plugs : la configuration des prises est enregistrée dans cette table
  * power : registre de la puissance consommée des prises
  * program\_index : sauvegarde et gère les programmes journaliers
  * programs : les programmes sont enregistrés dans cette table
  * sensors: cette table contient le type de vos différents capteurs branchés sur la Cultibox

Pour lister les tables disponible, utilisez la commande :

```
SHOW TABLES;
```

Pour lister les colonnes présentes dans une des tables (tbl\_name) :

```
SHOW COLUMNS FROM tbl_name;
```

## calendar ##

### Introduction ###

Cette table contient les événements du calendrier.
<a href='Hidden comment: 
\begin{landscape}
'></a>
### Structure ###

| **Field**     | **Type**        | **Null** | **Key** | **Default** | **Extra**  |
|:--------------|:----------------|:---------|:--------|:------------|:-----------|
| Id          | int(11)       | NO   | PRI | NULL    | auto\_increment |
| Title       | varchar(1000) | YES  |     | NULL    |                |
| Description | varchar(500)  | YES  |     | NULL    |                |
| StartTime   | datetime      | YES  |     | NULL    |                |
| EndTime     | datetime      | YES  |     | NULL    |                |
| Color       | varchar(7)    | NO   |     | #4A40A4 |                |
| Important   | int(1)        | NO   |     | 0       |                |
| program\_index | varchar(30) | YES  |     | NULL    |                |
| Icon        | varchar(30)   | YES  |     | NULL    |                |


## configuration ##

### Introduction ###

Cette table contient la configuration globale.

### Structure ###

| **Field**                 | **Type**       | **Null** | **Key** | **Default**   | **Extra**        |
|:--------------------------|:---------------|:---------|:--------|:--------------|:-----------------|
| id                      | int(11)      | NO   | PRI | NULL            | auto\_increment |
| VERSION                 | varchar(30)  | NO   |     | 1.1.38-noarch   |                |
| COLOR\_HUMIDITY\_GRAPH    | varchar(30)  | NO   |     | blue            |                |
| COLOR\_WATER\_GRAPH       | varchar(30)  | NO   |     | orange          |                |
| COLOR\_LEVEL\_GRAPH       | varchar(30)  | NO   |     | pink            |                |
| COLOR\_PH\_GRAPH          | varchar(30)  | NO   |     | brown           |                |
| COLOR\_EC\_GRAPH          | varchar(30)  | NO   |     | yellow          |                |
| COLOR\_ORP\_GRAPH         | varchar(30)  | NO   |     | blue            |                |
| COLOR\_OD\_GRAPH          | varchar(30)  | NO   |     | red             |                |
| COLOR\_TEMPERATURE\_GRAPH | varchar(30)  | NO   |     | red             |                |
| COLOR\_POWER\_GRAPH       | varchar(30)  | NO   |     | black           |                |
| COLOR\_COST\_GRAPH        | varchar(30)  | NO   |     | purple          |                |
| RECORD\_FREQUENCY        | int(11)      | NO   |     | 5               |                |
| POWER\_FREQUENCY         | int(11)      | NO   |     | 5               |                |
| NB\_PLUGS                | int(11)      | NO   |     | 3               |                |
| UPDATE\_PLUGS\_FREQUENCY  | int(20)      | NO   |     | -1              |                |
| ALARM\_ACTIV             | varchar(4)   | NO   |     | 0000            |                |
| ALARM\_VALUE             | varchar(5)   | NO   |     | 50.00           |                |
| COST\_PRICE              | decimal(6,4) | NO   |     | 0.1249          |                |
| COST\_PRICE\_HP           | decimal(6,4) | NO   |     | 0.1353          |                |
| COST\_PRICE\_HC           | decimal(6,4) | NO   |     | 0.0926          |                |
| START\_TIME\_HC           | varchar(5)   | NO   |     | 22:30           |                |
| STOP\_TIME\_HC            | varchar(5)   | NO   |     | 06:30           |                |
| COST\_TYPE               | varchar(20)  | NO   |     | standard        |                |
| STATISTICS              | varchar(5)   | NO   |     | True            |                |
| SECOND\_REGUL            | varchar(5)   | NO   |     | False           |                |
| ADVANCED\_REGUL\_OPTIONS  | varchar(5)   | NO   |     | False           |                |
| SHOW\_COST               | varchar(5)   | NO   |     | False           |                |
| RESET\_MINMAX            | varchar(5)   | NO   |     | 00:00           |                |
| WIFI                    | boolean      | NO   |     | false           |                |
| WIFI\_SSID               | varchar(32)  | YES  |     |                 |                |
| WIFI\_KEY\_TYPE           | varchar(10)  | NO   |     | NONE            |                |
| WIFI\_PASSWORD           | varchar(63)  | YES  |     |                 |                |
| WIFI\_IP                 | varchar(15)  | NO   |     | 000.000.000.000 |                |
| WIFI\_IP\_MANUAL          | boolean      | NO   |     | false           |                |
| RTC\_OFFSET              | DECIMAL(3,2) | NO   |     | 0               |                |

## informations ##

### Introduction ###

Cette table contient les informations sur la Cultibox et sur l'ordinateur utilisé.

### Structure ###

| **Field**     | **Type**        | **Null** | **Key** | **Default** | **Extra**  |
|:--------------|:----------------|:---------|:--------|:------------|:-----------|
| ID           | int(11)     | NO   | PRI | NULL    | auto\_increment |
| cbx\_id       | int(5)      | NO   |     | 0       |                |
| firm\_version | varchar(7)  | NO   |     | 000.000 |                |
| id\_computer  | varchar(50) | NO   |     | NULL    |                |
| log          | mediumtext  | YES  |     | NULL    |                |

## logs ##

### Introduction ###

Cette table contient les données climatiques.

### Structure ###

| **Field**     | **Type**        | **Null** | **Key** | **Default** | **Extra**  |
|:--------------|:----------------|:---------|:--------|:------------|:-----------|
| timestamp   | varchar(14) | NO   | MUL |         |       |
| record1     | int(4)      | YES  |     | NULL    |       |
| record2     | int(4)      | YES  |     | NULL    |       |
| date\_catch  | varchar(10) | YES  |     | NULL    |       |
| time\_catch  | varchar(10) | YES  |     | NULL    |       |
| fake\_log    | varchar(5)  | NO   |     | False   |       |
| sensor\_nb   | int(4)      | NO   |     | 1       |       |

## notes ##

Cette table contient les notes affichées dans l'écran de bienvenu.

Structure :

| **Field**     | **Type**        | **Null** | **Key** | **Default** | **Extra**  |
|:--------------|:----------------|:---------|:--------|:------------|:-----------|
| id        | int(11)      | NO   | PRI | NULL    | auto\_increment |
| title     | varchar(50)  | NO   |     | NULL    |                |
| desc      | varchar(500) | NO   |     | NULL    |                |
| image     | varchar(50)  | YES  |     | NULL    |                |
| link      | varchar(50)  | YES  |     | NULL    |                |
| type\_link | varchar(30)  | YES  |     | NULL    |                |
| lang      | varchar(5)   | NO   |     | fr\_FR   |                |

## plugs ##

### Introduction ###

Cette table contient la configuration des prises.

### Structure ###

| **Field**     | **Type**        | **Null** | **Key** | **Default** | **Extra**  |
|:--------------|:----------------|:---------|:--------|:------------|:-----------|
| id                    | int(11)      | NO   | PRI | NULL    | auto\_increment |
| PLUG\_ID               | varchar(3)   | YES  |     | NULL    |                |
| PLUG\_NAME             | varchar(30)  | YES  |     | NULL    |                |
| PLUG\_TYPE             | varchar(20)  | NO   |     | other   |                |
| PLUG\_TOLERANCE        | decimal(3,1) | YES  |     | NULL    |                |
| PLUG\_POWER            | int(11)      | YES  |     | NULL    |                |
| PLUG\_POWER\_MAX        | varchar(10)  | NO   |     | 1000    |                |
| PLUG\_REGUL            | varchar(5)   | NO   |     | False   |                |
| PLUG\_REGUL\_SENSOR     | varchar(7)   | NO   |     | 1       |                |
| PLUG\_SENSO            | varchar(1)   | NO   |     | T       |                |
| PLUG\_SENSS            | varchar(1)   | NO   |     | +       |                |
| PLUG\_REGUL\_VALUE      | decimal(3,1) | NO   |     | 35.0    |                |
| PLUG\_SECOND\_TOLERANCE | decimal(3,1) | NO   |     | 0.0     |                |
| PLUG\_COMPUTE\_METHOD   | varchar(1)   | NO   |     | M       |                |

## power ##

### Introduction ###

Cette table contient les données de consommation des prises.

### Structure ###

| **Field**     | **Type**        | **Null** | **Key** | **Default** | **Extra**  |
|:--------------|:----------------|:---------|:--------|:------------|:-----------|
| timestamp   | varchar(14) | NO   | MUL |         |       |
| record      | int(3)      | YES  |     | NULL    |       |
| plug\_number | int(3)      | YES  |     | NULL    |       |
| date\_catch  | varchar(10) | YES  |     | NULL    |       |
| time\_catch  | varchar(10) | YES  |     | NULL    |       |

## programs ##


### Introduction ###

Cette table contient les programmes.

### Structure ###

| **Field**     | **Type**        | **Null** | **Key** | **Default** | **Extra**  |
|:--------------|:----------------|:---------|:--------|:------------|:-----------|
| plug\_id    | int(11)      | NO   |     | NULL       |       |
| time\_start | varchar(6)   | NO   |     | NULL       |       |
| time\_stop  | varchar(6)   | NO   |     | NULL       |       |
| value      | decimal(3,1) | NO   |     | NULL       |       |
| number     | int(11)      | NO   |     | 1          |       |
| date\_start | varchar(10)  | NO   |     | 0000-00-00 |       |
| date\_end   | varchar(10)  | NO   |     | 0000-00-00 |       |
| type       | int(11)      | NO   |     | 0          |       |

## sensors ##

### Introduction ###

Cette table contient le type des capteurs actuellement branchés sur la Cultibox.

### Structure ###

| **Field**     | **Type**        | **Null** | **Key** | **Default** | **Extra**  |
|:--------------|:----------------|:---------|:--------|:------------|:-----------|
| id    | int(11) | NO   | PRI | NULL    |       |
| type  | varchar(1)  | NO   |     | 0       |       |

## program\_index ##

### Introduction ###

Cette table contient les références des différents programmes disponible dans la base programs.

### Structure ###

| **Field**    | **Type**       | **Null** | **Key** | **Default** | **Extra**  |
|:-------------|:---------------|:---------|:--------|:------------|:-----------|
| plug\_id    | int(11)      | NO   |     | NULL       |       |
| time\_start | varchar(6)   | NO   |     | NULL       |       |
| time\_stop  | varchar(6)   | NO   |     | NULL       |       |
| value      | decimal(3,1) | NO   |     | NULL       |       |
| number     | int(11)      | NO   |     | 1          |       |
| date\_start | varchar(10)  | NO   |     | 0000-00-00 |       |
| date\_end   | varchar(10)  | NO   |     | 0000-00-00 |       |
| type       | int(11)      | NO   |     | 0          |       |


<a href='Hidden comment: 
\end{landscape}
'></a>
