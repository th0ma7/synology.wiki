# Kodi
* https://kodi.wiki/view/Main_Page

# Client: Amazon FireTV 4K
Via le client "Downloader" accéder à l'URL de kodi:
* https://kodi.tv/download

Télécharger la version "ARMv7a-32bit" du client Android.

# Client: Ubuntu
## Installation standard
Installer KODI via les canaux standards:
<pre>
$ sudo apt update
$ sudo apt install kodi
</pre>

## Installation avancée
Installer le canal PPA:
* https://www.ubuntuupdates.org/ppa/xbmc
<pre>$ sudo add-apt-repository ppa:team-xbmc/ppa</pre>

Mettre à jour la BD les canaux APT et effacer les versions précédentes:
<pre>
$ sudo apt update
$ sudo apt remove --purge kodi
$ sudo apt autoremove --purge
</pre>

Installer Kodi (installera automatiquement kodi-inputstream-adaptive):
<pre>
$ sudo apt install kodi
</pre>

# Configuration
## Région et Langue
Accéder aux paramètres de Kodi:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametres.png" width="200">

Aller à la section `Interface`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametre-interface.png" width="400">

Dans l'onglet `Région` ajuster les paramètres suivants en fonction de vos besoins:
* Langue: `French (Canada)`
* Pays: `Canada`
* Fuseau horaire: `America/Toronro`
* Utiliser le format 12 ou 24 heures: `Régional (horloge 24 heures)`

<img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametre-interface-region_heure_langue.png" width="400">

## Retrait des menus inutilisés
Accéder aux paramètres de Kodi:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametres.png" width="200">

Aller à la section `Interface`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametre-interface.png" width="400">

Sous la rubrique `Habillage` puis `Configurer l'habillage...`
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametre-interface-habillage-configurer.png" width="400">

Désactiver les différents éléments non-requis afin d'épurer le menu principal:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametre-interface-habillage-configurer-elements_menus.png" width="400">
* Vidéos musicales: `OFF`
* Jeux: `OFF`
* Radio: `OFF`
* Vidéos: `OFF`
* Favoris: `OFF`

## Informations Additionnelle: TV, Films et Musique

Addiciels -> Fournisseurs d'informations -> Information sur le film -> Universal Movie Scraper

Addiciels -> Fournisseurs d'informations -> Informations sur la télé -> The TVDB
* Langue: fr
* Fallback language: en
* Also get ratings from IMDb

Addiciels -> Fournisseurs d'informations -> Information sur l'album -> Universal Album Scraper
* Langue préférée: fr

Addiciels -> Fournisseurs d'informations -> Information sur l'artiste -> Universal Artist Scraper
* Langue préférée: fr

## Météo: OpenWeatherMap
Documentation:
* https://kodi.wiki/view/Add-on:OpenWeatherMap_Extended

Se créer un compte à https://openweathermap.org/ et s'y générer une clé API (exemple: `efdd460c3e1853915a69d5f344d917e8`)


Système -> Services -> Météo -> Service d'informations météo: -> En obtenir d'avantage: OpenWeatherMap Extended

Système -> Services -> Météo ->  Paramètres -> API Key: `efdd460c3e1853915a69d5f344d917e8`

Système -> Services -> Météo ->  Paramètres -> Lieu 1: `<ma-ville>`

## Kodi Québec
* https://github.com/dualB/DepotQuebec

Sur Amazon FireTV 4K via l'application "Downloader" aller à:
* https://github.com/dualB/DepotQuebec
-> Choisir: Desktop version (en bas à droite) -> Téléchargez le fichier .zip du dépôt en cliquant ici; -> Done

Système -> Système -> Addiciels -> Sources inconnues: ON

Addiciels -> Installer d'un fichier zip -> Stockage externe -> Downloader -> repository.depot.quebec.1.0.0.zip -> Valider

Addiciels -> Installer d'un dépôt -> Dépôt Québec -> Addiciels de vidéos
* ICI TOU.TV
* <s>Illicoweb TV</s>
* La Fabrique Culturelle
* NOOVO
* TV5 Québec Canada
* TVA
* Télé-Québec
* Unis TV