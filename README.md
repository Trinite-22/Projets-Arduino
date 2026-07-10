---

# Simulation d'un Feu Tricolore avec Arduino

Ce projet pédagogique présente les fondamentaux de la programmation sur microcontrôleur Arduino et de l'électronique de base. Il illustre comment piloter plusieurs composants matériels externes (trois LEDs connectées aux broches digitales) pour simuler le cycle classique d'un feu de circulation (Vert, Orange, Rouge).

---

## Matériel Nécessaire (Hardware)

Pour réaliser ce montage, vous aurez besoin des composants suivants :

* **1x Carte Arduino** (Uno, Nano, Mega ou compatible)
* **3x LEDs** (1 rouge, 1 orange/jaune, 1 verte)
* ou **Un module feu tricolore** dans ce cas plus besoin de resistances 
* **3x Résistances de 220 Ω ou 330 Ω** *(Indispensables pour limiter le courant et protéger chaque LED)*
* **1x Breadboard** (Platine d'expérimentation)
* **Plusieurs Fils de connexion** (Jumper wires Mâle-Mâle)

---

## Schéma de Branchement

Avant de brancher votre carte en USB, réalisez le câblage suivant sur votre breadboard :

| Broche Arduino |Connexion LED |
| --- |--- |
| **Pin Digital 9** |LED Rouge |
| **Pin Digital 10** |LED Orange/Jaune|
| **Pin Digital 11** |LED Verte |
| **GND (Masse)** | **GND(-)** |

<img width="476" height="423" alt="Capture d&#39;écran 2026-07-10 090931" src="https://github.com/user-attachments/assets/e5777f81-ae24-4902-accb-8a5e5b313e5c" />


### Shémat realisé à l'aide de Cirkit Designer: [Cirkit Designer](https://app.cirkitdesigner.com)

## Architecture d'un Programme Arduino

La programmation sur microcontrôleur repose sur une architecture séquentielle en deux temps. Tout programme Arduino officiel (appelé "Sketch" ou "Croquis") exige impérativement la présence de deux fonctions natives :

### 1. La fonction `void setup()`

Cette fonction correspond à l'**initialisation** du système.

* **Comportement :** Elle est exécutée **une seule et unique fois** au démarrage de la carte, lors de sa mise sous tension ou après un appui sur le bouton `RESET`.
* **Rôle :** Elle sert à configurer le matériel : définir le mode des broches (entrées ou sorties), initialiser les bibliothèques ou démarrer la communication série.

### 2. La fonction `void loop()`

Cette fonction correspond au **moteur principal** du programme.

* **Comportement :** Une fois que la fonction `setup()` a terminé son travail, le microcontrôleur entre dans la fonction `loop()` et exécute les instructions de bas en haut en **boucle infinie**, indéfiniment, tant que l'Arduino est alimenté en électricité.
* **Rôle :** C'est ici que s'écrit la logique active du projet : lire l'état des capteurs, prendre des décisions algorithmiques et envoyer des actions aux actionneurs (comme nos LEDs).

---

## Code Complet

```cpp
// Définition des broches (pins) de la carte Arduino associées à chaque couleur
const int pinRouge = 9;   // Crée une constante entière nommée 'pinRouge' et lui assigne la valeur 13 (la broche 13)
const int pinOrange = 10;  // Crée une constante entière nommée 'pinOrange' et lui assigne la valeur 12 (la broche 12)
const int pinVert = 11;    // Crée une constante entière nommée 'pinVert' et lui assigne la valeur 11 (la broche 11)

void setup() { // Fonction d'initialisation, elle est exécutée une seule fois au démarrage de l'Arduino
  // Initialisation des broches en mode SORTIE (OUTPUT) pour qu'elles puissent envoyer du courant
  pinMode(pinRouge, OUTPUT);  // Configure la broche 9 (pinRouge) comme une sortie électrique
  pinMode(pinOrange, OUTPUT); // Configure la broche 10 (pinOrange) comme une sortie électrique
  pinMode(pinVert, OUTPUT);   // Configure la broche 11 (pinVert) comme une sortie électrique
} // Fin de la fonction setup

void loop() { // Fonction principale, elle se répète en boucle à l'infini tant que l'Arduino est alimenté
  
  // 🟢 Séquence 1 : Feu Vert
  digitalWrite(pinVert, HIGH);  // Envoie un signal HAUT (5 Volts) sur la broche verte pour allumer la LED
  digitalWrite(pinOrange, LOW); // Envoie un signal BAS (0 Volt) sur la broche orange pour s'assurer qu'elle est éteinte
  digitalWrite(pinRouge, LOW);  // Envoie un signal BAS (0 Volt) sur la broche rouge pour s'assurer qu'elle est éteinte
  delay(5000);                  // Met le programme en pause pendant 5000 millisecondes (soit 5 secondes)

  // 🟠 Séquence 2 : Feu Orange
  digitalWrite(pinVert, LOW);   // Éteint la LED verte en passant sa broche à 0 Volt
  digitalWrite(pinOrange, HIGH);// Allume la LED orange en envoyant 5 Volts sur sa broche
  digitalWrite(pinRouge, LOW);  // Maintient la LED rouge éteinte (0 Volt)
  delay(2000);                  // Met le programme en pause pendant 2000 millisecondes (soit 2 secondes)

  // 🔴 Séquence 3 : Feu Rouge
  digitalWrite(pinVert, LOW);   // Maintient la LED verte éteinte (0 Volt)
  digitalWrite(pinOrange, LOW); // Éteint la LED orange en passant sa broche à 0 Volt
  digitalWrite(pinRouge, HIGH); // Allume la LED rouge en envoyant 5 Volts sur sa broche
  delay(5000);                  // Met le programme en pause pendant 5000 millisecondes (soit 5 secondes)
  
  // Fin de la fonction loop : une fois ici, le programme remonte au début de la boucle 'loop'
}

```

---

## Analyse du Code Ligne par Ligne

### Les déclarations de variables

```cpp
const int pinRouge = 13;
const int pinOrange = 12;
const int pinVert = 11;

```

* **`int` (Integer) :** Indique que la variable va stocker un nombre entier (sans virgule).
* **`const` (Constant) :** Mot-clé interdisant au programme de modifier ces valeurs plus tard. Cela sécurise le code (impossible de changer de broche par accident) et économise la mémoire de l'Arduino.
* **Signification :** On associe des noms clairs (`pinRouge`, `pinOrange`, `pinVert`) aux numéros des broches digitales physiques (13, 12, 11) pour rendre le code lisible.

---

### La configuration matérielle

```cpp
  pinMode(pinRouge, OUTPUT);
  pinMode(pinOrange, OUTPUT);
  pinMode(pinVert, OUTPUT);

```

* **`pinMode(broche, mode)` :** Fonction configurant le comportement électrique d'une broche digitale.
* **`OUTPUT` (Sortie) :** On indique au processeur que les broches 13, 12 et 11 devront *fournir* du courant électrique pour piloter nos trois LEDs.

---

### Gérer les séquences : L'exemple du Feu Vert

```cpp
  digitalWrite(pinVert, HIGH);
  digitalWrite(pinOrange, LOW);
  digitalWrite(pinRouge, LOW);

```

* **`digitalWrite(broche, état)` :** Commande le niveau de tension d'une broche configurée en `OUTPUT`.
* **`HIGH` (Haut) :** Envoie **5 Volts** sur la broche verte. Le courant circule, la LED s'allume.
* **`LOW` (Bas) :** Force la tension à **0 Volt** sur les autres broches par sécurité. Sans tension, les LEDs orange et rouge restent éteintes.

---

### La gestion du temps et du rythme

```cpp
  delay(5000);

```

* **`delay(durée_en_millisecondes)` :** Met le processeur en pause. L'état des LEDs est "figé" pendant cette durée.
* **Le rythme du feu tricolore :** Le code reproduit la logique d'un vrai carrefour en adaptant le temps de pause. Le feu vert reste allumé 5 secondes (`5000`), le feu orange est plus court avec 2 secondes (`2000`), puis le feu rouge bloque la circulation pendant 5 secondes (`5000`).

---

### Le bouclage du cycle

Une fois la pause du feu rouge terminée (les dernières 5000 millisecondes), le programme atteint l'accolade fermante `}` de la fonction `loop()`. Le microcontrôleur remonte instantanément à la première ligne de cette boucle (allumage du feu vert) et recommence ce cycle tricolore à l'infini.
