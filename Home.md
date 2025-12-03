# Rapport sur l'utilisation d'un lecteur de carte RFID

## Introduction

Dans ce rapport nous allons voir comment utiliser (brancher, coder...) un lecteur de carte RFID accompagné d'un buzzer et de deux leds. Lorsque le lecteur détectera une carte, la led s'allumera en vert et le buzzer sonnera. Sinon, la led est allumé en rouge et le buzzer restera silencieux. Nous allons également utiliser node-red qui nous permettra d'afficher facilement un petit site internet qui nous informera si notre compte est connecté.

Voici une photo récapitulative des élements : 

<img width="854" height="378" alt="Image d'introduction" src="https://github.com/user-attachments/assets/6c7d938e-9d51-485c-8cce-15dc4f732348" />

## Aperçu du projet 

Pour ce projet nous auront donc besoin : 

        - D'une carte arduino R4 Wifi
        - D'un lecteur RFID
        - Un buzzer
        - 2 leds + 2 résistances
        - un cable usbc
        - de petits fils électriques

Voici un schéma très simplifié : 

<img width="768" height="512" alt="Schéma arduino2" src="https://github.com/user-attachments/assets/287303c9-9391-4346-8db8-c42c83e65240" />


Voici un diagramme plus précis des liens entre les différents éléments : 

<img width="630" height="389" alt="Diagramme_capteur_vivant4" src="https://github.com/user-attachments/assets/99e0d0d2-8c26-495a-86ee-fcc7fce9e6e5" />


Maintenant nous allons parler des branchements électriques de chaque composants. 

## Prérequis

## Composants

Pour réaliser ce projet vous aurez besoin des composants suivants : 

| Module                | Tarif            | Documentation    |
| :-------------        | :--------------- | :--------------- |
| Arduino R4 Wifi       | ~ 30€            | [Docs ardiono](https://docs.arduino.cc/hardware/uno-r4-wifi/) |
| Joy-it RFID-RC522     | ~ 8€             | [Docs Joy-it](https://joy-it.net/en/products/sbc-rfid-rc522)  |
| Keyes 8002            | ~ 10€            | Aucune docs                                                   |
| Joy-it KY-039         | ~ 6€             | [Docs Joy-it](https://joy-it.net/en/products/sen-ky039hs)     |
| Fils (~20/25)         | ~ 2€             | Aucune docs                                                   |
| Résistance (2 * 220Ω) | ~ 2€             | Aucune docs                                                   |

## Branchements

Pour monter le circuit, vous pouvez vous baser sur le schéma ci-dessous ainsi que sur les tableaux de branchements associé. Le montage devrait ressembler quelque chose dans le style de [l'image d'introduction](#Introduction).

<img width="1172" height="1078" alt="Schéma arduino" src="https://github.com/user-attachments/assets/c01e025d-58eb-4c8b-8836-133312252612" />

### Joy-it RFID-RC522 : 

| Pin du module  | Pin arduino    |
| :------------- |:---------------|
| VCC            | 3.3v           |
| RST            | Pin D9         |
| GND            | GND            |
| MISO           | Pin D12        |
| MOSI           | Pin D11        |
| SCK            | Pin D13        |
| NSS            | Pin D10        |
| IRQ            | -              |

### Joy-it Heart Sensor : 

| Pin du module  | Pin arduino    |
| :------------- |:---------------|
| VCC            | 5v             |
| GND            | GND            |
| Signal         | Pin A0         |

### Buzzer Keyes 8002 : 

| Pin du module  | Pin arduino    |
| :------------- |:---------------|
| VCC            | 5v             |
| GND            | GND            |
| Signal         | Pin D5         |

## Code