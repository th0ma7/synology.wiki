# Installation des dépendances
Ajouter la source de paquets:
* http://packages.synocommunity.com
* https://tvheadend.org/projects/tvheadend/wiki/Download
* http://syno.dierkse.nl/
* https://tvheadend.org/boards/5/topics/27780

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
