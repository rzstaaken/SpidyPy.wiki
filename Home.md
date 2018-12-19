#   Welcome to the SpidyPy wiki!

## Projekt: Spidy
### Funktion:
* Raspberry Pi, egal welcher, oder ein ESP32 steuert die Abläufe (Bewegung) des Spidies.
* Das Programm ist in Python geschrieben. Später sollte es auch auf dem ESP32 mit Micro-Python laufen.
* Die 3D Druckvorlagen sind von Thingiverse.com. Zu finden https://www.thingiverse.com/thing:1009659
* Die Hardware und die Software wird selber **hier** entwickelt!
* Als Servo-Controller dient der **PCA9685**. Dies macht die Verdrahtung einfach. Zur Zeit gibt es keine Lötarbeiten!

### Software:
Die Python Startdatei ist **SpidyPy.py**
Die .gitignor ist auf Visual Studio, Visual Studio Code, PyCharm und andere angepasst.
### Entwicklungsstand: Beta-Phase
Die Entwicklung ist noch in der Beta-Phase!
Das Programm läuft ersteinmal, aber der Spidy leider noch nicht.
Er kann sich zwar bewegen, aber es fehlt ihm noch die Kraft um selber aufzustehen.

### Raspberry Pi oder LINUX ich denke auch MAC OS

* (Auf dem RPi noch nicht getestet!)

* (Achtung, es könnte sein, dass die Namen sich ändern oder dass neue dazukommen!)

* (Mit Hardware funktioniert es nur auf einem Raspberry mit dem Benutzer 'pi'!)

Den Arbeitsordner erzeugen mit:
```
rkdir SpidyPy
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
wget https://github.com/rzstaaken/SpidyPy/blob/master/SpidyPy/posi/SpidyHoch0.json
wget https://github.com/rzstaaken/SpidyPy/blob/master/SpidyPy/posi/SpidyRunter0.json
```
Wieder zurück mit:
```
cd ..
```
Programm starten:
```
python3 SpidyPy.py
```

### Auf dem neuen Raspbian Image ist schon Python V3.5.3 drauf. Nur wenn das Python kleiner V3.5 ist, sollte das neue Python installiert werden!
### (Nur installieren wenn kleiner V3.5 ) Um Python V3.66 auf dem Raspberry Pi zu installieren

```
https://tecadmin.net/install-python-3-6-ubuntu-linuxmint/
```

Gesamte Anleitung befolgen. Die Installation dauert ca. 0,5 Stunden.

