# 9. Ebenen und Laserparameter

![Ebenen](images/05_ebenen.png)

Jede Ebene ist ein Arbeitsgang mit eigenen Parametern. Die **Reihenfolge** in der Liste ist die
Bearbeitungsreihenfolge (▲/▼). Gravuren werden automatisch vor Schnitte gesetzt – **Schneiden gehört nach
unten**, damit Teile erst herausfallen, wenn alles darauf fertig ist.

Das **Häkchen** vor einer Ebene bestimmt, ob sie ausgegeben wird. Ausgeschaltete Ebenen werden blass
dargestellt.

**Ebenenfarben:** Es gibt 32 feste Farben, mit *Farbe…* aus einem Farbfeld (8 × 4) gewählt. Ein Punkt
markiert Farben, die schon eine andere Ebene benutzt; der Tooltip nennt Nummer, Name und Ebene. Beim Import
werden die Farben der Datei auf die nächstliegende der 32 Farben abgebildet – reine Grundfarben (z. B.
Rot `#ff0000`, Blau `#0000ff`) auf die gleichnamige. Sehr ähnliche Farben landen dadurch auf derselben Ebene.

<!-- hilfe: modi -->
### Modi

| Modus | Wirkung |
|---|---|
| **Schneiden / Linie** | Der Laser fährt die Konturen ab (Schneiden oder Ritzen) |
| **Füllen (Schraffur)** | Geschlossene Flächen werden zeilenweise graviert (Löcher bleiben frei) |
| **Offset-Füllung (Konturen)** | Geschlossene Flächen werden mit Konturlinien im Zeilenabstand von außen nach innen gefüllt – weniger Hin-und-Her als Schraffur, gut für Schriften und schmale Formen |
| **Rasterbild** | Bilder werden pixelweise graviert |

<!-- hilfe: parameter -->
### Parameter

| Parameter | Modi | Beschreibung |
|---|---|---|
| Leistung max | alle | Laserleistung in % |
| Leistung min | Raster (Graustufen) | Leistung für helle Bildbereiche |
| Geschwindigkeit | alle | mm/min |
| Durchgänge | alle | Wie oft der Arbeitsgang wiederholt wird |
| Zeilenabstand | Füllen, Offset-Füllung, Raster | 0,1 mm ≈ 254 DPI; kleiner = dichter und langsamer |
| Winkel, Kreuzschraffur | Füllen | Richtung der Schraffur; zweite Schraffur um 90° gedreht |
| Überlappende Objekte vereinigen | Füllen | Aus (Standard): Überlappen sich zwei Objekte derselben Ebene, bleibt die Überlappung frei – wie bei Löchern (Even-Odd-Regel). An: überlappende Objekte werden zu einer gemeinsamen Fläche zusammengefasst. Löcher innerhalb eines Objekts (z. B. in Buchstaben) bleiben in beiden Fällen Löcher |
| Bildmodus | Raster | Floyd-Steinberg, Jarvis, Stucki, Atkinson (Dithering), Schwellwert, Graustufen |
| Schwellwert, Invertieren | Raster | |
| Helligkeit, Kontrast, Gamma | Raster | Bild vor dem Gravieren anpassen |
| Overscan | Raster | Anlaufweg vor/nach jeder Zeile gegen dunkle Ränder |
| Bidirektional | Füllen, Raster | Hin und zurück gravieren (schneller) |
| Innen vor außen | Schneiden | Löcher vor der Außenkontur schneiden, damit sich Teile nicht vorher lösen |
| **Kerf-Ausgleich** | Schneiden | Schnittbreite in mm. Außenkonturen werden um die Hälfte nach außen, Löcher nach innen versetzt – die Teile werden maßhaltig. Wichtig für Steck- und Presspassungen. Löcher, die kleiner als die Schnittbreite sind, verschwinden dabei; TiLaser meldet das beim Start als Hinweis. |
| **Haltestege** | Schneiden | Anzahl Stege je Kontur und Stegbreite. Die Teile bleiben im Material hängen und fallen nicht durch den Wabentisch. Optional nur an Außenkonturen. |
| **Anfahrweg** | Schneiden | Kurzes gerades Stück im Abfall vor jeder geschlossenen Kontur – bei Teilen von außen, bei Löchern von innen. Der Laser ist schon in Bewegung, wenn er die Kontur erreicht; die Einbrennstelle liegt im Abfall. Typisch 1–2 mm. 0 = aus |
| **Überschnitt** | Schneiden | Nach dem Umlauf läuft der Schnitt so weit über den Startpunkt hinaus. Dort, wo sich Anfang und Ende treffen, bleibt dann kein dünner Steg stehen, an dem das Teil hängt. Typisch 0,5–1 mm. 0 = aus |
| **Startpunkt an einer Ecke** | Schneiden | Geschlossene Konturen beginnen an der nächstgelegenen Ecke (Knick ab 30°) statt mitten auf einer Kante – die kleine Startmarke fällt an der Ecke kaum auf. Runde Konturen ohne Ecke und von Hand festgelegte Startpunkte bleiben, wie sie sind. |
| Z-Schritt je Durchgang | alle | Fokus nach jedem Durchgang absenken (nur mit motorisierter Z-Achse) |
| Z-Versatz | alle | Vor dieser Ebene fährt Z um den Wert (+ = höher), danach zurück – z. B. leicht defokussiert gravieren (nur mit motorisierter Z-Achse) |
| Air Assist | alle | Sendet M8/M9 (Druckluft ein/aus) |

![Raster-Ebene](images/06_ebene_raster.png)

Die Vorschau eines Bildes auf der Arbeitsfläche zeigt bereits das Ergebnis des gewählten Bildmodus.

<!-- hilfe: unterebenen -->
### Unterebenen

Mit **+** neben *Arbeitsgang* erhält eine Ebene weitere Arbeitsgänge auf **derselben Geometrie**, jeweils mit
eigenen Parametern – z. B. erst die Fläche gravieren, dann die Kontur ausschneiden. Über die Auswahl
*Arbeitsgang* wird zwischen Haupt- und Unterebenen gewechselt; **−** entfernt die gewählte Unterebene.

<!-- hilfe: kerf -->
### Kerf ermitteln

1. Ein Quadrat von genau 20 × 20 mm zeichnen und mit Kerf 0 ausschneiden.
2. Das Teil mit dem Messschieber messen, z. B. 19,82 mm.
3. Kerf = 20 − 19,82 = **0,18 mm** in die Schneid-Ebene eintragen.

---

<!-- hilfe: presets-kapitel -->

---
← [8. Nesting – Teile automatisch anordnen](08-Nesting-Teile-automatisch-anordnen) · [Übersicht](Home) · [10. Material-Presets und Materialtest](10-Material-Presets-und-Materialtest) →
