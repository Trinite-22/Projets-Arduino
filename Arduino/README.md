# Présentation de l’Arduino Uno

L’Arduino Uno est un petit ordinateur qui permet de recueillir des informations sur le monde qui nous entoure à l’aide de capteurs, comme les capteurs de présence, de température ou de distance. Il peut aussi contrôler des composants comme les moteurs, les relais et les LED. Tout cela est possible car on peut connecter divers appareils et composants à l’Arduino pour réaliser les projets souhaités.

L’Arduino Uno est une carte électronique très utilisée, aussi bien par des ingénieurs que par des passionnés d’électronique et de robotique.

## Sommaire

- [À quoi ressemble un Arduino Uno ?](#à-quoi-ressemble-un-arduino-uno-)
- [Les différentes parties d’un Arduino Uno](#les-différentes-parties-dun-arduino-uno)
- [Fiche technique](#fiche-technique)
- [Le logiciel Arduino IDE](#le-logiciel-arduino-ide)
- [Votre premier programme](#votre-premier-programme)
- [Les erreurs fréquentes](#les-erreurs-fréquentes)
- [La suite](#la-suite)

---

## À quoi ressemble un Arduino Uno ?

La carte Arduino Uno est représentée sur la figure ci-dessous. Les numéros correspondent aux parties expliquées juste après :

<img width="450" alt="Carte Arduino Uno avec ses différentes parties numérotées" src="images/arduino-uno.png" />

> **NB** : Le numéro 3 (broches PWM) n’apparaît pas sur la photo. Ces broches font partie de la zone 2 : ce sont celles marquées d’un `~`.

---

## Les différentes parties d’un Arduino Uno

### 1. Le microcontrôleur

C’est le cerveau de notre carte. Il reçoit le programme que nous allons créer et le stocke dans sa mémoire. C’est lui qui exécute les différentes instructions écrites dans le code.

Sur l’Arduino Uno, ce microcontrôleur est un **ATmega328P**. Selon les cartes, il se présente sous deux formes :
* **Version longue (DIP)** : c’est celle de la photo. La puce est posée sur un support et peut être remplacée.
* **Version CMS (SMD en anglais, composant monté en surface)** : la puce est petite, carrée et soudée directement sur la carte.

Les deux versions fonctionnent de la même façon et se programment avec le même code.

### 2. Les broches numériques

L’Arduino Uno dispose de 14 broches numériques, étiquetées de 0 à 13. Elles sont appelées broches numériques car elles ne peuvent lire et envoyer que 2 types de valeurs : 0 V ou 5 V.

Elles peuvent être configurées comme entrées ou comme sorties :
* **Entrées** : Lorsqu’elles sont définies comme entrées, ces broches peuvent lire la tension et distinguer deux états : HIGH (5 V) ou LOW (0 V).
* **Sorties** : Lorsqu’elles sont définies comme sorties, ces broches peuvent appliquer une tension de 5 V (HIGH) ou de 0 V (LOW).

> **NB** : Une broche ne fournit que très peu de courant (environ 20 mA conseillés). C’est suffisant pour une LED avec sa résistance, mais pas pour un moteur : il faut alors passer par un module de commande ou un relais.

### 3. Les broches PWM (Pulse Width Modulation / Modulation de Largeur d’Impulsion)

Certaines broches numériques (3, 5, 6, 9, 10 et 11) sont marquées d’un `~` et supportent la modulation de largeur d’impulsion (PWM).

Le PWM ne produit pas une vraie tension variable : il allume et éteint la broche très rapidement. Plus elle reste allumée longtemps à chaque cycle, plus l’effet obtenu est fort. On peut ainsi **simuler** une tension comprise entre 0 V et 5 V, par exemple pour régler la luminosité d’une LED ou la vitesse d’un moteur. Vous en apprendrez plus sur le PWM plus tard.

### 4. Les broches analogiques

Les 6 broches analogiques, étiquetées de A0 à A5, sont capables de mesurer une tension variable, c’est-à-dire une valeur qui peut changer progressivement entre 0 V et 5 V, contrairement aux broches numériques.

Elles peuvent donc lire des valeurs continues, comme une faible ou une forte lumière, une basse ou une haute température. Ces valeurs ne sont pas seulement HIGH ou LOW : l’Arduino les convertit en un nombre compris entre 0 (pour 0 V) et 1023 (pour 5 V).

Nous irons plus en profondeur sur ces broches au fur et à mesure que nous évoluerons.

### 5. Le bouton Reset

Le bouton Reset permet de relancer depuis le début le code téléversé sur l’Arduino. Il n’efface pas le programme.

### 6. Les broches TX et RX

Les broches numériques 0 (RX) et 1 (TX) sont utilisées pour la communication série. Il s’agit du moyen dont se sert l’Arduino pour communiquer avec l’ordinateur.
* **TX (Transmettre)** : Utilisée pour envoyer des données.
* **RX (Recevoir)** : Utilisée pour recevoir des données.
* **Usage** : L’Arduino utilise ces broches pour communiquer avec d’autres appareils électroniques, ainsi que lors du téléversement d’un nouveau code depuis l’ordinateur.

> **NB** : Évitez d’utiliser ces broches pour d’autres tâches que la communication série, sauf si nécessaire. Un composant branché dessus peut empêcher le téléversement.

### 7. Les broches 3.3V, 5V, GND et Vin

Il s’agit des broches d’alimentation :
* **3.3V et 5V** : Elles alimentent les capteurs et les modules reliés à l’Arduino Uno. Vérifiez toujours la tension demandée par votre composant avant de le brancher.
* **GND** : Ces broches sont la masse, c’est-à-dire le 0 V commun à tout le montage.
* **Vin** : Elle permet d’alimenter la carte avec une source externe de 7 à 12 V, sans passer par la prise jack.

> **NB** : Faites attention au sens de branchement sur Vin : le **+** de la source va sur Vin et le **-** sur GND. Contrairement à la prise jack, cette broche n’est pas protégée contre une inversion.

### 8 et 9. Les ports d’alimentation de l’Arduino

L’Arduino possède 2 ports d’alimentation :
* **Le port jack (numéro 8)** : Il permet d’alimenter l’Arduino sans ordinateur, par exemple avec une pile de 9 V ou un adaptateur secteur. Il accepte une tension de 7 à 12 V.
* **Le port USB (numéro 9)** : Il permet à la fois d’alimenter la carte et d’y téléverser des programmes.

> **NB** : Si vous alimentez votre Arduino par le port USB, n’utilisez pas une tension supérieure à 5 V : la carte risque de griller.

---

## Fiche technique

| Caractéristique | Valeur |
| :--- | :--- |
| Microcontrôleur | ATmega328P |
| Tension de fonctionnement | 5 V |
| Tension d’alimentation conseillée (jack ou Vin) | 7 à 12 V |
| Broches numériques | 14, dont 6 PWM (`~`) |
| Broches analogiques | 6 (A0 à A5) |
| Courant conseillé par broche | 20 mA |
| Mémoire pour le programme (Flash) | 32 Ko |
| Mémoire pour les variables (SRAM) | 2 Ko |
| Mémoire conservée sans alimentation (EEPROM) | 1 Ko |
| Vitesse | 16 MHz |

---

## Le logiciel Arduino IDE

Il s’agit du logiciel qui va nous permettre de rédiger le code, de le tester, puis de le téléverser sur la carte Arduino. Il fonctionne sur Windows, Mac et Linux.

### 1. Télécharger l’IDE Arduino

L’IDE est téléchargeable à l’adresse suivante : [https://www.arduino.cc/en/software/](https://www.arduino.cc/en/software/).

Nous allons utiliser la version Arduino IDE 2.3.7. Une version plus récente convient aussi.

### 2. Installer le logiciel (environ 2 minutes)

Exécutez le fichier téléchargé et suivez les instructions de l’installateur. Laissez les options par défaut cochées, et assurez-vous d’autoriser l’installation des pilotes (drivers) USB si votre système d’exploitation vous le demande.

> **Vérification** : Lancez l’application Arduino IDE. Vous devriez voir s’ouvrir une fenêtre avec un code minimal pré-écrit contenant `void setup()` et `void loop()`.

---

## Votre premier programme

Nous allons faire clignoter la petite LED marquée **L**, déjà présente sur la carte et reliée à la broche 13. Vous n’avez besoin d’aucun composant : seulement de l’Arduino et de son câble USB.

1. **Branchez la carte** à votre ordinateur avec le câble USB. La LED **ON** s’allume.
2. **Choisissez votre carte** : dans le menu `Outils`, sélectionnez `Arduino AVR Boards`, puis `Arduino Uno`.
3. **Choisissez le port** : dans `Outils > Port`, sélectionnez celui de votre Arduino (par exemple `COM3` sur Windows).
4. **Ouvrez l’exemple Blink** : `Fichier > Exemples > 01.Basics > Blink`. Vous pouvez aussi copier le code ci-dessous.
5. **Téléversez** le programme en cliquant sur la flèche vers la droite (`→`) en haut à gauche de l’IDE.

```cpp
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);     // Configure la LED « L » de la carte comme une sortie
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // Allume la LED
  delay(1000);                      // Attend 1 seconde (1000 millisecondes)
  digitalWrite(LED_BUILTIN, LOW);   // Éteint la LED
  delay(1000);                      // Attend 1 seconde
}
```

> **Vérification** : La LED **L** clignote toutes les secondes. Sur une carte neuve, elle clignote parfois déjà : remplacez alors les deux `1000` par `200` et téléversez à nouveau. Si elle clignote plus vite, c’est bien votre programme qui tourne.

---

## Les erreurs fréquentes

| Problème | Solution |
| :--- | :--- |
| Le port n’apparaît pas | Essayez un autre câble USB : certains ne servent qu’à la recharge et ne transmettent pas les données. Essayez aussi un autre port USB de l’ordinateur. |
| Le port n’apparaît toujours pas avec une carte compatible (clone) | Beaucoup de ces cartes utilisent une puce USB **CH340**, dont il faut parfois installer le pilote. |
| `avrdude: stk500_recv(): programmer is not responding` ou `not in sync` | Vérifiez la carte et le port choisis dans `Outils`, puis débranchez tout ce qui est relié aux broches 0 et 1. |
| Le port est occupé ou l’accès est refusé | Fermez les autres logiciels qui utilisent la carte, par exemple une deuxième fenêtre de l’IDE. |
| `expected ';' before ...` | Il manque un point-virgule, le plus souvent à la fin de la ligne précédente. |

---

## La suite

Votre carte fonctionne ? Passez à la pratique :

1. [Contrôle d’une LED](../Arduino-Led/) : branchez votre première LED et faites-la clignoter.
2. [Feu tricolore](../Arduino_Feu_Tricolore/) : pilotez trois LED pour simuler un feu de circulation.

---

## Licence

Ce projet est distribué sous [licence MIT](LICENSE).
