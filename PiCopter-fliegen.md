# Man benötigt folgende Teile
* Zusammengebauter PiCopter
* LiPo
* PS3-Kontroller
* Externen PC mit WLAN und SSH
* Geduld

# Fliegen
* LiPo auf der unteren Verbindungsplatte mit Klettband befestigen und die Kontakte verbinden
* ESCs piepen laut, Pi bootet (erkennbar an Aktivitätsleuchte)
* Nach einiger Wartezeit SSH-Verbindung aufbauen
* Die Dokumente liegen in /home/pi/picopter (Befehl `cd /home/pi/picopter`): Nun in der Konsole `python3 picopter.py --debug` eingeben (erfahrene Nutzer können --debug auch weglassen. Dies startet lediglich die grafische Oberfläche)
* Die TUI-Übersicht zeigt nun folgendes:
    * Geschwindikeit der vier Motoren in %
    * Accel-Werte
    * Gyro-Werte
    * Aktivierte Funktionen
* Zum Starten den Start-Button drücken
* Im Anschluss den Throttle-Button ganz eindrücken und wieder loslassen: Die ESCs Piepen gemeinsam einmal laut
* Nun kann geflogen werden. Es wird empfohlen den PiCopter zuerst zu Kallibrieren. Hierfür die Kallibrierungsbuttons nutzen
* Um das Fliegen zu unterbrechen Start-Button erneut drücken
* Um das Fliegen abzubrechen und das Programm zu beenden Abbruchtaste drücken

**Die Standard Button-Belegung ist im Folgenden aufgelistet**

Steuerkreuz: Kallibrierung Nicken/Rollen

LO/RO:       Kallibrierung Gieren

RU:          Throttle (Gasweg)

Select:      Kallibrierung der Sensoren (Immer nur in Nulllage ausführen)

PS-Button:   Abbruchtaste

Start:       Start-Button

Viereck:     Accel/Gyro umschalten

Joystick L:  Nicken/Rollen

