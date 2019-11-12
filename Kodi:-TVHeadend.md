Cette page a pour but d'expliquer comment faire communiquer Kodi avec notre service de télé TVHeadend hébergé par notre NAS Synology.

# Kodi: TVHeadend
* http://kodi.wiki/view/Tvheadend

# Serveur TVHeadend
Sur le serveur TVHeadend accéder aux configurations de base:
<br>![](https://github.com/th0ma7/synology/blob/master/images/tvheadend-menu-configuration-general-base.png)

Dans la section "Web Interface Setting"
<br>![](https://github.com/th0ma7/synology/blob/master/images/tvheadend-menu-configuration-general-base-Web_Interface_Settings.png)

Activer l'option "Kodi label formatting support"
<br>![](https://github.com/th0ma7/synology/blob/master/images/tvheadend-kodi_label_formatting_support.png)

# Kodi - Addiciel: TVHeadend

## Installation
### Ubuntu
Contrairement à Android l'addiciel TVHeadend pour Ubuntu est disponible via les canaux APT.  Installer l'addiciel numériscope TVheadend via:
<pre>
$ sudo apt update
$ sudo apt install kodi-pvr-hts
</pre>

### Android / FireTV
Accéder aux paramètres de Kodi:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametres.png" width="200">

Aller à la section `Addiciels`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametres-addiciels.png" width="400">

Sélectionner `Kodi Add-on repository`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametres-addiciels-kodi_repo.png" width="400">

Installer le client `TVheadend HTSP Client` sous la rubrique `Clients de numériscope`.

# Configuration
Une fois l'installation complétée accéder à la configuration:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-addiciel-tvheadend-configuration.png" width="400">

Ajuster l'adresse IP afin de pointer vers votre serveur TVHeadend sur votre réseau local:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-addiciel-tvheadend-configuration-connexion.png" width="400">

## Durée du guide (14 jours)
Accéder aux paramètres de Kodi:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametres.png" width="200">

Aller à la section `Numériscope et télé en direct`:
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametres-numeriscope.png" width="400">

Dans l'onglet `Guide` changer le `Jour futurs à afficher` à `14 jours` (doit être ≤ à la durée de l'ÉPG offert dans TVHeadend):
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-parametres-numeriscope-guide-14jours.png" width="400">

# Dépannage
## Icônes
Pour effacer les icônes (force un re-téléchargement au démarrage subséquent):
<pre>$ rm $HOME/.kodi/userdata/Thumbnails/*/*.png</pre>

Effacer le guide?!? (à confirmer)
<pre>$ rm $HOME/.kodi/userdata/Database/Textures13.db</pre>

## Erreur ÉPG
Dans certains cas on obtient une erreur de téléchargement du guide (ÉPG).  L'activation de l'option de "<tt>Transfert asynchrone de l'ÉGP</tt>" dans les paramètres avancés du client TVheadend HTSP de Kodi règle le problème.
<br><img src="https://github.com/th0ma7/synology/blob/master/images/kodi-addiciel-tvheadend-configuration-avance-async_EPG.png" width="400">

Fichier jouraux du client Kodi lorsque le problème survient:
<pre>
11:47:50.981 T:140497557378816   ERROR: AddOnLog: Tvheadend HTSP Client: pvr.hts - Command addDvrEntry failed: User does not have access
11:47:50.981 T:140497557378816   ERROR: PVR - AddTimer - addon 'Tvheadend:192.168.80.11:9982' returned an error: server error
11:47:50.981 T:140497557378816   ERROR: PVR - AddTimer - cannot add timer to client '2025648334': server error
</pre>