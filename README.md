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
