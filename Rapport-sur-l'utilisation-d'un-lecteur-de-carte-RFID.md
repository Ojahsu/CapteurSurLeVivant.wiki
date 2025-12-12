# Introduction

Dans ce rapport nous allons voir comment utiliser (brancher, coder...) un lecteur de carte RFID accompagné d'un buzzer et de deux leds. Lorsque le lecteur détectera une carte, la led s'allumera en vert et le buzzer sonnera. Sinon, la led est allumé en rouge et le buzzer restera silencieux. Nous allons également utiliser node-red qui nous permettra d'afficher facilement un petit site internet qui nous informera si notre compte est connecté.

Voici une photo récapitulative des élements : 

<img width="854" height="378" alt="Image d'introduction" src="https://github.com/user-attachments/assets/6c7d938e-9d51-485c-8cce-15dc4f732348" />

# Aperçu du projet 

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

***

# Prérequis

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

<img width="1078" height="1078" alt="Schéma arduino" src="https://github.com/user-attachments/assets/c01e025d-58eb-4c8b-8836-133312252612" />

### Pins :

<table style="border: none;">
<tr>
<td valign="top">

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

</td>
<td valign="top">

### Joy-it Heart Sensor : 

| Pin du module  | Pin arduino    |
| :------------- |:---------------|
| VCC            | 5v             |
| GND            | GND            |
| Signal         | Pin A0         |

</td>
<td valign="top">

### Buzzer Keyes 8002 : 

| Pin du module  | Pin arduino    |
| :------------- |:---------------|
| VCC            | 5v             |
| GND            | GND            |
| Signal         | Pin D5         |

</td>
</tr>
</table>

***

# Code arduino

***
# Gestion des données

## Broker MQTT

### Présentation

Un **broker MQTT** est un serveur central qui joue le rôle d'intermédiaire de messagerie entre des appareils connectés. Il fonctionne selon un système de publication/abonnement : les appareils émetteurs envoient des messages sur des sujets (topics) au broker, qui les redistribue automatiquement à tous les appareils abonnés à ces sujets. Léger et efficace, le broker MQTT est particulièrement utilisé dans l'Internet des Objets (IoT) car il peut gérer des milliers de connexions simultanées avec une faible consommation de bande passante.

### Topics utilisés

Le projet utilise **2 topics** pour organiser la communication :

| Topic | Description | Type | Format des données |
|-------|-------------|------|-------------------|
| `homeTrainerCastres/Groupe1-C/RFID` | Permet de récupérer l'UID de la carté qui à été scanné par l'utilisateur | Subscriber | JSON |
| `homeTrainerCastres/Groupe1-C/TONE` | Permet l'envoie d'un signal pour l'émission d'un son sur le buzzer | Publisher | JSON |
| `homeTrainerCastres/Groupe1-C/HEARTBEAT` | Permet de récupérer la fréquence cardiaque d'un utilisateur pour alimenter la jauge de suivi | Subscriber | JSON |

### Configuration

- **Adresse** : `[adresse:port]`
- **Protocole** : MQTT v3.1.1 / v5.0
- **Authentification** : Non


## Node-red

Un programme node-red est à l'écoute sur les topic du broker MQTT, Ce programme permet de faire un affichage dynamique en fonction de la carte scanné. Le script d'implémentation du flux node-red se trouve dans src/node-red/. Pour intégrer le flux node-red : voir annexes [Importer un flux node-red](#Importer-un-flux-node-red-et-initialisation).

<img width="2521" height="585" alt="mainFlux" src="https://github.com/user-attachments/assets/650237e1-d364-437c-a405-5a0d65b8ad60" />

Plusieurs pages sont visible coté utilisateur, les voici : 

### Page d'attente

C'est la page présente lorsqu'aucun utilisateur n'a scanné de carte.

<img width="363" height="548" alt="Attente" src="https://github.com/user-attachments/assets/0bc4457d-3d9a-4c3b-b296-7528d4dcc5f6" />

### Page d'inscription

C'est la page présente lorsqu'un utilisateur scanne une carte mais qu'il n'est pas connu du fichier user.json.

<img width="606" height="576" alt="Inscriptionpng" src="https://github.com/user-attachments/assets/e460437d-ce95-44e3-9afa-431ca66a03ec" />

### Page de bienvenue

C'est la page présente lorsqu'un utilisateur scanne une carte et qu'il est déjà présent dans le fichier user.json. Sur cette page se trouvent également une jauge indiquant la fréquence cardiaque du capteur.

<img width="615" height="572" alt="Bienvenue" src="https://github.com/user-attachments/assets/8f2c8a51-3ad9-42d2-b524-2061060e7c31" />

### Page de déconnexion

C'est la page qui s'affiche lorsqu'un utilisateur clique sur "Deconnexion" alors qu'il est présent sur la [page de bienvenue](#page-de-bienvenue). Cette page reste afficher pendant 3 secondes pour ensuite laisser place à la [la page d'attente](#page-dattente).

<img width="423" height="708" alt="Déco" src="https://github.com/user-attachments/assets/40d9c8dc-fea8-4a37-b7d2-8eaff25f0f7b" />

***

# Annexes :

## Importer un flux node-red et initialisation

### Importation 
1. Cliquer sur le menu burger en haut a droite 
> TODO : photo menu burger
2. Cliquer sur importer
> TODO : photo importer
3. Trouver le fichier source dans vos fichiers (Ex. C:User/ProjetArduino/CapteurSurLeVivant/src/node-red/flux.json)
> TODO : photo dossiers

### Initialisation
1. Changer les adresse des broker MQTT
   - Ouvrir
   - Changer l'adresse

> TODO : photo dossiers