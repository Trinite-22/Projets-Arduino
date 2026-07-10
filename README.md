# Feu Tricolore Arduino Uno 🚦 

Ce projet a pour but de simuler un feu tricolore (rouge, orange, vert) classique en utilisant une carte **Arduino Uno**. Il est idéal pour débuter avec la programmation Arduino et comprendre le contrôle séquentiel des broches de sortie (GPIO).

## Matériel Requis

Pour réaliser ce montage, vous aurez besoin des composants suivants :
* 1x Carte Arduino Uno
* 1x Breadboard (platine d'essai)
* Un module feu tricolore (Rouge, Orange/Jaune, Vert)
* Des câbles de connexion (Jumper wires)

## Schéma de Câblage

Voici la configuration des branchements à réaliser entre les composants et la carte Arduino :

| Feu Tricolore | Broche Arduino |
| :--- | :--- |
| **LED Rouge** | Pin 13 |
| **LED Orange**| Pin 12 |
| **LED Verte** | Pin 11 |
| **GND** | GND (Terre) |

<img width="476" height="423" alt="Capture d&#39;écran 2026-07-10 090931" src="https://github.com/user-attachments/assets/5b1b297c-06f6-4e88-a96d-89cb2ba4f316" />

### Shémat realisé à l'aide de Cirkit Designer: [Cirkit Designer](https://app.cirkitdesigner.com)


## Le Code (Sketch)

Voici le programme principal à téléverser sur votre carte. 

```cpp
// Définition des broches (pins) de la carte Arduino associées à chaque couleur
const int pinRouge = 13;   // Crée une constante entière nommée 'pinRouge' et lui assigne la valeur 13 (la broche 13)
const int pinOrange = 12;  // Crée une constante entière nommée 'pinOrange' et lui assigne la valeur 12 (la broche 12)
const int pinVert = 11;    // Crée une constante entière nommée 'pinVert' et lui assigne la valeur 11 (la broche 11)

void setup() { // Fonction d'initialisation, elle est exécutée une seule fois au démarrage de l'Arduino
  // Initialisation des broches en mode SORTIE (OUTPUT) pour qu'elles puissent envoyer du courant
  pinMode(pinRouge, OUTPUT);  // Configure la broche 13 (pinRouge) comme une sortie électrique
  pinMode(pinOrange, OUTPUT); // Configure la broche 12 (pinOrange) comme une sortie électrique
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
##  Comment fonctionne le code ?

Le programme est structuré en trois grandes parties, ce qui est le fonctionnement standard de tout code Arduino :

### 1. La déclaration des broches (Variables)
Au tout début du code, nous nommons une variable qui indiquera à l'Arduino la posions des Leds Verte, Jaune, et Rouge sur la carte. 
* Exemple : `const int pinRouge = 13;`
Le mot clé `const` indique que cette valeur est fixe et ne changera jamais. Le mot clé  `int` indique que la variable ou est stocker le la position des leds est un entier.  On indique à l'Arduino que maintenat le mot "pinRouge" correspond à la broche numéro 13. Cela évite d'utiliser des numéros partout et rend le code beaucoup plus facile à lire.

### 2. La fonction `setup()` (L'initialisation)
Cette fonction est exécutée **une seule fois** au démarrage de la carte Arduino ou après avoir appuyé sur le bouton "Reset".

```cpp 
pinMode(pinRouge, OUTPUT);`
```
Cette commande configure la broche pour qu'elle agisse comme une **sortie** électrique (`OUTPUT`). C'est indispensable pour dire à l'Arduino qu'il doit envoyer du courant vers les LEDs (et non lire un capteur, qui serait une entrée donc `INPUT`).

### 3. La fonction `loop()` (La boucle infinie)
C'est le cœur du programme. Une fois que le `setup()` est terminé, l'Arduino lit les instructions de la fonction `loop()` de haut en bas, puis recommence indéfiniment. 
Nous y utilisons deux instructions clés :
```cpp
digitalWrite(broche, ETAT);
//Exemple
 digitalWrite(pinVert, HIGH);// Permet de contrôler le courant. L'état `HIGH` allume la LED (envoie 5V), tandis que l'état `LOW` l'éteint (0V).
 ```
```cpp
 delay(temps_en_ms);//Met l'Arduino en pause pendant une durée définie en millisecondes (rappel : 1000 ms = 1 seconde).

```
* 
**Le déroulement logique d'un cycle :**
1. **Feu Vert :** On allume la LED verte (`HIGH`), on force l'extinction des autres (`LOW`), et on maintient cet état pendant 5 secondes avec `delay(5000)`.
2. **Feu Orange :** On éteint la LED verte, on allume l'orange, et on attend 2 secondes.
3. **Feu Rouge :** On éteint la LED orange, on allume la rouge, et on attend 5 secondes.
... Une fois arrivé en bas, le programme remonte au début de la boucle et le feu repasse au vert !
