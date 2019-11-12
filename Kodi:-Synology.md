# Synology: Compte `kodi`
Sur le serveur synology créer un groupe <tt>media</tt> et un compte <tt>kodi</tt> afin de permettre et limiter les accès et que les clients Kodi soient en mesure d'accéder en lecture uniquement l'ensemble des médias de notre bibliothèque:
* Utilisateur: `kodi`
* Mot de passe: `<passwd>`
* Groupe: `media`

Création du groupe `media`:
<br>[[File:synology-groupe-media.png|400px]]&nbsp; &nbsp;[[File:synology-groupe-media-permissions.png|400px]]&nbsp; &nbsp;[[File:synology-groupe-media-quota.png|400px]]
<br>[[File:synology-groupe-media-applications.png|400px]]&nbsp; &nbsp;[[File:synology-groupe-media-vitesse.png|400px]]&nbsp; &nbsp;[[File:synology-groupe-media-sommaire.png|400px]]

Création du compte `kodi`:
<br>[[File:synology-utilisateur-kodi.png|400px]]&nbsp; &nbsp;[[File:synology-utilisateur-kodi-groupe-media.png|400px]]&nbsp; &nbsp;[[File:synology-utilisateur-kodi-permissions.png|400px]]
<br>[[File:synology-utilisateur-kodi-quota.png|400px]]&nbsp; &nbsp;[[File:synology-utilisateur-kodi-applications.png|400px]]&nbsp; &nbsp;[[File:synology-utilisateur-kodi-vitesse.png|400px]]
<br>[[File:synology-utilisateur-kodi-sommaire.png|400px]]

# Configuration
Système -> Services -> Client SMB -> Groupe de Travail: `<netgroup>` (redémarrage requis)

Système -> Services -> Météo -> Service d'informations météo: -> En obtenir d'avantage: OpenWeatherMap Extended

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
