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
