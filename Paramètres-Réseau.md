_Documentation commune des paramètres réseau_

Les paramètres réseau permettent à l’objet de communiquer avec son webUI via un réseau wifi. 

|                         |                                                                                                                                                                                                   |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AP name                 | Le nom (SSID) du réseau wifi créé par l’objet                                                                                                                                                     |
| AP password             | Le mot de passe pour se connecter au réseau wifi de l’objet (doit être vide ou entre 8 et 20 caractères)                                                                                          |
| AP IP                   | L’adresse IP sur laquelle accéder au webUI (c’est une adresse IPv4)                                                                                                                               |
| AP netmask              | Le masque de sous-réseau associé à l’adresse IP de l’objet                                                                                                                                        |
| WebSocket Connexion     | Ces 2 icônes indiquent si la connexion entre le webUI et l’objet est fonctionnelle ❌ l’objet n’est pas connecté ✅ l’objet est connecté                                                            |
| Uptime                  | L’uptime indique depuis combien de temps l’objet est allumé                                                                                                                                       |
| Heartbeat               | Le heartbeat permet de savoir si l’objet envoie encore des informations au webUI  ☠ Le webUi ne reçoit plus d’informations de l’objet  ❤ Le webUi reçoit correctement les informations de l’objet |
| BLINK esp8266           | Ce bouton permet de faire clignoter l’objet en bleu afin de l’identifier                                                                                                                          |
| Default Object config   | Ce bouton permet de réinitialiser la configuration gameplay de l’objet                                                                                                                            |
| Default Network config  | Ce bouton permet de réinitialiser la configuration réseau de l’objet                                                                                                                              |
| Refresh config          | Ce bouton permet de relire la configuration de l’objet                                                                                                                                            |
| RESTART esp8266         | Ce bouton reboot l’objet. La connexion wifi sera également redémarrée, il faudra se reconnecter au réseau wifi après le démarrage                                                                 |