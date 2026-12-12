# 22. Referenz: alle Menüs, Fenster und Bedienelemente

Dieses Kapitel listet jedes Menü, jeden Knopf, jedes Feld und jedes Fenster von TiLaser mit seiner
Bedeutung auf. Ausführliche Erklärungen mit Beispielen stehen in den vorigen Kapiteln; die Verweise führen
dorthin. In TiLaser öffnet **F1** genau den passenden Abschnitt (siehe [Hilfe im Programm](22-Referenz-alle-Menüs-Fenster-und-Bedienelemente#hilfe-im-programm)).

<!-- hilfe: menu-datei -->
### Menü Datei

| Menüpunkt | Taste | Funktion |
|---|---|---|
| Neu | Strg+N | Leeres Projekt anlegen. Ungespeicherte Änderungen werden vorher abgefragt |
| Projekt öffnen… | Strg+O | TiLaser-Projekt (`.tlp`) oder LightBurn-Datei (`.lbrn2`, `.lbrn`) öffnen; ersetzt das aktuelle Projekt |
| Projekt speichern | Strg+S | Unter dem bisherigen Namen speichern (beim ersten Mal wie *Speichern unter*) |
| Projekt speichern unter… | Strg+Umschalt+S | Unter neuem Namen als `.tlp` speichern |
| Auswahl als Projekt speichern… | | Nur die ausgewählten Objekte mit ihren Ebenen als eigene `.tlp`-Datei speichern |
| Importieren… | Strg+I | SVG, DXF, PDF/AI, EPS, LightBurn oder Bild zum Projekt hinzufügen ([Kapitel 5](05-Dateien-öffnen-importieren-und-exportieren)) |
| Text einfügen… | Strg+T | Text aus einer Schrift einfügen ([Text](07-Zeichnen-Formen-und-Text#text)) |
| G-Code exportieren… | Strg+E | Auftrag als `.gcode`-Datei speichern; beachtet *Ursprung* und *Nur Auswahl* |
| Als SVG exportieren… | | Alle Objekte als SVG (mm, Ebenen als Gruppen) |
| Als DXF exportieren… | | Konturen als DXF, je Ebene ein DXF-Layer (ohne Bilder) |
| Als LightBurn-Datei speichern… | | Projekt als `.lbrn2` speichern ([LightBurn-Projekte](05-Dateien-öffnen-importieren-und-exportieren#lightburn-projekte)) |
| Beenden | Strg+Q | TiLaser schließen. Läuft ein Auftrag, wird vorher gefragt (der Laser wird dann gestoppt) |

<!-- hilfe: menu-bearbeiten -->
### Menü Bearbeiten

| Menüpunkt | Taste | Funktion |
|---|---|---|
| Rückgängig | Strg+Z | Letzten Schritt zurücknehmen; der Menütext nennt den Schritt |
| Wiederholen | Strg+Y | Zurückgenommenen Schritt wiederholen |
| Ausschneiden | Strg+X | Auswahl in die Zwischenablage verschieben |
| Kopieren | Strg+C | Auswahl in die Zwischenablage kopieren |
| Einfügen | Strg+V | Aus der Zwischenablage einfügen, um 10 mm versetzt |
| An Originalposition einfügen | Strg+Umschalt+V | Einfügen an der ursprünglichen Stelle |
| Duplizieren | Strg+D | Kopie der Auswahl, um 10 mm versetzt |
| Löschen | Entf | Ausgewählte Objekte löschen |
| Alles auswählen | Strg+A | Alle Objekte auswählen |
| Gruppieren | Strg+G | Ausgewählte Vektorobjekte zu einem Objekt zusammenfassen |
| Gruppierung aufheben | Strg+Umschalt+G | In Einzelteile zerlegen; eine Außenkontur bleibt mit ihren Löchern zusammen |
| Zentrieren | | Auswahl in die Mitte des Arbeitsbereichs setzen |
| An 0/0 | | Linke untere Ecke der Auswahl an den Nullpunkt setzen |
| Ebene zuweisen | | Untermenü: Auswahl auf eine vorhandene oder eine neue Ebene verschieben |

<!-- hilfe: menu-anordnen -->
### Menü Anordnen

| Menüpunkt | Taste | Funktion |
|---|---|---|
| Links ausrichten | Strg+Umschalt+← | Linke Kanten auf die linke Kante der gesamten Auswahl |
| Horizontal mittig ausrichten | | Mittelpunkte auf eine senkrechte Linie |
| Rechts ausrichten | Strg+Umschalt+→ | Rechte Kanten bündig |
| Oben ausrichten | Strg+Umschalt+↑ | Obere Kanten bündig |
| Vertikal mittig ausrichten | | Mittelpunkte auf eine waagerechte Linie |
| Unten ausrichten | Strg+Umschalt+↓ | Untere Kanten bündig |
| Horizontal verteilen (gleiche Abstände) | | Mindestens 3 Objekte mit gleichen Lücken nebeneinander |
| Kanten aneinanderlegen | Alt+K | Erst die Kante des zu bewegenden Teils anklicken, dann die Zielkante – das Teil wird gedreht und bündig angelegt ([Kanten aneinanderlegen](06-Objekte-bearbeiten#kanten-aneinanderlegen)) |
| Vertikal verteilen (gleiche Abstände) | | Mindestens 3 Objekte mit gleichen Lücken übereinander |
| Horizontal spiegeln | | An der senkrechten Mittellinie der Auswahl spiegeln |
| Vertikal spiegeln | | An der waagerechten Mittellinie spiegeln |
| 90° nach links drehen | Strg+L | Gegen den Uhrzeigersinn um die Mitte der Auswahl |
| 90° nach rechts drehen | Strg+R | Im Uhrzeigersinn |
| Array erstellen… | Strg+Umschalt+A | Kopien als Raster oder im Kreis ([Array](06-Objekte-bearbeiten#array)) |
| Nesting (Teile anordnen)… | Strg+Umschalt+N | Teile platzsparend anordnen ([Kapitel 8](08-Nesting-Teile-automatisch-anordnen)) |
| Zentrieren, An 0/0 | | wie im Menü *Bearbeiten* |
| Schnittreihenfolge → Zuerst schneiden | Strg+Umschalt+Bild↑ | Auswahl an den Anfang der Projektreihenfolge |
| Schnittreihenfolge → Früher schneiden | Strg+Bild↑ | Einen Platz nach vorn |
| Schnittreihenfolge → Später schneiden | Strg+Bild↓ | Einen Platz nach hinten |
| Schnittreihenfolge → Zuletzt schneiden | Strg+Umschalt+Bild↓ | Ans Ende |
| Schnittreihenfolge → Reihenfolge anzeigen | | Nummern der Objekte auf der Arbeitsfläche ein-/ausblenden |

Die Schnittreihenfolge wirkt, wenn in den Maschineneinstellungen *Objekt für Objekt* gewählt ist
([Anordnen](06-Objekte-bearbeiten#anordnen)).

<!-- hilfe: menu-formen -->
### Menü Formen

| Menüpunkt | Taste | Funktion |
|---|---|---|
| Vereinigen | Strg+Umschalt+U | Ausgewählte geschlossene Formen zu einer Fläche verschmelzen |
| Abziehen (größte Form minus andere) | Strg+Umschalt+D | Von der größten Form alle anderen abziehen |
| Schnittmenge | Strg+Umschalt+I | Nur die gemeinsame Fläche behalten |
| Ausschluss (XOR) | | Alles außer den Überlappungen (benötigt pyclipper) |
| Offset… | Alt+O | Konturen versetzen ([Fenster Offset](22-Referenz-alle-Menüs-Fenster-und-Bedienelemente#fenster-offset-kontur-versetzen)) |
| Pfade verbinden / schließen… | Alt+J | Offene Linien mit gemeinsamen Endpunkten verbinden; fragt nach dem größten erlaubten Abstand der Endpunkte |

<!-- hilfe: menu-werkzeuge -->
### Menü Werkzeuge

| Menüpunkt | Taste | Funktion |
|---|---|---|
| Bild nachzeichnen… | Alt+T | Bild in Vektorkonturen umwandeln ([Bild nachzeichnen](07-Zeichnen-Formen-und-Text#bild-nachzeichnen)) |
| Lasertests → Materialtest… | | Testraster Leistung × Geschwindigkeit ([Materialtest](10-Material-Presets-und-Materialtest#materialtest)) |
| Lasertests → Fokustest… | | Besten Fokusabstand finden ([Fokustest](10-Material-Presets-und-Materialtest#fokustest)) |
| Lasertests → Zeilenabstandstest… | | Besten Zeilenabstand finden ([Zeilenabstandstest](10-Material-Presets-und-Materialtest#zeilenabstandstest)) |
| Text auf Pfad… | | Text entlang einer Kontur ([Text auf Pfad](07-Zeichnen-Formen-und-Text#text-auf-pfad)) |
| QR-Code / Barcode einfügen… | Strg+Umschalt+Q | QR-Code oder Code 128 als Gravur ([Variabler Text, QR-Code und Barcode](07-Zeichnen-Formen-und-Text#variabler-text-qr-code-und-barcode)) |
| Variable Texte… | | Startnummer und CSV-Datei für Platzhalter |
| Generatoren → Box-Generator… | Strg+Umschalt+B | Kasten mit Fingerzinken ([Box-Generator](07-Zeichnen-Formen-und-Text#box-generator)) |
| Generatoren → Zahnrad… | | Evolventen-Zahnrad, optional mit Gegenrad |
| Generatoren → Puzzle… | | Puzzle mit Rahmen |
| Generatoren → Lineal-Skala… | | Gerade Skala mit Teilstrichen und Zahlen ([Skalen](07-Zeichnen-Formen-und-Text#lineal--und-kreis-skala)) |
| Generatoren → Kreis-Skala… | | Kreisskala für Drehknöpfe, Winkelmesser, Gradscheiben |
| Muster in Fläche → Biegescharnier… | | Schnittmuster zum Biegen ([Muster in einer Fläche](07-Zeichnen-Formen-und-Text#muster-in-einer-fläche)) |
| Muster in Fläche → Lochmuster / Lüftungsgitter… | | Löcher oder Langlöcher verteilen |
| Muster in Fläche → Gravurmuster… | | Hahnentritt, Fischgrät, Waben … als Gravur |
| Intarsie… | | Einlegeteil und passende Aussparung mit Ausgleich der Schnittbreite ([Intarsie](07-Zeichnen-Formen-und-Text#intarsie)) |
| Biegescharnier zwischen zwei Kanten… | | Zwei Teile über eine Biegezone aus Radius und Winkel zu einem Teil verbinden ([Biegescharnier zwischen zwei Kanten](07-Zeichnen-Formen-und-Text#biegescharnier-zwischen-zwei-kanten)) |
| Fingerzinken an Kante… | | Zinken an der gemeinsamen Kante zweier Teile ([Fingerzinken an Kante](07-Zeichnen-Formen-und-Text#fingerzinken-an-kante)) |
| Schwalbenschwanz an Kante… | | Trapezförmige Schwalbenschwänze an der gemeinsamen Kante zweier Teile ([Schwalbenschwanz an Kante](07-Zeichnen-Formen-und-Text#schwalbenschwanz-an-kante)) |
| Puzzle-Verbindung an Kante… | | Puzzle-Nasen an der gemeinsamen Kante zweier Teile ([Puzzle-Verbindung an Kante](07-Zeichnen-Formen-und-Text#puzzle-verbindung-an-kante)) |
| Snap-Lock an Kante… | | Federnde Rastlaschen an einem Teil, Schlitze im anderen ([Snap-Lock an Kante](07-Zeichnen-Formen-und-Text#snap-lock-an-kante)) |
| Hammerverbindung an Kante… | | Zapfen mit mitgelasertem Keil, Zapfenlöcher im anderen Teil ([Hammerverbindung an Kante](07-Zeichnen-Formen-und-Text#hammerverbindung-an-kante)) |
| Knöchelscharnier an Kante… | | Scharnier zwischen zwei Boxteilen: Knöchel mit Fingerzinken, Schlitze, Stift ([Knöchelscharnier an Kante](07-Zeichnen-Formen-und-Text#knöchelscharnier-an-kante)) |
| Federverschluss an Kante… | | Schnappverschluss für einen Deckel: Zunge an einer Mäanderfeder, Aussparung mit Schulter ([Federverschluss an Kante](07-Zeichnen-Formen-und-Text#federverschluss-an-kante)) |
| Federriegel mit Haken… | | Riegel hinter der Vorderwand, Haken durch den Deckel, Mäanderfeder ([Federriegel mit Haken](07-Zeichnen-Formen-und-Text#federriegel-mit-haken)) |
| Teile nummerieren… | | Teile durchnummerieren und Nummer eingravieren, gleiche Teile gleiche Nummer ([Teile nummerieren](07-Zeichnen-Formen-und-Text#teile-nummerieren)) |
| Schablonen-Stege… | | Stege für Innenteile von Buchstaben |

<!-- hilfe: menu-ansicht -->
### Menü Ansicht

| Menüpunkt | Taste | Funktion |
|---|---|---|
| Sprache / Language | | Sprache der Oberfläche wählen; *Eigene Übersetzung anlegen / bearbeiten…* legt eine Sprachdatei an ([Kapitel 21](21-Sprache-und-Übersetzungen)) |
| Alles zeigen | Strg+0 | Zoom auf alle Objekte und das Bett |
| Werkzeugweg-Vorschau | Strg+P | Brenn- und Leerwege anzeigen ([Kapitel 13](13-Vorschau-und-Simulation)) |
| Gelaserte Bereiche markieren | | Während des Laserns mitzeichnen, was schon gelasert ist; Farbe nach Anzahl ([Gelaserte Bereiche](13-Vorschau-und-Simulation#gelaserte-bereiche)) |
| Markierung gelaserter Bereiche löschen | | Markierung zurücksetzen, z. B. bei neuem Material |
| G-Code anzeigen… | | Fenster mit dem erzeugten G-Code (sehr lange Dateien werden gekürzt angezeigt; der Export ist vollständig) |
| Am Raster fangen | Strg+Umschalt+F | Beim Verschieben und Zeichnen am Raster einrasten |
| Schrittweiten der Pfeiltasten… | | Wie weit die Pfeiltasten verschieben: klein (Strg), mittel, groß (Shift); wird gespeichert |
| An Knoten fangen | | Den gegriffenen Knoten beim Ziehen an Knoten anderer Teile einrasten (Alt = ohne Fangen) |
| Gummiband-Rahmen anzeigen | | Linie des Gummiband-Rahmens dauerhaft zeigen (wird nicht gelasert) |
| Lineale | Strg+Umschalt+R | Lineale am oberen und linken Rand ein-/ausblenden ([Lineale, Hilfslinien und Messen](06-Objekte-bearbeiten#lineale-hilfslinien-und-messen)) |
| Hilfslinien anzeigen | Strg+; | Hilfslinien ein-/ausblenden (werden nicht gelasert) |
| An Hilfslinien fangen | | Kanten und Mitte der gezogenen Teile sowie Zeichenpunkte rasten an Hilfslinien ein |
| Hilfslinie hinzufügen… | | Hilfslinie an einer genau eingegebenen Stelle |
| Hilfslinien an Auswahl | | Hilfslinien an die Kanten und die Mitte der Auswahl legen |
| Alle Hilfslinien löschen | | Entfernt alle Hilfslinien des Projekts |
| Rastermaß | | Untermenü: Rasterweite 0,5 / 1 / 5 / 10 mm |

<!-- hilfe: menu-maschine -->
### Menü Maschine

| Menüpunkt | Taste | Funktion |
|---|---|---|
| Maschineneinstellungen… | | Firmware, Arbeitsbereich, Rahmen, Rotationsachse usw. ([Fenster Maschineneinstellungen](22-Referenz-alle-Menüs-Fenster-und-Bedienelemente#fenster-maschineneinstellungen)) |
| GRBL-Einstellungen (\$\$)… | | `$`-Werte der Steuerung anzeigen und ändern ([GRBL-Einstellungen](11-Maschine-einrichten-und-verbinden#grbl-einstellungen)) |
| Makros bearbeiten… | | Eigene G-Code-Knöpfe ([Fenster Makros bearbeiten](22-Referenz-alle-Menüs-Fenster-und-Bedienelemente#fenster-makros-bearbeiten)) |
| Auftragsprotokoll… | | Liste aller Aufträge mit Kosten ([Auftragsprotokoll](12-Lasern-Rahmen-Start-Pause-Stopp-Fortsetzen#auftragsprotokoll)) |
| Weboberfläche… | | Fernbedienung im Netz ([Weboberfläche](12-Lasern-Rahmen-Start-Pause-Stopp-Fortsetzen#weboberfläche-handy-tablet-pc)) |
| Rotationsachse aktiv | | Y-Werte für die Rollen-Rotationsachse umrechnen ([Kapitel 15](15-Rotationsachse)) |
| Laser zur Auswahl fahren | | Untermenü: Kopf zur Mitte oder zu einer Ecke der Auswahl fahren (Laser aus) |
| Startpunkt auf gewählten Knoten setzen | | Im Knoten-Werkzeug: Schnitt dieser Kontur beginnt am markierten Knoten (Taste A) |
| Kamera → Kamera wählen… | | USB-Kamera oder „Bild aus Datei“ zum Ausrichten wählen |
| Kamera → Passmarken lasern | | 9 oder 4 Kreuze mit 10 % Leistung lasern ([Ausrichten](14-Kamera#ausrichten)) |
| Kamera → Kamera ausrichten… | | Bild aufnehmen und Passmarken anklicken |
| Kamera → Kamerabild aktualisieren | F5 | Neues entzerrtes Bild unter die Arbeitsfläche legen |
| Kamera → Kamerabild anzeigen | | Kamerabild ein-/ausblenden |
| Kamera → Live-Kamera | Strg+Umschalt+K | Tab *Kamera* zeigen und Live-Bild einschalten |
| Kamera → Großes Kamerafenster | | Live-Bild in eigenem Fenster |

<!-- hilfe: menu-hilfe -->
### Menü Hilfe

| Menüpunkt | Taste | Funktion |
|---|---|---|
| Bedienungsanleitung | F1 | Diese Anleitung im Hilfe-Fenster öffnen; F1 an einer Stelle des Programms öffnet den passenden Abschnitt |
| Bedienungsanleitung als PDF | | Die PDF-Fassung mit dem Standardprogramm öffnen |
| Lizenzen… | | Lizenzübersicht von TiLaser und den mitgelieferten Bibliotheken |
| Über TiLaser | | Version, Lizenz und Markenhinweis |

<!-- hilfe: kontextmenue -->
### Kontextmenü der Arbeitsfläche

Ein Klick mit der rechten Maustaste auf die Arbeitsfläche öffnet ein Menü. Mit Auswahl enthält es:
*Inhalt ändern…* (bei Texten und Codes), *Gruppieren*, *Gruppierung aufheben*, *Ausschneiden*, *Kopieren*,
*Einfügen*, *Ebene zuweisen*, *Zentrieren*, *An 0/0*, *Duplizieren*, *Array erstellen…*,
*Nesting (Teile anordnen)…*, *Auswahl als Projekt speichern…*, bei einer Kontur *Text auf Pfad…*, bei einem
Bild *Bild nachzeichnen…* und *Löschen*. Ohne Auswahl: *Einfügen*, *Importieren…*, *Text einfügen…*,
*Alles auswählen* und *Alles zeigen*. Immer dabei sind **Laser hierher fahren (X… Y…)** – fährt den Kopf genau
an die angeklickte Stelle – und mit Auswahl **Laser zur Auswahl fahren** (Mitte, Links unten, Links oben,
Rechts oben, Rechts unten).

<!-- hilfe: objektleiste -->
### Objektleiste

Die Leiste über der Arbeitsfläche zeigt die ausgewählten Objekte („Kein Objekt ausgewählt“, ein Name oder
„n Objekte ausgewählt“) und ihre Werte. Eingaben gelten sofort:

| Feld | Bedeutung |
|---|---|
| X, Y | Mittelpunkt der Auswahl in mm |
| B, H | Breite und Höhe; beim Ändern bleibt das Seitenverhältnis erhalten |
| Skal. | Skalierung in % |
| ∠ | Drehung in Grad |
| Spiegeln | Waagerecht spiegeln |
| Ebene | Ebene, auf der die Auswahl liegt („— mehrere Ebenen —“ bei gemischter Auswahl) |

<!-- hilfe: arbeitsflaeche -->
### Arbeitsfläche und Zeichenleiste

Die Arbeitsfläche zeigt das Bett mit 10-mm-Raster und dem Nullpunkt links unten (rote Ecke). Bedienung mit Maus
und Tastatur: [Maus und Tastatur auf der Arbeitsfläche](04-Die-Oberfläche#maus-und-tastatur-auf-der-arbeitsfläche). Links stehen
die Zeichenwerkzeuge ([Zeichenwerkzeuge](07-Zeichnen-Formen-und-Text#zeichenwerkzeuge)); darunter die Felder **Ecken** (Ecken für
Polygon/Stern), **★** (Stern statt Polygon) und **r** (Eckenradius für Rechtecke in mm). Oben rechts in der
Werkzeugleiste stehen **Leerwege** (Leerfahrten in der Vorschau zeigen), **▶** (Simulation abspielen), der
Schieberegler (Simulation: Zeitpunkt im Auftrag) und die Abspielgeschwindigkeit.

<!-- hilfe: tab-ebenen -->
### Tab Ebenen

| Bedienelement | Funktion |
|---|---|
| Ebenenliste | Alle Ebenen mit Farbe, Name, Modus und Werten. Häkchen = Ebene wird ausgegeben. Klick wählt die Ebene zum Bearbeiten und als Ziel für neue Formen |
| ▲ / ▼ | Ebene früher bzw. später ausführen (Schneiden sollte zuletzt kommen) |
| Farbe… | Ebenenfarbe aus der Palette mit 32 Farben wählen ([Fenster Ebenenfarbe](22-Referenz-alle-Menüs-Fenster-und-Bedienelemente#fenster-ebenenfarbe)) |
| Neu | Neue Ebene anlegen (Untermenü: Rasterbild, Schneiden / Kontur, Füllen) |
| Leere entfernen | Ebenen ohne Objekte löschen |
| **Material-Presets** | |
| Maschinenfilter | Presets nach Maschine filtern („Alle Maschinen“) |
| Presetliste | Gespeicherte Materialwerte; der Tooltip nennt Material und Herkunft |
| Anwenden | Werte des Presets auf die gewählte Ebene bzw. Unterebene übernehmen |
| Speichern… | Aktuelle Werte als eigenes Preset speichern (Name und Material / Notiz) |
| Löschen | Gewähltes Preset löschen |
| **Ebeneneinstellungen** | |
| Arbeitsgang, **+**, **−** | Hauptarbeitsgang oder Unterebene wählen, Unterebene hinzufügen bzw. entfernen ([Unterebenen](09-Ebenen-und-Laserparameter#unterebenen)) |
| Name, Modus | Name der Ebene; Modus *Schneiden / Linie*, *Füllen (Schraffur)*, *Offset-Füllung (Konturen)*, *Rasterbild* |
| Leistung max, Leistung min | Laserleistung in %; *min* nur im Graustufen-Bildmodus |
| Geschwindigkeit, Durchgänge | mm/min und Anzahl der Wiederholungen |
| Zeilenabstand, Winkel, Kreuzschraffur | Abstand und Richtung der Füll-/Bildzeilen; zweite Schraffur um 90° gedreht |
| Überlappende Objekte vereinigen | Füllen: überlappende Objekte als eine Fläche statt mit ausgesparter Überlappung |
| Bildmodus, Schwellwert, Invertieren | Rasterbild: Floyd-Steinberg, Jarvis, Stucki, Atkinson, Schwellwert, Graustufen |
| Overscan | Anlaufweg vor/nach jeder Bildzeile |
| Bidirektional | Hin und her gravieren |
| Innen vor außen | Löcher vor der Außenkontur schneiden |
| Kerf-Ausgleich | Schnittbreite in mm ([Kerf ermitteln](09-Ebenen-und-Laserparameter#kerf-ermitteln)) |
| Haltestege, Stegbreite, Stege nur an Außenkonturen | Anzahl und Breite der Haltestege je Kontur |
| Helligkeit, Kontrast, Gamma | Bildkorrektur vor dem Gravieren |
| Z-Schritt je Durchgang, Z-Versatz | Fokus-Änderungen (nur mit motorisierter Z-Achse) |
| Air Assist (M8/M9) | Luftunterstützung für diese Ebene |
| Ausgeben | wie das Häkchen in der Liste |

Ausführlich: [Kapitel 9](09-Ebenen-und-Laserparameter) und [Kapitel 10](10-Material-Presets-und-Materialtest).

<!-- hilfe: tab-verbindung -->
### Tab Verbindung

| Bedienelement | Funktion |
|---|---|
| Art | *USB / Seriell* oder *Netzwerk (TCP/Telnet)* |
| Port, ↻, Baud | Serieller Anschluss, Portliste aktualisieren, Baudrate |
| Adresse, TCP-Port | IP-Adresse und Port bei Netzwerkverbindung |
| Verbinden / Trennen | Verbindung herstellen bzw. beenden |
| Firmware | Erkannte Firmware |
| Beim Start automatisch verbinden | Mit der zuletzt erfolgreichen Verbindung beim Programmstart verbinden |
| **Maschine** | |
| ⌂ Referenzfahrt | Referenzfahrt (`$H` bzw. `G28`) |
| Entsperren | Alarm aufheben (`$X` bzw. `M999`) |
| Nullpunkt hier | Aktuelle Kopfposition als Werkstück-Nullpunkt setzen |
| Zu 0/0 fahren | Kopf zum Nullpunkt fahren |

Ausführlich: [Verbindung](11-Maschine-einrichten-und-verbinden#verbindung).

<!-- hilfe: tab-bewegen -->
### Tab Bewegen

| Bedienelement | Funktion |
|---|---|
| **Relativ** | Acht Richtungsknöpfe und ⌂ (Referenzfahrt), *Schritt (mm)* und *Vorschub* |
| **Absolut (Werkstückkoordinaten)** | X/Y eingeben, *Fahren* fährt mit ausgeschaltetem Laser dorthin |
| Aktuelle Position übernehmen | Felder mit der aktuellen Kopfposition füllen |
| **Makros** | Eigene G-Code-Knöpfe; *Bearbeiten…* öffnet [Makros bearbeiten](22-Referenz-alle-Menüs-Fenster-und-Bedienelemente#fenster-makros-bearbeiten) |

Ausführlich: [Bewegen](11-Maschine-einrichten-und-verbinden#bewegen).

<!-- hilfe: tab-konsole -->
### Tab Konsole

Zeigt alle Meldungen der Steuerung (`<<`) und gesendeten Befehle (`>>`), dazu Hinweise von TiLaser (`--`) und
Warnungen (`!!`). Unten ein Eingabefeld: G-Code- oder `$`-Befehl eingeben, Enter sendet ihn.

<!-- hilfe: tab-kamera -->
### Tab Kamera

| Bedienelement | Funktion |
|---|---|
| Kameraliste, ⟳ | Webcam wählen, Liste aktualisieren |
| ▶ Einschalten / ■ Ausschalten | Live-Bild starten bzw. beenden |
| Foto speichern, ● Video aufnehmen | Foto (JPG) bzw. Video (MP4) im Speicherort ablegen |
| Großes Fenster | Live-Bild in eigenem Fenster |
| Drehen 90° | Nur die Anzeige drehen |
| Bei Auftragsstart automatisch einschalten | Kamera startet mit jedem Auftrag |
| Jeden Auftrag als Video aufnehmen | Video je Auftrag |
| Live-Bild als Hintergrund (entzerrt, alle 2 s) | Live-Bild unter der Arbeitsfläche (nur nach dem Ausrichten) |
| Speicherort, Ordner… | Ordner für Fotos und Videos |
| **Flammenwächter** | Flammen während des Auftrags erkennen, Bei Flamme, Empfindlichkeit, Auslösen nach, Erkannte Stellen rot zeigen, Testen – siehe [Flammenwächter](14-Kamera#flammenwächter) |

Ausführlich: [Live-Kamera](14-Kamera#live-kamera).

<!-- hilfe: auftragsleiste -->
### Auftragsleiste

| Bedienelement | Funktion |
|---|---|
| Status, Position | Zustand (Bereit, Läuft, Pausiert, Fertig, Gestoppt, Alarm …) und Kopfposition |
| Rahmen | Umriss des Auftrags abfahren |
| ▶ Start | Auftrag starten (mit Sicherheitsabfrage) |
| ⏸ Pause / ▶ Fortsetzen | Anhalten bzw. weiterlaufen lassen |
| ■ Stopp | Sofortiger Abbruch |
| Fortschrittsbalken, Zeit | Prozent, Restzeit, Laufzeit / erwartete Gesamtzeit |
| Ursprung | *Absolut* oder *Aktuelle Position* mit Ankerpunkt (↙ links unten … ↗ rechts oben) |
| Nur Auswahl | Nur ausgewählte Objekte lasern bzw. umrahmen |
| Gummiband, Anzeigen | Rahmen eng um die Teile; Linie dauerhaft zeigen |
| Fortsetzen… | Abgebrochenen Auftrag ab einer Zeile fortsetzen ([Fenster Auftrag fortsetzen](22-Referenz-alle-Menüs-Fenster-und-Bedienelemente#fenster-auftrag-fortsetzen)) |

Ausführlich: [Kapitel 12](12-Lasern-Rahmen-Start-Pause-Stopp-Fortsetzen).

<!-- hilfe: fenster -->
### Fenster und Dialoge

Alle Fenster haben **OK** (übernehmen) und **Abbrechen** (verwerfen), sofern nicht anders angegeben, und einen
Knopf **Hilfe**, der den passenden Abschnitt dieser Anleitung öffnet.

<!-- hilfe: dlg-maschine -->
#### Fenster Maschineneinstellungen

Maschinenvorlage mit *Übernehmen*, Name, Firmware / Dialekt mit *Standardwerte für Firmware übernehmen*,
S-Wert bei 100 %, Laser-Ein-Befehl, *S-Wert in jeder G1-Zeile (Inline-Leistung)*, *G0 mit Vorschub F (Marlin)*
(manche Marlin-Versionen fahren G0 sonst mit dem zuletzt benutzten Vorschub), Eilgang, Arbeitsbereich Breite,
Arbeitsbereich Tiefe, Rahmen: Leistung, Rahmen: Geschwindigkeit, Air Assist an, Air Assist aus, Durchgänge
(*Bei mehreren Durchgängen jede Kontur fertig schneiden*), Doppelte Linien (*Übereinanderliegende Linien nur
einmal schneiden*), Schnittreihenfolge, *Rotationsachse (Rolle) statt Y-Achse* mit Y-Weg je Rollenumdrehung und
Rollendurchmesser, G-Code Anfang und G-Code Ende. Bedeutung der Felder: [Maschineneinstellungen](11-Maschine-einrichten-und-verbinden#maschineneinstellungen).

<!-- hilfe: dlg-text -->
#### Fenster Text einfügen

Textfeld (mehrzeilig), Schrift (Liste der installierten Schriften, „…“ wählt eine Schriftdatei), Größe (Em-Höhe;
Großbuchstaben sind etwa 70 % davon), Zeilenabstand, Zeichenabstand, Ausrichtung (Links, Zentriert, Rechts),
Ebene (vorhandene Ebene, *Neue Ebene: Füllen (gravieren)* oder *Neue Ebene: Schneiden / Kontur*).
Siehe [Text](07-Zeichnen-Formen-und-Text#text).

<!-- hilfe: dlg-gcode -->
#### Fenster G-Code

Zeigt den erzeugten G-Code nur zum Lesen. Bei sehr langen Aufträgen wird der Anfang gezeigt und vermerkt, wie
viele Zeilen noch folgen; *Datei → G-Code exportieren* speichert immer alles.

<!-- hilfe: dlg-array -->
#### Fenster Array erstellen

Art *Raster (Zeilen × Spalten)*: Spalten, Zeilen, Abstand X, Abstand Y und Bedeutung (*Abstand zwischen den
Objekten* oder *Rastermaß (Mitte zu Mitte)*). Art *Kreis*: Anzahl (inkl. Original), Mittelpunkt X,
Mittelpunkt Y, Gesamtwinkel und *Kopien mitdrehen*. Siehe [Array](06-Objekte-bearbeiten#array).

<!-- hilfe: dlg-trace -->
#### Fenster Bild nachzeichnen

Schwellwert, *Invertieren (helle Bereiche nachzeichnen)*, Glättung, Mindestgröße, Helligkeit, Kontrast, Ebene,
*Bild behalten*. Siehe [Bild nachzeichnen](07-Zeichnen-Formen-und-Text#bild-nachzeichnen).

<!-- hilfe: dlg-materialtest -->
#### Fenster Materialtest

Modus (*Gravieren (Fläche füllen)* oder *Schneiden (Kontur)*), Leistung von / bis, Spalten, Geschwindigkeit von /
bis, Zeilen, Feldgröße, Feldabstand, Zeilenabstand (Gravur), Durchgänge, Position X, Position Y, *Beschriften* mit
Beschriftung Leistung und Beschriftung Geschwindigkeit. Knöpfe: **Vorschau**, **Ins Projekt**,
**Exportieren…**, **An Laser senden**, **Schließen**. Siehe [Materialtest](10-Material-Presets-und-Materialtest#materialtest).

<!-- hilfe: dlg-offset -->
#### Fenster Offset (Kontur versetzen)

Abstand (positiv = nach außen, negativ = nach innen), *Runde Ecken* (sonst spitz), *Original behalten*
(sonst wird die Kontur ersetzt).

<!-- hilfe: dlg-passmarken -->
#### Fenster Passmarken anklicken

Zeigt das Kamerabild. Die Passmarken in der angegebenen Reihenfolge anklicken; das Mausrad zoomt.
*Zurücksetzen* löscht alle Klicks. OK ist möglich, sobald alle Marken gesetzt sind. Siehe [Ausrichten](14-Kamera#ausrichten).

<!-- hilfe: dlg-textpfad -->
#### Fenster Text auf Pfad

Text, Schrift, Größe, Ausrichtung (*Am Anfang (bei Konturen: ab oben)* oder *Mittig (bei Konturen: oben
mittig)*), Abstand (der Grundlinie von der Kontur), Versatz (entlang des Pfades), *Umdrehen (bei Konturen: innen,
unten lesbar)*, Ebene. Siehe [Text auf Pfad](07-Zeichnen-Formen-und-Text#text-auf-pfad).

<!-- hilfe: dlg-nesting -->
#### Fenster Nesting – Teile anordnen

Grundfläche (*Arbeitsbereich*, *Eigene Maße* mit X (links), Y (unten), Breite, Höhe, oder *Größtes ausgewähltes
Objekt (dessen Umriss)*), Mindestabstand, Randabstand, Drehungen (*Keine Drehung*, *0° / 180°*, *90°-Schritte*,
*45°-Schritte*, *15°-Schritte (langsam)*), Kopien je Objekt, *Kleine Teile auch in Löcher größerer Teile setzen*,
*Bei Abstand 0 bündig anlegen (gemeinsame Kanten)*, *Gründlich (mehrere Strategien, langsamer, meist dichter)*,
*Grundfläche als Rahmen einzeichnen (Ebene ohne Ausgabe)*. Nach dem Anordnen: *Platzierte speichern…*,
*Speichern und entfernen…*, *Schließen*. Siehe [Kapitel 8](08-Nesting-Teile-automatisch-anordnen).

<!-- hilfe: dlg-fokustest -->
#### Fenster Fokustest

Art (*Ohne Z-Achse: Rampe (Brett schräg legen)* oder *Mit Z-Achse: Linien in verschiedenen Höhen*), Linienlänge
bzw. Z von / Z bis und Linien, Teilstriche alle, Leistung, Geschwindigkeit, Position X/Y, *Beschriftung*.
Knöpfe wie beim Materialtest. Siehe [Fokustest](10-Material-Presets-und-Materialtest#fokustest).

<!-- hilfe: dlg-box -->
#### Fenster Box-Generator

Maße (*Innenmaße* / *Außenmaße*), Breite (X), Tiefe (Y), Höhe (Z), Materialstärke, Zinkenbreite,
Schnittbreite (Kerf), *Mit Deckel*, Leistung, Geschwindigkeit, Durchgänge, Abstand der Teile, Position X/Y,
*Teile beschriften (Boden, Vorne, …)*. Darunter das Außenmaß und Hinweise. Knöpfe wie beim Materialtest.
Siehe [Box-Generator](07-Zeichnen-Formen-und-Text#box-generator).

<!-- hilfe: dlg-zeilenabstand -->
#### Fenster Zeilenabstandstest

Zeilenabstand von / bis, Felder, Feldgröße, Leistung, Geschwindigkeit, Winkel, Position X/Y, *Beschriftung*.
Knöpfe wie beim Materialtest. Siehe [Zeilenabstandstest](10-Material-Presets-und-Materialtest#zeilenabstandstest).

<!-- hilfe: dlg-barcode -->
#### Fenster QR-Code / Barcode einfügen

Art (*QR-Code* oder *Barcode (Code 128)*), Inhalt (Platzhalter erlaubt), Kantenlänge und Fehlerkorrektur
(QR: *L – 7 % (kleinster Code)*, *M – 15 % (Standard)*, *Q – 25 %*, *H – 30 % (robust)*), Breite und Höhe
(Barcode), Ebene. Siehe [Variabler Text, QR-Code und Barcode](07-Zeichnen-Formen-und-Text#variabler-text-qr-code-und-barcode).

<!-- hilfe: dlg-variablen -->
#### Fenster Variable Texte

Nummer `{nr}` (nächster Wert), Schritt, CSV-Datei (*…* wählen, *✕* entfernen), Aktuelle Zeile, *Nach jedem
Auftrag bzw. G-Code-Export weiterzählen*. Unten die Vorschau des nächsten Auftrags.

<!-- hilfe: dlg-grbl -->
#### Fenster GRBL-Einstellungen

Tabelle mit Nr., Wert und Bedeutung aller `$`-Einstellungen. *Neu lesen* fragt die Werte erneut ab,
*Exportieren…* sichert sie als Textdatei, *Änderungen schreiben* sendet geänderte Werte (mit Rückfrage).
Siehe [GRBL-Einstellungen](11-Maschine-einrichten-und-verbinden#grbl-einstellungen).

<!-- hilfe: dlg-makros -->
#### Fenster Makros bearbeiten

Links die Liste der Makros mit **+** (neues Makro), **−** (gewähltes löschen) und **↑/↓** (Reihenfolge der
Knöpfe). Rechts für das gewählte Makro: Name, G-Code (jede Zeile wird an die Steuerung gesendet) und
Tastenkürzel (in das Feld klicken und die gewünschte Tastenkombination drücken).

<!-- hilfe: dlg-web -->
#### Fenster Weboberfläche

*Weboberfläche einschalten*, Port, PIN mit *Neue PIN*, *Aufträge aus der Ferne starten erlauben*, Adresse und
QR-Code zum Scannen. Siehe [Weboberfläche](12-Lasern-Rahmen-Start-Pause-Stopp-Fortsetzen#weboberfläche-handy-tablet-pc).

<!-- hilfe: dlg-protokoll -->
#### Fenster Auftragsprotokoll

Tabelle der Aufträge, Summenzeile, Stundensatz, Leistungsaufnahme, Strompreis, *Aufträge protokollieren*,
*Als CSV speichern…*, *Protokoll leeren…*. Siehe [Auftragsprotokoll](12-Lasern-Rahmen-Start-Pause-Stopp-Fortsetzen#auftragsprotokoll).

<!-- hilfe: dlg-generator -->
#### Fenster der Generatoren und Muster

*Biegescharnier*, *Lochmuster*, *Gravurmuster*, *Fingerzinken an Kante*, *Schablonen-Stege*, *Zahnrad* und
*Puzzle* öffnen ein Fenster mit ihren Einstellungen und einer Ebenenwahl (vorhandene Ebene oder neue Ebene).
Die Felder sind in [Muster in einer Fläche](07-Zeichnen-Formen-und-Text#muster-in-einer-fläche),
[Fingerzinken an Kante](07-Zeichnen-Formen-und-Text#fingerzinken-an-kante) und [Zahnrad, Puzzle und Schablonen-Stege](07-Zeichnen-Formen-und-Text#zahnrad-puzzle-und-schablonen-stege)
beschrieben. Die zuletzt benutzten Werte bleiben bis zum Beenden erhalten.

<!-- hilfe: dlg-farbe -->
#### Fenster Ebenenfarbe

Raster mit 32 Farben. Ein Punkt markiert Farben, die schon eine Ebene benutzt; der Tooltip nennt Nummer, Name
und Ebene. Klick wählt die Farbe.

<!-- hilfe: dlg-preset -->
#### Preset speichern

Fragt nach dem Preset-Namen und Material / Notiz. Das Preset gilt für die gewählte Maschine und erscheint
danach in der Liste *Material-Presets*.

<!-- hilfe: dlg-fortsetzen -->
#### Fenster Auftrag fortsetzen

Zeigt, nach welcher Zeile der Auftrag abgebrochen ist, und schlägt eine etwas frühere Zeile vor. Nach OK wird
noch einmal bestätigt, dass das Werkstück nicht verschoben wurde.

<!-- hilfe: dlg-startabfrage -->
#### Sicherheitsabfrage beim Start

Vor jedem Start nennt TiLaser die geschätzte Dauer, die Zahl der Zeilen, den Dialekt und Hinweise (z. B.
Objekte außerhalb des Arbeitsbereichs). *Ja* startet, *Nein* bricht ab. Bei *Rahmen* mit Laserleistung erscheint
eine eigene Abfrage.

<!-- hilfe: dlg-flamme -->
#### Meldung Flammenwächter

Erscheint, wenn der Flammenwächter auslöst: *Auftrag stoppen*, *Weiter beobachten*,
*Wächter für diesen Auftrag aus*. Siehe [Flammenwächter](14-Kamera#flammenwächter).

<!-- hilfe: dlg-sprache -->
#### Eigene Übersetzung

Fragt nach dem Sprachcode (zwei Buchstaben, z. B. fr, nl, it, pl) und legt die Sprachdatei an. Siehe
[Kapitel 21](21-Sprache-und-Übersetzungen).

<!-- hilfe: dlg-lizenzen -->
#### Fenster Lizenzen und Über TiLaser

*Über TiLaser* zeigt Version, Lizenz und Markenhinweis; *Lizenzen…* öffnet die Übersicht aller mitgelieferten
Bibliotheken mit dem Ort der vollständigen Lizenztexte.

<!-- hilfe: fenster-kamera -->
#### Großes Kamerafenster

Live-Bild in eigenem Fenster („TiLaser – Kamera“). **F11** oder Doppelklick: Vollbild, **Esc** beendet das
Vollbild. Das Fenster kann auf einen zweiten Bildschirm gezogen werden.

<!-- hilfe: hilfe -->
### Hilfe im Programm

*Hilfe → Bedienungsanleitung* (**F1**) öffnet diese Anleitung in einem eigenen Fenster:

| Bedienelement | Funktion |
|---|---|
| Inhaltsverzeichnis (links) | Klick springt zum Kapitel bzw. Abschnitt |
| ◀ / ▶ | Zurück und vor, wie im Browser |
| Inhalt | Zum Anfang der Anleitung |
| Suchfeld | Begriff eingeben, Enter sucht den nächsten Treffer, Umschalt+Enter den vorigen |
| PDF | Die PDF-Fassung öffnen |
| Online | Die Anleitung auf der Projektseite im Browser öffnen |
| Links im Text | Verweise auf andere Abschnitte springen dorthin; Internetadressen öffnen den Browser |

**Kontexthilfe:** **F1** öffnet immer den Abschnitt, der zu dem passt, was man gerade bedient:

- im geöffneten Menü: zum markierten Menüpunkt,
- über einem Knopf der Werkzeugleiste oder einem Bedienelement: zu dessen Beschreibung (die Maus darüber halten
  und F1 drücken),
- in einem Fenster: zum Abschnitt dieses Fensters – dafür hat jedes Fenster außerdem einen Knopf **Hilfe**,
- auf der Arbeitsfläche: zur Bedienung der Arbeitsfläche, in einem Tab: zu diesem Tab.

Die Anleitung erscheint in der eingestellten Sprache (Deutsch oder Englisch; andere Sprachen zeigen die
englische Fassung).

---
← [21. Sprache und Übersetzungen](21-Sprache-und-Übersetzungen) · [Übersicht](Home)
