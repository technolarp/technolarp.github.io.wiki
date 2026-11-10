Il est possible d'uploader un firmware sur un objet technoLARP sans passer par une connexion au port USB

_L'objet doit-être connecter à un réseau wifi opérationnel_

# Préparer le firmware
Le firmware est automatiquement créé par Visual Studio Code. Il se compose de deux fichiers
* firmware.bin, qui contient le programme en lui-même
* littlefs.bin, qui contient l'ensemble des 

Pour les générer, il faut ouvrir le repo github d'un objet dans Visual Studio Code, dans le menu platformio, et faire 
* un "Build" pour créer le fichier firmware.bin
* un "Build Filesystem Image" pour créer le fichier litllefs.bin

<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_01.png" width="300">  


Les fichiers se trouvent dans le répertoire du projet Visual Studio Code dans .pio\build\d1_mini_pro  
_exemple, pour la bombe : C:\AAA_ARDUINO\technolarp\panneau_01\.pio\build\d1_mini_pro_

<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_02.png" width="500">  

# Uploader les fichiers firmware
## URL
Une fois l'objet démarré et connecté au wifi, se rendre sur l'url de l'objet en ajoutant /update à la fin  
**!! Attention, la configuration actuelle de l'objet sera supprimée, il faudra la recréer !!**

_exemple, pour la bombe :_ [](url)http://bombe-01.local/update

L'upload se fait en deux temps :
* Le fichier firmware.bin va sur "Firmware"
* Le fichier littlefs.bin va sur "Filesystem"

## Upload du firmware.bin
1. Choisir la destination "Firmware" en cliquant sur la liste déroulante  
<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_03.png" width="300">  

2. Envoyer le fichier via le "Drop a .bin file here"  

3. Appuyez sur "Write firmware"  
<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_05.png" width="300">  

4. Attendre la fin de l'upload  
<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_06.png" width="300">  
<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_07.png" width="300">  

=> L'objet reboot ensuite

## Upload du littlefs.bin
1. Choisir la destination "Filesystem" en cliquant sur la liste déroulante  
<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_04.png" width="300">

2. Envoyer le fichier via le "Drop a .bin file here"  

3. Appuyez sur "Write filestystem"  
<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_08.png" width="300">  

4. Attendre la fin de l'upload  
<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_09.png" width="300">  
<img src="https://github.com/technolarp/technolarp.github.io/blob/main/images/vsc_build_10.png" width="300">  

=> L'objet reboot ensuite

## Fin
L'upload du firmware et du filesystem sont terminé. L'objet est opérationnel