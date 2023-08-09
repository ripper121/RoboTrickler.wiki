# Erste Schritte

1. Verbinde die Steuereinheit mit der Waage via RS-232 Stecker
2. Verbinde die Steuereinheit mit dem Trickler
3. Stelle sicher das sich die SD-Karte in der Steuereinheit befindet
4. Verbinde die Steuereinheit mit dem Netzteil

Jetzt sollte der Robo-Trickler mit einem standard Pulverprofiel starten.

# Die Config Datei
```
{
   "wifi":{
      "ssid":"",
      "psk":""
   },
   "scale":{
      "protocol":"GUG",
      "baud":9600
   },
![configGenerator](https://github.com/ripper121/RoboTrickler/assets/11836272/ac55b1f8-fdbc-4e57-9825-8d24f9ac4fe4)

   "mode":"trickler",
   "log_measurements":10,
   "powder":"calibrate",
   "beeper":"done",
   "arduino_ota":false
}
```
* wifi
  * ssid <- Trage hier dein Wifi Name ein, nur 2.4GHz wird unterstützt!
  * psk  <- Trage hier dein Wifi Password ein
* scale
  * potocol <- zur Zeit werden G&G Waage "GUG" und Satorius (Denver) Waagen "SBI" unterstützt
  * baud <- die Geschwindigkeit mit der die Waage Daten per RS-232 überträgt
* mode <- Es gibt 2 Modie, 1. Trickler Modus ("trickler") und 2. Logger Modus ("logger")
* log_measurements <- Wie viele Messungen im "Logger Modus" durchgeführt werden müssen, damit der Wert in die CSV Datei geschrieben wird
* powder <- der Name des Pulverprofiels, wenn der Dateiname "MeinPulver.txt" ist, muss hier "MeinPulver" eingetragen werden
* beep <- Es gibt 3 Modies, 1. Wenn der Trickler fertig ist soll es Piepen ("done"), 2. Beim drücken auf den Touchscreen ("button"), 3. Beides ("both")
* arduino_ota <- nur zum entwickeln, hier wird der Arduino OTA modus an gestellt "true" oder "false" aus

# Pulverprofiel Aufbau

Beispiel N135 Pulverprofiel mit 10 Schritten:
```
{
   "1": {
      "weight": 1,
      "steps": 2000,
      "speed": 200,
      "measurements": 2
   },
   "2": {
      "weight": 0.5,
      "steps": 1000,
      "speed": 200,
      "measurements": 2
   },
   "3": {
      "weight": 0.25,
      "steps": 500,
      "speed": 200,
      "measurements": 2
   },
   "4": {
      "weight": 0.125,
      "steps": 250,
      "speed": 200,
      "measurements": 2
   },
   "5": {
      "weight": 0.062,
      "steps": 124,
      "speed": 200,
      "measurements": 2
   },
   "6": {
      "weight": 0.031,
      "steps": 62,
      "speed": 200,
      "measurements": 2
   },
   "7": {
      "weight": 0.015,
      "steps": 30,
      "speed": 200,
      "measurements": 2
   },
   "8": {
      "weight": 0.007,
      "steps": 14,
      "speed": 200,
      "measurements": 5
   },
   "9": {
      "weight": 0.003,
      "steps": 6,
      "speed": 200,
      "measurements": 15
   },
   "10": {
      "weight": 0.001,
      "steps": 2,
      "speed": 200,
      "measurements": 20
   }
}
```
* "ZAHL" <- Nummer des Schrittes, es sind 1 bis 32 Schritte möglich, muss aufsteigend nummeriert sein
* weight <- das Gewicht bei dem dieser Schritt ausgeführt wird
* steps <- Schritte die der Trickler ausführen soll (360 = 1 Umdrehung)
* speed <- Geschwindigkeit mit dem der Trickler sich dreht
* measurements <- Messungen die durchgeführt werden müssen bis zum nächsten Trickel

# Pulverprofiel erstellen

Zum erstellen eines eigenen Pulverprofiels wird das "calibrate" Profiel benutzt, welches sich in der calibrate.txt befindet

calibrate.txt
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

Das "calibrate" Profiel dreht den Trickler 10x mit der Geschwindigkeit von 200.

Um das "calibrate" Profiel zu benutzen, tragen wir dieses in die config.txt ein
```
{
   "wifi":{
      "ssid":"",
      "psk":""
   },
   "scale":{
      "protocol":"SBI",
      "baud":9600
   },
   "mode":"trickler",
   "log_measurements":10,
   "powder":"calibrate",
   "beeper":"done",
   "arduino-ota":true
}
```

Bitte nicht einfach kopieren, sondern passt eure config.txt bei dem Eintrag powder an -> "powder":"calibrate".

1. wenn das erfolgt ist stellt beim Gewicht was getrickelt werden soll 3 Gram ein
2. jetzt drückt auf Start
3. wenn ihr den Trickler Tank erst frisch mit Pulver aufgefüllt habt, lasst den Trickler mindestens 5x laufen, damit das Trickler rohr richtig gefüllt ist
4. notiert euch wie viel der Trickler bei einem Durchgang (10 Umdrehungen) getrickelt hat
5. öffnet die configGenerator.html von der SD Karte (oder im Webbrowser wenn der Trickler mit Wifi verbunden ist)



6. tragt auf der configGenerator.html den notierten Wert bei "Weight for 3600 steps (in grams):" ein
7. falls ihr die calibrate.txt Geschwindigkeit angepasst habt, tragt diese bei "Stepper Speed:" ein
8. klicke auf "Generate Configuration"
9. es wird ein neues Pulverprofiel erzeugt
10. erstelle auf der SD-Karte eine neue Profieldatei "PULVERNAME.txt" z.B. "RS52.txt"
11. kopiere das neue Pulverprofiel vom configGenerator in die erstellte Profieldatei und speicher diese ab
12. bearbeite die config.txt und trage bei powder dein neue Profiel ein, !ohne! Dateiendung. Profieldatei "RS52.txt" -> "powder":"RS52"

```
{
   "wifi":{
      "ssid":"",
      "psk":""
   },
   "scale":{
      "protocol":"SBI",
      "baud":9600
   },
   "mode":"trickler",
   "log_measurements":10,
   "powder":"RS52",
   "beeper":"done"
}
```