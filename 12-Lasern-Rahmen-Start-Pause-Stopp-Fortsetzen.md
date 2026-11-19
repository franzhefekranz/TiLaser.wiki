# 12. Lasern: Rahmen, Start, Pause, Stopp, Fortsetzen

Die **Auftragsleiste** rechts unten ist in jedem Tab sichtbar.

| Element | Funktion |
|---|---|
| Status / Position | Zustand der Maschine (Bereit, Läuft, Pausiert, Alarm …) und Kopfposition |
| **Rahmen** | Fährt den Umriss des Auftrags ab (mit der Rahmen-Leistung aus den Maschineneinstellungen) |
| **Gummiband** | Häkchen unter *Nur Auswahl*: Der Rahmen folgt eng den Teilen (konvexe Hülle) statt dem umschließenden Rechteck – wie ein um alle Teile gespanntes Gummiband. Bei runden oder schräg liegenden Teilen sieht man so genauer, wo gelasert wird, und der Kopf fährt nicht über leere Ecken. Die abgefahrene Linie wird auf der Arbeitsfläche einige Sekunden orange gestrichelt angezeigt. Mit dem Häkchen **Anzeigen** daneben (oder *Ansicht → Gummiband-Rahmen anzeigen*) bleibt sie dauerhaft eingeblendet und folgt beim Verschieben den Teilen – bei *Nur Auswahl* nur den ausgewählten. Die Linie ist reine Anzeige und wird nie gelasert. Beide Einstellungen bleiben gespeichert |
| **▶ Start** | Erzeugt den G-Code und startet nach einer Sicherheitsabfrage (mit geschätzter Dauer und Hinweisen) |
| **⏸ Pause / Fortsetzen** | Hält an bzw. setzt fort (GRBL: Feed-Hold `!` / `~`). Bei Marlin/Smoothie sendet TiLaser sofort `M5` – die Steuerung fährt die schon gepufferten Bewegungen noch zu Ende, der Laser brennt danach aber nicht im Stillstand weiter; beim Fortsetzen wird er wieder eingeschaltet |
| **■ Stopp** | Sofortiger Abbruch (GRBL: Soft-Reset); danach ggf. *Entsperren*. Bei Marlin/Smoothie sofort `M410` (Quickstop), `M5` und der Befehl *Luft aus* |
| Fortschritt und Zeit | Während des Laserns: Balken mit Prozent und **Restzeit** („noch ~4:12“), daneben **bisherige Laufzeit / erwartete Gesamtzeit** (z. B. „3:05 / ~7:17“, Minuten:Sekunden, ab einer Stunde Stunden:Minuten:Sekunden). Die erste Schätzung kommt aus Weg und Vorschub jeder G-Code-Zeile; sobald ein Teil gelasert ist, wird sie an das tatsächliche Tempo der Maschine angepasst (Beschleunigung, langsamere Ecken). Pausen zählen nicht mit. Nach dem Ende steht die tatsächliche Dauer da, in der Konsole zusammen mit der ursprünglichen Schätzung. *Fertig* meldet TiLaser erst, wenn die Maschine wirklich steht: bei GRBL, sobald sie nach der letzten Zeile *Idle* meldet, bei Marlin/Smoothie über ein angehängtes `M400` (wartet auf das Ende aller Bewegungen) |
| **Ursprung** | *Absolut*: Koordinaten wie auf der Arbeitsfläche. *Aktuelle Position*: der gewählte **Ankerpunkt** (z. B. links unten) des Auftrags liegt dort, wo der Laserkopf gerade steht – praktisch zum Positionieren per Jog |
| **Nur Auswahl** | Nur die ausgewählten Objekte lasern bzw. umrahmen |
| **Fortsetzen…** | Nach Stopp, Alarm oder Verbindungsabbruch ab einer wählbaren Zeile weitermachen |

**Fortsetzen:** TiLaser merkt sich, bis zu welcher Zeile die Steuerung den Auftrag bestätigt hat. Weil die
Steuerung einige Befehle im Voraus puffert, wird standardmäßig etwa 15 Zeilen früher begonnen – kurze Stücke
werden dabei doppelt gelasert. Position, Vorschub, Leistung und Air Assist werden wiederhergestellt, ebenso ein
Fokus-Versatz der Z-Achse (Z-Versatz der Ebene, Absenken je Durchgang). Verstellt der Auftrag Z, fragt TiLaser,
ob der Kopf noch auf der Höhe beim Abbruch steht oder der Fokus neu auf die Ausgangshöhe eingestellt wurde.
**Das Werkstück darf dazwischen nicht verschoben worden sein.**

---


<!-- hilfe: weboberflaeche -->
### Weboberfläche (Handy, Tablet, PC)

Unter *Maschine → Weboberfläche…* lässt sich TiLaser über den Browser eines anderen Geräts im selben Netz
beobachten und bedienen – z. B. vom Handy, wenn TiLaser auf dem Raspberry Pi am Laser läuft, oder vom
Arbeitsplatz-PC aus der Nachbarecke. TiLaser selbst muss dafür laufen.

| Einstellung | Wirkung |
|---|---|
| Weboberfläche einschalten | Startet den Webserver (bleibt auch nach einem Neustart von TiLaser an) |
| Port | Standard 8080 |
| PIN | Wird im Browser abgefragt. Die Anmeldung gilt bis zu 24 Stunden, endet aber, wenn TiLaser neu startet oder dieser Dialog mit OK geschlossen wird. Nach 10 falschen Eingaben ist die Anmeldung 5 Minuten gesperrt. Die PIN ist Pflicht und muss mindestens 4 Zeichen haben; ist sie leer oder kürzer, erzeugt TiLaser eine neue. Aufrufe über fremde Rechnernamen (statt IP-Adresse oder eigenem Rechnernamen) werden abgewiesen – das schützt vor Webseiten, die den Browser auf TiLaser umleiten |
| Aufträge aus der Ferne starten erlauben | Zeigt einen Knopf *Auftrag starten*, der das aktuell geöffnete Projekt mit den Einstellungen der Auftragsleiste startet. Standardmäßig aus |

Der Dialog zeigt die Adresse (z. B. `http://192.168.1.20:8080/`) und einen QR-Code, den man mit der
Handykamera scannt. Die Seite zeigt:

- Zustand, Position, Fortschritt als „abbrennenden“ Holzstreifen, Laufzeit und Restzeit
- das Live-Kamerabild (etwa ein Bild pro Sekunde, wenn die Kamera in TiLaser läuft)
- Knöpfe **Pause/Fortsetzen** und **Stopp** (mit Rückfrage), optional *Auftrag starten*
- die letzten Zeilen der Konsole
- eine rote Meldung mit Ton und Vibration, wenn der [Flammenwächter](14-Kamera#flammenwächter) auslöst

Auf dem Handy steht alles untereinander, auf dem PC (ab etwa 900 Pixel Breite) ist das Kamerabild groß
links und die Bedienung rechts; dort gilt außerdem **Leertaste** = Pause/Fortsetzen und **Esc** = Stopp.

> Nur im eigenen Netz verwenden und **keine Portfreigabe im Router** einrichten. Unter Windows fragt die
> Firewall beim ersten Start, ob TiLaser im privaten Netz erreichbar sein darf – das mit *Zulassen*
> bestätigen. Auch mit Weboberfläche gilt: den Laser nie unbeaufsichtigt lassen.

<!-- hilfe: auftragsprotokoll -->
### Auftragsprotokoll

*Maschine → Auftragsprotokoll…* zeigt alle Aufträge: Start, Dauer, Ergebnis (fertig, gestoppt, Alarm …),
Art (Auftrag oder Testmuster), Projektdatei, Ebenen mit Leistung und Geschwindigkeit, ob über die
Weboberfläche gestartet wurde, ein Flammenalarm und die Kosten. Darunter stehen die Summen.

Für die **Kosten** drei Werte eintragen (0 = nicht berechnen):

- *Stundensatz* – z. B. Abnutzung der Laserdiode und Maschine oder die eigene Arbeitszeit
- *Leistungsaufnahme* – Laser, Absaugung und Luftpumpe zusammen in Watt
- *Strompreis* je kWh

Kosten = Laufzeit × Stundensatz + Laufzeit × Leistungsaufnahme × Strompreis (Pausen zählen nicht mit).
Das Protokoll ist die Datei `auftraege.csv` im Einstellungsordner (siehe Kapitel 19), mit Semikolon
getrennt, so dass Excel und LibreOffice sie direkt öffnen. *Als CSV speichern…* legt eine Kopie ab,
*Protokoll leeren…* löscht alle Einträge. Rahmenfahrten werden nicht protokolliert; das Protokollieren
lässt sich im selben Dialog ausschalten.

<!-- hilfe: vorschau -->

---
← [11. Maschine einrichten und verbinden](11-Maschine-einrichten-und-verbinden) · [Übersicht](Home) · [13. Vorschau und Simulation](13-Vorschau-und-Simulation) →
