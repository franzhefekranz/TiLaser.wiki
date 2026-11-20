# 4. Die Oberfläche

![Hauptfenster](images/01_hauptfenster.png)

| Bereich | Inhalt |
|---|---|
| **Menüleiste** | Datei, Bearbeiten, Anordnen, Formen, Werkzeuge, Ansicht, Maschine, Hilfe |
| **Werkzeugleiste** (oben) | Neu, Öffnen, Speichern, Importieren, Text, Alles zeigen, Vorschau, Simulation, Export, Gruppieren und Anordnen |
| **Objektleiste** (darunter) | Eigenschaften des ausgewählten Objekts |
| **Zeichenwerkzeuge** (links) | Auswählen, Rechteck, Ellipse, Polygon/Stern, Linie, Knoten |
| **Arbeitsfläche** (Mitte) | Bett mit 10-mm-Raster, Nullpunkt links unten (rote Ecke) |
| **Seitenleiste** (rechts) | Tabs *Ebenen*, *Verbindung*, *Bewegen*, *Konsole*, *Kamera* |
| **Auftragsleiste** (rechts unten) | Status, Position, Rahmen, Start, Pause, Stopp, Ursprung, Nur Auswahl, Fortsetzen, Gummiband |
| **Statusleiste** (unten) | Mausposition in mm, Auftragsgröße, geschätzte Dauer, Zeilenzahl |

**Hilfe:** *Hilfe → Bedienungsanleitung* oder **F1** öffnet diese Anleitung im Programm – F1 springt dabei direkt zu dem Abschnitt, der zum gerade benutzten Menüpunkt, Fenster oder Bedienelement passt ([Hilfe im Programm](22-Referenz-alle-Menüs-Fenster-und-Bedienelemente#hilfe-im-programm)). Kapitel 22 beschreibt jedes Bedienelement einzeln.

Die Werkzeugleisten zeigen Symbole. Zeigt man mit der Maus darauf, erscheinen Name und Tastenkürzel; die
Menüs verwenden dieselben Symbole.

![Werkzeugleiste](images/02_werkzeugleiste.png)

#### Werkzeugleiste oben

Von links nach rechts:

| Symbol | Funktion | Beschreibung | Taste |
|:------:|------------------|------------------------------------------------------------|--------------|
| ![Neu](images/icon_new.png) | **Neu** | Leeres Projekt anlegen | Strg+N |
| ![Öffnen](images/icon_open.png) | **Öffnen** | Projekt öffnen (TiLaser `.tlp` oder LightBurn `.lbrn2`) | Strg+O |
| ![Speichern](images/icon_save.png) | **Speichern** | Projekt speichern | Strg+S |
| ![Importieren](images/icon_import.png) | **Importieren** | SVG, DXF, PDF/AI, EPS, LightBurn oder Bild hinzufügen | Strg+I |
| ![Text](images/icon_text.png) | **Text** | Text aus einer Schrift einfügen | Strg+T |
| ![Alles zeigen](images/icon_fit.png) | **Alles zeigen** | Ansicht so zoomen, dass alle Objekte und das Bett sichtbar sind | Strg+0 |
| ![Vorschau](images/icon_toolpath.png) | **Vorschau** | Werkzeugweg-Vorschau ein/aus: Brennwege in Ebenenfarbe, Leerfahrten gestrichelt (daneben *Leerwege* zum Ausblenden) | Strg+P |
| ![Simulation](images/icon_play.png) | **Simulation** | Auftrag als Animation abspielen (in der Vorschau). Daneben: Schieberegler für den Zeitpunkt und Abspielgeschwindigkeit 1×–500×. Während des Abspielens wird das Symbol zu Pause |  |
| ![G-Code exportieren](images/icon_laser.png) | **G-Code exportieren** | Auftrag als `.gcode`-Datei speichern | Strg+E |
| ![Gruppieren](images/icon_group.png) | **Gruppieren** | Ausgewählte Objekte zu einem Objekt zusammenfassen | Strg+G |
| ![Gruppierung aufheben](images/icon_ungroup.png) | **Gruppierung aufheben** | Gruppe bzw. importierte Datei in Einzelteile zerlegen | Strg+Shift+G |
| ![Zentrieren](images/icon_center.png) | **Zentrieren** | Auswahl in die Mitte des Arbeitsbereichs setzen |  |
| ![An 0/0](images/icon_origin.png) | **An 0/0** | Auswahl mit der linken unteren Ecke an den Nullpunkt setzen |  |
| ![Duplizieren](images/icon_duplicate.png) | **Duplizieren** | Kopie der Auswahl, um 10 mm versetzt | Strg+D |
| ![Löschen](images/icon_delete.png) | **Löschen** | Ausgewählte Objekte löschen | Entf |

#### Zeichenwerkzeuge links

| Symbol | Funktion | Beschreibung | Taste |
|:------:|------------------|------------------------------------------------------------|--------------|
| ![Auswählen](images/icon_select.png) | **Auswählen** | Objekte anklicken, mit Rahmen auswählen, verschieben; Anfasser zum Skalieren und Drehen | V |
| ![Rechteck](images/icon_rect.png) | **Rechteck** | Rechteck aufziehen. Shift: Quadrat, Strg: von der Mitte aus. Eckenradius im Feld *r* unten | R |
| ![Ellipse](images/icon_ellipse.png) | **Ellipse** | Ellipse aufziehen. Shift: Kreis, Strg: von der Mitte aus | E |
| ![Polygon/Stern](images/icon_polygon.png) | **Polygon/Stern** | Vieleck aufziehen; Eckenzahl im Feld darunter, ★ macht einen Stern | P |
| ![Linie/Polylinie](images/icon_line.png) | **Linie/Polylinie** | Punkte anklicken; Doppelklick oder Enter beendet, Klick auf den Startpunkt schließt die Form; mit gedrückter Umschalttaste (Shift) nur waagrecht oder senkrecht | L |
| ![Knoten bearbeiten](images/icon_node.png) | **Knoten bearbeiten** | Punkte und Kurvenanfasser ziehen; Doppelklick auf eine Linie fügt einen Punkt ein, Entf löscht ihn | N |

Esc schaltet jederzeit zurück zu *Auswählen*.

![Objektleiste](images/03_objektleiste.png)

<!-- hilfe: maus -->
### Maus und Tastatur auf der Arbeitsfläche

| Aktion | Bedienung |
|---|---|
| Zoomen | Mausrad (zur Mausposition hin) |
| Ansicht verschieben | Mittlere Maustaste oder rechte Maustaste **ziehen**, Bildlaufleisten |
| Seitlich scrollen | Shift+Mausrad oder Touchpad seitwärts wischen |
| Hoch/runter scrollen | Strg+Mausrad |
| Kontextmenü | Rechte Maustaste **klicken** |
| Auswählen | Klicken; mehrere mit Strg+Klick oder Rahmen aufziehen: **nach rechts** gezogen (von oben links) werden nur Objekte ausgewählt, die ganz im Rahmen liegen, **nach links** gezogen (von unten rechts) alle, die der Rahmen berührt. Mit Strg oder Shift kommt die Rahmenauswahl zur bestehenden Auswahl hinzu |
| Verschieben | Ziehen, oder Pfeiltasten (1 mm, mit Shift 10 mm, mit Strg 0,1 mm – einstellbar unter *Ansicht → Schrittweiten der Pfeiltasten…*) |
| Alles zeigen | Strg+0 |
| Löschen | Entf |

Dateien können direkt aus dem Explorer bzw. Dateimanager auf die Arbeitsfläche gezogen werden.

---

<!-- hilfe: dateien -->

---
← [3. Schnellstart: das erste Werkstück](03-Schnellstart-das-erste-Werkstück) · [Übersicht](Home) · [5. Dateien öffnen, importieren und exportieren](05-Dateien-öffnen-importieren-und-exportieren) →
