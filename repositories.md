
# Paketrepositorien einrichten - Paketquellen

## Release Key importieren


Die Pakete von **linuxmuster.net** stehen auf dem Server http://pkg.linuxmuster.net zur Verfügung. Damit der linuxmuster.net-Quelle vertraut wird, muss auf dem Server bzw. dem Ubuntu-Client der linuxmuster.net-Schlüssel installiert werden. Als Benutzer *root* erledigt man das mit folgendem Einzeiler auf der Konsole:

	# wget http://pkg.linuxmuster.net/linuxmuster.net.key -O - | apt-key add -


## Paketquellen für den linuxmuster.net-Server

Für das Setup müssen die entsprechenden Paketquellen in ``/etc/apt/sources.list.d/linuxmuster-net.list`` eingetragen werden. Dies erledigen Sie so: 

     # echo "deb http://pkg.linuxmuster.net/ lmn7-testing/" > /etc/apt/sources.list.d/linuxmuster-net.list
     # apt-get update
     # <snip>
     # W: GPG-Fehler: http://pkg.linuxmuster.net lmn7-testing/ Release: Die folgenden Signaturen waren ungültig: BADSIG 83903BC6684B336E linuxmus>
     # W: The repository 'http://pkg.linuxmuster.net lmn7-testing/ Release' is not signed.
     # N: Data from such a repository can't be authenticated and is therefore potentially dangerous to use.
     # N: See apt-secure(8) manpage for repository creation and user configuration details.

Zur Zeit werden die Pakete noch mit einem älteren Algorithmus signiert. Bis zur Umstellung erscheint diese Warnung.

Hier die Einträge für die jeweiligen Versionen:

### linuxmuster.net 7.0 testing

 | Repo         | Eintrag in sources.list.d/*.list                                                                                                                     | 
 | ----         | --------------------------------                                                                                                                     | 
 | lmn7-testing | `deb http://pkg.linuxmuster.net/ lmn7-testing/` <br> `deb-src http://pkg.linuxmuster.net/ lmn7-testing/` | 



### linuxmuster.net 6.2 

 | Repo   | Eintrag in sources.list.d/*.list                                                                                                                     | 
 | ----   | --------------------------------                                                                                                                     | 
 | babo62 | `deb http://pkg.linuxmuster.net/ babo62/` <br> `deb-src  http://pkg.linuxmuster.net/ babo62`/ | 


### linuxmuster.net 6.1

 | Repo | Eintrag in sources.list.d/*.list                                                                                                                 | 
 | ---- | --------------------------------                                                                                                                 | 
 | babo | `deb  http://pkg.linuxmuster.net/ babo/` <br> `deb-src  http://pkg.linuxmuster.net/ babo`/ | 


### linuxmuster.net 6.0

 | Repo    | Eintrag in sources.list.d/*.list                                                                                                                       | 
 | ----    | --------------------------------                                                                                                                       | 
 | precise | `deb  http://pkg.linuxmuster.net/ precise/` <br> `deb-src  http://pkg.linuxmuster.net/ precise`/ | 

###  linuxmuster.net 5.1 (obsolet) 

 | Repo             | sources.list                                                                                                | 
 | ----             | ------------                                                                                                | 
 | openml5-addons   | `deb http://pkg.linuxmuster.net/ openml5-addons/` <br>  `deb-src http://pkg.linuxmuster.net/ openml5-addons/`     | 
 | openml5-security | `deb http://pkg.linuxmuster.net/ openml5-security/` <br>  `deb-src http://pkg.linuxmuster.net/ openml5-security`/ | 
 | openml5-stable   | `deb http://pkg.linuxmuster.net/ openml5-stable/` <br>  `deb-src http://pkg.linuxmuster.net/ openml5-stable/`     | 
 | openml5-testing  | `deb http://pkg.linuxmuster.net/ openml5-testing/` <br>  `deb-src http://pkg.linuxmuster.net/ openml5-testing/`   | 

## Paketquellen für den Ubuntu-Client

 | Repo            | Eintrag in sources.list.d/*.list                                                                                                                                       | 
 | ----            | --------------------------------                                                                                                                                       | 
 | trusty          | `deb  http://pkg.linuxmuster.net/ trusty/` <br> `deb-src  http://pkg.linuxmuster.net/ trusty/`                   | 
 | trusty-testing  | `deb  http://pkg.linuxmuster.net/ trusty-testing/` <br> `deb-src  http://pkg.linuxmuster.net/ trusty-testing/`   | 
 | trusty-unstable | `deb  http://pkg.linuxmuster.net/ trusty-unstable/` <br> `deb-src  http://pkg.linuxmuster.net/ trusty-unstable/` | 

## linuxmuster.net 5.1 statt PaedML 5.1 (obsolet)

Aus verschiedenen Gründen können ab 2013 die Repositorien des LMZ (support-netz) und linuxmuster.net divergieren, d.h. man sollte keinesfalls beide Repositorien aktiviert haben.
Wer also linuxmuster.net statt einer PaedML haben will, muss zuerst die Zeilen von support-netz in */etc/apt/sources.list* und jeder ".list" Datei in */etc/apt/sources.list.d*/ mit einem "#" auskommentieren:

	
	# paedML Linux package sources
	#deb http://pkg.lml.support-netz.de/paedml51-updates ./
	#deb-src http://pkg.lml.support-netz.de/paedml51-updates ./






