# Introduction

Dans ce wiki, nous allons explorer la mise en œuvre d'un système de contrôle d'accès intelligent basé sur la technologie RFID. Ce projet combine plusieurs composants électroniques pour créer une solution complète de gestion d'accès avec feedback visuel et sonore.

Le système fonctionne de la manière suivante : lorsqu'un utilisateur présente sa carte RFID au lecteur, celui-ci identifie automatiquement la carte. Si la carte est reconnue et enregistrée dans le système, une LED verte s'allume pour confirmer l'accès autorisé, accompagnée d'un signal sonore du buzzer. Dans le cas contraire, une LED rouge s'illumine pour signaler un accès refusé, et le buzzer reste silencieux.

Au-delà du simple contrôle d'accès, nous intégrons également un capteur de fréquence cardiaque qui permet de monitorer l'état physique de l'utilisateur en temps réel. Toutes ces informations sont centralisées et visualisées via une interface web développée avec Node-RED, offrant ainsi un tableau de bord interactif et facile à utiliser.

Ce projet illustre parfaitement les principes de l'Internet des Objets (IoT) en combinant capteurs, actionneurs et interface utilisateur dans un système cohérent et fonctionnel.

Voici une photo récapitulative des éléments : 

<img width="100%" alt="Image d'introduction" src="https://github.com/user-attachments/assets/a04c11ce-3d25-40d2-9757-ae5e531e48c3" />

# Aperçu du projet 

## Liste du matériel nécessaire

Pour réaliser ce projet dans son intégralité, vous aurez besoin des composants suivants : 

- **Une carte Arduino R4 WiFi** : Le cerveau de notre système, cette carte microcontrôleur récente d'Arduino offre des capacités WiFi intégrées, essentielles pour la communication MQTT
- **Un lecteur RFID (Joy-it RFID-RC522)** : Ce module permet la lecture des cartes et badges RFID à 13.56 MHz
- **Un buzzer (Keyes 8002)** : Composant piézoélectrique permettant d'émettre des signaux sonores pour le feedback utilisateur
- **Un capteur de fréquence cardiaque (Joy-it KY-039)** : Capteur optique permettant de mesurer le rythme cardiaque en temps réel
- **2 LEDs** (une verte et une rouge) : Pour le feedback visuel du système
- **2 résistances de 220Ω** : Pour limiter le courant traversant les LEDs et éviter leur détérioration
- **Un câble USB-C** : Pour alimenter et programmer l'Arduino
- **Des fils de connexion** (environ 20 à 25) : Pour réaliser tous les branchements électriques du circuit

## Architecture du système

Voici un schéma très simplifié du montage final : 

<img width="768" height="512" alt="Schéma arduino2" src="https://github.com/user-attachments/assets/287303c9-9391-4346-8db8-c42c83e65240" />

Le système repose sur une architecture modulaire où chaque composant remplit une fonction spécifique :

1. **L'Arduino R4 WiFi** agit comme contrôleur central, orchestrant tous les autres composants
2. **Le lecteur RFID** capture les identifiants des cartes présentées
3. **Le capteur cardiaque** mesure en continu la fréquence cardiaque de l'utilisateur
4. **Les LEDs et le buzzer** fournissent un retour immédiat à l'utilisateur
5. **Le broker MQTT** fait office de hub de communication entre l'Arduino et Node-RED
6. **Node-RED** traite les données et génère l'interface web utilisateur

Voici un diagramme plus détaillé illustrant les interactions entre les différents éléments : 

<img width="630" height="389" alt="Diagramme_capteur_vivant4" src="https://github.com/user-attachments/assets/99e0d0d2-8c26-495a-86ee-fcc7fce9e6e5" />

Les flèches de ce diagramme montrent le flux de données : l'Arduino collecte les informations des capteurs, les publie sur le broker MQTT, qui les redistribue à Node-RED pour traitement et affichage. Les commandes (comme le déclenchement du buzzer) suivent le chemin inverse.

Dans les sections suivantes, nous détaillerons les branchements électriques précis de chaque composant ainsi que le code nécessaire au fonctionnement du système.

***

# Prérequis

## Composants

Pour réaliser ce projet vous aurez besoin des composants suivants. Les prix indiqués sont approximatifs et peuvent varier selon les fournisseurs :

| Module                | Tarif            | Type             | Documentation    |
| :-------------        | :--------------- | :--------------- | :--------------- |
| Arduino R4 Wifi       | ~ 30€            | Carte arduino    | [Docs Arduino](https://docs.arduino.cc/hardware/uno-r4-wifi/) |
| Joy-it RFID-RC522     | ~ 8€             | Lecteur RFID     | [Docs Joy-it](https://joy-it.net/en/products/sbc-rfid-rc522)  |
| Keyes 8002            | ~ 10€            | Buzzer           | Aucune documentation officielle |
| Joy-it KY-039         | ~ 6€             | Capteur de pouls | [Docs Joy-it](https://joy-it.net/en/products/sen-ky039hs)     |
| Fils (~20/25)         | ~ 2€             | Fils             | Câbles de connexion standards   |
| Résistances (2 × 220Ω) | ~ 2€            | Résistances      | Résistances 1/4W standards      |

**Budget total estimé : ~58€**

## Branchements

### Vue d'ensemble

Le schéma ci-dessous présente l'intégralité du câblage à réaliser. Prenez le temps de bien l'étudier avant de commencer le montage. Il est recommandé de procéder composant par composant en vérifiant chaque connexion avant de passer au suivant. Le montage final devrait ressembler à [l'image d'introduction](#Introduction).

<img width="1216" height="905" alt="Schéma des branchements" src="https://github.com/user-attachments/assets/5ad2c87e-d41b-48a3-bd33-fcfa2228d67d" />

### Détails des connexions par module

Les tableaux suivants détaillent précisément chaque connexion à effectuer. Notez que :
- Le **RFID-RC522** utilise le protocole SPI, d'où l'utilisation des pins spécifiques (MISO, MOSI, SCK)
- Le **capteur cardiaque** utilise une entrée analogique (A0) pour mesurer les variations de lumière
- Le **buzzer** est connecté à une sortie PWM (D5) pour permettre différentes tonalités
- Les **LEDs** nécessitent des résistances de 220Ω en série pour limiter le courant à environ 10-15mA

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

### Conseils de montage

1. **Commencez par l'alimentation** : Connectez d'abord tous les GND ensemble, puis les VCC
2. **Utilisez des couleurs de fils** : Rouge pour le 5V, noir pour le GND, autres couleurs pour les signaux
3. **Vérifiez la polarité** : Les LEDs ont un sens (patte longue = +, patte courte = -)
4. **Testez progressivement** : Après chaque module ajouté, vérifiez son fonctionnement avant de continuer
5. **Attention au 3.3V** : Le module RFID fonctionne en 3.3V, ne pas le connecter au 5V sous peine de l'endommager

***

# Code Arduino

## Structure du programme

Le code Arduino est organisé en plusieurs sections principales qui gèrent les différents aspects du système :

### 1. Initialisation et bibliothèques

Le programme utilise plusieurs bibliothèques essentielles :
- **MFRC522** : Pour la communication avec le lecteur RFID
- **WiFiS3** : Pour la connexion WiFi de l'Arduino R4
- **ArduinoMqttClient** : Pour la communication MQTT
- **ArduinoJson** : Pour formater les données en JSON

### 2. Gestion du RFID

Cette section gère la lecture des cartes RFID :
- Détection de présence d'une carte
- Lecture de l'UID (Unique Identifier)
- Publication de l'UID sur le topic MQTT approprié
- Activation du feedback (LED verte + buzzer) en cas de carte reconnue

### 3. Monitoring cardiaque

Le capteur de fréquence cardiaque fonctionne en continu :
- Lecture analogique sur le pin A0
- Filtrage du signal pour éliminer le bruit
- Calcul du BPM (battements par minute)
- Publication périodique des données sur MQTT

### 4. Communication MQTT

Le système maintient une connexion permanente avec le broker MQTT :
- Connexion au broker au démarrage
- Gestion des reconnexions en cas de perte de signal
- Publication des données au format JSON
- Abonnement aux topics de commande (ex: déclenchement du buzzer)

### 5. Feedback utilisateur

Les LEDs et le buzzer fournissent un retour immédiat :
- **LED verte** : Allumée lors d'un accès autorisé
- **LED rouge** : Allumée par défaut ou en cas d'accès refusé
- **Buzzer** : Émet un son lors de la validation d'une carte

## Points clés du code

- La fréquence d'échantillonnage du capteur cardiaque est optimisée pour obtenir des mesures précises
- Un système de timeout évite les blocages en cas de problème de connexion
- Les données JSON sont structurées de manière cohérente pour faciliter le traitement côté Node-RED
- Le code gère les cas d'erreur (WiFi déconnecté, MQTT inaccessible, etc.)

***

# Gestion des données

## Broker MQTT

### Présentation

Un **broker MQTT** (Message Queuing Telemetry Transport) est un serveur central qui joue le rôle d'intermédiaire de messagerie entre des appareils connectés. Il fonctionne selon un modèle de publication/abonnement (publish/subscribe) particulièrement adapté à l'IoT.

**Principe de fonctionnement** :
1. Les appareils **émetteurs** (publishers) publient des messages sur des **topics** (sujets thématiques)
2. Le broker reçoit ces messages et les conserve temporairement
3. Les appareils **abonnés** (subscribers) reçoivent automatiquement tous les messages des topics auxquels ils sont abonnés
4. Un appareil peut être à la fois publisher et subscriber

Dans notre projet, le broker MQTT fait le lien entre l'Arduino (qui publie les données des capteurs) et Node-RED (qui les consomme et les affiche).

### Topics utilisés

Le projet utilise **3 topics** distincts pour organiser la communication. Chaque topic a un rôle spécifique dans l'architecture du système :

| Topic | Description | Type | Format des données | Fréquence d'envoi |
|-------|-------------|------|-------------------|-------------------|
| `homeTrainerCastres/Groupe1-C/RFID` | Transmet l'UID complet de la carte RFID scannée pour identification de l'utilisateur | Publisher | JSON : `{"uid": "A1:B2:C3:D4"}` | À chaque scan |
| `homeTrainerCastres/Groupe1-C/TONE` | Commande le déclenchement du buzzer avec différentes tonalités possibles (succès, erreur) | Subscriber | JSON : `{"tone": 1000, "duration": 200}` | Sur événement |
| `homeTrainerCastres/Groupe1-C/HEARTBEAT` | Envoie la fréquence cardiaque mesurée en temps réel pour le monitoring de l'utilisateur | Publisher | JSON : `{"bpm": 75, "timestamp": 1234567890}` | Toutes les 2 secondes |

**Structure de l'arborescence des topics** :
- `homeTrainerCastres/` : Racine du projet (permet de séparer différents projets sur le même broker)
- `Groupe1-C/` : Identifiant du groupe (évite les conflits entre groupes travaillant en parallèle)
- `RFID/TONE/HEARTBEAT` : Nom du capteur ou de l'actionneur concerné

Cette organisation hiérarchique facilite la gestion des droits d'accès et le filtrage des messages.

### Configuration

- **Adresse** : `broker.example.com:1883` *(à adapter selon votre installation)*
- **Protocole** : MQTT v3.1.1
- **Authentification** : Non (pour ce projet de démonstration)
- **QoS** : Niveau 0 (at most once) - suffisant pour nos cas d'usage
- **Retain** : Désactivé sur tous les topics
- **Keep Alive** : 60 secondes (l'Arduino envoie un ping toutes les 60s pour maintenir la connexion)

**Note de sécurité** : Dans un environnement de production, il est fortement recommandé d'activer l'authentification par login/mot de passe et d'utiliser le protocole MQTTS (MQTT over TLS) pour chiffrer les communications.

## Node-RED

### Présentation

Node-RED est un outil de programmation visuelle open-source, particulièrement adapté à l'IoT. Il permet de créer des flux de traitement de données en connectant des "nœuds" (nodes) par glisser-déposer, sans écrire de code complexe.

**Fonctionnalités utilisées dans ce projet** :
- **Nœuds MQTT** : Pour se connecter au broker et écouter/publier sur les topics
- **Nœuds de fonction** : Pour traiter et transformer les données JSON
- **Nœuds de stockage** : Pour gérer le fichier `users.json` contenant les utilisateurs enregistrés
- **Nœuds Dashboard** : Pour créer l'interface web interactive
- **Nœuds de temporisation** : Pour gérer les timeouts et transitions entre pages

Le programme Node-RED fonctionne en continu, à l'écoute des topics MQTT. Dès qu'un message arrive (carte scannée, nouveau battement cardiaque), il déclenche automatiquement les traitements appropriés et met à jour l'interface utilisateur en temps réel.

Le script d'implémentation complet du flux Node-RED se trouve dans le dossier `src/node-red/`. Pour l'intégrer dans votre installation : voir la section [Importer un flux Node-RED](#Importer-un-flux-node-red-et-initialisation) en annexes.

### Architecture du flux

<img width="2521" height="585" alt="mainFlux" src="https://github.com/user-attachments/assets/650237e1-d364-437c-a405-5a0d65b8ad60" />

Ce flux Node-RED est organisé en plusieurs sections fonctionnelles :

1. **Zone de réception MQTT** (gauche) : Nœuds MQTT In écoutant les 3 topics
2. **Zone de traitement** (centre) : Fonctions JavaScript traitant les données reçues
3. **Zone de gestion utilisateur** (centre-haut) : Vérification de l'existence de l'utilisateur dans le fichier JSON
4. **Zone d'interface** (droite) : Nœuds Dashboard générant les pages web
5. **Zone de temporisation** (bas) : Gestion des délais et transitions automatiques

**Logique principale** :
- Une carte est scannée → Recherche de l'UID dans `users.json`
- UID trouvé → Affichage de la page de bienvenue avec le nom
- UID inconnu → Affichage de la page d'inscription
- Toutes les 2 secondes → Mise à jour de la jauge cardiaque

### Interface utilisateur

L'interface web générée par Node-RED propose plusieurs pages adaptées au contexte. Elle est accessible via un navigateur à l'adresse `http://[IP-DE-VOTRE-SERVEUR]:1880/ui`.

#### Page d'attente

C'est la page affichée par défaut lorsqu'aucun utilisateur n'a scanné de carte. Elle invite à présenter une carte RFID pour commencer une session.

<img width="363" height="548" alt="Attente" src="https://github.com/user-attachments/assets/0bc4457d-3d9a-4c3b-b296-7528d4dcc5f6" />

**Éléments affichés** :
- Message d'accueil
- Instruction pour scanner une carte
- Animation visuelle indiquant que le système est actif

#### Page d'inscription

Cette page s'affiche automatiquement lorsqu'un utilisateur scanne une carte RFID dont l'UID n'est pas encore enregistré dans le fichier `users.json`.

<img width="606" height="576" alt="Inscriptionpng" src="https://github.com/user-attachments/assets/e460437d-ce95-44e3-9afa-431ca66a03ec" />

**Fonctionnalités** :
- Formulaire de saisie du prénom et nom
- Affichage de l'UID de la carte scannée
- Bouton de validation ajoutant l'utilisateur au système
- Après validation, redirection automatique vers la page de bienvenue

L'enregistrement ajoute une entrée dans `users.json` au format :
```json
{
  "users": [
    {
      "nom": "PINOT",
      "prenom": "Léa",
      "UID": "04856715369885"
    }
  ]
}
```

# Annexes : 

## Importer un flux node-red

Pour importer un flux Node-red, clique en haut à droite de votre écran sur le menu burger (Les trois barres superposées)

<img width="374" height="202" alt="Frame 53" src="https://github.com/user-attachments/assets/b550f608-4160-4a28-91bf-bf314975b5e9" />

Ensuite cliquez sur l'onglet d'import de flux "Importer"

<img width="261" height="504" alt="Frame 56" src="https://github.com/user-attachments/assets/0014f3ef-61f2-4afe-b314-f6a98d7b8eba" />

Enfin, cliquez sur l'encart "Sélectionnera un fichier à importer".

<img width="645" height="545" alt="Frame 57" src="https://github.com/user-attachments/assets/8b19a5d4-1781-4a9e-8096-d5e69a93eaf0" />

Vous n'aurais plus qu'à naviguer dans vos dossiers pour retrouver le dossier Github du projet que fous aurez au préalable cloner. Ainsi vous pourrez, sélectionner à l'intérieur du dossier "src" le fichier flux.json 
