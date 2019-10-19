# Installation des dépendances
Ajouter la source de paquets:
* http://packages.synocommunity.com
* https://tvheadend.org/projects/tvheadend/wiki/Download
* http://syno.dierkse.nl/
* https://tvheadend.org/boards/5/topics/27780

[[File:synology-PackageCenter-SynoCommunity-AddSource.png]]

## ffmpeg
Une version plus récente que celle fournie par Synology et SynoCommunity pour installation manuelle se trouve ici:
* https://github.com/th0ma7/synology/tree/master/packages
Installer ffmpeg:
<br>[[File:synology-PackageCenter-ffmpeg.png|350px]]

# TVHeadend
Une version plus récente que celle fournie par SynoCommunity pour installation manuelle se trouve ici:
* https://github.com/th0ma7/synology/tree/master/packages
Installer TVHeadend:
<br>[[File:synology-PackageCenter-tvheadend.png|350px]]

## Démarrage / Arrêt : Manuel
Via <tt>synoservice</tt>:'''
<pre>$ sudo synoservice --restart pkgctl-tvheadend</pre>
ou si erreur de réception de signal dû au périphérique de capture DVB:
<pre>$ sudo /opt/bin/hauppauge.sh reset</pre>
Ou manuellement:
<pre>
$ sudo synoservice --stop pkgctl-tvheadend
$ sudo rmmod em28xx_dvb
$ sudo insmod /usr/local/lib/modules/$(uname -r)/em28xx-dvb.ko
$ sudo synoservice --start pkgctl-tvheadend
</pre>

## Copies de Sauvegardes
### Sauvegarde : Manuelle
Pour sauvegarder l'ensemble de la configuration ainsi que les scripts EPG:
* Ajouter l'option <tt>--acls</tt> ou pas?  Théoriquement utilisé uniquement sur le répertoire des enregistrements?
<pre>
$ sudo tar -jcvf - \
    --exclude='.lock' \
    --exclude='tvheadend.pid' \
    /var/packages/tvheadend/target/bin/zap2xml.* \
    /var/packages/tvheadend/target/bin/tv_grab_file \
    /var/packages/tvheadend/target/cache \
    /var/packages/tvheadend/target/.xmltv \
    /var/packages/tvheadend/target/perl5 \
    /var/packages/tvheadend/target/.cpan \
    /var/packages/tvheadend/target/share/tvheadend/data/dvb-scan/atsc/ca-QC-* \
    /volume1/@appstore/tvheadend/var \
    > /volume1/backup/tvheadend/tvheadend-backup-`date +%Y%m%d-%H%M`.tar.bz2
</pre>

### Sauvegarde : Automatique
Un script pour automatiser les copies de sauvegardes est disponible ici:
* https://raw.githubusercontent.com/th0ma7/synology/master/TVH-backup.sh
Il suffit de l'installer dans le répertoire <tt>/opt/bin</tt>:
<pre>
$ sudo wget https://raw.githubusercontent.com/th0ma7/synology/master/TVH-backup.sh -P /opt/bin
</pre>
Ensuite créer une tâche de sauvegarde automatique:
* Tâche: <tt>zap2xml</tt>
* Utilisateur: <tt>root</tt>
* Jours: Quotidienne
* Début: 00:00
* Fréquence: 12h
[[File:synology-DSM-zap2xml-01.png|400px]]
&nbsp;[[File:synology-DSM-zap2xml-02.png|400px]]
&nbsp;[[File:synology-DSM-zap2xml-03.png|400px]]

### Récupération
Arrêter <tt>tvheadend</tt>:
<pre>
$ sudo synoservice --stop pkgctl-tvheadend
</pre>

Remettre en place la copie de sauvegarde:
<pre>
$ sudo tar -jxvf /volume1/backup/tvheadend/tvheadend-backup-20190804-2149.tar.bz2 -C /
</pre>

Télécharger la plus récente grille horaire:
<pre>$ sudo su -s /bin/bash sc-tvheadend -c '~/bin/zap2xml.sh'</pre>

## Configuration Wizard
<br>[[File:tvheadend-Welcome-01.png|400px]]

<br>Créer les utilisateurs:
* réseau: 192.168.<>.0/24
* Administrateur: <tt>admin</tt>
* Utilisateur générique: <tt>*</tt> (mot de passe <tt>*</tt>)
[[File:tvheadend-Welcome-02.png|400px]]

<br>Quatre syntonisateurs seront disponible en plus de l'IPTV offrant alors:
* 2x ATSC-T (Antenne Terrestre)
* 2x ATSC-C (Câble)
Les syntonisateurs "Câble" ne seront pas utilisés alors ils peuvent être laissé avec une configuration vierge.
<br>[[File:tvheadend-Welcome-03.png|400px]]

<br>Choisir les options suivantes:
* Network 1 - ATSC-C: Ne devrait pas apparaître si laissé "vide" à l'étape précédente
* Network 2 - ATSC-T: <tt>Canada: ca-QC-saint-jean-sur-richelieu</tt> (pré-requis: voir Balayage Configuration )
* Network 3 - IPTV: L'URL suivant est un bon test de départ: "<tt><nowiki>http://iptv.matthuisman.nz/nz/tvh-tv.m3u8</nowiki></tt>" (IPTV Nouvelle-Zélande)
[[File:tvheadend-Welcome-04.png|400px]]

<br>[[File:tvheadend-Welcome-05.png|400px]]

<br>[[File:tvheadend-Welcome-06.png|400px]]

<br>[[File:tvheadend-Welcome-07.png|400px]]

## Configuration de base
### Mode Expert
Aller dans la section <tt>Configuration</tt> -> <tt>General</tt> -> <tt>Base</tt>:
<br>[[File:tvheadend-Configuration-General-Base-Menu.png]]

Monter le niveau d'interface par défaut a "<tt>Expert</tt>" rend disponible les onglets:
* <tt>Channel / EPG</tt> -> <tt>EPG Grabber</tt>
* <tt>Channel / EPG</tt> -> <tt>EPG Grabber Modules</tt>
[[File:tvheadend-Configuration-General-Base-Config.png]]

## Caractères spéciaux
Le fichier généré par <tt>tv_grab_file</tt> est au format UTF-8:
<pre>
$ file tv_grab_file.xmltv 
tv_grab_file.xmltv: XML 1.0 document, UTF-8 Unicode text
</pre>
Aller à Configuration -> DVB Inputs -> Networks afin d'éditer le réseau associé à nos poste et choisir l'encodage UTF-8.
<br>[[File:DVBinput-Networks-ATSC-UTF8.png]]

### Icônes dans Kodi (Authentication Type)
Un problème découvert avec la version 4.3 concerne l'affichage des icônes dans le client Kodi.  Changer l'authentification à "Plain text & Digest" règle le tout.
* https://tvheadend.org/issues/5370?next_issue_id=5369&prev_issue_id=5371
Toujours dans la section <tt>Configuration</tt> -> <tt>General</tt> -> <tt>Base</tt>:
<br>[[File:tvheadend-Configuration-General-Base-Menu.png]]

Changer l'authentification permise:
<br>[[File:tvheadend-Configuration-General-Base-Config-AuthenticationType.png]]

### Hauppauge WinTV DualHD
Ce syntonisateur télé HD de Hauppauge peut être utilisé via des antennes terrestres (ATSC-T) ou par la câblodistribution (ATSC-C).  Puisque l'on utilise que l'antenne HD classique (ATSC-T) les syntonisateurs ATSC-C nous sont inutiles.
<br>[[File:tvheadend-Configuration-Tuner.png]]

#### Désactivation des syntonisateurs ATSC-C
Afin de réduire les ressources on peut alors les désactiver les syntonisateur ATSC-C en décochant "<tt>Enabled</tt>"
<br>[[File:tvheadend-Configuration-Tuner-ATSC-C-Disable.png|400px]]

<br>État final:
<br>[[File:tvheadend-Configuration-Tuner-Final-Status.png|400px]]

#### Configuration des syntonisateurs ATSC-T
Après beaucoup de tests il s'avère que trois (4x) options doivent être activées afin d'être en mesure de:
# voir Radio-Canada sans erreurs
# obtenir la détection de la valeur de la puissance du signal
# éviter les erreurs du à l'USB auto-suspend
Les paramètres essentiels sont:
* Power save (DÉSACTIVÉ - essentiel pour #3)
* Idle scan (DÉSACTIVÉ - essentiel pour #1 et #2)
* Force old status (essentiel pour #1 et #2)
* Removed Scrambled bits (essentiel pour #1 et #2)
Voir commentaires #56:
* https://discourse.osmc.tv/t/tvheadend-a-lot-of-continuity-errors/77815/61
[[File:tvheadend-Tuner-Parameters.png|400px]]

### HDhomeRun
Aucune configuration n'a été requise pour HDHomeRun CONNECT QUATRO et la détection du syntonisateur sur le réseau s'est faite sans intervention.  Le modèle exact utilisé est: HDHR5-4US 
<br>[[File:tvheadend-tvadaptors-hdhomerun.png]]

À noter que dans la section <tt>Configuration</tt> -> <tt>General</tt> -> <tt>Base</tt>:
<br>[[File:tvheadend-Configuration-General-Base-Menu.png]]

Il y a une section pour entrer l'adresse de notre HDhomerun qu'il ne m'a pas été nécessaire de modifier:
<br>[[File:tvheadend-config-general-hdhomerun.png]]

### Enregistrements
'''Note:''' Présume qu'un espace dédié à été préalablement mis en place à cet effet à une étape précédente.

Via l'interface de configuration web accéder à la section "<tt>Digital Video Recorder Profiles</tt>":
<br>[[File:TVheadend-DigitalVideoRecorderProfile.png|TVheadend-DigitalVideoRecorderProfile.png]]

<br>'''Synology:'''
<br>Créer un répertoire partagé nommé "TV" et donner les permissions à l'utilisateur système <tt>sc-tvheadend</tt>.  Le chemin effectif sera <tt>/volume1/TV</tt>:
<br>[[File:synology-tvheadend-enregistrements-DossierPartage.png|400px]]
&nbsp;
[[File:synology-tvheadend-enregistrements-DossierPartage-Permissions.png|400px]]
<br>Pour déplacer les enregistrements d'un répertoire à un autre, d'abord tester:
<pre>
# sed -n 's?/usr/local/tvheadend/var?/volume1/TV?gp' /usr/local/tvheadend/var/dvr/log/*
			"filename": "/volume1/TV/Bonsoir bonsoir/Bonsoir bonsoir!-6.ts",
			"filename": "/volume1/TV/Les 50 premiers rendez-vous.ts",
			"filename": "/volume1/TV/Rapport minoritaire.ts",
			"filename": "/volume1/TV/Bonsoir bonsoir/Bonsoir bonsoir!-5.ts",
			"filename": "/volume1/TV/Mission: Impossible Rogue Nation.ts",
			"filename": "/volume1/TV/Bonsoir bonsoir/Bonsoir bonsoir!-4.ts",
</pre>
Puis exécuter:
<pre>
# sed -i 's?/usr/local/tvheadend/var?/volume1/TV?gp' /usr/local/tvheadend/var/dvr/log/*
</pre>
<br>Dans TVHeadend ajuster les paramètres suivants:
* Storage Path: <tt>/volume1/TV</tt>
* Character set: UTF-8
* Inclure time in filename
* Include episode in filename
* Tag files with metadata
* EPG update window: 12h
* Skip commercials
[[File:tvheadend-synology-reccordings-01.png]]

#### Timeshift
<br>Avec tvheadend 4.3 Timeshift semble mieux fonctionner avec les paramètres suivants:
* Répertoire <tt>/volume1/TV</tt>
* Maximum RAM size (MB): 4000
* RAM only
* Fit to RAM (cut rewind)
[[File:tvheadend-synology-reccordings-timeshift-01.png]]

<br>'''Ubuntu:'''
<br>Ajuster les paramètres comme suit:
* Recording system path: <tt>/home/hts/recordings</tt>
* Filename character set: <tt>UTF-8</tt>
[[File:TVheadend-DigitalVideoRecorderProfile-RecordingFileOptions.png|TVheadend-DigitalVideoRecorderProfile-RecordingFileOptions.png]]

#### Fanart
Activer le téléchargement d'informations détaillées provenant de themoviedb.org (tmdb).

Se créer un compte à:
* https://www.themoviedb.org/account/signup
* https://www.thetvdb.com/

Dans les paramètres du compte créer une clé API pour développeur.
<br><b>themoviedb.org</b>
* Type: Clé de l'API (v3 auth)
* Clé: 58fc10c0ac4ab187cd374b8055995c2d
<b>thetvdb.com</b>
* Clé: 8US4QFN76CO7GN9E

Ajouter l'option "<tt>--tmdb-key 58fc10c0ac4ab187cd374b8055995c2d --tvdb-key 8US4QFN76CO7GN9E --tvdb-languages en,fr</tt>" puis enrgistrer les changements.

## Balayage des canaux disponibles
En théorie le balayage a été effectué avec succès lors de la configuration initiale.  Cependant durant ou après l'alignement d'antennes il peut s'avérer requis d'effectuer de nouveau un balayage manuel de canaux maintenant détectés.
; ATSC-C: Télévision par Câble, non-requis, ne devrait pas apparaître si laissé "vide" lors de la configuration initiale
; ATSC-T: Télévision par antenne dite "Terrestre" (antenne HDTV classique)

Le principe est de sélectionner diverses configurations de balayage des ondes afin de trouver tous les canaux disponibles.  Pour ce faire il suffit d'accéder à la section Configuration -> DVB Inputs -> Networks, sélectionner la source <tt>ATSC-T Network</tt> puis <tt>Edit</tt>.
<br>[[File:tvheadend-Configuration-DVBinput-Networks-ATSC-T.png]]

<br>Ensuite sélectionner une nouvelle source de balayage <tt>Canada: ca-QC-saint-jean-sur-richelieu</tt> (pré-requis: voir Balayage Configuration) puis appuyer sur "<tt>Save</tt>":
<br>[[File:tvheadend-Configuration-DVBinput-Networks-ATSC-T-PreDefinedMuxes.png]]

<br>À noter que lorsque l'on choisi la même configuration de "mutex" que précédent on doit plutôt forcer le balayage:
<br>[[File:tvheadend-Configuration-DVBinput-Networks-ATSC-T-PreDefinedMuxes-FORCE_SCAN.png]]

<br>De retour à la fenêtre principale on voit apparaître à la gauche le balayage en cours (scan):
<br>[[File:tvheadend-Configuration-DVBinput-Networks-ATSC-T-PreDefinedMuxes-SCAN.png]]

<br>Une fois terminé aller dans la section Configuration -> DVB Inputs -> Services et sélectionner "<tt>Map all services</tt>":
<br>[[File:tvheadend-Configuration-DVBinput-Networks-Services-MapAllServices.png]]

<br>Sélectionner les options suivantes et appuyer sur "<tt>Map services</tt>":
<br>[[File:tvheadend-Configuration-DVBinput-Networks-Services-MapAllServices-Settings.png]]

<br>Le "mappage" des canaux disponibles prendra effet:
<br>[[File:tvheadend-Status-ServiceMapper-MAPPING.png]]

# Kodi
* http://kodi.wiki/view/Tvheadend

Installer KODI:
<pre>
$ sudo apt-get update
$ sudo apt-get install kodi
</pre>

Installer le plugins PVR TVheadend (Ubuntu):
<pre>$ sudo apt-get install kodi-pvr-hts</pre>

## Guide: long délai à obtenir
Redémarrer <tt>tvheadend</tt>:
<pre>$ sudo systemctl restart tvheadend</pre>

## Icônes
Pour effacer les icônes (force un re-téléchargement au démarrage subséquent):
<pre>$ rm $HOME/.kodi/userdata/Thumbnails/*/*.png</pre>

Effacer le guide?!? (à confirmer)
<pre>$ rm $HOME/.kodi/userdata/Database/Textures13.db</pre>

## Erreur
<pre>
11:47:50.981 T:140497557378816   ERROR: AddOnLog: Tvheadend HTSP Client: pvr.hts - Command addDvrEntry failed: User does not have access
11:47:50.981 T:140497557378816   ERROR: PVR - AddTimer - addon 'Tvheadend:192.168.80.11:9982' returned an error: server error
11:47:50.981 T:140497557378816   ERROR: PVR - AddTimer - cannot add timer to client '2025648334': server error
</pre>

Pour corriger activer l'option de "<tt>Transfert asynchrone de l'ÉGP</tt>" dans les paramètres avancés du client TVheadend HTSP de Kodi.