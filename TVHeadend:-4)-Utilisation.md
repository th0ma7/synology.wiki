# Utilisation
## Démarrage / Arrêt : Manuel
En ligne de commande via <tt>synoservice</tt>:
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

Il suffit de l'installer dans le répertoire `/opt/bin`:
```
$ sudo wget https://raw.githubusercontent.com/th0ma7/synology/master/TVH-backup.sh -P /opt/bin
```
Ensuite créer une tâche de sauvegarde automatique:
* Tâche: `zap2xml`
* Utilisateur: `root`
* Jours: Quotidienne
* Début: 00:00
* Fréquence: 12h
* Tâche: `bash /opt/bin/TVH-backup.sh`

<img src="https://github.com/th0ma7/synology/blob/master/images/synology-taskscheduler-tvh_backup-01.png" width="225">
<img src="https://github.com/th0ma7/synology/blob/master/images/synology-taskscheduler-tvh_backup-02.png" width="225">
<img src="https://github.com/th0ma7/synology/blob/master/images/synology-taskscheduler-tvh_backup-03.png" width="225">


### Récupération
Arrêter <tt>tvheadend</tt>:
<pre>
$ sudo synoservice --stop pkgctl-tvheadend
</pre>

Remettre en place la copie de sauvegarde:
<pre>
$ sudo tar -jxvf /volume1/backup/tvheadend/tvheadend-backup-20190804-2149.tar.bz2 -C /
</pre>

Télécharger la plus récente grille horaire via [zap2xml](https://github.com/th0ma7/synology/wiki/TVHeadend:-Guide-t%C3%A9l%C3%A9#zap2xmlpl):
<pre>$ sudo su -s /bin/bash sc-tvheadend -c '~/bin/zap2xml.sh'</pre>