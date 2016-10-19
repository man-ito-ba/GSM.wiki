## Carte SIM
Abonnement SOSH, réseau ORANGE
Numéro : **0688364880**
IMEI : 
Bande GSM : GSM850_EGSM_DCS_PCS_MODE

## Infos générales sur le shield GSM 2
- Se connecte à internet via le réseau sans fil GPRS
- pins 2 & 3 pour la communication SERIAL avec le M10
- pin 7 pour le RESET
- M10 : 
	- modem radio GPRS quadribandes (Quad-band GSM/GPRS) qui fonctionne aux fréquences suivantes :
		- GSM850MHz
		- GSM900MHz
		- DCS1800MHz
		- PCS1900MHz
	- Accepte les protocoles TCP/UDP & HTTP par une connection GPRS
	- vitesses d'envoi et réception par le GPRS : 85.6 kbps max
- La révision la plus récente du shield GSM utilises le pinout 1.0 sur la rév. 3 de l'Arduino UNO
- Alimentation : 
	- source externe entre 700mA et 1000mA (recommandé)
	- port USB Ø recommandé : ne peut pas fournir courant requis lorsque le modem est en utilisation intensive
		- 2A de courant au pic d'utilisation, par ex. lors de transmission de données ; ce courant est fourni par le capacitor orange présent sur le shied
- Leds de statut : 
	- On     = shield alimenté
	- Status = s'allume quand le modem est alimenté et que des données sont transférées à/du réseau GSM/GPRS
	- Net    = Clignote lorsque le modem communique avec le réseau radio
- boutons :
	- reset : connecté au pin RESET de l'arduino
	- power : connecté au modem et allume/éteint le modem

sources : http://fr.hobbytronics.co.uk/arduino-gsm-shield-2