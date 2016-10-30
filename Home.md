## Fonctions principales

Le projet cherche à rendre possible la communication entre un opérateur d'une part, et un système communiquant par GSM d'autre part. Le code utilise pour l'instant un [shield GSM 2](http://www.arduino.org/products/shields/arduino-gsm-shield-2) officiel d'Arduino.

> Ce wiki détaille les différentes fonction du programme, donne accès à des informations complémentaires sur le matériel utilisé, et sur les bugs rencontrés dans le développement et qui méritent d'être répertoriés ici au cas où ils se reproduisent par la suite.  
> Se référer à la table des matière sur la droite pour avoir accès aux pages optionnelles, et à la liste ci-dessous pour les fonctions principales.

1. Fonction de **[[réception|Réception]]**.

```C
void setup(){
   pindMode(LED,OUTPUT);
}
```