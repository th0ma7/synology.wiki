# Projet
Le projet consiste à être en mesure de se déconnecter entièrement des fournisseurs de câblodistribution classique.  

Les requis sont:
* Capter les postes télé HD numériques via antennes (OTA)
* Enregistrer et programmer des enregistrements avec un dépôt partagé unique
* Mettre en veille la lecture en temps réel d'un poste télé en cours (i.e. pause/play)
* Visionner la télé à partir de divers clients simultanément
* Visionner les enregistrements à partir d'une source unique via divers clients simultanément
* Accès à un guide télé sur plusieurs jours

# Stratégie
Pour ce faire la documentation qui suit vise à utiliser:
* un NAS à titre de serveur de streaming et d'enregistrement télé
* syntoniseur(s) DVB avec antenne(s) télé HD numérique(s)
* solution multi-plateforme permettant de visionner la télé et programmer les enregistrements

# Solution
La solution qui suit représente l'ensemble du matériel utilisé afin de remplacer en totalité mon câblodistributeur.  Les liens vers les détails pour achats ne sont qu'à titre de référence puisque dans bien des prix sont plus avantageux chez d'autres détaillants.

## Antennes
Étant donné le positionnement de ma demeure j'ai besoin d'utiliser un antenne unidirectionnelle pointée dans une direction précise afin d'être en mesure de capter certaines chaînes en particulier (i.e. Télé-Québec et TVA à partir de la rive-sud de Montréal).  En contre-partie une antenne omnidirectionnelle me permet de capter les autres chaînes disponibles aux alentours.  Il m'aurait même été possible d'ajouter une seconde antenne unidirectionnelle pointée vers les USA afin de capter d'autres chaînes plus éloignées (i.e. FOX).

Mes antennes sont installées directement dans mon grenier.  Mes tests effectués confirme qu'il est primordial d'utiliser du câblage coaxial quadruple protections avec des embouts de bonne qualité sans quoi s'en suit une perte de signal importante (ce qui peut faire toute la différence en fonction de la météo).

* [Antenne omnidirectionnelle](https://www.amazon.ca/-/fr/gp/product/B01MTVVTSY/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1) avec [kit de montage](https://www.amazon.ca/-/fr/gp/product/B003D1QPHK/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1)

<img src="https://github.com/th0ma7/synology/blob/master/images/antenne-omnidirectionnelle.jpg" width="250">

* [Antenne unidirectionnelle](https://www.amazon.ca/-/fr/gp/product/B01KUXVKK0/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)

<img src="https://github.com/th0ma7/synology/blob/master/images/antenne-unidirectionnelle.jpg" width="250">

* [Câblage quadruple protections type RG 6/U 18 AWG](https://www.amazon.ca/-/fr/gp/product/B0069F4H3G/ref=ppx_yo_dt_b_asin_title_o09_s00?ie=UTF8&psc=1)
* [Outils de fixation](https://www.amazon.ca/-/fr/gp/product/B00ABTG2HA/ref=ppx_yo_dt_b_asin_title_o09_s00?ie=UTF8&psc=1) pour câblage coaxial

## Syntoniseur
Qui dit 2x antennes = coupleur de signal: **FAUX**

J'ai effectué plusieurs tests afin de jumeler le signal de mes 2x antennes avec plusieurs coupleurs disponibles.  À tout coup la chaîne TVA à 195MHz s'est retrouvée filtrée rendant caduque la vocation même de la seconde antenne.
Utiliser qu'un seul syntoniseur s'est donc avéré impossible.  L'achat d'un second syntoniseur m'a permis de régler l'enjeu tout en profitant de la pleine puissance du signal à chaque antenne.

Lors de ma première tentative j'ai opté pour un [Hauppauge WinTV Dual-Tuner HD](https://www.amazon.ca/-/fr/HAUPPAUGE-WinTV-DualHD-Double-Tuner-Windows/dp/B0787JFGWM).  J'ai eu beaucoup de difficulté à faire fonctionner le tout sur mon NAS Synology puisque les pilotes ne sont pas disponibles dans la DSM 6.x pour ce modèle de syntoniseur.  Des modules pré-compilés sont disponibles [ici](https://github.com/th0ma7/synology/tree/master/hauppauge).

Mon choix s'est ensuite tourné vers SiliconDust HDHomeRun Connect Duo/Quatro.  Cette fois ce fût un succès immédiat:  TVHEadend reconnaît automatiquement les syntoniseurs!  En plus d'être reconnus nativement par certains périphériques intelligents, il nous est aussi possible d'y accéder avec un simple navigateur.  De très loin la solution que je recommande.

Pour ma solution désirée il m'est essentiel d'avoir la capacité d'enregistrer et écouter plusieurs postes simultanément.  L'utilisation d'un modèle Duo ou mieux, Quatro permet alors de faire jusqu'à 4x opérations lecture/enregistrement en simultané.

<img src="https://github.com/th0ma7/synology/blob/master/images/hdhomerun.jpeg" width="250">

* 1x Syntoniseur [SiliconDust Hdhr5–4US HDHomeRun Connect Quatro](https://www.amazon.ca/-/fr/SiliconDust-Hdhr5-4US-HDHomeRun-coupante-t%C3%A9l%C3%A9vision/dp/B078LH47CD)
* 1x Syntoniseur [SiliconDust Hdhr5–2US HDHomeRun Connect Duo](https://www.amazon.ca/SiliconDust-HDHomeRun-Connect-2-tuner-Hdhr5-2US/dp/B076FNSM6B)

## Serveur
Il y a un peu plus d'un an j'ai fait le choix de ne pas renouveler mon PC et d'opter plutôt vers un NAS polyvalent permettant notamment de faire de la virtualisation.  Mon choix s'est arrêté sur le modèle DS918+, un bête permettant d'augmenter la mémoire jusqu'à 16GB et d'y greffer 2x NVMe afin de profiter pleinement d'optimisations I/O en lecture/écriture.  Pour une utilisation NAS plus commune je recommande les modèles DS218, DS218+, DS418, DS418play ou DS718+ avec un minimum de 2GB.  Optionnellement je recommande 4GB pour activer la fonctionnalité `Timeshift` de TVHeadend.

Au niveau des disques durs c'est vraiment juste une question de quantité d'espace requis et de fenêtre d'opportunité.  L'écart de prix entre une taille et une autre est parfois dérisoire.  L'utilisation de 4x disques plutôt que deux permet un débit théorique plus élevé au détriment d'un calcul de parité (> % utilisation CPU).  Le choix de disques type "`NAS`" est un choix judicieux compte-tenu de l'utilisation ciblé (ex: Western Digital WD Red).

<img src="https://github.com/th0ma7/synology/blob/master/images/ds918.jpg" width="250">

* 1x NAS [Synology DS918+](https://www.amazon.ca/Synology-NAS-DiskStation-4-bay-DDR3L/dp/B075N1Z9LT)
* Expension 16GB [DDR3 1866 MHz PC3–14900](https://www.amazon.ca/-/fr/gp/product/B01LZ538E2/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1)
* 2x [Intel NVMe SSD Série 660p 256GB](https://www.amazon.ca/Intel-Ssd660p-SER-512GB-M-2-PCIE3-0-X4-3d2qlc/dp/B07GBKQ9ST?ref_=ast_bbp_dp)
* 4x [Western Digidal WD Red NAS Hard Drive 3.0TB ](https://www.amazon.ca/WD-Red-NAS-Twister-3TB/dp/B008JJLW4M?ref_=ast_bbp_dp)
* Synology DSM 6.x
* TVHeadend 4.3+

## Clients
L'utilisation de Kodi à titre de client rend la chose plutôt aisée: tous ont alors une apparence, une méthode de navigation et un contenu similaire.  Kodi est compatible sous Linux, Android et bien d'autres plateformes.  Mon choix s'est arrêté sur l'Amazon Fire TV Stick 4K, principalement dû à une vente éclair à 50% du prix régulier.  Je dois admettre qu'il s'agit d'un appareil très discret et très performant.  J'ai cependant rencontré des latences par moment chose qui a été entièrement réglé par l'ajout d'adaptateurs Ethernet afin de câbler le périphérique à mon réseau local plutôt que d'utiliser mon WIFI.

<img src="https://github.com/th0ma7/synology/blob/master/images/fireTV.jpg" width="150">
<img src="https://github.com/th0ma7/synology/blob/master/images/fireTV-network.jpg" width="100">

Je complète mon offre de service à l'aide d'un abonnement à ici.tou.tv conjointement à Netflix.  Pour la location vidéo j'utilise plutôt Cinéplex Store conjointement à ma Google Chromecast.

* 2x [Amazon Fire TV Stick 4K](https://www.amazon.ca/-/fr/gp/product/B079QH9GG7/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)
* 2x [Adaptateur Ethernet Amazon pour appareils FireTV](https://www.amazon.ca/-/fr/gp/product/B01LXP5TXI/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
* 1x Google Chromecast
* Kodi + Addiciel TVHeadend
* ici.tou.tv + Netflix + Cinéplex Store

S'en suit une solution 100% légale avec aucune utilisation d'IPTV provenant de sites douteux en ligne.  De plus, l'abonnement à ici.tou.tv permet de contribuer au développement et financement de la télévision d'ici.