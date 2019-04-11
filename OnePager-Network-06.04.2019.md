## Agenda
1. Netzwerkplan
2. Raspberry Pi Adressvergabe
3. Testnetzwerk aufbauen
4. Verbinden
***
## 1. Netzwerkplan
Begonnen wurde mit einer kurzen Diskussion, welcher Netzwerktechnologie zum Einsatz kommen sollte. Nach einer kurzen Recherche zum Vergleich von Bluetooth und WLAN fiel die Entscheidung auf WLAN, da mehrere Geräte damit einfacher zu verwalten sind. 
Betreffend dem Netzwerkplan wurden einige verschiedene Topologie-Optionen besprochen. Ausgewählt wurde eine Sterntopologie mit dem MatLab-Rechner als Zentrum. Wahlweise kann dieser Aufbau durch einen Router, welcher die Netzwerkinfrastruktur an stelle des Rechners aufbaut, ergänzt werden (siehe [Establish local WLAN](https://github.com/Denkschmied/fire-and-ice/issues/5)). Das gewählte Layout bildet einen Kompromiss zwischen Schwarmverhalten und zentraler Steuerung und ist somit für unsere Einsatzzwecke am einfachsten umsetzbar.

![](https://github.com/Denkschmied/fire-and-ice/blob/master/Network%20Topology.png)
***
## 2. Raspberry Pi Adressvergabe
Da WLAN unser Netzwerkstandard für dieses Projekt ist, muss auch die Adressvergabe geklärt werden. Am einfachsten ist hier eine Vergabe von statischen IP-Adressen, die vom Router den jeweiligen Geräten zugewiesen werden. In der höheren Netzebene findet eine Unterscheidung nach Team Fire und Team Ice statt.

* 192.168.1.X Team Fire | 192.168.2.X Team Ice
* 192.168.X.0 Zentraleinheit (MatLab) | 192.168.X.1 ... 192.168.X.N statische Geräteadressen
***
## 3. Testnetzwerk aufbauen
Nachdem die Rahmenbedingungen geklärt waren und das MatLab Support Package for Raspberry Pi installiert und eingerichtet wurde (siehe [Configure Raspberry Pi for MATLAB](https://github.com/Denkschmied/fire-and-ice/issues/6)) konnte ein Testnetzwerk aufgebaut werden. Hierzu wurde ein Notebook über die interne Hotspot-Funktion von Windows 10 als Netzwerk-Host eingerichtet. Auf den anderen Geräten musste nur noch eine Verbindung mit diesem Router über WLAN hergestellt werden.
***
## 4. Verbinden
Testweise wurden zwei Pis und ein Notebook mit dem Netzwerk verbunden. Über ein paar einfache Zeilen Code, in denen die Clients mit IP-Adresse und Benutzername/Passwort angesprochen wurden, konnte auch schon eine Verbindung aufgebaut werden. Nun konnte über das Notebook und MatLab die Kontrolle der Pis stattfinden. Zur Probe wurde auf beiden Geräten simultan eine LED zum blinken gebracht.

![](https://github.com/Denkschmied/fire-and-ice/blob/master/Raspi%20Connect%20Test%20Code.PNG)
***
## 5. To Do
* [Determine maximum number of connected Pis](https://github.com/Denkschmied/fire-and-ice/issues/3)
* [Establish MATLAB Wiki (@Github) about interaction with Raspberry Pi](https://github.com/Denkschmied/fire-and-ice/issues/4)
* [Establish local WLAN](https://github.com/Denkschmied/fire-and-ice/issues/5)
* [Configure Raspberry Pi for MATLAB](https://github.com/Denkschmied/fire-and-ice/issues/6)
* [Collect code snippetsfor sensors](https://github.com/Denkschmied/fire-and-ice/issues/13)

