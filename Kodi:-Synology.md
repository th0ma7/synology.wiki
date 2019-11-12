# Synology: Compte d'accès `kodi`
Sur le serveur synology créer un groupe <tt>media</tt> et un compte <tt>kodi</tt> afin de permettre et limiter les accès et que les clients Kodi soient en mesure d'accéder en lecture uniquement l'ensemble des médias de notre bibliothèque:
* Utilisateur: `kodi`
* Mot de passe: `<passwd>`
* Groupe: `media`

## Groupe `media`
Accéder au panneau de configuration:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-icon.png" width="80">

Aller sous la rubrique `groupe`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-groupe-icon.png" width="80">

Créer un groupe `media`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-group-media-01.png" width="325">

Auquel uniquement des permissions en lectures sont octroyées pour les répertoires relatifs à nos médias (vos répertoires personnels pourraient varier):
* `/TV` : répertoire maître d'enregistrements pour TVHeadend
* `/media` : répertoire maître où se trouve musique, photos et vidéos

<img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-group-media-02.png" width="325">

Auquel aucun autre privilège n'est accordée:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-group-media-03.png" width="225">
<img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-group-media-04.png" width="225">
<img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-group-media-05.png" width="225">

Récapitulatif:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-group-media-06.png" width="325">

## Compte `kodi`
Accéder au panneau de configuration:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-icon.png" width="80">

Aller sous la rubrique `utilisateur`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-utilisateur-icon.png" width="80">

Créer un utilisateur `kodi`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-user-kodi-01.png" width="325">

Faisant partie uniquement des groupes:
* `media`
* `users`

<img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-user-kodi-02.png" width="325">
<img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-user-kodi-03.png" width="325">

Auquel aucun autre privilège n'est accordée:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-user-kodi-04.png" width="225">
<img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-user-kodi-05.png" width="225">
<img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-user-kodi-06.png" width="225">

Récapitulatif:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/synology-configuration-user-kodi-07.png" width="325">

# Kodi: Configuration

## Netgroup
Système -> Services -> Client SMB -> Groupe de Travail: `<netgroup>` (redémarrage requis)

Système -> Gestionnaire de fichiers -> Ajouter une source -> Saisir un nom pour cette source de média. : `th0ma7-nas`
* Parcourir -> Ajouter un emplacement réseau...
** Protocole: Réseau Windows (SMB)
** Nom du serveur: `th0ma7-nas`
** Dossier Partagé: `/media`
** Utilisateur: `kodi`
** Mot de passe: `<passwd>`
** Parcourir -> Valider
* Parcourir -> Ajouter un emplacement réseau...
** Protocole: Réseau Windows (SMB)
** Nom du serveur: `th0ma7-nas`
** Dossier Partagé: `/TV`
** Utilisateur: `kodi`
** Mot de passe: `<passwd>`
** Parcourir -> Valider

Films -> +Ajouter des vidéos... -> Saisir un nom pour cette source de média. : `th0ma7-nas/media/video/film`
* Parcourir -> smb://th0ma7-nas/media -> video -> film -> Valider
* Définir le contenu -> Ce répertoire contient: Films
* Valider
* Voulez-vous actualiser les informations pour tous les éléments dans ce chemin? OUI

Séries Télé -> +Ajouter des vidéos... -> Saisir un nom pour cette source de média. : `th0ma7-nas/media/video/serie`
* Parcourir -> smb://th0ma7-nas/media -> video -> serie -> Valider
* Définir le contenu -> Ce répertoire contient: Séries télé
* Valider
* Voulez-vous actualiser les informations pour tous les éléments dans ce chemin? OUI

Musique -> Fichiers -> +Ajouter de la musique... -> Saisir un nom pour cette source de média. : `th0ma7-nas/media/musique/mp3`
* Parcourir -> smb://th0ma7-nas/media -> musique -> mp3 -> Valider
* Valider
* Voulez-vous ajouter les médias de cette source à votre médiathèque? OUI

Images -> +Ajouter des images... -> Saisir un nom pour cette source de média. : `th0ma7-nas/media/photo`
* Parcourir -> smb://th0ma7-nas/media -> photo -> Valider
* Valider

Vidéos musicales -> Retirer cet élément du menu principal

Jeux -> Retirer cet élément du menu principal

Radio -> Retirer cet élément du menu principal

Système -> Interface -> Habillage -> Configurer l'habillage... -> Éléments du menu principal
* Vidéos musicales: `OFF`
* Radio: `OFF`
* Vidéos: `OFF`
* Favoris: `OFF`
