Für Firmware Version 2.04

# Erste Schritte

1. Verbinde die Steuereinheit mit der Waage via RS-232 Stecker
2. Verbinde die Steuereinheit mit dem Trickler
3. Stelle sicher das sich die SD-Karte in der Steuereinheit befindet
4. Verbinde die Steuereinheit mit dem Netzteil
5. Schalte die Waage an und Nulle diese (TARE)

Jetzt sollte im Display der Steuerung das gleiche Gewicht wie auf der Waage angezeigt werden.

Sollte es nicht gleich funktionieren prüft als erstes die [Einstellungen eurer Waage](https://github.com/ripper121/RoboTrickler/wiki#waagen) und ob die [Konfiguration passt](https://github.com/ripper121/RoboTrickler/wiki#konfiguration) ("protocol" & "baud")

Jetzt sollte der Robo-Trickler mit einem standard (avg) Pulverprofil starten.

Nun musst du nur noch im Display das Zielgewicht einstellen und auf Start Drücken. Der Trickler startet nur wenn die Wagge Genullt ist (TARE).

Wähle im Profil-Tab ein passendes Pulver aus, wenn das gewünschte Pulver noch nicht da ist, nimm das "avg" Pulverprofil.
Das "avg" Pulverprofil ist aus dem durchschnitt vieler Pulver berechnet und sollte mit jedem Pulver funktionieren.

**Es MUSS für jedes Pulver [ein eigenes Profil angelegt](https://github.com/ripper121/RoboTrickler/wiki#erstellen) werden, um ein optimales Trickeln zu gewährleiste!**


![screen](https://github.com/ripper121/RoboTrickler/assets/11836272/988fc66b-6269-4b3c-8205-689d55ea32a8)

# SD Karte
Falls die SD-Karte mal defekt ist oder du beim bearbeiten ein Fehler gemacht hast, hier kannst du die SD-Karten Daten neu runterladen.

https://github.com/ripper121/RoboTrickler/releases

Die SD-Karte muss mit FAT32 formatiert sein!

Unter Windows kannst du auch die "Create_SD_Card.bat" benutzen. Dort gibst du einfach den Laufwerksbuchstaben ein und die SD-Karte wird automatisch erstellt.

Video Anleitung:

[![youtube video](https://img.youtube.com/vi/xDl3C_Wfq4Y/0.jpg)](https://www.youtube.com/watch?v=xDl3C_Wfq4Y)

## Konfiguration

```
{
  "wifi": {
    "ssid": "MeinWlanName",
    "psk": "MeinWlanPassword",
    "IPStatic": "",
    "IPGateway": "",
    "IPSubnet": "",
    "IPDNS": ""
  },
  "scale": {
    "protocol": "GG",
    "customCode": "",
    "baud": 9600
  },
  "profile": "calibrate",
  "weight": 2.540,
  "log_Measurements": 20,
  "microsteps": 1,
  "beeper": "done",
  "debug_log": false,
  "fw_check": true
}
```
* wifi
  * ssid <- Trage hier dein Wlan Name ein, nur 2.4GHz Wlan wird unterstützt!
  * psk  <- Trage hier dein Wlan Password ein, wenn es ein offenes Wlan ist, einfach leer lassen
  * IPStatic <- Optional Statische IP Adresse
  * IPGateway <- Wenn Statische IP Adresse verwendet wird muss die Gateway IP ausgefüllt werden.
  * IPSubnet <- Wenn Statische IP Adresse verwendet wird muss die Subnet IP ausgefüllt werden.
  * IPDNS <- Optional DNS Server IP, z.B. 8.8.8.8
* scale
  * potocol <- zur Zeit werden G&G Waage "GG" , Satorius (Denver) Waagen "SBI", Kern "KERN", Steingerg "STE" und A&D "AD" unterstützt.
  * baud <- die Geschwindigkeit mit der die Waage Daten per RS-232 überträgt, meistens mit 9600 baud
  * customCode <- Falls es sich um eine Waage handelt welche noch nicht unterstützt ist, kann man hier das Kommando eintragen, mit welchen man Daten von der Waage anfordern kann. Dieses Kommando kann man meistens dem Handbuch entnehmen.
* profile <- der Name des Pulverprofils, wenn der Dateiname "MeinPulver.txt" ist, muss hier "MeinPulver" eingetragen werden
* weight <- das zuletzt eingestellte Gewicht zum trickeln
* log_measurements <- wie viele Messungen im "Logger Modus" durchgeführt werden müssen, damit der Wert in die CSV Datei geschrieben wird
* beep <- es gibt 3 Modies, 1. Wenn der Trickler fertig ist soll es Piepen ("done"), 2. Beim drücken auf den Touchscreen ("button"), 3. Beides ("both")
* microsteps <- Microsteps Einstellung vom Schrittmotor  1/1 = 1, 1/2 = 2, ... , 1/64 = 64
* debug_log <- true loggt die Daten der Wagge in eine debugLog.txt auf der SD-Karte. Standard Einstellung ist false
* fw_check <- true prüft ob eine neue Firmware verfügbar ist und zeigt dies im Display an. Standard Einstellung ist true

Auf der SD-Karte ist die configGenerator.html welche das erstellen einer Konfiguration erleichtert. Der configGenerator wird auch via Webserver bereitgestellt.

Wenn die Konfiguration fertig ist, kopiere den Text in deine config.txt oder gehe auf Download und kopiere die config.txt direkt auf die SD-Karte

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/4f03a9cb-fd73-49ec-b0ca-dec5daa9c527)

## Pulverprofil
### Aufbau

Beispiel N135 Pulverprofil mit 12 Schritten:
```
{
    "1": {
        "weight": 46.297,
        "tolerance": 0,
        "alarmThreshold": 1,
        "stepsPerUnit": 155,
        "steps": 7165,
        "speed": 200,
        "measurements": 5,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "2": {
        "weight": 30.865,
        "steps": 4777,
        "speed": 200,
        "measurements": 5,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "3": {
        "weight": 15.432,
        "steps": 2388,
        "speed": 200,
        "measurements": 5,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "4": {
        "weight": 7.716,
        "steps": 1194,
        "speed": 200,
        "measurements": 5,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "5": {
        "weight": 3.858,
        "steps": 597,
        "speed": 200,
        "measurements": 5,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "6": {
        "weight": 1.929,
        "steps": 299,
        "speed": 200,
        "measurements": 5,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "7": {
        "weight": 0.965,
        "steps": 149,
        "speed": 200,
        "measurements": 5,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "8": {
        "weight": 0.482,
        "steps": 75,
        "speed": 200,
        "measurements": 5,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "9": {
        "weight": 0.241,
        "steps": 37,
        "speed": 200,
        "measurements": 5,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "10": {
        "weight": 0.121,
        "steps": 19,
        "speed": 200,
        "measurements": 10,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "11": {
        "weight": 0.06,
        "steps": 10,
        "speed": 200,
        "measurements": 15,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    },
    "12": {
        "weight": 0,
        "steps": 10,
        "speed": 200,
        "measurements": 15,
        "oscillate": false,
        "reverse": false,
        "acceleration": false
    }
}
```
* "ZAHL" <- Nummer des Schrittes, es sind 1 bis 15 Schritte möglich, diese müssen aufsteigend nummeriert sein
* number <- welcher Trickler verwendet werden soll, 1 oder 2, Standard ist 1 wenn man den Parameter weg lässt
* weight <- das Gewicht bei dem dieser Schritt ausgeführt wird. Entfernung zum Zielgewicht.
* steps <- Schritte die der Trickler ausführen soll (200 = 1 Umdrehung)
* speed <- Geschwindigkeit mit dem der Trickler sich dreht
* measurements <- Anzahl gleicher Messergebnisse von der Waage welche kommen müssen bis zum nächsten Trickel
* tolerance <- Ist die Abweichung die erlaubt ist zum Zielgewicht in der verwendeten Einheit. Nur in Schritt 1 Definieren!
* alarm_threshold <- Gibt ein Alarm aus wenn der Zielwert um die verwendeten Einheit überschritten ist. Nur in Schritt 1 Definieren!
* oscillate <- für Tricklerrohre die innen nicht blank sind auf "false" stellen (rohr dreht sich in eine Richtung), default ist "true" dabei bewegt sich das rohr hin und her (180°)
* reverse <- true Drehrichtung umkehren, default ist false
* stepsPerUnit <- schritte die es braucht um 1 Gramm oder 1 Grain zu Trickeln, Anhand dieses Wertes wird der erste Trickelschrit berechnet, um möglichst schnell zum Zielgewicht zu kommen, wird stepsPerUnit weg gelassen oder auf 0 gesetzt, dann wählt er den nächst passenden Schritt vom Profil aus.  Nur in Schritt 1 Definieren!
* acceleration <- true = der Tricklermotor beschleunigt, das ist bei hoher Motordrehzahl nötig, sonst vibriert der Motor nur

### Erstellen

Zum erstellen eines eigenen Pulverprofils wird das "calibrate" Profil benutzt, welches sich in der calibrate.txt befindet

calibrate.txt
```
{
   "1":{
      "weight":0.000,
      "steps":20000,
      "speed":200,
      "alarmThreshold": 1,
      "measurements":20
   }
}
```

Das "calibrate" Profil dreht den Trickler 10x mit der Geschwindigkeit von 200.

Um das "calibrate" Profil zu benutzen, wähle dieses im "Profile Tab" auf der Steuerung mit den Pfeiltasten aus.

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/a941bd0a-9c93-40d5-b2b6-a844727b5865)

1. wenn das erfolgt ist stell beim Gewicht welches getrickelt werden soll >3 Gramm oder >40 Grain ein
2. jetzt drücke auf Start
3. wenn du den Trickler Tank erst frisch mit Pulver aufgefüllt hast, lasse den Trickler mindestens 3x mit dem calibrate Profil laufen, damit das Tricklerrohr richtig gefüllt ist
4. notiere dir wie viel der Trickler bei einem Durchgang (10 Umdrehungen) getrickelt hat
5. öffnet die profileGenerator.html von der SD Karte (oder im Webbrowser wenn der Trickler mit Wifi verbunden ist)

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/67fcc33f-f18f-44a9-9f25-5ea08cc997fe)

6. trage beim "Profile Generator" den notierten Wert bei "Weight of Calibration run (20000 Steps)" ein
7. wähle die Einheit mit der du getrickelt hast, Unit Gramm / Grain
8. klicke auf "Generate Profile"
9. es wird ein neues Pulverprofil erzeugt
10. trage ein Profilname ein, am einfachsten das Pulver Kürzel, bei "Vihtavuori n140" z.B. n140
11. klicke auf Download
12. kopiere das heruntergeladene Profil in das Hauptverzeichniss der SD-Karte
13. Steckt die SD-Karte wieder in den Trickler und starte diesen neu (Strom ab / dran)
14. jetzt sollte euer neues Profil im "Profile Tab" auswählbar sein

Du kannst natürlich auch das Pulverprofil komplett selbst erstellen. Der Generator erzeugt nur eine Basis auf die man aufbauen kann.

Noch ein paar Dinge auf die man achten sollte.

Wenn man zu wenig "steps" angibt (kommt auf den Motor an der im Trickler verbaut ist) dann kann es sein der Trickler bewegt sich gar nicht.

Der "speed" sollte sich zwischen 10 und 200 befinden, sonst kann es wieder ein das der Trickler sich nicht bewegt.

Niedrigere trickel Geschwindigkeiten ("speed") bringen meist eine Höhere Pulvermenge getrickelt.

Es kann in einem Profil bei jedem Schritt eine andere Geschwindigkeit benutzt werden.
z.B. kann man am Anfang eine langsame Geschwindigkeit benutzen um viel Pulver zu fördern und am ende hohe Geschwindigkeit um nur ein Körnchen zu trickeln

Zu viele "measurements" und es kann sehr lange dauern bis ein Schritt bearbeitet ist. 
Gerade bei den anfangs Schritten kann man mit 2 Messungen gut fahren.
Gegen ende sollte man aber min. 5 Messungen durchführen lassen.

### Gramm / Grain

Wenn du die Einheit der Waage umstellt, muss auch das Pulverprofil angepasst werden.

Hierzu musst du bei jedem Schritt im Profil die "weight" auf Grain oder Gramm umrechnen / umstellen.

Wenn du bereits ein Profil in Gramm hast, dann einfach die Gramm mit 15,432 multiplizieren.

DU kannst auch für jedes Pulver jeweils für Gramm und Grain ein eigenes [Profil](https://github.com/ripper121/RoboTrickler/wiki#pulverprofil) anlegen.

Z.B. RS14Gramm.txt und RS14Grain.txt

diese kannst du dann einfach in der [config.txt](https://github.com/ripper121/RoboTrickler/wiki#konfiguration) bei "powder" umstellen.

Gramm Profil:
```
{
   "1":{
      "weight":0.001,
      "steps":3600,
      "speed":200,
      "measurements":20
   }
}
```
Umgebaut auf Grain:
```
{
   "1":{
      "weight":0.015,
      "steps":3600,
      "speed":200,
      "measurements":20
   }
}
```

### Mehrere Trickler

Über den Parameter "number" im Pulverprofil legt man fest welcher Trickler benutzt wird.

Wird "number" nicht angegeben benutzt er standardmäßig Trickler 1, um kompatibel mit den alten Profilen zu bleiben.

Statt ein 2. Trickler kann man hier auch ein Pulverfüllgerät​ mit einem Schrittmotor versehen und diesen im Profil genau so benutzen (hier kann die option "oscillate" hilfreich sein).

Pulverprofil beispiel für 2 Trickler, in den Schritten 1-5 benutzt er Trickler 2 und in den restlichen Trickler 1:​

```
​{
   "1": {
      "number": 2,
      "weight": 1,
      "steps": 2000,
      "speed": 200,
      "tolerance": 0.000,
      "alarm_threshold": 0.100,
      "measurements": 2
   },
   "2": {
      "number": 2,
      "weight": 0.5,
      "steps": 1000,
      "speed": 200,
      "measurements": 2
   },
   "3": {
      "number": 2,
      "weight": 0.25,
      "steps": 500,
      "speed": 200,
      "measurements": 2
   },
   "4": {
      "number": 2,
      "weight": 0.125,
      "steps": 250,
      "speed": 200,
      "measurements": 2
   },
   "5": {
      "number": 2,
      "weight": 0.062,
      "steps": 124,
      "speed": 200,
      "measurements": 2
   },
   "6": {
      "number": 1,
      "weight": 0.031,
      "steps": 62,
      "speed": 200,
      "measurements": 2
   },
   "7": {
      "number": 1,
      "weight": 0.015,
      "steps": 30,
      "speed": 200,
      "measurements": 2
   },
   "8": {
      "number": 1,
      "weight": 0.007,
      "steps": 14,
      "speed": 200,
      "measurements": 5
   },
   "9": {
      "number": 1,
      "weight": 0.003,
      "steps": 6,
      "speed": 200,
      "measurements": 15
   },
   "10": {
      "number": 1,
      "weight": 0.001,
      "steps": 5,
      "speed": 200,
      "measurements": 20
   }
}
```

## Firmware Update
Es gibt 2 Möglichkeiten ein Firmware Update zu machen.

1. Ihr kopiert eine update.bin in auf die SD-Karte
2. Ihr macht das Update via Webbrowser -> "FW Update"

Die neuste Firmware findet ihr hier: https://github.com/ripper121/RoboTrickler/releases

## Deserialization failed
Prüfe die config.txt und das damit verwendete Pulverprofil mit dieser Seite: https://jsonformatter.curiousconcept.com

Die Seite zeigt Formatierungsfehler in den Dateien an und korrigiert sie ggf.

# Logger

Drückt auf den "Logger Tab" um in den Logger Modus zu gehen

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/66dca116-4737-4590-a1b0-e0716063a6cd)

1. Klicke auf Start und platziere dein erste Objekt z.B. ein Projektil
2. Warte bis "Count: N Saved" auf dem Display steht
3. nehme das Projektil von der Waage und platziere es auf Position 1 in einem Brett
4. warte bis "Place next..." auf dem Display steht
5. platziere das nächste Projektil auf der Waage usw...
6. wenn du alle Projektile gewogen hast klicke auf Stop
7. öffne die Logdatei auf der SD-Karte, sie befindet sich in dem Ordner "log"
8. die Logdatei ist im CSV format abgespeichert, dies kann man mit jedem Tabellenkalkulationsprogramm öffnen z.B. Excel
9. Mit Excel (oder anderer Software) kann man sich jetzt die Projektile nach Gewicht sortieren

![log_csv](https://github.com/ripper121/RoboTrickler/assets/11836272/b8e7d66b-6321-43ba-9bc8-ed71ddbcbb47)

![log_csv_1](https://github.com/ripper121/RoboTrickler/assets/11836272/4cb057cc-315f-410c-b3a9-7f79ab68563b)

![log_csv_2](https://github.com/ripper121/RoboTrickler/assets/11836272/c3e38851-7a18-4691-ab9d-6339bb3ceb9e)

Video Anleitung:

[![youtube video](https://img.youtube.com/vi/BuMvTgufnPM/0.jpg)](https://www.youtube.com/watch?v=BuMvTgufnPM)

# Wifi (Wlan)
Um den Wifi Modus zu Aktivieren trage SSID (Wifi Name) und PSK (Wifi Password) in die "config.txt" ein.
!!! nur 2.4GHz Wifi wird unterstützt !!!

```
{
    "wifi": {
        "ssid": "Mein Wifi Name",
        "psk": "Mein Wifi Password"
    },
    "scale": {
        "protocol": "GG",
        "baud": 9600
    },
    "profile": "n135",
    "log_measurements": 10,
    "microsteps": 1,
    "beeper": "done",
    "debug_log": false
}
```
Der Trickler sollte sich dann beim Starten mit dem WIFI verbinden und dies im Display anzeigen "Connecting WIFI...".
Bei Erfolgreicher Verbindung steht auch im "Info Tab" die IP-Adresse worüber der Trickler erreichbar ist.

Je nachdem welchen Router Ihr habt, solltet ihr den Trickler jetzt über http://robo-trickler.local oder http://robo-trickler erreichen.
Wenn das nicht geht, benutzt die IP-Adresse welche im "Info Tab" erscheint und gebt diese IP dann im Browser ein, z.B. http://192.168.178.22

!!! die Website vom Trickler funktioniert nur wenn er nicht Läuft, also klickt vorher nochmal auf "Stop" !!!

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/6d1b3d82-a14a-4d59-b1f0-4ec83f4624f1)

## File Browser
Mit dem File Browser könnt ihr die Dateien auf der SD-Karte ganz bequem über den Webbrowser bearbeiten, ohne jedes mal die SD-Karte raus nehmen zu müssen. Achtung, Änderungen an der Konfiguration / Profilen wird erst nach einem Neustart übernommen. Dafür ist der Reboot Button da.

!!! Jede Änderung an einer Config Datei oder Pulverprofil wird erst nach einem Neustart des Tricklers übernommen !!!

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/e3c420b0-bd87-42ac-ae9b-8e6ad72f0107)

## Pulverprofil Generator

Hilft bei der Erstellung von Pulverprofilen

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/1f0889a2-dd43-465e-9663-53749c10e3c1)

## Config.txt Generator

Hilft bei der Erstellung und Anpassung der config.txt

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/8517fdfa-cf77-41bc-a916-02b4148f9728)

## Zielgewicht
Um das Zielgewicht zu setzen kann man http://robo-trickler.local/setValue?targetWeight=WERT aufrufen.
Also für 2.353g -> http://robo-trickler.local/setValue?targetWeight=2.353

## Reboot
Um den Trickler neu zu Starten könnt Ihr auf "Reboot" Klicken im Webbrowser

## Firmware Update
Es gibt 2 Möglichkeiten ein Firmware Update zu machen.

1. Ihr kopiert eine update.bin in auf die SD-Karte
2. Ihr macht das Update via Webbrowser -> "FW Update"

Die neuste Firmware findet ihr hier: https://github.com/ripper121/RoboTrickler/releases


# Waagen

## G&G
Es sollten alle G&G Waagen mit RS232 kompatibel sein.

Hier auch eine Empfehlung für Wiederlader direkt von G&G: https://gandg.de/download/anleitungen/Wiederlader%20Infobrosch%C3%BCre.pdf

### Einstellungen

Man sollte alle Filter aus machen und die Sensibilität auf Maximal stellen.

Falls der Gewichtswert zu sehr schwanken sollte, spielt etwas mit C1 und C2.

Anleitung für G&G Waagen: https://gandg.de/index.php/downloads

Beispiel Einstellung für die PLC100:
```
C1 - 0 Sensibilität
C2 - 0 Schwingungsfilter
C3 - 6 Baudrate (9600) oder 0 (9600 baud, stream mode), 1 (9600 baud, auto print on stable)
C4 - 27 Gerätenummer
C5 - 0 Autom. Abschaltung
C6 - 0 Belegung der Print-Taste
C7 - 0 Hinteres Display abschalten
```

### RS232 Converter

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/4a397b8c-e06e-447c-9e50-c234959e1674)


### PLC Serie
Empfehlung die G&G PLC100BC, max. 100g und 0,001g Messbereich reichen aus.
Diese habe ich selbst im Einsatz.

* https://waage-shop.com/PLC-Feinwaagen-Tischwaage-Praezisionswaagen_10
* https://www.amazon.de/PLC-Baureihe-Pr%C3%A4zisionswaage-Industriewaage-Tischwaage-Batteriebetrieb/dp/B00ZCRLPY6

### JJ-B Serie

Empfehlung die G&G JJ100B, max. 100g und 0,001g Messbereich reichen aus.
Die G&G JJ200B wurde auch schon getestet.

* https://waage-shop.com/JJ-B-Praezisionwaage-Laborwaage
* https://www.amazon.de/JJ100B-Pr%C3%A4zisionswaage-Laborwaage-Industriewaage-Tischwaage/dp/B004S5V09I

### JJ-BC
Wer es ganz genau haben will kann diese Serie bentuzen.

0,1 mg Messbereich.

* https://waage-shop.com/JJ-BC-Industrie-Analysenwaage-mit-externer-Justierung-120g-01mg-JJ124BC
* https://www.amazon.de/Industrie-Analysenwaage-Pr%C3%A4zisionwaage-Feinwaage-Laborwaage/dp/B00AQZEPZK

## Sartorius

Es sollten alle Sartorius Waagen mit RS232 kompatibel sein.

Ich habe das Übertragungsprotokoll Sartorius Balance Interface (SBI) implementiert

* SI-603A habe ich persönlich (sehr altes model, wurde noch von Denver vertrieben)

Ihr braucht ein RS232-TTL Converter mit Male Anschluss:

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/fb07bd2f-ba54-41fd-af22-c8f09cd0b43c)

### Einstellungen

DAT.PROT. - SBI

BAUD - 9600

PARITY - NONE

HANDSHK. - NONE

DATABIT - 8 BITS


KOM. AUSG. - AUTO.OHN

ABBRUCH - AUS

AUTO.ZYK - JEDER

FORMAT - 16 ZEICH.

AUTO.TARA - AUS


DEZ.ZEICH. - DEZ.PUNKT


![image](https://github.com/ripper121/RoboTrickler/assets/11836272/2763ccd4-52f9-4e05-be47-212e6be39fe4)
![image](https://github.com/ripper121/RoboTrickler/assets/11836272/ad07b19b-2c40-4f48-90c5-792e7eefb256)
![image](https://github.com/ripper121/RoboTrickler/assets/11836272/59d735af-b699-481b-b775-00e516723e08)

https://www.sartorius.com/download/492950/manual-cubis-mce-precision-balances-wmc6024-d-data.pdf

## Kern

### Einstellungen

RS232 Stecker Einstellung:

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/12f587be-d7bb-4766-b507-4f53a89fc4ee)

Kern 440-21a wurde erfolgreich getestet.

Kern PCB 100-3 wurde erfolgreich getestet.

Kern ABT-120 4NM wurde erfolgreich getestet.

Kern EG-220 3NM wurde erfolgreich getestet.

5-Pol Stecker:

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/5ded86e4-43c8-4a66-bfd4-8bf8fca7fd6b)

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/9330e2ba-fd3d-4b44-8cd4-ee5ada302e3a)

https://www.amazon.de/dp/B000LB4Q7G


[Betriebsanleitung Kern 440](https://dok.kern-sohn.com/manuals/files/German/440-BA-d-1643.pdf)

[Betriebsanleitung Kern PCB 100-3](https://www.kern-sohn.com/manuals/files/French/PCB-BA-def-1617.pdf)

Einstellungen für Kern PCB 100-3 , die Kern 440-21a hat leider keine Filter Einstellung:

![KernSettigns](https://github.com/ripper121/RoboTrickler/assets/11836272/0d9a26fe-68dd-4759-9979-cf476ec7c7a0)


## A&D

Sind Implementiert aber noch nicht getestet

Ihr braucht ein RS232-TTL Converter mit Female Anschluss:

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/c6d66575-07e2-4255-bab5-ba949c195bcc)

### Einstellungen

https://www.aandd.jp/products/manual/balances/gxa_com_de.pdf

* Stream-Modus

* Baudrate 9600

* Datenbits 8 Bits

* Parität KEINE (Datenbitlänge 8 Bits)

* Stoppbits 1 Bit

* Code ASCII  


https://www.aandd.jp/products/manual/balances/gp_de.PDF

Kapittel  9.3

*   dougt-> Prt -> 3 ( StreamerModus/ Intervallspeichermodus )  

*   dougt-> int -> 0 ( Jede Messung )  

*   dougt-> PUSE -> 0 ( Keine Pause )  


*   5iF-> bPS ->  4 ( 9600 bps )

*   5iF->btPr -> 2  (8 bits, keine)

*   5iF->t-UP ->  0 ( Keine Begrenzung )



  optional:

*   bASFnc -> Cond 0 (FAST )

*   bASFnc -> 5Pd -> 1 ( 10-mal/Sekunde )    

*   bASFnc -> Pnt -> 0 ( Punkt (.) )  



## Steinberg

SBS-LW-200A
- 2COM
- 9600 brt

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/ad7d7a08-e925-4a65-bd4b-26a1941fcecf)

Ihr braucht ein RS232-TTL Converter mit Male Anschluss:

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/fb07bd2f-ba54-41fd-af22-c8f09cd0b43c)



# Flash via USB

Lade die ZIP runter : https://github.com/ripper121/RoboTrickler/releases/latest

Entpacke sie und öffnet die flash.bat und tragt den COM Port ein, dann drückt auf Enter.

Im Geräte-Manager wird dir der Com-Port angezeigt (in meinem Fall, COM7).

Video Anleitung:

[![youtube video](https://img.youtube.com/vi/YgwGswSUJdI/0.jpg)](https://www.youtube.com/watch?v=YgwGswSUJdI)

# Hardware Aufbau

Füllt den Standfuß mit etwas schweren.
Ihr könnt z.B. Bleischrot nehmen, ich fülle ihn immer mit Gips.

Prüft vor der Montage der Lager, ob das Alurohr in die Lager passt. Sollte das nicht passen, klemmt das Aluhrohr in ein Akkuschrauber / Bohrmaschine und schleift etwas mit Sandpapier den Durchmesser des Rohres runter. Prüft regelmäßig, bis alles passt.

Macht vor der Montage der Lager einen Tropfen Sekundenkleber, an die Stelle wo die Lager sitzen werden.
Genau so an die Stelle der Moto-Kupplung in die das Alurohr rein kommt.

Trickler Körper und Standfuß werden auch miteinander verklebt.

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/73345940-74c1-419e-9a17-0448f0cc215a)

3D-Ansicht: https://a360.co/3uPOsYw


Anschluss an die Waage:

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/402d324c-5ebe-4109-9119-ce106cf7c60f)

TTL (RS232) Kabel an der Steuerung:

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/3f49355b-6205-420c-b77b-78484a10c055)

TTL Kabel am RS232-TTL Konverter:

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/a707c305-6be2-4301-aab5-92149167e254)

Motor Driver Einstellungen:

![image](https://github.com/ripper121/RoboTrickler/assets/11836272/1617481f-c859-44ee-93a6-0f5c7c211055)



