# Work in progress!!!

Die [CometVisu](http://www.cometvisu.org/) ist eine elegante Lösung um eine Visualisierung für 
das Smart Home zu realisieren. Jedoch stellt die CometVisu nur die Server-Seite zur Verfügung,
auf dem Client reicht schließlich jeder moderne Web-Browser für die Darstellung aus. Somit
ist die Bedienung auf PCs, Laptops, Tablets und Smartphones leicht und intuitiv möglich.

Bei Wand-Panel PCs kann man nun auf ein übliches Betriebssystem mit entsprechendem Web-Browser
setzten - oder aber ein spezielles, leichtgewichtiges System, das auf die Anzeige der Visu
optimiert ist.  
Unter dem Stichwort "Kiosk Modus", ggf. auch unter "Digital Signage" finden sich hierzu einige
Ressourcen im Internet.

Bei diesem HowTo wird nun beschrieben, wie man ein solches System selber aufsetzt, da ein
Wand-Panel PC im Smart Home ein paar Anforderungen hat, die über ein übliches Kiosk System
hinaus gehen:
* Aufwecken über Wake-on-LAN
* Schlafen legen (Suspend to RAM) und Herunterfahren (Shutdown) über das Netzwerk
* Sicherheitsupdates im Rahmen von einer Mainstream Versorgung eines großen Betriebssystems

# Vorbereitung

Für ein älteres Linux wurden die Schritte bereits unter https://knx-user-forum.de/forum/%C3%B6ffentlicher-bereich/knx-eib-forum/9702-howto-visu-pc-aufsetzen beschrieben. Hier nun für das aktuelle Ubuntu 16.04 LTS:

* Aktuellen Ubuntu Server in der LTS Version herunter laden
* Auf USB kopieren und davon booten
* Per F4 den "Ein Minimalsystem installieren" wählen
* Installieren nach Menü
* Bei der zu installierenden Software / Paketen nur noch den OpenSSH Server zusätzlich auswählen
* sudo apt-get install xorg chromium-browser

### Touch Screen kalibrieren
Um den Touch-Screen zu kalibrieren, muss in `/etc/X11/xorg.conf.d` eine Konfigurationsdatei angelegt werden. Das Verzeichnis muss dazu zuerst erzeugt werden und der Dateiname muss sich an die Konventionen halten. Für ein HomeCockpit Minor aus 2010, bei dem auch die X- und Y-Achsen getauscht werden müssen, gilt:

`mkdir /etc/X11/xorg.conf.d`  
`vim /etc/X11/xorg.conf.d/90-my-evdev.conf`

    Section "InputClass"
            Identifier "my evdev tablet catchall"
            MatchIsTablet "on"
            MatchDevicePath "/dev/input/event*"
            Driver "evdev"
            Option "SwapAxes" "on"
            Option "Calibration" "144 3971 94 3965"
    EndSection

f