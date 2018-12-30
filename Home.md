#   Welcome to the SpidyPy wiki!

## Projekt: SpidyPy
### Projektbeschreibung:
* Raspberry Pi, egal welcher, oder ein ESP32 steuert die Abläufe (Bewegung) des Spidies.
* Das Programm ist in Python geschrieben. Später sollte es auch direkt auf dem ESP32 mit Micro-Python laufen.
* Die 3D Druckvorlagen sind von Thingiverse.com. Zu finden https://www.thingiverse.com/thing:1009659
* Die Hardware und die Software wird selber **hier** entwickelt!
* Als Servo-Controller dient der **PCA9685**. Dieses macht die Verdrahtung einfacher. Zur Zeit gibt es keine Lötarbeiten!

### Software:
Die Python Startdatei ist **SpidyPy.py**
Im selben Verzeichnis müssen sich auch diese folgenden Dateien befinden:
* **Drag_and_Drop_Listbox.py** Hilfsklasse für das Verschieben in einer Listbox
* **JsonIO.py** Hilfsklasse für die JSON-Dateien
* **LegsMinMax.json** JSON-Datei, hier werden die Minimal- und Maximal-Werte für die Slider gelesen
* **PCA9685.py** Treiber für den gleichnamigen Servocontroller
* **SpiderDefaults.py** legt LegsMinMax.json wenn nicht vorhanden an, oder liest diese Datei
* **SpidyPy.py** Hauptdatei, hiermit wird das Prg. gestartet
* **TrialPCA01.py** Hier wird entschieden ob das Prg. mit Hardware läuft
* * **/posi** Unterordner für Bewegungen 
* * /posi/**SpidyHoch0.json** bewegt den Roboter nach oben
* * /posi/**SpidyRunter0.json** bewegt den Roboter nach unten

Weitere Dateien:
* **.gitignor** ist auf Visual Studio, Visual Studio Code, PyCharm und andere angepasst.
* **SpidyPy.pyproj** Projektdatei für Visual Studio
### Entwicklungsstand: Beta-Phase
Die Entwicklung ist noch in der Beta-Phase!
Das Programm läuft ersteinmal, aber der Spidy leider noch nicht.
Er kann sich zwar bewegen, aber es fehlt ihm noch die Kraft um selber aufzustehen.

### Raspberry Pi oder LINUX ich denke auch MAC OS
* Achtung, es könnte sein, dass sich die Namen der Dateien ändern oder dass neue dazukommen!
* Mit Hardware funktioniert es nur auf einem Raspberry mit dem Benutzer 'pi'!

Den Arbeitsordner erzeugen mit:
```
mkdir SpidyPy
```

Mit 'cd' in den Arbeitsordner wechseln.
```
cd SpidyPy
```

Einzelne Dateien von GitHub holen:
Hier aber nur die gebraucht werden, beim ersten Mal alle. 
```
wget https://raw.githubusercontent.com/rzstaaken/SpidyPy/master/SpidyPy/Drag_and_Drop_Listbox.py
wget https://raw.githubusercontent.com/rzstaaken/SpidyPy/master/SpidyPy/JsonIO.py
wget https://raw.githubusercontent.com/rzstaaken/SpidyPy/master/SpidyPy/LegsMinMax.json
wget https://raw.githubusercontent.com/rzstaaken/SpidyPy/master/SpidyPy/PCA9685.py
wget https://raw.githubusercontent.com/rzstaaken/SpidyPy/master/SpidyPy/SpiderDefaults.py
wget https://raw.githubusercontent.com/rzstaaken/SpidyPy/master/SpidyPy/SpidyPy.py
wget https://raw.githubusercontent.com/rzstaaken/SpidyPy/master/SpidyPy/TrialPCA01.py
```
Unterordner im Arbeitsordner erzeugen:
```
mkdir posi
```
In den Ordner gehen:
```
cd posi
```
Die beiden Positionen von GitHub holen:
```
wget https://raw.githubusercontent.com/rzstaaken/SpidyPy/master/SpidyPy/posi/SpidyHoch0.json
wget https://raw.githubusercontent.com/rzstaaken/SpidyPy/master/SpidyPy/posi/SpidyRunter0.json
```
Wieder zurück mit:
```
cd ..
```
Programm starten:
```
python3 SpidyPy.py
```

### Python-Version soll >= V3.5
Auf dem neuen Raspbian Image November 2018 ist schon Python V3.5.3 drauf. Nur wenn das Python kleiner V3.5 ist, sollte das neue Python installiert werden!

### **Raspberry Pi** Nur installieren wenn Python kleiner V3.5 ) Um Python V3.66 auf dem Raspberry Pi zu installieren
Besser und schneller ist ein neues Image ab November 2018 zu installieren!
* Ein Python-Update ist nicht zu empfehlen. Es dauert je nach Version und Anzahl der RPi-Kerne zu viel zu lange! Bei mir dauerte es einmal 5 Stunden!

### Verdrahtung

![spidyfritzing](https://user-images.githubusercontent.com/45656660/50423228-feff5e80-0852-11e9-9438-3ec955f7c028.PNG)

Die Fritzing-Library für den PCA9685 gibt es bei GitHub

https://github.com/adafruit/Fritzing-Library/blob/master/parts/retired/PCA9685%2016x12-bit%20PWM%20Breakout.fzpz

einfach download drücken!
