# Sommaire #


# Introduction #

La Cultibox répond à un certain nombre d'exigences. Le tableau ci-dessous indique pour chaque exigence les critères d'acceptabilités, l'issue associée et le rapport permettant de conclure.


# Cahier des charges #

## environnement ##
<a href='Hidden comment: 
\begin{landscape}
'></a>

| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_operating\_temperature\_°C | Température de fonctionnement (IEC 60068-2-1 & IEC 60068-2-2 & IEC 60068-2-14) | 2 | 25 | 40 | °C | PASS | [CBX 1\_13\_0019](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0019_PTS_operating_temperature_°C_-.pdf) |
| PTS\_operating\_humidity\_RH | Humidité de fonctionnement (IEC 60068-2-30 & IEC 60068-2-78) | 5 | 45 | 90 | %RH | PASS | [CBX 1\_13\_0018](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0018_PTS_operating_humidity_RH_-.pdf) |
| PTS\_operating\_pressure\_range\_mbar | Pression de fonctionnement |  | 1013 |  | mBar | PASS | [CBX 1\_13\_0006](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0006_PTS_operating_pressure_range_mbar_-.pdf) |
| PTS\_operating\_vibrations\_g | Vibrations admissibles de fonctionnement 10Hz-150Hz 5 balayages 3 Axes (IEC 60068-2-6) |  |  | 1 | g | PASS | [CBX\_1\_13\_0015](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0015_PTS_operating_vibrations_g_A.pdf) |

| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_operating\_bumps\_g | Secousses admissibles de fonctionnement (IEC 60068-2-27 6ms 1000 shocks 3 axes) |  |  | 15 | g | PASS | [CBX\_1\_13\_0015](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0015_PTS_operating_vibrations_g_A.pdf) |
| PTS\_operating\_drop\_test\_mm | Chute en fonctionnement (IEC 60068-2-31) |  |  | 1000 | mm | PASS | [CBX\_1\_13\_0007](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0007_PTS_operating_drop_test_mm_A.pdf) |
| PTS\_storage\_temperature\_°C | Température de stockage (IEC 60068-2-1 & IEC 60068-2-2 & IEC 60068-2-14) | 0 | 25 | 60 | °C | PASS |[CBX\_1\_13\_0011](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0011_PTS_storage_temperature_°C_-.pdf) |
| PTS\_storage\_humidity\_RH | Humidité de stockage (IEC 60068-2-30 & IEC 60068-2-78) | 5 | 45 | 95 | %RH | PASS |[CBX\_1\_13\_0020](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0020_PTS_storage_humidity_RH_-.pdf) |

| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_storage\_vibrations\_g | Vibrations admissibles en transport (10Hz-150Hz 5 balayages 3 Axes (IEC 60068-2-6) |  |  | 1 | g | PASS | [CBX\_1\_13\_0015](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0015_PTS_operating_vibrations_g_A.pdf) |
| PTS\_storage\_bumps\_g | Secousses admissibles de fonctionnement (IEC 60068-2-27 6ms 1000 shocks 3 axes)  |  |  | 15 | g | PASS | [CBX\_1\_13\_0015](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0015_PTS_operating_vibrations_g_A.pdf) |
| PTS\_storage\_drop\_test\_cm | Chute en transport |  |  | 1000 | mm | PASS | [CBX\_1\_13\_0007](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0007_PTS_operating_drop_test_mm_A.pdf) |
| PTS\_EMC | Immunité et émission |  |  |  |  | En cours |  [CBX\_1\_13\_0023](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0023_PTS_CEM_B.pdf) |

## Électronique ##
| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_electronic\_input\_voltage | Tension d'entrée admissible  | 4.5 | 5 | 5.5 | V| PASS | [CBX 1\_13\_0003](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/PTS_electronic_input_voltage_current_-.pdf) |
| PTS\_electronic\_input\_current | Courant d'entrée admissible |  |  | 0.5 | A | PASS | [CBX 1\_13\_0003](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/PTS_electronic_input_voltage_current_-.pdf) |
| PTS\_electronic\_precision\_temperature\_°C | Précision température / Capteur de température et d'humidité | -1.2 | 0 | 1.2 | °C par rapport à la vrai valeur | PASS | [CBX\_1\_13\_0009](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0009_PTS_electronic_precision_temperature_°C_A.pdf) |
| PTS\_electronic\_precision\_humidity\_RH | Précision Humidité / Capteur de température et d'humidité | -5 | 0 | 5 | %RH par rapport à la vrai valeur | PASS | [CBX\_1\_13\_0010](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0010_PTS_electronic_precision_humidity_RH_-.pdf) |

| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_electronic\_precision\_underwater\_temperature\_°C | Précision température / Capteur de température immergeable | -1 | 0 | 1 | °C par rapport à la vrai valeur | PASS | [CBX\_1\_14\_0001](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_14_0001_PTS_electronic_range&precision_water_temperature_°C_-.pdf) |
| PTS\_electronic\_battery\_lifetime\_days | Durée de vie non branchée | 100 |  |  | days | PASS | [CBX\_1\_13\_0017](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0017_PTS_electronic_battery_lifetime_days_-.pdf) |
| PTS\_electronic\_rtc\_precision\_sec\_days | Précision de l'horloge | -8 | 0 | 8 | s/jour | PASS | [CBX\_1\_13\_0001](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0001_PTS_electronic_rtc_precision_sec_days_A.pdf) |
| PTS\_electronic\_nb\_logs\_logs | Nombre de logs par jour | 1400 | 1439 | 1439 | logs/jour | PASS | [CBX\_1\_13\_0016](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0016_PTS_electronic_nb_logs_logs_-.pdf) |

| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_electronic\_nb\_sensor | Nombre de capteur de T/RH "branchable" | 0 | 1 | 4 | sensor | PASS | [CBX\_1\_13\_0009](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0009_PTS_electronic_precision_temperature_°C_A.pdf) |
| PTS\_electronic\_nb\_plug\_1000W\_plug | Nombre de prises différentes pilotable | 1 | 2 | 9 | prises | PASS |[CBX\_1\_13\_0013](http://code.google.com/p/cultibox/source/browse/trunk/02_documentation/05_verif/CBX_1_13_00013_PTS_Electronic_nb_state_change_nb_plug1000W_3500W_plug_one_reponse_time_A.pdf) |
| PTS\_electronic\_nb\_plug\_3500W\_plug | Nombre de prises différentes pilotable | 1 | 1 | 8 | prises | PASS |[CBX\_1\_13\_0013](http://code.google.com/p/cultibox/source/browse/trunk/02_documentation/05_verif/CBX_1_13_00013_PTS_Electronic_nb_state_change_nb_plug1000W_3500W_plug_one_reponse_time_A.pdf) |
| PTS\_electronic\_transmitter\_distance\_m | Distance d'émission | 3 |  |  | m | PASS | [CBX\_1\_13\_0022](http://code.google.com/p/cultibox/source/browse/trunk/02_documentation/05_verif/CBX_1_13_0022_PTS_electronic_transmitter_distance_m_-.pdf) |

| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_electronic\_plug\_one\_reponse\_time\_s | Temps de réponse d'une prise |  |  | 5 | s | PASS |[CBX\_1\_13\_0013](http://code.google.com/p/cultibox/source/browse/trunk/02_documentation/05_verif/CBX_1_13_00013_PTS_Electronic_nb_state_change_nb_plug1000W_3500W_plug_one_reponse_time_A.pdf) |
| PTS\_electronic\_regulation\_temperature | Être capable de réguler une prise / T |  |  |  |  | PASS | [CBX\_1\_13\_0012](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0012_PTS_electronic_regulation_temperature_humidity_A.pdf) |
| PTS\_electronic\_regulation\_humidity | Etre capable de réguler une prise / RH |  |  |  |  | PASS | [CBX\_1\_13\_0012](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0012_PTS_electronic_regulation_temperature_humidity_A.pdf) |
| PTS\_electronic\_regulation\_Secondary | Etre capable d'effectuer une régulation secondaire |  |  |  |  | PASS | [CBX\_1\_13\_0012](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0012_PTS_electronic_regulation_temperature_humidity_A.pdf) |
| PTS\_electronic\_day\_program | Etre capable d'effectuer un programme au jour |  |  |  |  | PASS | [CBX\_1\_14\_0003](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_14_0003_PTS_electronic_day_program_-.pdf) |

| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_electronic\_nb\_state\_plug\_change\_day | Nombre de changement d'état pour l'ensemble des prises chaque jour | 250 |  |  | change | PASS |[CBX\_1\_13\_0013](http://code.google.com/p/cultibox/source/browse/trunk/02_documentation/05_verif/CBX_1_13_00013_PTS_Electronic_nb_state_change_nb_plug1000W_3500W_plug_one_reponse_time_A.pdf) |
| PTS\_electronic\_temperature\_range\_°C | Plage de mesure de température / Capteur de température et d'humidité  | 0 |  | 60 | °C |  PASS | [CBX\_1\_13\_0009](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0009_PTS_electronic_precision_temperature_°C_A.pdf) |
| PTS\_electronic\_humidity\_range\_RH | Plage de mesure d'humidité / Capteur de température et d'humidité | 0 |  | 100 | %RH | PASS | [CBX\_1\_13\_0010](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0010_PTS_electronic_precision_humidity_RH_-.pdf) |

| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_electronic\_underwater\_temperature\_range\_°C | Plage de mesure de température / Capteur de température immergeable  | 0 |  | 70 | °C | PASS | [CBX\_1\_14\_0001](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_14_0001_PTS_electronic_range&precision_water_temperature_°C_-.pdf) |
| PTS\_electronic\_alarm | Arrêt des prises sous certaines conditions  |  |  |  |  | PASS | [CBX 1\_13\_0008](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0008_PTS_electronic_alarm_-.pdf) |
| PTS\_electronic\_SDcard | Taille de la carte SD  | 1 | 2 | 2 | Go | PASS | [CBX 1\_13\_0005](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0005_PTS_electronic_SDcard_-.pdf) |

## Mécanique ##
| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_mechanic\_RJ12\_length | Longueur du câble RJ12 | 3 | 3 |  | m | PASS | [CBX 1\_13\_0004](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0004_PTS_mechanic_cable_length_-.pdf) |
| PTS\_mechanic\_USB\_length | Longueur du câble USB | 1 | 1.5 |  | m | PASS | [CBX 1\_13\_0004](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0004_PTS_mechanic_cable_length_-.pdf) |

## Fiabilité ##
| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_reliability\_main | Taux de défaillance de la Cultibox sur la période de garantie  |  |  | 5 | % | PASS | [CBX\_1\_13\_0014](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0014_PTS_reliability_-.pdf) |
| PTS\_reliability\_sensor | Taux de défaillance de la Cultibox sur la période de garantie  |  |  | 1 | % | PASS | [CBX\_1\_13\_0014](http://cultibox.googlecode.com/svn/trunk/02_documentation/05_verif/CBX_1_13_0014_PTS_reliability_-.pdf) |

## Logiciel ##
| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_soft | Vérification des fonctionnalités du logiciel |  |  |  |  | PASS | CBX\_1\_13\_0021 |

## Documentation ##
| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_documentation\_project\_qualification |  |  |  |  |  | PASS | [Lien](http://code.google.com/p/cultibox/wiki/pts) |
| PTS\_documentation\_users\_manual |  |  |  |  |  | PASS | [Lien](http://code.google.com/p/cultibox/wiki/Introduction) |
| PTS\_documentation\_users\_storage |  |  |  |  |  | PASS  | [Lien](http://code.google.com/p/cultibox/wiki/general_caution) |
| PTS\_documentation\_users\_general\_caution |  |  |  |  |  | PASS | [Lien](http://code.google.com/p/cultibox/wiki/general_caution) |
| PTS\_documentation\_technical\_documentation |  |  |  |  |  | en cours | CBX\_4\_13\_0001 |

## Vérification ##
| **Mot clé** | **Description** | **Min** | **Typique** | **Max** | **Unité** | **Status** | **Lien** |
|:-------------|:----------------|:--------|:------------|:--------|:-----------|:-----------|:---------|
| PTS\_verif\_marquage\_CE |  |  |  |  |  | en cours | [Lien](http://code.google.com/p/cultibox/wiki/declaration_ce) |
| PTS\_verif\_directive\_CE |  |  |  |  |  | en cours | CBX\_4\_13\_0002 CBX\_4\_13\_0003 CBX\_4\_13\_0004 |


<a href='Hidden comment: 
\end{landscape}
'></a>