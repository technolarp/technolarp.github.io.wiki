Il est possible d'uploader un firmware sur un objet technoLARP sans passer par une connexion au port USB

_L'objet doit-être connecter à un réseau wifi opérationnel_

# Préparer le firmware
Le firmware est automatiquement créé par Visual Studio Code. Il se compose de deux fichiers
* firmware.bin, qui contient le programme en lui-même
* littlefs.bin, qui contient l'ensemble des 

Pour les générer, il faut ouvrir le repo github d'un objet dans Visual Studio Code, dans le menu platformio, et faire 
* un "Build" pour créer le fichier firmware.bin
* un "Build Filesystem Image" pour créer le fichier litllefs.bin

<img src="https://github.com/technolarp/technolarp.github.io/blob/dev_1.1/images/vsc_build_01.png" width="800">  


Les fichiers se trouvent dans le répertoire du projet Visual Studio Code dans .pio\build\d1_mini_pro
_exemple, pour la bombe : C:\AAA_ARDUINO\technolarp\panneau_01\.pio\build\d1_mini_pro_

<img src="https://github.com/technolarp/technolarp.github.io/blob/dev_1.1/images/vsc_build_02.png" width="800">  

# Uploader les fichiers firmware
Une fois l'objet démarré et connecté au wifi, se rendre sur l'url de l'objet en ajoutant /update à la fin

_exemple, pour la bombe : [text](url)http://bombe-01.local/update

L'upload se fait en deux temps :
* Le fichier firmware.bin va sur "Firmware"
* Le fichier littlefs.bin va sur "Filesystem"

Choisir la destination en cliquant sur la liste déroulante
<img src="https://github.com/technolarp/technolarp.github.io/blob/dev_1.1/images/vsc_build_03.png" width="800">  
<img src="https://github.com/technolarp/technolarp.github.io/blob/dev_1.1/images/vsc_build_04.png" width="800">  