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