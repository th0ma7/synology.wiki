Le projet consiste à être en mesure de se déconnecter des fournisseurs de câblodistribution classique.  Les requis sont:
* Capacité de visionner plusieurs postes télé via antenne HD
* Capacité d'enregistrer en un seul dépôt commun et de visionner via plusieurs sources en simultané
Pour ce faire la documentation qui suit vise à utiliser:
* un NAS Synology à titre de serveur de streaming et d'enregistrement télé
* périphérique(s) de capture (DVB) et/ou via IPTV
* périphériques portables pour visionner la télé et programmer les enregistrements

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

## Entware
Le paquet Entware permet d'installer un système de paqets parallèle utilisant la ligne de commande via l'outil opkg.  Avec ce système il nous sera ensuite possible d'installer d'autres paquets autrement non-disponibles.

Installer le paquet Entware:
<br>[[File:synology-entware-01.png|400px]]
<br>[[File:synology-entware-05.png|250px]]
[[File:synology-entware-04.png|250px]]
[[File:synology-entware-03.png|250px]]
[[File:synology-entware-02.png|250px]]

## Make
Mettre à jour la liste des paquets:
<pre>
$ sudo -i
# /opt/bin/opkg update
Downloading http://bin.entware.net/x64-k3.2/Packages.gz
Updated list of available packages in /opt/var/opkg-lists/entware
</pre>

Installer <tt>make</tt>:
<pre>
# /opt/bin/opkg install make
Installing make (4.2.1-2) to root...
Downloading http://bin.entware.net/x64-k3.2/make_4.2.1-2_x64-3.2.ipk
Configuring make.
# logout
</pre>

Valider l'état:
<pre>
$ export PATH=$PATH:/opt/bin
$ make --version
GNU Make 4.2.1
Built for x86_64-openwrt-linux-gnu
Copyright (C) 1988-2016 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
</pre>

## Perl
Installer le paquet Perl:
<br>[[File:synology-perl-01.png|400px]]

OPTIONNEL: Effectuer la configuration de base des modules CPAN essentiels:
<pre>
$ export PATH=$PATH:/opt/bin
$ cpan
Would you like to configure as much as possible automatically? [yes]
What approach do you want?  (Choose 'local::lib', 'sudo' or 'manual')
 [local::lib]

Autoconfiguration complete.

Attempting to bootstrap local::lib...

local::lib is installed. You must now add the following environment variables
to your shell configuration files (or registry, if you are on Windows) and
then restart your command line shell and CPAN before installing modules:

PATH="/var/services/homes/admin/perl5/bin${PATH:+:${PATH}}"; export PATH;
PERL5LIB="/var/services/homes/admin/perl5/lib/perl5${PERL5LIB:+:${PERL5LIB}}"; export PERL5LIB;
PERL_LOCAL_LIB_ROOT="/var/services/homes/admin/perl5${PERL_LOCAL_LIB_ROOT:+:${PERL_LOCAL_LIB_ROOT}}"; export PERL_LOCAL_LIB_ROOT;
PERL_MB_OPT="--install_base \"/var/services/homes/admin/perl5\""; export PERL_MB_OPT;
PERL_MM_OPT="INSTALL_BASE=/var/services/homes/admin/perl5"; export PERL_MM_OPT;

commit: wrote '/var/services/homes/admin/.cpan/CPAN/MyConfig.pm'

You can re-run configuration any time with 'o conf init' in the CPAN shell
</pre>

Installer le module <tt>install Test::Pod</tt>:
<pre>
cpan[*]> install Test::Pod
  ETHER/Test-Pod-1.52.tar.gz
  /opt/bin/make install  -- OK
</pre>

Installer le module <tt>JSOM</tt>:
<pre>
cpan[*]> install JSON
  ISHIGAKI/JSON-4.02.tar.gz
  /opt/bin/make install  -- OK
</pre>

Installer le module <tt>LWP::Protocol::https</tt>:
<pre>
cpan[*]> install LWP::Protocol::https
  OALDERS/LWP-Protocol-https-6.07.tar.gz
  /opt/bin/make install  -- OK
cpan[*]> quit
</pre>

# Antenne
Positionnement:
* http://www.tvfool.com/?option=com_wrapper&Itemid=29&q=id%3d60ed26b31f5438

## Balayage des fréquences (<tt>w_scan</tt> et <tt>dvbv5-scan</tt>)
Installer <tt>w_scan</tt>:
<pre>$ sudo apt install w-scan</pre>

NOTE: Il ne faut pas que tvheadend fonctionne!  Au besoin l'arrêter:
<pre>$ sudo systemctl stop tvheadend</pre>

S'assurer que notre utilisateur fait partie du groupe video:
<pre>
$ id | grep -o 'video'
video
</pre>

Effectuer le balayage général des fréquences disponibles et obtention de la liste des chaînes dans un fichier <tt>channel.conf</tt> (l'option <tt>-ft</tt> donne le même résultat):
<pre>$ sudo w_scan -fa -A1 -c CA -C UTF-8 -x > channel.conf</pre>
Avec toutes les options avancées:
<pre>sudo w_scan -fa -A1 -c US -C UTF-8 -R0 -t3 -F -O1 -x > channel.conf</pre>
Sortie:
<pre>
503000: 8VSB(time: 01:04.116)         signal ok:	8VSB     f=503000 kHz (0:0:0)
509000: 8VSB(time: 01:04.836) 
515000: 8VSB(time: 01:07.984)         signal ok:	8VSB     f=515000 kHz (0:0:0)
521000: 8VSB(time: 01:08.704)         signal ok:	8VSB     f=521000 kHz (0:0:0)
527000: 8VSB(time: 01:09.428) 
533000: 8VSB(time: 01:12.576) 
539000: 8VSB(time: 01:17.704) 
545000: 8VSB(time: 01:21.092)         signal ok:	8VSB     f=545000 kHz (0:0:0)
...
tune to: 8VSB     f=503000 kHz (0:0:0) (time: 03:47.686) 
        8VSB     f=503000 kHz (0:0:0) : updating transport_stream_id: -> (0:0:17509)
service is running. Channel number: 2:1. Name: 'MONTREAL CBFT-DT'
tune to: 8VSB     f=515000 kHz (0:0:0) (time: 03:48.714) 
        8VSB     f=515000 kHz (0:0:0) : updating transport_stream_id: -> (0:0:17511)
service is running. Channel number: 6:1. Name: 'MONTREAL CBMT-DT'
tune to: 8VSB     f=545000 kHz (0:0:0) (time: 03:49.802) 
service is running. Channel number: 17:1. Name: 'CIVM-HD'
        8VSB     f=545000 kHz (0:0:0) : updating transport_stream_id: -> (0:0:17517)
(time: 03:50.886) dumping lists (3 services)
..
MONTREAL CBFT-DT:503000000:VSB_8:49:52:3
MONTREAL CBMT-DT:515000000:VSB_8:49:52:3
CIVM-HD:545000000:VSB_8:49:52:3
Done, scan time: 03:50.890
</pre>

Fichier résultant après quelques positionnement d'antenne:
<pre>
A 195000000     8VSB
A 473000000     8VSB
A 479000000     8VSB
A 503000000     8VSB
A 515000000     8VSB
A 521000000     8VSB
A 545000000     8VSB
A 581000000     8VSB
A 599000000     8VSB
A 683000000     8VSB
</pre>

Effectuer un balayage exhaustif de chacun des fréquences détectées par <tt>w_scan</tt> et produire un fichier de configuration résultat au format DVBV5 nommé <tt>dvb_channel.conf</tt>:
<pre>
$ dvbv5-scan -I channel channel.conf
$ ls -la dvb_channel.conf
</pre>

## Tester la force du signal (`dvbv5-zap` et `femon`)
* https://www.linuxtv.org/wiki/index.php/Testing_reception_quality
Installer <tt>femon</tt>:
<pre>$ sudo apt install dvb-apps</pre>

Démarrer la lecture du flux <tt>dvbv5-zap</tt> pour un poste en particulier:
<pre>
$ dvbv5-zap -c dvb_channel.conf '2.1' -m
using demux 'dvb0.demux0'
reading channels from file 'dvb_channel.conf'
tuning to 503000000 Hz
...

$ dvbv5-zap -c dvb_channel.conf 'CBFT-DT' -m
</pre>
On peut préciser l'adaptateur à utiliser avec l'option "<tt>-a #</tt>":
<pre>
$ dvbv5-zap -a 1 -c dvb_channel.conf '2.1' -m
using demux 'dvb1.demux0'
reading channels from file 'dvb_channel.conf'
tuning to 503000000 Hz
Lock   (0x1f) Signal= -58,00dBm C/N= 28,49dB
</pre>

Sortie:
<pre>
 PID          FREQ         SPEED       TOTAL
0000     13,33 p/s     19,6 Kbps      185 KB
0001      2,10 p/s      3,1 Kbps       29 KB
0030      2,67 p/s      3,9 Kbps       37 KB
0031  11641,17 p/s  17098,0 Kbps   162467 KB
0034    265,60 p/s    390,1 Kbps     3706 KB
0035    132,80 p/s    195,0 Kbps     1853 KB
1019      4,21 p/s      6,2 Kbps       58 KB
1099      2,10 p/s      3,1 Kbps       29 KB
1ffb     62,33 p/s     91,5 Kbps      869 KB
TOT   12133,71 p/s  17821,4 Kbps   169341 KB

Lock   (0x1f) Signal= -48,00dBm C/N= 27,63dB
</pre>

Une fois actif utiliser l'outil <tt>femon</tt> afin d'obtenir la force du signal:
<pre>
$ femon -H
FE: LG Electronics LGDT3306A VSB/QAM Frontend (ATSC)
status SCVYL | signal  82% | snr   0% | ber -1 | unc 0 | FE_HAS_LOCK
...
</pre>

On peut préciser l'adaptateur à utiliser avec l'option "<tt>-a #</tt>":
<pre>
$ femon -a 1 -H
FE: LG Electronics LGDT3306A VSB/QAM Frontend (ATSC)
status SCVYL | signal  82% | snr   0% | ber -1 | unc 0 | FE_HAS_LOCK
...
</pre>

### Postes Détectés
Liste des canaux:
* https://www.illicotech.com/NumOTA.html
{| class="wikitable sortable"
|-
! # !! ID<br>(<tt>dvbv5-scan</tt>) !! ID<br>(<tt>tvheadend</tt>) !! Nom !! Fréquence<br>(<tt>dvbv5-scan</tt>) !! Omni<br>(hauppauge)!! Omni<br>(hdhomerun) !! Uni<br>(hauppauge) !! Uni<br>(hdhomerun)
|-
| 2.1 || CBFT-DT || MONTREAL CBFT-DT || ICI Radio-Canada || 503000000 || <font color=green>100%</font> || Strength: <font color=darkgreen>87-89%</font><br>Quality (SNR): <font color=darkgreen>100%</font> || <font color=green>100%</font> || Strength: <font color=darkgreen>90-91%</font><br>Quality (SNR): <font color=darkgreen>100%</font>
|-
| 3.1 || WCAX-HD || WCAX || CBS || 521000000 || <font color=green>91-92%</font> || Strength: <font color=darkorange>62-63%</font><br>Quality (SNR): <font color=green>74-86%</font> || <font color=green>82-83%</font> || Strength: <font color=red>46-47%</font><br>Quality (SNR): <font color=darkorange>60-64%</font>
|-
| 3.2 || Movies || Movies || Movies || 521000000 || <font color=green>91-94%</font> || Strength: <font color=darkorange>64-69%</font><br>Quality (SNR): <font color=green>77-79%</font> || <font color=green>82-83%</font> || Strength: <font color=red>45-46%</font><br>Quality (SNR): <font color=darkorange>56-58%</font>
|-
| 3.3 || Ion || Ion || Ion || 521000000 || <font color=green>90-94%</font> || Strength: <font color=darkorange>66-69%</font><br>Quality (SNR): <font color=green>74-83%</font> || <font color=green>82-83%</font> || Strength: <font color=red>47-49%</font><br>Quality (SNR): <font color=darkorange>61-65%</font>
|-
| 3.4 || StartTV || StartTV || StartTV || 521000000 || <font color=green>89-93%</font> || Strength: <font color=darkorange>64-66%</font><br>Quality (SNR): <font color=green>78-84%</font> || <font color=green>83-84%</font> || Strength: <font color=red>47-49%</font><br>Quality (SNR): <font color=darkorange>58-67%</font>
|-
| 5.1 || WPTZ-HD || WPTZ || NBC || 473000000 || <font color=green>91-92%</font> || Strength: <font color=darkorange>61-62%</font><br>Quality (SNR): <font color=green>78-82%</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 5.3 || Me TV || Me TV || Me TV || 473000000 || <font color=green>92-93%</font> || Strength: <font color=darkorange>61-62%</font><br>Quality (SNR): <font color=green>78-82%</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 6.1 || CBMT-DT || MONTREAL CBMT-DT || CBC || 515000000 || <font color=green>100%</font> || Strength: <font color=darkgreen>87-88%</font><br>Quality (SNR): <font color=darkgreen>100%</font> || <font color=green>100%</font> || Strength: <font color=darkgreen>89%</font><br>Quality (SNR): <font color=darkgreen>100%</font>
|-
| 10.1 || CFTM-HD || CFTM || TVA || 195000000 || <font color=green>86%</font> || Strength: <font color=darkorange>69%</font><br>Quality (SNR): <font color=darkorange>66-68%</font> || <font color=green>100%</font> || Strength: <font color=green>77%</font><br>Quality (SNR): <font color=darkgreen>100%</font>
|-
| 12.1 || CFCF || CFCF || --- || --- || --- || --- || --- || ---
|-
| 15.1 || CKMI || CKMI || Global || 479000000 || <font color=red>FAIL</font> || Strength: <font color=darkorange>63%</font><br>Quality (SNR): <font color=green>81%</font> || <font color=green>-</font> || Strength: <font color=red>48-49%</font><br>Quality (SNR): <font color=green>77%</font>
|-
| 17.1 || CIVM-HD || CIVM || Télé-Québec || 545000000 || <font color=green>95-96%</font> || Strength: <font color=darkorange>67%</font><br>Quality (SNR): <font color=green>85%</font> || <font color=green>94-95%</font> || Strength: <font color=darkorange>56-57%</font><br>Quality (SNR): <font color=darkgreen>93-94%</font>
|-
| 31.1 || WNNE-HD || WNNE-HD || CW || 473000000 || <font color=green>91-92%</font> || Strength: <font color=darkorange>69%</font><br>Quality (SNR): <font color=green>79%</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 33.1 || VPBS || VPBS-1 || PBS || 581000000 || <font color=green>94-95%</font> || Strength: <font color=darkorange>61-62%</font><br>Quality (SNR): <font color=green>85-86%</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 33.2 || VPBS+ || VPBS-2 || PBS+ || 581000000 || <font color=green>93-94%</font> || Strength: <font color=darkorange>62-63%</font><br>Quality (SNR): <font color=green>83-92%</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 33.3 || CREATE || VPBS-3 || Create || 581000000 || <font color=green>92-93%</font> || Strength: <font color=darkorange>62-63%</font><br>Quality (SNR): <font color=green>82-86%</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 33.4 || VTKIDS || VPBS-4 || PBS Kids || 581000000 || <font color=green>94%</font> || Strength: <font color=darkorange>64-65%</font><br>Quality (SNR): <font color=green>84-86%</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 35.1 || CFJP-DT || V-Télé || V-Télé || 599000000 || <font color=green>96-97%</font> || Strength: <font color=green>70-71%</font><br>Quality (SNR): <font color=green>84-85%</font> || <font color=green>89-90%</font> || Strength: <font color=darkorange>51-52%</font><br>Quality (SNR): <font color=green>79-84%</font>
|-
| 44.1 || WFFF-DT || WFFF-DT || Fox || 647000000 || <font color=red>FAIL</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 44.2 || Escape || Escape || Escape || 647000000 || <font color=red>FAIL</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 44.3 || Bounce || Bounce || Bounce || 647000000 || <font color=red>FAIL</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font> || <font color=red>FAIL</font>
|-
| 62.1 || CJNTDT || CJNT || CityTV || 683000000 || <font color=green>91-92%</font> || Strength: <font color=darkorange>57-58%</font><br>Quality (SNR): <font color=green>79-80%</font> || <font color=green>87%</font> || <font color=red>FAIL</font>
|}

### Configuration
La configuration qui suit peut être copiée pour utilisation de balayage par TVheadend.  Le nom du fichier destination (`$DEST`) peut être ajusté en fonction de votre localisation.  À noter qu'il est essentiel d'effectuer un déconnexion/reconnexion de l'interface d'administration afin que les modifications prennent effet!

* https://github.com/SynoCommunity/spksrc/issues/3705
```
$ export DEST="ca-QC-saint-jean-sur-richelieu"
$ sudo cp -p dvb_channel.conf /volume1/@appstore/tvheadend/share/tvheadend/data/dvb-scan/atsc/$DEST
OU (même endroit!)
$ sudo cp -p dvb_channel.conf /usr/local/tvheadend/share/tvheadend/data/dvb-scan/atsc/$DEST
$ sudo chmod 0644 /volume1/@appstore/tvheadend/share/tvheadend/data/dvb-scan/atsc/$DEST
$ sudo chown sc-tvheadend:tvheadend /volume1/@appstore/tvheadend/share/tvheadend/data/dvb-scan/atsc/$DEST
```

Configuration finale (le balayage varie d'une fois à l'autre en fonction de l'orientation de l'antenne), fichier <tt>dvb_channel.conf</tt> résultant:
<pre>
[CBFT-DT]
	VCHANNEL = 2.1
	SERVICE_ID = 3
	VIDEO_PID = 49
	AUDIO_PID = 52 53
	FREQUENCY = 503000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[WCAX-HD]
	VCHANNEL = 3.1
	SERVICE_ID = 1
	VIDEO_PID = 49
	AUDIO_PID = 52 53
	FREQUENCY = 521000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[Movies]
	VCHANNEL = 3.2
	SERVICE_ID = 2
	VIDEO_PID = 65
	AUDIO_PID = 68
	FREQUENCY = 521000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[Ion]
	VCHANNEL = 3.3
	SERVICE_ID = 3
	VIDEO_PID = 49
	AUDIO_PID = 52 53
	FREQUENCY = 521000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[WPTZ-HD]
        VCHANNEL = 5.1
        SERVICE_ID = 3
        VIDEO_PID = 49
        AUDIO_PID = 52 53
        FREQUENCY = 473000000
        MODULATION = VSB/8
        DELIVERY_SYSTEM = ATSC

[Me TV]
        VCHANNEL = 5.3
        SERVICE_ID = 7
        VIDEO_PID = 65
        AUDIO_PID = 68 69
        FREQUENCY = 473000000
        MODULATION = VSB/8
        DELIVERY_SYSTEM = ATSC

[CBMT-DT]
	VCHANNEL = 6.1
	SERVICE_ID = 3
	VIDEO_PID = 49
	AUDIO_PID = 52 53
	FREQUENCY = 515000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[CFTM-HD]
	VCHANNEL = 10.1
	SERVICE_ID = 1
	VIDEO_PID = 49
	AUDIO_PID = 52 53
	PID_f1 = 261
	FREQUENCY = 195000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[CKMI]
        VCHANNEL = 15.1
        SERVICE_ID = 1
        VIDEO_PID = 49
        AUDIO_PID = 52 53
        FREQUENCY = 479000000
        MODULATION = VSB/8
        DELIVERY_SYSTEM = ATSC

[CIVM-HD]
	VCHANNEL = 17.1
	SERVICE_ID = 3
	VIDEO_PID = 49
	AUDIO_PID = 52 53
	FREQUENCY = 545000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[WNNE-HD]
        VCHANNEL = 31.1
        SERVICE_ID = 6
        VIDEO_PID = 97
        AUDIO_PID = 100 101
        FREQUENCY = 473000000
        MODULATION = VSB/8
        DELIVERY_SYSTEM = ATSC

[VPBS]
	VCHANNEL = 33.1
	SERVICE_ID = 3
	VIDEO_PID = 49
	AUDIO_PID = 52 53
	FREQUENCY = 581000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[VPBS+]
	VCHANNEL = 33.2
	SERVICE_ID = 4
	VIDEO_PID = 65
	AUDIO_PID = 68 69
	FREQUENCY = 581000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[CREATE]
	VCHANNEL = 33.3
	SERVICE_ID = 5
	VIDEO_PID = 81
	AUDIO_PID = 84 85
	FREQUENCY = 581000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[VTKIDS]
	VCHANNEL = 33.4
	SERVICE_ID = 6
	VIDEO_PID = 97
	AUDIO_PID = 100 101
	FREQUENCY = 581000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[CFJP-DT]
        VCHANNEL = 35.1
        SERVICE_ID = 1
        VIDEO_PID = 49
        AUDIO_PID = 51
        PID_06 = 59
        FREQUENCY = 599000000
        MODULATION = VSB/8
        DELIVERY_SYSTEM = ATSC

[WFFF-DT]
	VCHANNEL = 44.1
	SERVICE_ID = 3
	VIDEO_PID = 49
	AUDIO_PID = 52 53
	FREQUENCY = 647000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[Escape]
	VCHANNEL = 44.2
	SERVICE_ID = 4
	VIDEO_PID = 65
	AUDIO_PID = 68
	FREQUENCY = 647000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[Bounce]
	VCHANNEL = 44.3
	SERVICE_ID = 5
	VIDEO_PID = 81
	AUDIO_PID = 84
	FREQUENCY = 647000000
	MODULATION = VSB/8
	DELIVERY_SYSTEM = ATSC

[CJNT]
        VCHANNEL = 62.1
        SERVICE_ID = 1
        VIDEO_PID = 93
        AUDIO_PID = 96 97
        FREQUENCY = 683000000
        MODULATION = VSB/8
        DELIVERY_SYSTEM = ATSC
</pre>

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

# Guide télé et icônes

Voir HOWTO complet à:
* https://github.com/rocky4546/script.xmltv.tvheadend/wiki/Guide:-How-to-Setup-XMLTV-for-TVHeadEnd
* https://tvheadend.org/boards/4/topics/10322

## tvlistings.zap2it.com
Se créer un compte à:
* https://tvlistings.zap2it.com/?aid=gapzap

Se créer une liste de favoris correspondant à nos chaînes télé captées via notre antenne (ceci permet de réduire le téléchargement et réduit l'impact au site web):
<br>[[File:tvlisting.zap2it-favoris.png|800px]]

## zap2xml: Synology
### Installation des dépendances
Redémarrer <tt>tvheadend</tt>:
<pre>
$ sudo synoservice --start pkgctl-tvheadend
</pre>
Réexécuter la configuration CPAN pour l'utilisateur <tt>sc-tvheadend</tt>:
<pre>
$ sudo su -s /bin/bash sc-tvheadend -c 'PATH=$PATH:/opt/bin cpan'

Would you like to configure as much as possible automatically? [yes]

What approach do you want?  (Choose 'local::lib', 'sudo' or 'manual')
 [local::lib]

local::lib is installed. You must now add the following environment variables
to your shell configuration files (or registry, if you are on Windows) and
then restart your command line shell and CPAN before installing modules:

PATH="/var/packages/tvheadend/target/perl5/bin${PATH:+:${PATH}}"; export PATH;
PERL5LIB="/var/packages/tvheadend/target/perl5/lib/perl5${PERL5LIB:+:${PERL5LIB}}"; export PERL5LIB;
PERL_LOCAL_LIB_ROOT="/var/packages/tvheadend/target/perl5${PERL_LOCAL_LIB_ROOT:+:${PERL_LOCAL_LIB_ROOT}}"; export PERL_LOCAL_LIB_ROOT;
PERL_MB_OPT="--install_base \"/var/packages/tvheadend/target/perl5\""; export PERL_MB_OPT;
PERL_MM_OPT="INSTALL_BASE=/var/packages/tvheadend/target/perl5"; export PERL_MM_OPT;

cpan[1]> install Test::Pod
cpan[2]> install JSON
cpan[3]> install LWP::Protocol::https
cpan[4]> quit
</pre>
Télécharger le script perl <tt>zap2xml.pl</tt> et le déposer dans le compte <tt>sc-tvheadend</tt> à partir du site:
* http://zap2xml.awardspace.info/
* zap2xml@gmail.com
'''NOTE:''' L'adresse exacte de téléchargement varie en fonction des révisions
<pre>
$ sudo curl -o ~sc-tvheadend/bin/zap2xml.pl http://phatic.ml/?h=1gvu9iy
$ sudo chmod 0755 ~sc-tvheadend/bin/zap2xml.pl
$ sudo chown sc-tvheadend:tvheadend ~sc-tvheadend/bin/zap2xml.pl
</pre>

Créer le répertoire ~sc-tvheadend/.xmltv:
<pre>
$ sudo mkdir --mode=0755 ~sc-tvheadend/.xmltv ~sc-tvheadend/cache
$ sudo chown sc-tvheadend:tvheadend ~sc-tvheadend/.xmltv ~sc-tvheadend/cache
</pre>

Créer un script d'exécution <tt>~sc-tvheadend/bin/zap2xml.sh</tt> afin d'acquérir l'environnement Perl et de télécharger 15 jours de guide télé:
* On télécharge 15 jours dans le but que Kodi soit toujour en mesure d'avoir accès à 14 jours pleins d'information dans le guide horaire
<pre>
#!/bin/sh

PATH="/var/packages/tvheadend/target/perl5/bin${PATH:+:${PATH}}"; export PATH;
PERL5LIB="/var/packages/tvheadend/target/perl5/lib/perl5${PERL5LIB:+:${PERL5LIB}}"; export PERL5LIB;
PERL_LOCAL_LIB_ROOT="/var/packages/tvheadend/target/perl5${PERL_LOCAL_LIB_ROOT:+:${PERL_LOCAL_LIB_ROOT}}"; export PERL_LOCAL_LIB_ROOT;
PERL_MB_OPT="--install_base \"/var/packages/tvheadend/target/perl5\""; export PERL_MB_OPT;
PERL_MM_OPT="INSTALL_BASE=/var/packages/tvheadend/target/perl5"; export PERL_MM_OPT;

~/bin/zap2xml.pl -U -u th0ma7@gmail.com -p 9O08CwFAfgnUAu2O -d 15 -c ~/cache -o ~/.xmltv/tv_grab_file.xmltv -l fr -I -i ~/.xmltv 
</pre>

Ajuster les permissions du script d'exécution:
<pre>
$ sudo chown sc-tvheadend:tvheadend ~sc-tvheadend/bin/zap2xml.sh
$ sudo chmod 0755 ~sc-tvheadend/bin/zap2xml.sh
</pre>

En tant qu'utilisateur <tt>sc-tvheadend</tt> faire un premier test manuel:
<pre>$ sudo su -s /bin/bash sc-tvheadend -c '~/bin/zap2xml.sh'</pre>

Créer une tâche quotidienne dans la DSM qui s'exécutera tout juste avant la tâche de mise à jour d'EPG spécifique à <tt>tvheadend</tt> (00:05 et 12:05):
* Tâche: <tt>zap2xml</tt>
* Utilisateur: <tt>root</tt>
* Jours: Quotidienne
* Début: 00:00
* Fréquence: 12h
[[File:synology-DSM-zap2xml-01.png|400px]]
&nbsp;[[File:synology-DSM-zap2xml-02.png|400px]]
&nbsp;[[File:synology-DSM-zap2xml-03.png|400px]]

## TVHeadend</tt> - EPG Grabber

Documentation générale:
* https://docs.tvheadend.org/webui/config_epggrab/
<br>Dans la section <tt>Configuration</tt> -> <tt>General</tt> -> <tt>Base</tt>:
<br>[[File:tvheadend-Configuration-General-Base-Menu.png]]

Ajuster le chemin vers les icônes pour <tt>file://usr/local/tvheadend/.xmltv/</tt>:
<br>[[File:tvheadend-synology-icones-config-general.png]]

Ajouter un nouveau "<tt>EPG Grabber Module</tt>" en téléchargeant <tt>tv-grab-file</tt> et le rendre exécutable puis recharger TVHeadend:
<pre>
$ sudo wget https://raw.githubusercontent.com/Rigolo/tv-grab-file/master/tv_grab_file -P /var/packages/tvheadend/target/bin
$ sudo chown sc-tvheadend:tvheadend /var/packages/tvheadend/target/bin/tv_grab_file
$ sudo chmod 755 /var/packages/tvheadend/target/bin/tv_grab_file
$ sudo ln -s /var/packages/tvheadend/target/bin/tv_grab_file /usr/local/bin/tv_grab_file
$ sudo synoservice --restart pkgctl-tvheadend
</pre>

<br>Aller dans l'interface de configuration de <tt>TVheadend</tt> dans la section "<tt>Collecteur d'EPG</tt>":
[[File:tvheadend-CollecteurEPG-Menu.png]]

Cocher les options suivantes:
* Update channel icon (Mise à jour de l'icônes des chaines)
* Save EPG to disk after xmltv import
[[File:tvheadend-CollecteurEPG-Config.png]]

Aller dans l'interface de configuration de <tt>TVheadend</tt> dans la section "<tt>EPG Grabber Module</tt>":
<br>[[File:TVheadend-EPGgrabberModule.png|TVheadend-EPGgrabberModule.png]]

Trouver le module nommé "<tt>tv_grab_file is a simple grabber that just read the ~/.xmltv/tv_grab_file.xmltv file</tt>":
<br>[[File:tv_grab_file-module.png|tv_grab_file-module.png]]

Cocher/activer les options suivantes:
* Enabled: coché
* Priority: 1
* Channel numbers (heuristic): Only digits
[[File:Tv_grab_file-Enabled.png|Tv_grab_file-Enabled.png]]

Forcer l'exécution des "<tt>EPG Grabber Module</tt>":
<br>[[File:Re-runInternalEPGgrabbers.png|Re-runInternalEPGgrabbers.png]]

Accéder à la section <tt>Chaines</tt> et configurer chaque poste afin d'associer une "Source de l'EPG" correspondante
* '''Synology: ''' Associer manuellement les chaînes en complétant le chemin avec le nom de l'icône correspondant au numéro de chaine <tt>.png</tt>
[[File:tvheadend-synology-chaines-icones.png]]
* '''Ubuntu:''' Les icônes devraient se mettre a jour automatiquement suivant un redémarrage manuel de <tt>tvheadend</tt>
<pre>$ sudo systemctl restart tvheadend</pre>
[[File:TVheadend-Channels-Setup.png|TVheadend-Channels-Setup.png]]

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