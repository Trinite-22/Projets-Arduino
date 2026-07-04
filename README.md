# Contrôle d'une LED avec Arduino

Ce projet pédagogique présente les fondamentaux de la programmation sur microcontrôleur Arduino et de l'électronique de base. Il illustre comment piloter un composant matériel externe (une LED connectée à la broche digitale) en créant un cycle de clignotement rythmé (Blink).

---

## Matériel Nécessaire (Hardware)

Pour réaliser ce montage, vous aurez besoin des composants suivants :

* **1x Carte Arduino** (Uno, Nano, Mega ou compatible)
* **1x LED** (couleur au choix : rouge, verte, jaune, bleue...)
* **1x Résistance de 220 Ω ou 330 Ω** *(Indispensable pour limiter le courant et protéger la LED)*
* **1x Breadboard** (Platine d'expérimentation)
* **2x Fils de connexion** (Jumper wires Mâle-Mâle)

---

## Schéma de Branchement Textuel

Avant de brancher votre carte en USB, réalisez le câblage suivant sur votre breadboard :

```text
[Arduino Pin Digital 8] ---> [Résistance 220Ω] ---> [Anode (+) de la LED (Patte longue)]
[Arduino GND (Masse)]   --------------------------> [Cathode (-) de la LED (Patte courte)]

```

> **Attention :** Une LED possède un sens de branchement (polarité). La patte la plus longue (Anode) doit être reliée à la broche 8 via la résistance, et la patte la plus courte (Cathode), qui correspond souvent à un côté plat sur le boîtier plastique de la LED, doit être reliée à la masse (`GND`).

---

## Installation et Exécution

1. **Préparation de l'environnement :**
Téléchargez et installez l'environnement de développement [Arduino IDE](https://www.arduino.cc/en/software).
2. **Création du projet :**
Ouvrez l'IDE Arduino, créez un nouveau croquis (`Fichier > Nouveau`) et remplacez le texte par défaut par le code source ci-dessous.
3. **Connexion du matériel :**
Reliez votre carte Arduino à votre ordinateur à l'aide d'un câble USB.
4. **Configuration de l'IDE :**
* Sélectionnez le modèle de votre carte via : `Outils > Type de carte > Arduino AVR Boards > Arduino Uno` (ou le modèle approprié).
* Sélectionnez le port de communication actif via : `Outils > Port`.


5. **Téléversement :**
Cliquez sur le bouton **Téléverser** (icône de flèche vers la droite `→`) en haut à gauche de l'IDE pour compiler le code et l'envoyer dans la mémoire du microcontrôleur.

---

## Architecture d'un Programme Arduino

La programmation sur microcontrôleur repose sur une architecture séquentielle en deux temps. Tout programme Arduino officiel (appelé "Sketch" ou "Croquis") exige impérativement la présence de deux fonctions natives :

### 1. La fonction `void setup()`

Cette fonction correspond à l'**initialisation** du système.

* **Comportement :** Elle est exécutée **une seule et unique fois** au démarrage de la carte, lors de sa mise sous tension ou après un appui sur le bouton `RESET`.
* **Rôle :** Elle sert à configurer le matériel : définir le mode des broches (entrées ou sorties), initialiser les bibliothèques ou démarrer la communication série.

### 2. La fonction `void loop()`

Cette fonction correspond au **moteur principal** du programme.

* **Comportement :** Une fois que la fonction `setup()` a terminé son travail, le microcontrôleur entre dans la fonction `loop()` et exécute les instructions de bas en haut en **boucle infinie**, indéfiniment, tant que l'Arduino est alimenté en électricité.
* **Rôle :** C'est ici que s'écrit la logique active du projet : lire l'état des capteurs, prendre des décisions algorithmiques et envoyer des actions aux actionneurs (comme notre LED).

---

## Code Source

```cpp
// =====================================================================
// PROGRAMME DE TEST : BLINK SUR LE PIN DIGITAL 8
// =====================================================================

// 1. DÉCLARATION DES VARIABLES
// Au lieu de LED_BUILTIN, on indique directement le numéro 
// de la broche digitale sur laquelle est branchée notre LED externe.
const int brocheLed = 8; 

// On garde un temps d'attente de 500 ms (0.5 seconde) pour un clignotement
// un peu plus dynamique cette fois-ci !
const int tempsAttente = 500;


// ---------------------------------------------------------------------
// 2. FONCTION SETUP() : INITIALISATION
// ---------------------------------------------------------------------
void setup() {
  // On configure la broche digitale 8 en mode SORTIE (OUTPUT).
  // C'est indispensable pour que l'Arduino sache qu'il doit envoyer
  // de l'électricité sur cette broche spécifique.
  pinMode(brocheLed, OUTPUT);
}


// ---------------------------------------------------------------------
// 3. FONCTION LOOP() : BOUCLE PRINCIPALE
// ---------------------------------------------------------------------
void loop() {
  // Allume la LED en envoyant du 5V sur le pin 8
  digitalWrite(brocheLed, HIGH);
  
  // Pause de 500 millisecondes (0.5 s)
  delay(tempsAttente);
  
  // Éteint la LED en remettant le pin 8 à 0V
  digitalWrite(brocheLed, LOW);
  
  // Pause de 500 millisecondes (0.5 s) avant de relancer la boucle
  delay(tempsAttente);
}

```

---

## Analyse du Code Ligne par Ligne

### Les déclarations de variables

```cpp
const int brocheLed = 8; 
const int tempsAttente = 500;

```

* **`int` (Integer) :** Indique que la variable va stocker un nombre entier (sans virgule).
* **`const` (Constant) :** Est un mot-clé de bonne pratique qui interdit au programme de modifier cette valeur plus tard. Cela sécurise le code et économise la mémoire vive (RAM) de l'Arduino.
* **Signification :** On attribue le nom lisible `brocheLed` au chiffre `8` (le numéro du pin) et `tempsAttente` au chiffre `500`. Au lieu de taper des chiffres bruts dans le code, on utilise des mots explicites.

---

### La configuration matérielle

```cpp
pinMode(brocheLed, OUTPUT);

```

* **`pinMode(broche, mode)` :** Fonction fondamentale qui configure le comportement électrique d'une broche digitale de l'Arduino.
* **`OUTPUT` (Sortie) :** On indique au processeur que la broche 8 devra *fournir* du courant électrique pour piloter un composant externe (la LED). *(Si nous avions branché un bouton, nous aurions utilisé `INPUT` pour recevoir du courant).*

---

### L'action : Allumer la LED

```cpp
digitalWrite(brocheLed, HIGH);

```

* **`digitalWrite(broche, état)` :** Cette instruction commande directement le niveau de tension d'une broche digitale préalablement configurée en `OUTPUT`.
* **`HIGH` (Haut) :** Demande au microcontrôleur d'envoyer une tension de **5 Volts** (ou 3.3V selon le modèle d'Arduino) sur la broche 8. Le courant circule dans la résistance puis dans la LED : **la LED s'allume**.

---

### La gestion du temps

```cpp
delay(tempsAttente);

```

* **`delay(durée_en_millisecondes)` :** Met le processeur en pause pendant la durée indiquée en argument.
* **Pourquoi 500 ?** 1 seconde équivaut à 1000 millisecondes. En indiquant `500` (via notre variable `tempsAttente`), l'Arduino fige l'état actuel (la LED reste allumée) pendant exactement une demi-seconde.

---

### L'action : Éteindre la LED

```cpp
digitalWrite(brocheLed, LOW);

```

* **`LOW` (Bas) :** Demande à l'Arduino de ramener la tension de la broche 8 à **0 Volt** (la masse). Sans différence de potentiel électrique, le courant cesse de circuler : **la LED s'éteint**.

---

### Le bouclage du cycle

```cpp
delay(tempsAttente);

```

* Une nouvelle pause de 500 millisecondes permet de laisser la LED éteinte de manière visible par l'œil humain.
* Arrivé au crochet de fin `}` de la fonction `loop()`, le processeur remonte instantanément à la première ligne du `loop()` (`digitalWrite(brocheLed, HIGH);`) et recommence le cycle à l'infini.

---

## Licence

Ce projet est distribué sous licence MIT. Libre à vous de l'utiliser, de le modifier et de le distribuer à des fins éducatives ou personnelles.

```

```
