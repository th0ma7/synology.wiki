# Projet
Le projet consiste à être en mesure de se déconnecter des fournisseurs de câblodistribution classique.  Les requis sont:
* Capter les postes télé HD numériques via antennes (OTA)
* Enregistrer et programmer des enregistrements avec un dépôt partagé unique
* Mettre en veille la lecture en temps réel d'un poste télé en cours (i.e. pause/play)
* Visionner la télé à partir de divers clients simultanément
* Visionner les enregistrements à partir d'une source unique via divers clients simultanément
* Accès à un guide télé sur plusieurs jours

# Stratégie
Pour ce faire la documentation qui suit vise à utiliser:
* un NAS Synology à titre de serveur de streaming et d'enregistrement télé
* périphérique(s) de capture (DVB) avec antenne(s) télé HD numérique(s)
* périphériques portables pour visionner la télé et programmer les enregistrements

# Solution
## Serveur
* NAS Synology DS918+
* 2x antennes (1x unidirectionnelle + 1x omnidirectionnelle)
* 2x syntoniseur numérique haute définition (SiliconDust HDHomeRun Connect Duo/Quatro 2/4-tuner)
* TVHeadend 4.3+
## Clients
* 2x Amazon FireTV 4K + Téléphones/Tablettes Android
* Kodi + Addiciel TVHeadend
* ici.tou.tv + Netflix