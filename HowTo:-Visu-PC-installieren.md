##### Inhaltsverzeichnis  
* [Vorbereitung](#Vorbereitung)
* [Einrichtung](#Einrichtung)
  * [SSH Key Exchange](#KeyExchange)
  * [Autostart des Browsers](#Autostart)
  * [Wake on LAN aktivieren](#WOLaktivieren)
  * [Touch Screen kalibrieren](#TouchKalibrieren)
* [Einrichtung (optional)](#EinrichtungOptional)
  * [GRUB Menü beschleunigen](#GRUB)
  * [Boot Splash (plymouth)](#BootSplash)
* [Abschluss](#Abschluss)
  * [Wake on LAN](#WOL)
  * [Schlafen legen](#Schlafen)
  * [Herunterfahren](#Herunterfahren)

***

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

**Hinweis:** Dieses HowTo mag auf den ersten Blick sehr lang erscheinen. Dies täuscht, da 
die notwendigen Schritte schnell und leicht zu erledigen sind und die Länge der Ausführlichkeit
der Beschreibung geschuldet ist.  
Dennoch wird ein gewisses PC KnowHow, optimalerweise bereits Linux KnowHow, vorausgesetzt.
So sind z.B. die verwendeten IP-Adressen selbständig an die lokalen Gegebenheiten anzupassen,
ohne dass dies im Text extra erwähnt wird.

So gelten die grundsätzlichen Annahmen:
* Der Visu PC (Client) hat die IP Adresse 192.168.0.50
* Der Visu PC (Client) hat die MAC Adresse aa:bb:cc:dd:ee:ff
* Die Visu selbst ist auf dem Server unter der URL http://192.168.0.30/cometvisu/ zu erreichen
* Der Editor der Wahl ist der `vim` - je nach persönlicher Vorliebe kann aber auch der `nano` 
  oder jeder andere Editor auch verwendet werden

<a name="Vorbereitung"/>
# Vorbereitung

Für ein älteres Linux wurden die Schritte bereits unter https://knx-user-forum.de/forum/%C3%B6ffentlicher-bereich/knx-eib-forum/9702-howto-visu-pc-aufsetzen beschrieben. Hier nun für das aktuelle Ubuntu 16.04 LTS:

* Aktuellen Ubuntu Server in der LTS Version herunter laden https://www.ubuntu.com/download/server
* Auf einen USB Speicher kopieren und davon booten
* Per Taste `F4` den Eintrag "Ein Minimalsystem installieren" wählen
* Installieren nach Menü, dabei die gewünschten Einstellungen vornehmen (insb. die Netzwerk-Einstellungen)
  Hierbei auch einen User mit dem Namen "vu" (für visu user) anlegen.
* Bei der zu installierenden Software / Paketen nur noch zusätzlich "OpenSSH Server" auswählen

<a name="Einrichtung"/>
# Einrichtung

* Nach der Installation steht nun ein nacktes Ubuntu mit reiner Kommandozeile zur Verfügung.
  Dies muss nun noch eingerichtet werden:
  * Für die Nutzung von _vim_ als Editor, muss dieses Paket noch installiert werden  
      `sudo apt-get install vim`  
    Es ist natürlich auch jeder andere Editor möglich und jeder hat hier andere Präferenzen,
    im folgenden wird jedoch davon ausgegangen, dass _vim_ genutzt wird. Falls nicht, muss einfach
    das entsprechende Kommando abgeändert werden.
* Für die Installation des Wake-on-LAN wird _ethtool_ benötigt, für den Browser das X-Windows System und
  der Web-Browser. Als Browser wird hier der _chromium_ genutzt, die Open Source Variante des bekannten
  Google Chrome Browsers:  
  `sudo apt-get install ethtool xorg xinput-calibrator chromium-browser`

<a name="KeyExchange"/>
## SSH Key Exchange

Um über das Netzwerk auf den Visu PC zugreifen zu können bietet sich ein SSH Key Exchange an. Zum einen 
ist dies sicherer als ein Passwort-Login (zugegeben: im Heim-Netzwerk ist das nicht sonderlich relevant),
zum anderen - und für uns wesentlich wichtiger - kann man sich so von außen anmelden und v.a. auch
Befehle ausführen, ohne extra ein Passwort eingeben zu müssen.

In dieser Anleitung wird der Key Exchange mit dem root User auf dem Visu PC durchgeführt um später
den PC remote leicht schlafen legen zu können oder um ihn herunterzufahren.

    sudo mkdir /root/.ssh

Nun muss in die Datei `/root/.ssh/authorized_keys` der Inhalt der Datei `/<HOME>/.ssh/id_rsa.pub` 
von dem System, dass auf den Visu PC zugreifen soll, angehängt werden. (Das `<HOME>` ist
natürlich durch den Pfad des entsprechenden Home-Verzeichnisses zu ersetzen).

Als einen einfachen Funktionstest kann man nun auf dem System, dass auf den Visu PC zugreifen
können soll, den Befehl

    ssh root@192.168.0.50 whoami

ausführen. Als Ergebnis sollte nur ein `root` zurück gemeldet werden.

### Fehlermöglichkeit: Es gibt kein id_rsa.pub

Um einen Schlüssel zu erzeugen führt man auf dem System, dass auf den Visu PC zugreifen soll,
als der User, der zugreifen soll, den Befehl

    ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa

aus.

Bei der Abfrage des Passworts drückt man - in diesem speziellen Fall - sofort
Return um ein leeres Passwort zu erzeugen.

### Fehlermöglichkeit: Es wird ein Passwort abgefragt

Wenn bei dem einfach Test `ssh root@192.168.0.50 whoami` ein Passwort abgefragt wird,
so wurde ein Key mit Passwort erzeugt. Dies ist im normalen Umfeld die sicherere Lösung, um jedoch
entfernt Skript gesteuert Befehle auszuführen ist dies nicht optimal.  
Hier sollte der Schlüssel ggf. neu erstellt werden.

<a name="Autostart"/>
## Autostart des Browsers

Um den Browser zu starten muss nach `/root/start_browser.sh` ein Start-Skript, dass alle notwendigen Befehle zum
Start aufnimmt (die letzte Zeile ist durch die Web-Adresse der Visu zu ersetzen):

    #!/bin/sh
    
    # disable screen saver and simple timeout based display power management
    /usr/bin/xset s off
    /usr/bin/xset -dpms
    
    # allow any local user to use the X server
    /usr/bin/xhost local:
    
    # run the browser as the user "vu"
    /usr/bin/sudo -H -u vu -- /usr/bin/chromium-browser \
      --window-position=0,0            \
      --window-size=1024,768           \
      --no-first-run                   \
      -disable-dev-tools               \
      -disable-hang-monitor            \
      -disable-java                    \
      -disable-logging                 \
      -disable-metrics                 \
      -disable-metrics-reporting       \
      -disable-plugins                 \
      -disable-popup-blocking          \
      -disable-prompt-on-repost        \
      -start-maximized                 \
      --disable-popup-blocking         \
      --disable-infobars               \
      --disable-session-crashed-bubble \
      --kiosk                          \
      http://192.168.0.30/cometvisu/

Damit dieses Skript vom systemd als graphical.target (anstatt eines Display Managers) gestartet wird,
wird nun die Datei `/etc/systemd/system/display-manager.service` mit diesem Inhalt erzeugt:

    [Unit]
    Description=Direct browser starter
    # Change this if you want to start the browser in a different tty
    Conflicts=getty@tty7.service
    After=getty@tty7.service
    
    # Ordering
    Conflicts=plymouth-quit-wait.service
    After=systemd-user-sessions.service plymouth-start.service plymouth-quit-wait.service
    OnFailure=plymouth-quit.service
    
    [Service]
    ExecStart=/usr/bin/xinit /root/start_browser.sh -- -background none vt7
    Restart=always
    RestartSec=1s
    EnvironmentFile=-/etc/default/locale

Über

    chmod 644  /etc/systemd/system/display-manager.service
    systemctl enable display-manager.service

wird dieser Service nun scharf geschalten.

Mit einem `systemctl start display-manager.service` lässt sich nun testen, ob der Browser startet.

<a name="WOLaktivieren"/>
## Wake on LAN aktivieren
### Netzwerk-Einstellungen
Zuerst muss die Bezeichnung des Netzwerk-Interfaces in Erfahrung gebracht werden. Neben dem Nachschlagen in den System-Log-Dateien kann man sich auch mit `ifconfig` einen schnellen Überblick verschaffen. Beispielsweise:

    # ifconfig 
    enp0s10   Link encap:Ethernet  Hardware Adresse aa:bb:cc:dd:ee:ff  
              inet Adresse:192.168.0.50  Bcast:192.168.0.255  Maske:255.255.255.0
              UP BROADCAST RUNNING MULTICAST  MTU:1500  Metrik:1
              RX-Pakete:178 Fehler:0 Verloren:0 Überläufe:0 Fenster:0
              TX-Pakete:120 Fehler:0 Verloren:0 Überläufe:0 Träger:0
              Kollisionen:0 Sendewarteschlangenlänge:1000 
              RX-Bytes:18018 (18.0 KB)  TX-Bytes:16829 (16.8 KB)
    
    lo        Link encap:Lokale Schleife  
              inet Adresse:127.0.0.1  Maske:255.0.0.0
              inet6-Adresse: ::1/128 Gültigkeitsbereich:Maschine
              UP LOOPBACK RUNNING  MTU:65536  Metrik:1
              RX-Pakete:160 Fehler:0 Verloren:0 Überläufe:0 Fenster:0
              TX-Pakete:160 Fehler:0 Verloren:0 Überläufe:0 Träger:0
              Kollisionen:0 Sendewarteschlangenlänge:1 
              RX-Bytes:11840 (11.8 KB)  TX-Bytes:11840 (11.8 KB)

Bei diesem System latet nun die Bezeichnung des Interface `enp0s10` und die MAC-Addresse für dieses Interface ist `aa:bb:cc:dd:ee:ff`.

Über den Befehl `ethtool enp0s10` (das `enp0s10` ist durch den eigenen Interface-Namen zu ersetzen) lässt sich
feststellen, ob das Netzwerkinterface grundsätzlich Wake on LAN fähig ist:

    # ethtool enp0s10
    Settings for enp0s10:
            Supported ports: [ MII ]
            Supported link modes:   10baseT/Half 10baseT/Full 
                                    100baseT/Half 100baseT/Full 
                                    1000baseT/Full 
            Supported pause frame use: No
            Supports auto-negotiation: Yes
            Advertised link modes:  10baseT/Half 10baseT/Full 
                                    100baseT/Half 100baseT/Full 
                                    1000baseT/Full 
            Advertised pause frame use: No
            Advertised auto-negotiation: Yes
            Speed: 1000Mb/s
            Duplex: Full
            Port: MII
            PHYAD: 1
            Transceiver: external
            Auto-negotiation: on
            Supports Wake-on: g
            Wake-on: d
            Link detected: yes

Hier bedeutet das `Supports Wake-on: g` die Fähigkeit per MagicPacket aufgeweckt zu werden und das `Wake-on: d`, dass dies aktuell nicht aktiviert ist.

### systemd einrichten
Um dies nun bei jedem System-Start zu aktivieren, wird die Datei `/etc/systemd/system/wol.service` neu angelegt und mit diesem Inhalt befüllt (das `enp0s10` wird durch den Interface-Namen ersetzt):

    [Unit]
    Description=Wake-on-LAN
    Requires=network.target
    After=network.target
    
    [Service]
    ExecStart=/sbin/ethtool -s enp0s10 wol g
    Type=oneshot
    
    [Install]
    WantedBy=multi-user.target

Anschließend muss die Berechtigung dieser Datei richtig gesetzt werden und der _systemd_ aktiviert werden:

    chmod 644 /etc/systemd/system/wol.service
    systemctl enable wol.service
    systemctl start wol.service

### Halt
Damit bei herunter gefahrenem System die Netzwerk-Karte noch mit Strom versorgt wird um das MagicPacket
zu empfangen, muss die Datei `/etc/default/halt` um die Zeile 

    NETDOWN=no

erweitert werden.

<a name="TouchKalibrieren"/>
## Touch Screen kalibrieren
Um den Touch-Screen zu kalibrieren, muss in `/etc/X11/xorg.conf.d` eine Konfigurationsdatei angelegt werden. Das Verzeichnis muss dazu zuerst erzeugt werden und der Dateiname muss sich an die Konventionen halten. 
Das Kalibrieren selbst geht sehr einfach über den Befehl `xinput_calibrator`.

Für ein HomeCockpit Minor aus 2010, bei dem auch die X- und Y-Achsen getauscht werden müssen, sieht dies 
beispielsweise so aus:

    # xinput_calibrator
    Warning: multiple calibratable devices found, calibrating last one (eGalax Inc. USB TouchController)
            use --device to select another one.
    Calibrating EVDEV driver for "eGalax Inc. USB TouchController" id=11
            current calibration values (from XInput): min_x=144, max_x=3971 and min_y=94, max_y=3965
    
    Doing dynamic recalibration:
            Setting calibration data: 61, 4002, 135, 3962
            --> Making the calibration permanent <--
      copy the snippet below into '/etc/X11/xorg.conf.d/99-calibration.conf' (/usr/share/X11/xorg.conf.d/ in some distro's)
    Section "InputClass"
            Identifier      "calibration"
            MatchProduct    "eGalax Inc. USB TouchController"
            Option  "Calibration"   "61 4002 135 3962"
            Option  "SwapAxes"      "1"
    EndSection

Nun muss nur durch

    mkdir /etc/X11/xorg.conf.d
    vim /etc/X11/xorg.conf.d/99-calibration.conf

das Verzeichnis und die Config-Datei angelegt werden, in diese Config-Datei kommt die Ausgabe des 
`xinput_calibrator` (also der Teil mit `Section ... EndSection`)

<a name="EinrichtungOptional"/>
# Einrichtung (optional)

<a name="GRUB"/>
## GRUB Menü beschleunigen]

Bei jedem Boot-Vorgang wird als erstes das GRUB Menü angezeigt. Dies ist jedoch auf einem Visu PC ohne
Tastatur nicht sonderlich nützlich, so dass man dieses Menü direkt überspringen kann und nicht erst auf
den Time Out warten muss:

* In der Datei `/etc/default/grub` den Wert `GRUB_TIMEOUT=0` setzen
* Außerdem kann in der Datei `/etc/default/grub` die Zeilen 

        GRUB_GFXMODE=1024x768
        GRUB_GFXPAYLOAD_LINUX=keep

  hinzugefügt werden um bereits durch GRUB die Bildschirmauflösung richtig zu setzen.  
  (Je nach verwendetem Monitor muss natürlich das `1024x768` angepasst werden)
* Anschließend `update-grub` ausführen

<a name="BootSplash"/>
## Boot Splash (plymouth)

Standardmäßig zeigt der Visu PC beim Booten und Herunterfahren die verschiedensten Status-Meldungen.
Um das ganze Wohnungstauglicher zu bekommen kann man diese Meldungen hinter einer hübschen Anzeige
verbergen - dies wird durch Plymouth erledigt.

Für einen CometVisu Visu PC bietet es sich an, das CometVisu Plymouth Theme zu verwenden, dass auf
https://github.com/CometVisu/Misc/tree/master/plymouth verfügbar ist.

Zuerst muss der Boot-Vorgang durch GRUB auf einen Splash-Screen umgestellt werden. Hierzu ist in 
der Datei `/etc/default/grub` der Eintrag `GRUB_CMDLINE_LINUX_DEFAULT` um die Werte `quiet splash`
zu erweitern. D.h. bei einem nach diesem HowTo aufgesetzem System sollte dort die Zeile

    GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"

vorhanden sein. Im Anschluss wird über `update-grub` diese Konfiguration aktiviert.

Als `root` User führt man nun folgende Befehle aus:

    apt-get install plymouth-label
    cd /usr/share/plymouth/themes/
    wget -qO- https://github.com/CometVisu/Misc/releases/download/CometVisuPlymouth_16.04/cometvisu.tar.gz | tar -xvz cometvisu
    update-alternatives --install /usr/share/plymouth/themes/default.plymouth default.plymouth /usr/share/plymouth/themes/cometvisu/cometvisu.plymouth 100
    update-initramfs -u -k all

Ob die Installation funktioniert hat, lässt sich mit `update-alternatives --config default.plymouth` überprüfen.

<a name="Abschluss"/>
# Abschluss

Der Visu-PC ist nach den obigen Schritten fertig eingerichtet und kann im täglichen Betrieb genutzt werden.
Um die erweiterten Features des Power Managements nutzen zu können, müssen auf der Logik Engine entsprechende
Aktionen laufen. Diese werden normalerweise mit Events im Heimautomatisierungssystem verknüpft, so kann der
Visu-PC schlafen gelegt werden, wenn der Präsenzmelder keine Person im Raum erkennt und herunter gefahren
werden, wenn niemand zu Hause ist.  
Das Verknüpfen mit den Events führt für dieses HowTo zu weit, es ist abhängig von der verwendeten Logik Engine.
Aber die dort auszuführenden Befehle sind hier kurz zusammengefasst:

<a name="WOL"/>
## Wake on LAN
Um den Visu-PC aufzuwecken ist der Befehl 

    wakeonlan aa:bb:cc:dd:ee:ff

auszuführen. Das `aa:bb:cc:dd:ee:ff` ist durch die MAC-Addresse des Netzwerk-Interfaces zu ersetzen.

<a name="Schlafen"/>
## Schlafen legen

Um den Visu PC schlafen zu legen, also ein Suspend to RAM, muss der Befehl `systemctl suspend` ausgeführt werden.
Dies kann - nach erfolgtem SSH Key Exchange - auch von einem anderen System aus (z.B. dem Server der
Logik Engine) erfolgen.  
Beispielsweise in einem Skript zusammengefasst könnte das wie folgt aussehen:

    #/bin/sh
    ssh 192.168.0.50 "systemctl suspend &" &

<a name="Herunterfahren"/>
## Herunterfahren

Analog zu dem Schlafen legen kann mit `systemctl poweroff` der Visu PC ausgeschaltet werden. Das dazu
gehörige Skript würde dann diesen Inhalt haben:

    #/bin/sh
    ssh 192.168.0.50 "systemctl poweroff &" &