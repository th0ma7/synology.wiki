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
