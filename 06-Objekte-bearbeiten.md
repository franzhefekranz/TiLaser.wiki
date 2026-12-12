# 6. Objekte bearbeiten

<!-- hilfe: auswahl -->
### Auswahl, Anfasser und Objektleiste

![Auswahl mit Anfassern](images/07_auswahl_anfasser.png)

Um die Auswahl erscheint ein gestrichelter Rahmen mit Anfassern:

- **Ecken ziehen:** proportional skalieren (die gegenüberliegende Ecke bleibt stehen).
- **Runder Anfasser oben ziehen:** drehen um die Mitte der Auswahl; mit **Shift** in 15°-Schritten.

In der **Objektleiste** lassen sich Werte exakt eingeben: X/Y (Mittelpunkt), Breite, Höhe (proportional),
Skalierung in %, Drehung, Spiegeln und die Ebene.

<!-- hilfe: rueckgaengig -->
### Rückgängig, Kopieren, Einfügen

| Funktion | Kürzel |
|---|---|
| Rückgängig / Wiederholen | Strg+Z / Strg+Y (oder Strg+Shift+Z) |
| Ausschneiden / Kopieren / Einfügen | Strg+X / Strg+C / Strg+V (um 10 mm versetzt) |
| An Originalposition einfügen | Strg+Shift+V |
| Duplizieren | Strg+D |

Im Menü *Bearbeiten* steht jeweils, was rückgängig gemacht wird. Es werden bis zu 60 Schritte gespeichert.

<!-- hilfe: anordnen -->
### Anordnen

Menü **Anordnen**:

| Funktion | Beschreibung |
|---|---|
| Ausrichten | Links, horizontal mittig, rechts, oben, vertikal mittig, unten – bezogen auf die Gesamtauswahl (mind. 2 Objekte) |
| Verteilen | Horizontal oder vertikal mit gleichen Abständen zwischen den Objekten (mind. 3 Objekte) |
| Spiegeln | Horizontal oder vertikal um die Mitte der Auswahl |
| 90° drehen | Strg+L (links) / Strg+R (rechts) |
| Array erstellen | Strg+Shift+A, siehe unten |
| Nesting | Strg+Shift+N, siehe [Kapitel 8](08-Nesting-Teile-automatisch-anordnen) |
| Zentrieren / An 0/0 | Auswahl in die Mitte des Arbeitsbereichs bzw. an den Nullpunkt schieben |
| Schnittreihenfolge | *Zuerst / Früher / Später / Zuletzt schneiden* (Strg+Shift+Bild↑, Strg+Bild↑, Strg+Bild↓, Strg+Shift+Bild↓) verschiebt die Auswahl in der Reihenfolge des Projekts. *Reihenfolge anzeigen* blendet die Nummern auf der Arbeitsfläche ein (nur Anzeige). Wirksam, wenn in den Maschineneinstellungen *Schnittreihenfolge: Objekt für Objekt* gewählt ist |

**Schnittreihenfolge:** Standard ist *Optimiert* – TiLaser sucht je Ebene den kürzesten Weg über alle Konturen
(innen vor außen). Mit *Objekt für Objekt* (Maschineneinstellungen) wird ein Objekt nach dem anderen in der
Reihenfolge des Projekts fertig gelasert; innerhalb eines Objekts bleibt es bei innen vor außen und kurzen Wegen.
Die Ebenen-Reihenfolge gilt in beiden Fällen weiterhin zuerst.

**Am Raster fangen:** *Ansicht → Am Raster fangen* (Strg+Shift+F). Beim Verschieben rastet die linke untere
Objektecke auf das Raster ein. Rastermaß unter *Ansicht → Rastermaß* (0,5 / 1 / 5 / 10 mm).
Beim Zeichnen rasten auch die Punkte ein.

**An Knoten fangen:** *Ansicht → An Knoten fangen* (standardmäßig an). Ein Teil **an einem Knoten greifen**
(Ecke oder Ankerpunkt, der Mauszeiger muss nahe daran sein) und ziehen: Kommt dieser Knoten in die Nähe eines
Knotens eines anderen Teils, **rastet er genau darauf ein** – ein kleines oranges Quadrat zeigt den Fangpunkt.
So legt man Teile Ecke an Ecke aneinander. Sind mehrere Teile ausgewählt, bewegen sich alle gleich mit.
Greift man das Teil nicht an einem Knoten, gilt wie bisher das Raster (falls eingeschaltet). **Alt** gedrückt
halten = ohne Fangen ziehen. Ganze Kanten legt man mit [Kanten aneinanderlegen](06-Objekte-bearbeiten#kanten-aneinanderlegen) an.

<!-- hilfe: hilfslinien -->
### Lineale, Hilfslinien und Messen

**Lineale:** Am oberen und linken Rand der Zeichenfläche zeigen Lineale die Lage in mm; die Teilung passt sich
dem Zoom an, eine rote Marke zeigt die Mausposition. Ein-/ausblenden mit *Ansicht → Lineale* (Strg+Umschalt+R).

**Hilfslinien** sind gestrichelte türkise Linien, die nur zum Ausrichten dienen und **nicht gelasert** werden.

- **Anlegen:** mit gedrückter Maustaste aus dem oberen Lineal ziehen (waagrechte Linie) oder aus dem linken
  (senkrechte Linie). Genau: *Ansicht → Hilfslinie hinzufügen…* oder *Ansicht → Hilfslinien an Auswahl* (an die
  Kanten und die Mitte der ausgewählten Teile).
- **Verschieben:** mit dem Auswahlwerkzeug an der Linie greifen (der Mauszeiger wird zum Doppelpfeil) und ziehen.
  Ist *Am Raster fangen* an, rastet die Hilfslinie am Raster ein.
- **Genau einstellen oder löschen:** Doppelklick auf die Hilfslinie. Löschen geht auch, indem man sie auf ein
  Lineal zurückzieht; *Ansicht → Alle Hilfslinien löschen* entfernt alle.
- **Fangen:** Beim Ziehen eines Teils rasten seine linke, rechte, obere oder untere Kante und seine Mitte an
  Hilfslinien ein; beim Zeichnen rasten die Punkte ein. Ausschalten mit *Ansicht → An Hilfslinien fangen*.
  Hilfslinien haben Vorrang vor dem Raster, der Knotenfang hat Vorrang vor beiden.

Hilfslinien werden mit dem Projekt gespeichert. Rückgängig ändert sie nicht.

**Messen (M):** Das Werkzeug 📏 in der Werkzeugleiste wählen und von Punkt zu Punkt ziehen. Eine orange Linie
zeigt Abstand, ΔX, ΔY und Winkel (gegen die waagrechte Achse, gegen den Uhrzeigersinn); die Werte stehen auch in
der Statuszeile. Die Endpunkte rasten an **Knoten** der Teile ein (oranges Quadrat), sonst an Hilfslinien und am
Raster. **Shift** = Winkel in 15°-Schritten. Die Messung bleibt stehen, bis man neu misst oder mit **Esc** das
Werkzeug verlässt.

<!-- hilfe: kanten-anlegen -->
### Kanten aneinanderlegen

Legt ein Teil mit einer seiner geraden Kanten bündig an die Kante eines anderen Teils – passend gedreht,
ohne Überlappung. Praktisch vor dem [Verzinken](07-Zeichnen-Formen-und-Text#fingerzinken-an-kante) oder um Teile ohne Lücke
aneinanderzusetzen.

1. *Anordnen → Kanten aneinanderlegen* (Alt+K). Die Statuszeile zeigt, was zu tun ist.
2. Mit der Maus über eine Kante des Teils fahren, das **bewegt** werden soll – die Kante wird orange
   hervorgehoben – und klicken. Sie bleibt blau markiert.
3. Die **Zielkante** am anderen Teil anklicken. Das erste Teil wird gedreht und verschoben, so dass die beiden
   Kanten genau aufeinanderliegen und die Teile nebeneinander liegen.

| Beim zweiten Klick | Ausrichtung entlang der Kante |
|---|---|
| ohne Taste | Mitten bündig |
| mit Umschalt | links bzw. unten bündig |
| mit Strg | rechts bzw. oben bündig |

Als Kante zählt das ganze gerade Stück, auch wenn es aus mehreren Punkten besteht. Bei Kurven wird nur das
kleine Stück unter der Maus genommen. Esc bricht ab, Strg+Z macht das Anlegen rückgängig.

<!-- hilfe: array -->
### Array

![Array](images/23_array.png)

- **Raster:** Spalten × Zeilen mit Abstand X/Y. *Abstand zwischen den Objekten* = Lücke, *Rastermaß* =
  Mitte-zu-Mitte-Abstand. Zeilen werden nach unten angelegt.
- **Kreis:** Anzahl (inklusive Original), Mittelpunkt, Gesamtwinkel (360° = voller Kreis) und ob die Kopien
  mitgedreht werden.

<!-- hilfe: gruppieren -->
### Gruppieren und Ebene zuweisen

![Kontextmenü](images/09_kontextmenue.png)

- **Gruppieren** (Strg+G): Mehrere Vektorobjekte werden zu einem Objekt.
- **Gruppierung aufheben** (Strg+Shift+G): Ein Objekt zerfällt in seine Teile. Eine Außenkontur bleibt dabei
  mit ihren Löchern zusammen (ein „O“ oder eine Platte mit Bohrungen). Nochmals aufheben zerlegt so ein Teil
  in einzelne Konturen.
- **Ebene zuweisen** (Rechtsklick oder *Bearbeiten*): ordnet die Auswahl einer anderen Ebene zu – auch einer
  **neuen Ebene** mit frei wählbarer Farbe. So lassen sich einzelne Teile z. B. gravieren statt schneiden.

---

<!-- hilfe: zeichnen -->

---
← [5. Dateien öffnen, importieren und exportieren](05-Dateien-öffnen-importieren-und-exportieren) · [Übersicht](Home) · [7. Zeichnen, Formen und Text](07-Zeichnen-Formen-und-Text) →
