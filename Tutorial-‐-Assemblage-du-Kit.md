# Tutorial - Assemblage du Kit

## Sommaire

- [1. Inventaire](#1-inventaire)
- [2. Assembler le PCB](#2-assembler-le-pcb)
  - [2.1 Adresse i2c](#21-adresse-i2c)
  - [2.2 Résistances](#22-résistances)
  - [2.3 Support du MCP23017](#23-support-du-mcp23017)
  - [2.4 Connecteur JST XH 2.54](#24-connecteur-jst-xh-254)
  - [2.5 Connecteurs dupont femelles](#25-connecteurs-dupont-femelles)
  - [2.6 Connecteurs dupont mâles](#26-connecteurs-dupont-mâles)
  - [2.7 Condensateur](#27-condensateur)
  - [2.8 Multiplexer MCP23017](#28-multiplexer-mcp23017)
  - [2.9 Jumper](#29-jumper)
- [3. Wemos D1 mini pro](#3-wemos-d1-mini-pro)
  - [3.1 Broches Dupont](#31-broches-dupont)
- [4. Connecteurs](#4-connecteurs)
  - [4.1 Mode d'emploi](#41-mode-demploi)
    - [4.1.1 Connecteur mâle](#411-connecteur-mâle)
    - [4.1.2 Fils électriques](#412-fils-électriques)
    - [4.1.3 Connecteur femelle](#413-connecteur-femelle)
    - [4.1.4 Périphériques](#414-périphériques)
  - [4.2 Couleurs utilisées](#42-couleurs-utilisées)
- [5. Périphériques](#5-périphériques)
  - [5.1 Périphériques sur bus I2C](#51-périphériques-sur-bus-i2c)
    - [5.1.1 PCF8574](#511-pcf8574)
    - [5.1.2 Clavier matriciel 4x4](#512-clavier-matriciel-4x4)
    - [5.1.3 Écran oled 0.93"](#513-écran-oled-093)
    - [5.1.4 Lecteur RFID PN532 en mode i2c](#514-lecteur-rfid-pn532-en-mode-i2c)
    - [5.1.5 Lecteur RFID PN532 en mode SPI](#515-lecteur-rfid-pn532-en-mode-spi)
  - [5.2 Périphériques d'entrée](#52-périphériques-dentrée)
    - [5.2.1 Potentiomètre](#521-potentiomètre)
    - [5.2.2 Encodeur rotatif](#522-encodeur-rotatif)
    - [5.2.3 Bouton poussoir](#523-bouton-poussoir)
    - [5.2.4 Interrupteur on/off](#524-interrupteur-onoff)
    - [5.2.5 Interrupteur on/off à clef](#525-interrupteur-onoff-à-clef)
    - [5.2.6 Interrupteur magnétique](#526-interrupteur-magnétique)
    - [5.2.7 Photoresistor](#527-photoresistor)
  - [5.3 Périphériques de sortie](#53-périphériques-de-sortie)
    - [5.3.1 Afficheur 4x7 segments 0.36"](#531-afficheur-4x7-segments-036)
    - [5.3.2 Anneau de 8 leds RGB neopixel](#532-anneau-de-8-leds-rgb-neopixel)
    - [5.3.3 Buzzer piezo](#533-buzzer-piezo)
  - [5.4 Support de batterie 18650](#54-support-de-batterie-18650)

---

# 1. Inventaire

## PCB TechnoLarp (carte principale)

- 1 PCB technoLARP
  - Toutes les informations pour fabriquer le circuit imprimé sont trouvables [ici](https://github.com/technolarp/pcb).
- Wemos :
  - 1 carte Wemos D1 mini pro
  - 2 barrettes de connecteurs dupont mâles 8 broches
- Composants traversants
  - 3 résistances 10k Ohms
  - 1 résistance 470 Ohms
  - 1 condensateur 470 µF
- Multiplexer :
  - support IC DIP 28 (pour le multiplexer MCP23017)
  - multiplexer MCP23017
- Connecteurs JST XH 2.54 mm :
  - 1 à 5 broches - encodeur rotatif
  - 6 à 4 broches - i2c \* 4, serial TX/RX \* 1, 7 segment \* 1
  - 2 à 3 broches - potentiomètre \* 1, neopixel \* 1
  - 2 à 2 broches - photoresistor \* 1, buzzer \* 1
- Connecteurs dupont :
  - 2 connecteurs dupont femelles 8 broches (pour le wemos)
  - 4 barrettes de connecteurs dupont mâles 8 broches (2 noires, 1 bleue, 1 verte)
  - 4 barrettes de connecteurs dupont mâles 2 broches :
    - 2 noires - RESET et PULLDOWN LDR
    - 1 rouge et 1 jaune (alimentation néopixel)
  - 2 jumpers

## Batterie

- 1 support de batterie li-po 18650
- 1 batterie li-po 18650
- connecteur JST PH 2mm
- fil AWG 18 / diam 1,02 mm / section 0,823 mm²

## Clavier

- 1 clavier matriciel 4x4
- 1 carte PCF8574 I²C
- 1 barrette dupont femelle 9 broches
- 1 connecteur JST XH 2.54 femelle 4 broches

## Écran

- 1 écran oled 0.93"
- 1 connecteur JST XH 2.54 femelle 4 broches

## Lecteur RFID

- 1 lecteur RFID PN532
- carte RFID blanche
- 1 badge RFID bleu
- 1 connecteur JST XH 2.54 femelle 4 broches

## Composants à 2 broches

- Boutons poussoirs
  - 4 boutons poussoirs
  - 4 connecteurs dupont femelle 2 broches
- Interrupteurs on/off
  - 4 interrupteurs on/off
  - 4 connecteurs dupont femelle 2 broches
- Interrupteurs on/off à clef
  - 1 interrupteur on/off à clef
  - 1 connecteur dupont femelle 2 broches
- Interrupteurs magnétiques
  - 4 interrupteurs magnétiques
  - 4 connecteurs dupont femelle 2 broches
- Photorésistance
  - 1 photorésistance
  - 1 connecteur JST XH 2.54 femelle 2 broches
- Buzzer Piezo
  - 1 buzzer piezo
  - 1 connecteur JST XH 2.54 femelle 2 broches

## Composants à + de 2 broches

- Potentiomètre
  - 1 potentiomètre
  - 1 connecteur JST XH 2.54 femelle 3 broches
- Anneau LED
  - 1 anneau de 8 leds RGB neopixel
  - 1 connecteur JST XH 2.54 femelle 3 broches
- Afficheur 4x7 segments
  - 1 afficheur 4x7 segments 0.36"
  - 1 connecteur JST XH 2.54 femelle 4 broches
- Encodeur rotatif
  - 1 encodeur rotatif
  - 1 connecteur JST XH 2.54 femelle 4 broches

---

# 2. Assembler le PCB

## 2.1 Adresse i2c

Souder les 3 ponts d'adresse i2c du multiplexeur MCP23017. Les 2 pads de gauche et du milieu doivent être reliés par la soudure (0 et B)

*[Insérer une image ici]*

## 2.2 Résistances

Souder 3 résistances **10 000 Ohms** et 1 résistance **470 Ohms**

*[Insérer une image ici]*

## 2.3 Support du MCP23017

Souder le support du multiplexer MCP23017

*[Insérer une image ici]*

Le détrompeur (encoche en demi-lune) doit être positionné à gauche

## 2.4 Connecteur JST XH 2.54

Souder les connecteurs JST XH 2.54 mm. Les détrompeurs doivent être orientés vers le bas :

- 5 broches - encodeur rotatif
- 4 broches - i2c \* 4, serial TX/RX \* 1, 7 segment \* 1
- 3 broches - potentiomètre \* 1, neopixel \* 1
- 2 broches - photoresistor \* 1, buzzer \* 1

*[Insérer une image ici]*

*[Insérer une image ici]*

## 2.5 Connecteurs dupont femelles

Souder 2 connecteurs dupont femelles 8 broches pour la carte Wemos D1 mini pro

*[Insérer une image ici]*

*[Insérer une image ici]*

## 2.6 Connecteurs dupont mâles

Souder 4 barrettes de connecteurs dupont mâles 8 broches :

- 2 \* 8 noires en haut
- 1 verte et 1 bleue 8 broches en dessous des noires (verte à gauche, bleue à droite)

*[Insérer une image ici]*

*[Insérer une image ici]*

Souder 4 barrettes dupont mâles 2 broches :

- 2 broches noires - RESET et PULLDOWN LDR
- 2 broches rouge et jaune en bas (alimentation néopixel)

## 2.7 Condensateur

Souder le condensateur 470 µF - broche moins (-) vers le haut

*[Insérer une image ici]*

## 2.8 Multiplexer MCP23017

Insérer le multiplexer MCP23017 dans son support

*[Insérer une image ici]*

Le détrompeur (encoche en demi-lune) doit être positionné à gauche

## 2.9 Jumper

Insérer un jumper dupont sur l'alimentation neopixel 3.3V (jaune)

*[Insérer une image ici]*

---

# 3. Wemos D1 mini pro

## 3.1 Broches Dupont

Souder 2 barrettes dupont mâles 8 broches sur le Wemos D1 mini pro

*[Insérer une image ici]*

*[Insérer une image ici]*

Insérer le Wemos D1 mini pro sur les connecteurs dupont femelles

---

# 4. Connecteurs

## 4.1 Mode d'emploi

La plupart des périphériques sont connectés au PCB par un connecteur de type JST XH 2.54 mm (un format standardisé).

Ce connecteur se compose de 3 parties :

### 4.1.1 Connecteur mâle

Le connecteur mâle est soudé au PCB. Les encoches sont des détrompeurs

*[Insérer une image ici]*

### 4.1.2 Fils électriques

Ces fils électriques sont dotés d'un embout métallique sur une extrémité qui vient se positionner dans le connecteur femelle. Chaque partie métallique a un ergot qui va permettre au fil de ne pas sortir du connecteur femelle

*[Insérer une image ici]*

Exemple : les ergots sont vers le bas

### 4.1.3 Connecteur femelle

Le connecteur femelle vient s'enficher sur le connecteur mâle et retient les fils électriques

*[Insérer une image ici]*

- Sur la gauche, on voit les détrompeurs qui permettent de toujours enficher le connecteur dans le bon sens
- Sur la droite, on voit des trous rectangulaires qui vont bloquer les ergots métalliques des fils électriques

*[Insérer une image ici]*

Exemple : un fil rouge bien positionné dans le connecteur femelle

Une fois tous les fils électriques positionnés, le connecteur femelle est enfiché sur le connecteur mâle

*[Insérer une image ici]*

Les détrompeurs retiennent les connecteurs mâles et femelles ensemble

### 4.1.4 Périphériques

L'autre extrémité des fils électriques est soudée sur les périphériques :

*[Insérer une image ici]*

Il est fortement conseillé de renforcer la soudure par de la thermo-colle ou de la gaine thermo-rétractable

*[Insérer une image ici]*

*[Insérer une image ici]*

## 4.2 Couleurs utilisées

La couleur de chaque fil électrique permet d'identifier la fonction du fil :

| **COULEUR** | **BROCHE** | **PÉRIPHÉRIQUES** |
|-------------|------------|-------------------|
| rouge | +3.3 volt | tous |
| noir | ground / GND | tous |
| jaune | SDA i2c | PCF8574, écran oled 0.93", lecteur RFID PN532 |
| blanc | SCL i2c / SCK i2c | PCF8574, écran oled 0.93", lecteur RFID PN532 |
| bleu | encoder rotatif DT | encodeur rotatif |
| marron | encoder rotatif CLK | encodeur rotatif |
| violet | encoder rotatif SW | encodeur rotatif |
| orange | afficheur 7 segment DIO | afficheur 4x7 segments 0.36" |
| vert | afficheur 7 segment CLK | afficheur 4x7 segments 0.36" |
| gris | led ws2812b data / DI | led ring 8 ws2812b |
| gris | potentiomètre / photoresistor | potentiomètre / photoresistor |
| orange | buzzer + | buzzer piezo |

Quel que soit le nombre de fils du connecteur JST XH, le fil rouge est toujours à gauche des détrompeurs, le noir à droite des détrompeurs. Les autres couleurs se répartissent entre les broches restantes.

*[Insérer une image ici]*

Exemple sur un connecteur i2c

---

# 5. Périphériques

## 5.1 Périphériques sur bus I2C

### 5.1.1 PCF8574

- Retirer les connecteurs dupont mâles
- À l'aide d'une pince coupante, casser le bloc plastique noir

*[Insérer une image ici]* => *[Insérer une image ici]*

- Dessouder chaque broche mâle
- Remettre un peu de soudure sur les trous
- Souder les 4 fils

*[Insérer une image ici]* *[Insérer une image ici]* *[Insérer une image ici]*

Souder les fils dans cet ordre :

- **ROUGE** => VCC
- **NOIR** => GND
- **JAUNE** => SDA
- **BLANC** => SCL

Connecter les fils sur le connecteur femelle dans cet ordre :

**ROUGE / JAUNE / BLANC / NOIR**

*[Insérer une image ici]*

### 5.1.2 Clavier matriciel 4x4

Souder une barrette dupont femelle 8 broches

*[Insérer une image ici]*

=> laisser un trou de chaque côté

Souder les broches sur le clavier

*[Insérer une image ici]*

Positionner les 3 cavaliers jaunes sur les broches les plus à gauche

*[Insérer une image ici]*

Enficher le PCF8574 sur les connecteurs dupont femelle

*[Insérer une image ici]*

=> la broche INT du PCF8574 n'est pas connectée (à gauche sur l'image)

### 5.1.3 Écran oled 0.93"

*[Insérer une image ici]*

Souder les fils dans cet ordre :

- **NOIR** => GND
- **ROUGE** => VCC
- **BLANC** => SCL
- **JAUNE** => SDA

Connecter les fils sur le connecteur femelle dans cet ordre :

**ROUGE / JAUNE / BLANC / NOIR**

*[Insérer une image ici]*

### 5.1.4 Lecteur RFID PN532 en mode i2c

*[Insérer une image ici]* *[Insérer une image ici]*

- **BLANC** => SCL
- **JAUNE** => SDA
- **ROUGE** => VCC
- **NOIR** => GND

Connecter les fils sur le connecteur femelle dans cet ordre :

**ROUGE / JAUNE / BLANC / NOIR**

*[Insérer une image ici]*

Il faut configurer le PN532 pour fonctionner en i2c. Sur le dessus de la carte, il y a 2 interrupteurs qu'il faut positionner correctement

*[Insérer une image ici]*

=> le premier (inter 1) vers la droite
=> le second (inter 2) vers la gauche

### 5.1.5 Lecteur RFID PN532 en mode SPI

Ce mode est nécessaire pour utiliser le PN532 en mode émulation de tag RFID (pour le cloneur RFID par exemple)

*[Insérer une image ici]* *[Insérer une image ici]*

- **VIOLET** => SCK
- **BLANC** => MISO
- **BLEU** => MOSI
- **VERT** => SS
- **ROUGE** => VCC
- **NOIR** => GND

Connecter les fils sur les connecteurs femelles dans cet ordre :

Connecteur JST XH 4 broches :

**RIEN / VERT / VIOLET / RIEN**

Connecteur JST XH 5 broches :

**ROUGE / BLEU / BLANC / RIEN / NOIR**

*[Insérer une image ici]*

Il faut configurer le PN532 pour fonctionner en SPI. Sur le dessus de la carte, il y a 2 interrupteurs qu'il faut positionner correctement

*[Insérer une image ici]*

=> le premier (inter 1) vers la gauche
=> le second (inter 2) vers la droite

## 5.2 Périphériques d'entrée

### 5.2.1 Potentiomètre

*[Insérer une image ici]* *[Insérer une image ici]* *[Insérer une image ici]*

Souder les fils dans cet ordre sur le potentiomètre :

- **ROUGE** => broche du haut
- **GRIS** => broche du milieu
- **NOIR** => broche du bas

Utiliser de la gaine thermo-rétractable pour solidifier les soudures

Connecter les fils sur le connecteur femelle dans cet ordre :

**ROUGE / GRIS / NOIR**

*[Insérer une image ici]*

### 5.2.2 Encodeur rotatif

*[Insérer une image ici]*

- **MARRON** => CLK
- **BLEU** => DT
- **VIOLET** => SW
- **ROUGE** => +
- **NOIR** => GND

Connecter les fils sur le connecteur femelle dans cet ordre :

**ROUGE / BLEU / MARRON / VIOLET / NOIR**

*[Insérer une image ici]*

### 5.2.3 Bouton poussoir

- Couper un double câble dupont femelle - femelle au milieu

*[Insérer une image ici]*

- Dénuder les extrémités, étamer les fils, passer la gaine thermo-rétractable

*[Insérer une image ici]*

- Souder les fils sur les 2 broches du bouton

*[Insérer une image ici]*

- Pousser la gaine et la rétracter avec une flamme

*[Insérer une image ici]*

Les boutons sont à connecter sur le PCB sur les broches dupont en haut à gauche

*[Insérer une image ici]*

### 5.2.4 Interrupteur on/off

- Couper un double câble dupont femelle - femelle au milieu

*[Insérer une image ici]*

- Dénuder les extrémités, étamer les fils, passer la gaine thermo-rétractable

*[Insérer une image ici]*

- Souder les fils sur les 2 broches de l'interrupteur

*[Insérer une image ici]*

- Pousser la gaine et la rétracter avec une flamme

*[Insérer une image ici]*

Les interrupteurs sont à connecter sur le PCB sur les broches dupont en haut à gauche

*[Insérer une image ici]*

### 5.2.5 Interrupteur on/off à clef

- Couper un double câble dupont femelle - femelle au milieu

*[Insérer une image ici]*

- Étamer les pattes de l'interrupteur et les fils
- Passer la gaine thermo-rétractable

*[Insérer une image ici]*

- Souder les fils
- Pousser et rétracter la gaine

Les fils sur les connecteurs dupont :

*[Insérer une image ici]*

### 5.2.6 Interrupteur magnétique

- Couper un double câble dupont femelle - femelle au milieu

*[Insérer une image ici]*

- Étamer les pattes des fils
- Passer la gaine thermo-rétractable

*[Insérer une image ici]* *[Insérer une image ici]* *[Insérer une image ici]*

- Couper une patte courte
- Étamer les pattes de l'interrupteur
- Souder les fils
- Pousser et rétracter la gaine

Les fils sur les connecteurs dupont :

*[Insérer une image ici]*

### 5.2.7 Photoresistor

*[Insérer une image ici]* *[Insérer une image ici]*

- Étamer les pattes du photoresistor et les fils
- Passer la gaine thermo-rétractable

*[Insérer une image ici]* *[Insérer une image ici]*

- Souder les fils
- Pousser et rétracter la gaine

Connecter les fils sur le connecteur femelle dans cet ordre :

**GRIS / NOIR**

*[Insérer une image ici]*

## 5.3 Périphériques de sortie

### 5.3.1 Afficheur 4x7 segments 0.36"

*[Insérer une image ici]*

Souder les fils dans cet ordre :

- **VERT** => CLK
- **ORANGE** => DIO
- **ROUGE** => VCC
- **NOIR** => GND

Connecter les fils sur le connecteur femelle dans cet ordre :

**ROUGE / ORANGE / VERT / NOIR**

*[Insérer une image ici]*

### 5.3.2 Anneau de 8 leds RGB neopixel

*[Insérer une image ici]* *[Insérer une image ici]*

Souder les fils dans cet ordre :

- **GRIS** => DI
- **ROUGE** => 5V
- **NOIR** => GND

Connecter les fils sur le connecteur femelle dans cet ordre :

**ROUGE / GRIS / NOIR**

*[Insérer une image ici]*

### 5.3.3 Buzzer piezo

*[Insérer une image ici]* *[Insérer une image ici]* *[Insérer une image ici]*

- Étamer les broches
- Passer la gaine thermo-rétractable sur les fils
- Souder les fils sur les broches

- **ORANGE** => broche + (la plus longue des 2)
- **NOIR** => broche - (la plus courte des 2)

- Pousser la gaine et la rétracter avec une flamme

Connecter les fils sur le connecteur femelle dans cet ordre :

**ORANGE / NOIR**

*[Insérer une image ici]*

## 5.4 Support de batterie 18650

*[Insérer une image ici]* *[Insérer une image ici]*

- Étamer les deux ressorts du holder
- Étamer les fils du connecteur JST PH 2mm

*[Insérer une image ici]*

- Souder le fil rouge du connecteur côté **+**
- Souder le fil noir du connecteur côté **-**

> **⚠️ ATTENTION**
>
> Le positionnement des fils dans le connecteur JST PH n'est pas standardisé.
>
> Pour un kit technoLARP, les fils doivent impérativement être dans cet ordre (détrompeur sur le dessus) :
>
> **NOIR / ROUGE**

*[Insérer une image ici]*

Vu de dos :

*[Insérer une image ici]*

La batterie 18650 doit être positionnée dans le holder avec le **+** côté fil rouge

*[Insérer une image ici]*
