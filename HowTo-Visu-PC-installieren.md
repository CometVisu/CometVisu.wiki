# Work in progress!!!

Für ein älteres Linux wurden die Schritte bereits unter https://knx-user-forum.de/forum/%C3%B6ffentlicher-bereich/knx-eib-forum/9702-howto-visu-pc-aufsetzen beschrieben. Hier nun für das aktuelle Ubuntu 16.04 LTS:

* Aktuellen Ubuntu Server in der LTS Version herunter laden
* Auf USB kopieren und davon booten
* Per F4 den "Ein Minimalsystem installieren" wählen
* Installieren nach Menü
* Bei der zu installierenden Software / Paketen nur noch den OpenSSH Server zusätzlich auswählen
* sudo apt-get install xorg chromium-browser

Kalibrieren:
/usr/share/X11/xorg.conf.d/