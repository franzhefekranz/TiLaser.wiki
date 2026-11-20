# 7. Zeichnen, Formen und Text

<!-- hilfe: zeichenwerkzeuge -->
### Zeichenwerkzeuge

![Zeichenwerkzeuge](images/04_zeichenwerkzeuge.png)

| Werkzeug | Taste | Bedienung |
|---|---|---|
| Auswählen | V | Standard. Rahmen nach rechts ziehen = nur ganz umschlossene Objekte, nach links ziehen = alle berührten Objekte |
| Rechteck | R | Aufziehen. Shift = Quadrat, Strg = vom Mittelpunkt aus. Eckenradius im Feld unter den Werkzeugen. |
| Ellipse | E | Aufziehen. Shift = Kreis, Strg = vom Mittelpunkt aus. |
| Polygon/Stern | P | Aufziehen. Eckenzahl im Feld darunter, ★ = Stern. |
| Linie/Polylinie | L | Punkte anklicken. Doppelklick oder Enter beendet, Klick auf den Startpunkt schließt die Form, Esc bricht ab. Mit gedrückter Umschalttaste (Shift) verläuft das nächste Segment nur waagrecht oder senkrecht – je nachdem, in welche Richtung die Maus weiter vom letzten Punkt entfernt ist. |
| Knoten | N | Knotenbearbeitung, siehe unten |

Neue Formen landen auf der gerade im Tab *Ebenen* gewählten Ebene. Mit **Esc** geht es zurück zum Auswahlwerkzeug.

<!-- hilfe: knoten -->
### Knotenbearbeitung

![Knotenbearbeitung](images/08_knoten.png)

Mit dem Knotenwerkzeug (N) ein Objekt anklicken. Die Knoten erscheinen als Quadrate, der ausgewählte rot.
Am ausgewählten Knoten erscheinen die **Kurven-Anfasser** (Kreise).

| Aktion | Bedienung |
|---|---|
| Knoten verschieben | Ziehen |
| Kurve formen | Anfasser ziehen. Glatte Knoten bleiben glatt; mit **Alt** wird nur ein Anfasser bewegt (Ecke). |
| Knoten einfügen | Doppelklick auf die Kontur |
| Knoten löschen | Entf |
| Segment in Kurve umwandeln | C (Segment nach dem ausgewählten Knoten) |
| Segment in Linie umwandeln | L |
| Knoten glätten | S |
| Pfad auftrennen | B (geschlossene Kontur öffnen bzw. offene Linie teilen) |
| **Startpunkt setzen** | A (oder *Maschine → Startpunkt auf gewählten Knoten setzen*): Am ausgewählten Knoten beginnt der Schnitt dieser Kontur; TiLaser wählt den Startpunkt dann nicht mehr selbst. Bei offenen Linien geht das an einem der beiden Enden. Mit Kerf-Ausgleich oder Haltestegen wählt TiLaser den Startpunkt weiterhin selbst |

Kurven aus SVG, PDF, DXF, Schriften und den Zeichenwerkzeugen bleiben echte Bézierkurven mit wenigen Knoten.

<!-- hilfe: formen -->
### Formen kombinieren

Menü **Formen** (mindestens zwei geschlossene Vektorobjekte auswählen):

| Funktion | Ergebnis |
|---|---|
| Vereinigen (Strg+Shift+U) | Gemeinsamer Umriss aller Formen |
| Abziehen (Strg+Shift+D) | Größte Form minus alle anderen (z. B. Platte minus Ausschnitte) |
| Schnittmenge (Strg+Shift+I) | Nur der überlappende Bereich |
| Ausschluss (XOR) | Alles außer den Überlappungen |
| Offset (Alt+O) | Konturen um einen Abstand nach außen (+) oder innen (−) versetzen, eckig oder rund |
| Pfade verbinden / schließen (Alt+J) | Offene Linien mit gemeinsamen Endpunkten verbinden und schließen – nützlich nach DXF-Importen |

![Offset](images/24_offset.png)

<!-- hilfe: text -->
### Text

![Text einfügen](images/21_text.png)

*Datei → Text einfügen* (Strg+T): Text (mehrzeilig), Schrift (alle installierten TrueType-/OpenType-Schriften
oder eine Datei über „…“), Größe in mm, Zeilen- und Zeichenabstand, Ausrichtung und Ebene. Neue Ebenen für
Text sind standardmäßig **Füllen** (Gravur) oder **Schneiden/Kontur**. Den Inhalt eines eingefügten Textes
ändert man später per Rechtsklick → *Inhalt ändern…*.

<!-- hilfe: variabler-text -->
### Variabler Text, QR-Code und Barcode

Texte und Code-Inhalte dürfen **Platzhalter** enthalten, die vor jedem Auftrag eingesetzt werden:

| Platzhalter | Ergebnis |
|---|---|
| `{nr}` | fortlaufende Nummer, z. B. `17`; `{nr:03}` mit führenden Nullen: `017` |
| `{datum}` / `{zeit}` | Tagesdatum `18.11.2026` / Uhrzeit `14:05`; außerdem `{jahr}`, `{monat}`, `{tag}` |
| `{Spaltenname}` | Wert aus der aktuellen Zeile einer CSV-Datei, z. B. `{Name}` |

*Werkzeuge → Variable Texte…* legt Startnummer und Schrittweite fest, wählt eine CSV-Datei (erste Zeile =
Spaltennamen, Trennzeichen `;` oder `,`) und die aktuelle Zeile. Mit *Nach jedem Auftrag bzw. G-Code-Export
weiterzählen* erhöht TiLaser die Nummer und geht zur nächsten CSV-Zeile, sobald ein Auftrag fertig ist –
für Seriennummern, Namensschilder oder Etiketten. Die Vorschau zeigt immer die nächsten Werte.

*Werkzeuge → QR-Code / Barcode einfügen…* (Strg+Shift+Q) erzeugt einen **QR-Code** (Kantenlänge,
Fehlerkorrektur L/M/Q/H, auch Umlaute und Adressen) oder einen **Barcode Code 128** (Breite, Höhe; Zeichen
ASCII 32–126) als Gravur auf einer Füll-Ebene. Der Inhalt darf Platzhalter enthalten, z. B.
`https://example.com/teil/{nr:05}`. Für zuverlässiges Scannen einen kleinen Zeilenabstand (höchstens ein Viertel
der Modulbreite) und einen hellen Rand um den Code lassen und vor einer Serie mit dem Handy testen.

<!-- hilfe: text-auf-pfad -->
### Text auf Pfad

![Text auf Pfad](images/22_text_auf_pfad.png)

Kontur auswählen (Kreis, Bogen, Wellenlinie …) → *Werkzeuge → Text auf Pfad* oder Rechtsklick.
Bei geschlossenen Konturen steht der Text außen und ist oben mittig lesbar; mit **Umdrehen** innen und unten.
*Abstand* = Abstand der Schrift von der Kontur, *Versatz* = Verschiebung entlang der Kontur.

<!-- hilfe: nachzeichnen -->
### Bild nachzeichnen

![Bild nachzeichnen](images/25_nachzeichnen.png)

Ein Bild auswählen → *Werkzeuge → Bild nachzeichnen* (Alt+T). Aus dunklen Bereichen werden geschlossene
Konturen, z. B. um ein Logo zu schneiden.

| Einstellung | Wirkung |
|---|---|
| Schwellwert | Pixel dunkler als dieser Wert werden zur Fläche |
| Invertieren | Helle Bereiche nachzeichnen |
| Glättung | Größer = weniger Punkte, glattere Kanten |
| Mindestgröße | Kleinere Flecken werden ignoriert |
| Helligkeit / Kontrast | Bild vorher anpassen |
| Bild behalten | Sonst wird das Bild durch die Konturen ersetzt |

<!-- hilfe: box -->
### Box-Generator

*Werkzeuge → Generatoren → Box-Generator…* (Strg+Umschalt+B) erzeugt einen Kasten mit Fingerzinken: Boden, vier
Wände und optional einen Deckel. Die Teile werden zusammengesteckt und bei Bedarf verleimt.

| Einstellung | Wirkung |
|---|---|
| Maße | *Innenmaße* (der Inhalt muss hineinpassen, z. B. eine Platine) oder *Außenmaße* |
| Breite, Tiefe, Höhe | Größe in X, Y und Z |
| Materialstärke | Vorher mit dem Messschieber messen. Sperrholz „3 mm“ ist oft 2,7 oder 3,2 mm dick, und schon 0,2 mm Unterschied machen die Zinken zu locker oder zu stramm |
| Zinkenbreite | Gewünschte Breite; das Programm verteilt eine ungerade Zahl gleich breiter Zinken auf jede Kante |
| Schnittbreite (Kerf) | Wird als Kerf der neuen Ebene „Box“ eingetragen. Größer = strammer. Für eine Presspassung etwa 0,02–0,05 mm über der gemessenen Schnittbreite (siehe [Kerf ermitteln](09-Ebenen-und-Laserparameter#kerf-ermitteln)) |
| Mit Deckel | Ohne Häkchen entsteht eine oben offene Schale |
| Leistung, Geschwindigkeit, Durchgänge | Werte für die Ebene „Box“; am einfachsten danach im Ebenen-Tab ein Preset anwenden |
| Teile beschriften | Graviert „Boden“, „Vorne“ usw. mit wenig Leistung auf die Teile (Ebene „Box-Beschriftung“) |

*Vorschau* zeigt den Werkzeugweg, *Ins Projekt* legt die Teile als einzelne Objekte an. Danach lassen sie sich
verschieben, mit [Nesting](08-Nesting-Teile-automatisch-anordnen) platzsparend anordnen oder um Löcher,
Lüftungsschlitze und Gravuren ergänzen (z. B. mit *Formen → Abziehen*). Die Zinken bleiben dabei unverändert.

Tipp: Erst eine kleine Probe-Box (z. B. 40 × 30 × 20 mm) schneiden und die Passung prüfen, dann den Kerf anpassen.

<!-- hilfe: muster -->
### Muster in einer Fläche

![Biegescharnier, Lochmuster, Zinken, Zahnräder, Puzzle und Schablone](images/muster_generatoren.png)

Unter *Werkzeuge → Muster in Fläche* füllt TiLaser eine **ausgewählte geschlossene Kontur** (z. B. ein
Rechteck oder die Umrisslinie eines Teils, auch mit Löchern). Das Ergebnis ist ein neues Objekt; die
Kontur selbst bleibt unverändert und wird wie gewohnt ausgeschnitten.

**Biegescharnier** – versetzte Schnittlinien, mit denen sich Sperrholz biegen lässt (Living Hinge).

| Einstellung | Wirkung |
|---|---|
| Art | *Normal* (gerade Schlitze), *Dreifach versetzt* (weicher) oder *Wellenschlitze* (weicher, dekorativ), siehe unten |
| Schlitzlänge, Steg | Länge der Schnitte und der stehen bleibenden Stege dazwischen |
| Abstand der Reihen | Kleiner = biegsamer, aber zerbrechlicher. 3-mm-Sperrholz: etwa 1,5 mm |
| Abstand zum Rand | Abstand der Schlitze zum Rand (siehe unten) |
| Richtung der Schlitze | 0° = waagerecht; die Biegeachse liegt parallel zu den Schlitzen |

Das Muster ist symmetrisch: Die Reihen liegen mittig in der Fläche, und jede Reihe ist links und rechts
gleich aufgebaut. Die beiden äußeren Reihen und jede zweite Reihe dazwischen halten den *Abstand zum Rand*
ein. Die Reihen dazwischen sind um eine halbe Teilung versetzt: Ihre Stege liegen genau in der Mitte der
Schlitze der Nachbarreihen, und sie laufen bis an den Rand durch. Damit jede Reihe aufgeht, wird die
Schlitzlänge minimal angepasst. In runden oder schrägen Flächen richtet sich jede Reihe nach ihrer eigenen
Breite.

Wie weich das Scharnier wird, hängt von den Holzstreifen zwischen den Reihen ab: Sie verdrehen sich beim
Biegen zwischen den Stegen. Je länger das freie Stück und je schmaler der Streifen, desto weicher.

![Die drei Arten des Biegescharniers](images/scharnier_arten.png)

- **Normal** – gerade Schlitze, jede Reihe um eine halbe Teilung versetzt (wie oben beschrieben). Jede
  Reihe ist spiegelsymmetrisch.
- **Dreifach versetzt** – jede Reihe ist um eine drittel Teilung gegen die vorige versetzt. Die Stege
  benachbarter Reihen liegen dadurch weiter auseinander, und die Streifen können sich auf längerer Strecke
  verdrehen: spürbar weicher, aber noch formstabil – gut für Boxdeckel und runde Ecken. Auch hier halten
  die äußeren Reihen und jede zweite den Randabstand ein. Weil eine Drittelteilung nicht spiegelbar ist,
  ist das Muster punktsymmetrisch zur Mitte (um 180° gedreht sieht es gleich aus).
- **Wellenschlitze** – Aufbau wie *Normal*, aber die Schlitze sind Wellen (Höhe 40 % des Reihenabstands,
  zwei Wellen je Teilung). Alle Wellen laufen parallel, sodass der Abstand zwischen den Reihen erhalten
  bleibt. Die längeren Streifen verteilen die Spannung besser, das Holz bricht seltener; dafür dauert das
  Lasern etwas länger. Ebenfalls punktsymmetrisch.

**Lochmuster / Lüftungsgitter** – Kreise, Sechsecke, Quadrate oder Langlöcher, als Raster oder versetzt
(Waben). Es werden nur ganze Löcher gesetzt, die mit dem Randabstand vollständig in der Fläche liegen –
ideal für Lüftungsgitter in Gehäusewänden.

**Gravurmuster** – Flächenmuster auf einer Füll-Ebene:

![Gravurmuster](images/muster_gravur.png)

*Größe* ist der Rapport (Wiederholung), *Fuge* der Abstand zwischen den Elementen (Rauten, Punkte, Waben,
Ziegel, Wellen), *Drehung* dreht das Muster. Hahnentritt und Fischgrät sind wie beim Stoff aus kleinen
Quadraten aufgebaut.

<!-- hilfe: biegezone -->
### Biegescharnier zwischen zwei Kanten

*Werkzeuge → Biegescharnier zwischen zwei Kanten…* verbindet zwei Teile über eine **Biegezone** zu einem
Teil – z. B. Boden und Wand eines Gehäuses mit runder Ecke. Die Länge der Biegezone berechnet TiLaser aus
**Radius und Winkel**.

1. Werkzeug aufrufen und die **Kante des ersten Teils** anklicken – dieses Teil wird gedreht und
   verschoben (die Kante wird beim Darüberfahren orange markiert, die erste gewählte blau).
2. Die **Kante des zweiten Teils** anklicken, an die die Biegezone anschließen soll.
3. Im Dialog Radius, Winkel und Materialstärke eingeben, dazu die Einstellungen des Schnittmusters.

TiLaser legt das erste Teil so, dass seine Kante der anderen im Abstand der Biegelänge gegenüberliegt (Mitten
bündig), füllt den Streifen dazwischen und vereinigt alles zu **einem Teil**. Der Streifen bekommt das
[Biegescharnier-Muster](07-Zeichnen-Formen-und-Text#muster-in-einer-fläche); die Schlitze laufen parallel zu den Kanten. Löcher und
Gravuren beider Teile bleiben erhalten. *Bearbeiten → Rückgängig* stellt die beiden Teile wieder her.

![Biegescharnier zwischen zwei Kanten: vorher und nachher](images/biegezone_kanten.png)

| Einstellung | Wirkung |
|---|---|
| Biegeradius (innen) | Innenradius der Biegung |
| Biegewinkel | Um wie viel Grad gebogen wird (90° = rechtwinklige Ecke, 180° = Kehre) |
| Materialstärke | Biegelänge = Winkel × (Radius + halbe Materialstärke), gemessen in der Mitte des Materials – z. B. 90° bei 10 mm Radius und 3 mm Material: 18,1 mm |
| Art, Schlitzlänge, Steg, Abstand der Reihen | Wie beim [Biegescharnier](07-Zeichnen-Formen-und-Text#muster-in-einer-fläche) in einer Fläche |
| Abstand zum Rand | Abstand der geschlossenen Schlitzreihen von den Enden der Biegezone |

Die Biegezone ist so breit, wie sich die beiden Kanten nach dem Ausrichten überdecken. Sind die Kanten
verschieden lang, steht das längere Teil seitlich über.

<!-- hilfe: fingerzinken -->
### Fingerzinken an Kante

Verzinkt zwei beliebige Teile miteinander – z. B. eine selbst gezeichnete Rückwand mit einem Boden: Das
eine Teil bekommt Zinken, das andere genau passende Aussparungen. So geht es:

1. Die beiden Teile so hinlegen, dass die zu verbindenden **Kanten aufeinanderliegen** (gleiche Linie,
   überlappend). Am einfachsten mit [Kanten aneinanderlegen](06-Objekte-bearbeiten#kanten-aneinanderlegen) (Alt+K).
2. Beide Teile auswählen → *Werkzeuge → Fingerzinken an Kante…*
3. Unter **Zinken an** wählen, welches Teil die Zinken bekommt; die Liste nennt beide Teile mit ihrer Lage
   (z. B. „Boden (unten)“).

![Ineinandergreifend und Eckverbindung](images/zinken_arten.png)

| Einstellung | Wirkung |
|---|---|
| Art | **Ineinandergreifend: ein Teil mit Zinken, das andere mit Aussparungen** (Standard): Die Zinken ragen um die Materialstärke über die Kante hinaus, das Gegenstück bekommt an denselben Stellen gleich tiefe Aussparungen. So wie die Teile liegen, füllen die Zinken die Aussparungen lückenlos (Bild links); die gemeinsame Linie wird nur einmal geschnitten. Für eine 90°-Ecke zeichnet man das Teil mit den Zinken um die Materialstärke kürzer. **Eckverbindung: beide Teile mit versetzten Aussparungen, Außenmaße bleiben**: wie beim Box-Generator – beide Teile behalten ihr Außenmaß und bekommen abwechselnd Aussparungen (Bild rechts). Flach nebeneinander bleiben Lücken; erst um 90° gedreht greifen sie ineinander |
| Zinken an | Teil, das die Zinken bekommt (bei *Eckverbindung*: Teil, dessen äußere Zinken stehen bleiben) |
| Materialstärke | Tiefe der Zinken/Aussparungen |
| Zinkenbreite | Gewünschte Breite; auf der Kante wird eine ungerade Anzahl gleich breiter Zinken verteilt |
| Dogbone-Durchmesser | Rundet jede **Innenecke** mit einem kleinen Kreis frei („Hundeknochen“), damit eckige Zinken ganz hineinpassen – wichtig bei dickem Material, starker Kegelform des Strahls oder beim Fräsen. 0 = aus |
| Toleranz | Wie weit die Kanten auseinanderliegen dürfen und trotzdem als „berührend“ gelten |
| Alle gemeinsamen Kanten | Sonst wird nur die längste gemeinsame Kante bearbeitet |

Kurven der Teile werden dabei in feine Linienzüge umgewandelt. Für die Passung den Kerf-Ausgleich der Ebene
nutzen ([Kerf ermitteln](09-Ebenen-und-Laserparameter#kerf-ermitteln)).

<!-- hilfe: puzzle-verbindung -->
### Puzzle-Verbindung an Kante

Verbindet zwei Teile, die **flach Kante an Kante** liegen, mit runden Nasen wie bei Puzzleteilen – z. B. um
eine Platte, die größer als die Arbeitsfläche ist, aus zwei Teilen zusammenzusetzen, oder für Schilder und
Spiele. Der Hals jeder Nase ist schmaler als ihr Kopf, deshalb lassen sich die Teile in der Ebene nicht
auseinanderziehen.

1. Die beiden Teile so hinlegen, dass die zu verbindenden **Kanten aufeinanderliegen** – am einfachsten mit
   [Kanten aneinanderlegen](06-Objekte-bearbeiten#kanten-aneinanderlegen) (Alt+K).
2. Beide Teile auswählen → *Werkzeuge → Puzzle-Verbindung an Kante…*
3. Unter **Nasen an** wählen, welches Teil die Nasen bekommt; das andere bekommt genau passende Aussparungen.

![Puzzle-Verbindung: Nasen an einem Teil und abwechselnd](images/puzzle_verbindung.png)

| Einstellung | Wirkung |
|---|---|
| Nasen an | Teil, das die Nasen bekommt (bei *abwechselnd*: Teil mit der ersten Nase) |
| Nasengröße (Kopfdurchmesser) | Durchmesser des runden Kopfes. Der Hals ist 60 % so breit, die Nase ragt etwa 1,15 × Kopfdurchmesser über die Kante – so tief muss auch das andere Teil mindestens sein |
| Anzahl je Kante | 0 = automatisch: etwa alle 2,5 Kopfdurchmesser eine Nase, gleichmäßig verteilt |
| Nasen abwechselnd an beiden Teilen | Die Nasen sitzen abwechselnd am einen und am anderen Teil (Bild rechts) – hält auch bei Zug in beide Richtungen quer zur Kante gleich gut |
| Spiel | Abstand zwischen Nase und Aussparung (je zur Hälfte an beiden Teilen). Positiv = lockerer, negativ = strammer. Der Laser schneidet selbst schon etwas Material weg (Kerf); bei Sperrholz passt meist 0 oder ein leicht negativer Wert, siehe [Kerf ermitteln](09-Ebenen-und-Laserparameter#kerf-ermitteln) |
| Toleranz | Wie weit die Kanten auseinanderliegen dürfen und trotzdem als „berührend“ gelten |
| Alle gemeinsamen Kanten | Sonst wird nur die längste gemeinsame Kante bearbeitet |

Ist ein Teil an der Kante zu schmal für die Nasen oder passen nicht so viele Nasen auf die Kante, meldet
TiLaser das und ändert nichts. Kurven der Teile werden in feine Linienzüge umgewandelt. Für die Puzzle-Teile
eines ganzen Bildes gibt es den [Puzzle-Generator](07-Zeichnen-Formen-und-Text#zahnrad-puzzle-und-schablonen-stege).

<!-- hilfe: snap-lock -->
### Snap-Lock an Kante

Steckverbindung **im rechten Winkel ohne Leim und Schrauben**: Das eine Teil bekommt Laschen aus zwei
federnden Zungen mit kleinen Haken, das andere passende rechteckige Schlitze. Beim Durchstecken werden die
Zungen zusammengedrückt, auf der Rückseite rasten die Haken ein. Zum Lösen die Zungen mit den Fingern
zusammendrücken. Typisch für Gehäuse, Boxen und Halterungen.

1. Die beiden Teile so hinlegen, dass die zu verbindenden **Kanten aufeinanderliegen** – am einfachsten mit
   [Kanten aneinanderlegen](06-Objekte-bearbeiten#kanten-aneinanderlegen) (Alt+K). Die Kante des einen Teils wird später an die
   Fläche des anderen gesteckt.
2. Beide Teile auswählen → *Werkzeuge → Snap-Lock an Kante…*
3. Unter **Laschen an** wählen, welches Teil die Laschen bekommt.

TiLaser setzt die Laschen an die Kante, schneidet die Schlitze in das andere Teil und schiebt das Teil mit
den Laschen anschließend etwas weg, damit sich nichts überlappt (die Statusleiste nennt den Weg).

![Snap-Lock: Teile wie erzeugt und eingerastet im Schnitt](images/snap_lock.png)

| Einstellung | Wirkung |
|---|---|
| Laschen an | Teil, das die Laschen bekommt; das andere bekommt die Schlitze |
| Materialstärke | Dicke des Materials (beide Teile). Die Haken sitzen knapp darüber, die Schlitze sind so breit |
| Laschenbreite | Breite einer Lasche (beide Zungen und der Federschlitz zusammen) |
| Anzahl je Kante | 0 = automatisch: etwa eine Lasche je 4 Laschenbreiten, gleichmäßig verteilt |
| Haken (seitlicher Überstand) | Wie weit jeder Haken seitlich übersteht. Mehr = hält fester, lässt sich schwerer stecken. Muss zusammen kleiner sein als Federschlitz + Spiel, sonst kommen die Zungen nicht durch |
| Federschlitz | Breite des Schlitzes zwischen den beiden Zungen. Er reicht etwas in das Teil hinein, damit die Zungen länger und weicher federn |
| Spiel | Luft im Schlitz und unter den Haken |
| Abstand der Schlitze zur Kante | Wie weit die Schlitze vom Rand des anderen Teils entfernt sind – das Teil mit den Laschen steht später genau dort |
| Toleranz | Wie weit die Kanten auseinanderliegen dürfen und trotzdem als „berührend“ gelten |
| Alle gemeinsamen Kanten | Sonst wird nur die längste gemeinsame Kante bearbeitet |

**Tipps:** Die Federwirkung hängt stark vom Material ab – Sperrholz und Acryl (spröde!) vorher mit einem
Probestück testen. Bei Acryl kleine Haken (0,3–0,5 mm) und einen breiteren Federschlitz wählen. Passen die
Schlitze nicht in das andere Teil (zu schmal oder zu nah am Rand), meldet TiLaser das und ändert nichts.

<!-- hilfe: hammerverbindung -->
### Hammerverbindung an Kante

Zapfenverbindung **im rechten Winkel ohne Schrauben und Leim** nach der „Hammer Joint“-Zeichnung von
Jiskar Schmitz (Lasersheets, frei verwendbar): Das eine Teil bekommt Zapfen mit einem sich verjüngenden
Schlitz, das andere passende Zapfenlöcher. Der **Keil wird direkt im Schlitz mitgelasert** und hängt nur an
zwei kurzen Stegen; er steht über den Zapfen hinaus.

**Zusammenbau:** Zapfen durch das Loch stecken und den Keil mit dem Hammer einschlagen. Die Stege brechen,
der Keil rutscht in den engen Teil des Schlitzes und drückt die beiden Zapfenhälften im Loch auseinander –
die Verbindung klemmt. Danach ist der Keil bündig mit dem Zapfen, der seinerseits minimal übersteht
(*Überstand des Zapfens*) und bündig geschliffen werden kann. Die Verbindung lässt sich nicht mehr
zerstörungsfrei lösen.

1. Die beiden Teile so hinlegen, dass die zu verbindenden **Kanten aufeinanderliegen** – am einfachsten mit
   [Kanten aneinanderlegen](06-Objekte-bearbeiten#kanten-aneinanderlegen) (Alt+K).
2. Beide Teile auswählen → *Werkzeuge → Hammerverbindung an Kante…*
3. Unter **Zapfen an** wählen, welches Teil die Zapfen bekommt.

TiLaser setzt Zapfen samt Keil an die Kante, schneidet die Löcher in das andere Teil und schiebt das Teil mit
den Zapfen etwas weg, damit sich nichts überlappt.

![Hammerverbindung: Teile wie erzeugt, Zapfen mit Keil und Stegen, eingeschlagen im Schnitt](images/hammerverbindung.png)

| Einstellung | Wirkung |
|---|---|
| Zapfen an | Teil, das die Zapfen bekommt; das andere bekommt die Zapfenlöcher |
| Materialstärke | Dicke des Materials (beide Teile); das Zapfenloch ist so breit plus *Spiel*, der Zapfen so lang plus *Überstand* |
| Zapfenbreite | Länge des Zapfenlochs (bewährt: 20 mm). Der Zapfen selbst ist um das *Übermaß* breiter |
| Anzahl je Kante | 0 = automatisch: etwa ein Zapfen je 3 Zapfenbreiten, gleichmäßig verteilt |
| Überstand des Zapfens | So weit steht der Zapfen über das Gegenstück hinaus (zum Bündigschleifen) |
| Keilüberstand vor dem Einschlagen | So weit ragt der Keil über den Zapfen – das ist auch der Weg, den er beim Einschlagen in den Schlitz rutscht. Die Originalzeichnung verwendet für alle Stärken 10 mm |
| Spreizung durch den Keil | Um so viel ist der Keil oben breiter als der Schlitz an der Zapfenspitze (gesamt). Mehr = fester, aber höhere Bruchgefahr |
| Länge der Haltestege | Die zwei Stege links und rechts, an denen der Keil hängt (5 mm unter der Zapfenspitze). Zu lang = lässt sich schwer einschlagen, zu kurz = Keil fällt beim Lasern heraus |
| Schlitztiefe in das Teil | Wie tief Keilschlitz und Entlastungsschlitze unter die Kante reichen (Original: 20 mm) |
| Entlastungsschlitze | Keilförmige Schlitze links und rechts neben dem Zapfen (oben so breit, unten spitz). Sie machen die Zapfenhälften beweglich. 0 = keine |
| Übermaß des Zapfens (Breite) | So viel ist der Zapfen breiter als das Loch lang (Original: 0,15 mm) – klemmt zusätzlich quer |
| Spiel im Zapfenloch | So viel ist das Loch breiter als das Material dick (Original: 0,075 mm) |
| Abstand der Zapfenlöcher zur Kante | Wie weit die Löcher vom Rand des anderen Teils entfernt sind – dort steht später das Teil mit den Zapfen |
| Toleranz, Alle gemeinsamen Kanten | Wie bei den anderen Verbindungen |

Die Voreinstellungen entsprechen der Originalzeichnung (für 3 bis 12 mm gleich aufgebaut; nur Zapfenlänge
und Lochbreite wachsen mit der Materialstärke). **Tipps:** Am besten geeignet sind Birken-Sperrholz und
Massivholz ab 6 mm, MDF geht auch. Spröde oder sehr glatte Materialien (Acryl, Bambus quer zur Faser, POM)
sind ungeeignet. Die Klemmkraft hängt stark von Material, Kerf und Strahlkegel ab – unbedingt vorher an
einem Probestück testen. Beim Einschlagen die Verbindung flach auf den Tisch legen, damit sich der Zapfen
nicht schräg stellt.

<!-- hilfe: zahnrad-puzzle -->
### Zahnrad, Puzzle und Schablonen-Stege

**Zahnrad** (*Werkzeuge → Generatoren*) – Stirnrad mit Evolventenverzahnung. Wichtig ist das **Modul**:
Teilkreis = Modul × Zähnezahl, nur Räder mit gleichem Modul passen zusammen. Mit *Gegenrad erzeugen*
entstehen zwei kämmende Räder im richtigen Achsabstand (Modul × (z1 + z2) / 2, steht nach dem Erzeugen
in der Statusleiste). Das *Flankenspiel* macht die Zähne etwas schmaler, damit die Räder nicht klemmen.
Unter etwa 17 Zähnen werden die Zahnfüße nicht unterschnitten – die Räder laufen dann etwas rauer.

**Puzzle** – Rahmen und Schnittlinien mit zufälligen Nasen. Breite, Höhe, Spalten und Reihen festlegen;
*Nasengröße* und *Unregelmäßigkeit* bestimmen das Aussehen. Die *Zufallszahl* steht nach dem Erzeugen in
der Statusleiste – dieselbe Zahl ergibt wieder dasselbe Puzzle. Tipp: erst ein Foto auf die Fläche
gravieren, dann das Puzzle ausschneiden.

**Schablonen-Stege** (*Werkzeuge → Schablonen-Stege…*) – für Schablonen, bei denen Buchstaben aus einer
Platte ausgeschnitten werden: Innenteile wie im O, A, B oder 8 würden herausfallen. Text oder Form
auswählen; TiLaser legt durch jedes Innenteil einen Steg (senkrecht oder waagerecht) der eingestellten
Breite.

<!-- hilfe: knoechelscharnier -->
### Knöchelscharnier an Kante

*Werkzeuge → Knöchelscharnier an Kante…* baut ein **Scharnier nur aus Laserteilen** zwischen zwei Teilen
einer Box – typisch die **Rückwand der Box und die Rückwand des Deckels**. Die Knöchel sind Scheiben aus dem
Material, die senkrecht außen auf den Wänden stehen, abwechselnd an beiden Teilen. Jeder Knöchel steckt mit
**zwei kleinen Fingerzinken** in Schlitzen seiner Wand. Das Auge mit dem Loch sitzt genau über der
gemeinsamen Kante, zum Ende hin ist der Knöchel **abgeschrägt**. Durch alle Augen geht der **Stift**, um den
sich der Deckel dreht.

1. Die beiden Rückwände so hinlegen, wie sie bei geschlossener Box aneinanderstoßen: **Kante an Kante**
   (am einfachsten mit [Kanten aneinanderlegen](06-Objekte-bearbeiten#kanten-aneinanderlegen), Alt+K).
2. Beide auswählen → *Werkzeuge → Knöchelscharnier an Kante…*

TiLaser schneidet die Schlitze in beide Rückwände und legt die Knöchel (und die Stifte) rechts neben die
Teile. Knöchel 1, 3, 5 … jedes Scharniers gehören zu dem zuerst ausgewählten Teil, 2, 4 … zum anderen – die
Statusleiste nennt die Zuordnung.

![Knöchelscharnier: Rückwände mit Schlitzen, Schnitt quer zur Achse, einzelner Knöchel](images/knoechelscharnier.png)

**Zusammenbau:** Die Knöchel in die Schlitze stecken (gerne verleimen), Box und Deckel zusammenstellen, so
dass die Knöchel abwechselnd stehen und die Augen fluchten, dann den Stift durchschieben. Der mitgelaserte
Vierkantstift steht beidseitig eine Materialstärke über und klemmt in den Vierkantlöchern der äußeren
Knöchel; die Knöchel liegen für jedes Teil getrennt neben den Teilen (*Knöchel* + Teilname).

| Einstellung | Wirkung |
|---|---|
| Materialstärke | Dicke des Materials – Breite jedes Knöchels, Tiefe der Fingerzinken |
| Anzahl Scharniere | 1 = ein Scharnier in der Mitte der Kante. Ab 2 sitzen die äußeren nahe den Enden, die übrigen gleichmäßig dazwischen – für breite Teile |
| Abstand der äußeren Scharniere vom Ende der Kante | Ab zwei Scharnieren: wie weit die äußeren von den Enden der Kante entfernt sind |
| Knöchel je Scharnier | Ein Scharnier ist *Knöchel × Materialstärke* lang. Bei ungerader Anzahl sitzen außen beide Knöchel am ersten Teil |
| Knöchellänge | Wie weit der Knöchel ab der Kante auf der Wand liegt |
| Höhe am abgeschrägten Ende | Der Knöchel fällt vom Auge bis hierhin ab |
| Länge der Fingerzinken | Länge der beiden Zinken (und Schlitze) entlang der Wand; einer sitzt gleich hinter dem Auge, einer kurz vor dem Ende |
| Stiftdurchmesser | 0 = ein **Vierkantstift** wird mitgelasert (Kantenlänge = Materialstärke). Die **beiden äußeren Knöchel** jedes Scharniers haben ein Vierkantloch (Materialstärke + halbes Spiel), in dem der Stift fest sitzt – so kann er nicht herausrutschen und braucht keinen Leim. In allen anderen Knöcheln dreht er sich im runden Loch, dessen Durchmesser der Diagonale entspricht. Bei gerader Knöchelzahl haben der erste und der letzte Knöchel des ersten Teils ein Vierkantloch (die beiden äußeren gehören dann zu verschiedenen Teilen). Sonst der Durchmesser eines Rundstabs oder Drahts – dann haben alle Knöchel runde Löcher |
| Wandstärke um das Loch | Material zwischen Loch und Außenrand des Auges |
| Spiel | Luft im Loch um den Stift und in den Schlitzen um die Zinken |
| Toleranz | Wie weit die Kanten auseinanderliegen dürfen und trotzdem als „berührend“ gelten |

<!-- hilfe: nummerieren -->
### Teile nummerieren

*Werkzeuge → Teile nummerieren…* nummeriert die ausgewählten Teile – ohne Auswahl alle – und **graviert die
Nummer ein**. **Gleiche Teile bekommen dieselbe Nummer**, auch wenn sie gedreht liegen; so lassen sich Bausätze
mit vielen gleichen Teilen leicht sortieren und zusammenbauen.

![Teile nummerieren: gleiche Teile tragen dieselbe Nummer](images/teile_nummerieren.png)

- **Reihenfolge:** wie beim Lesen – Zeilen von oben nach unten, darin von links nach rechts. Die erste
  Nummer bekommt das Teil oben links, jede neue Teileform die nächste Nummer.
- **Platz:** Die Nummer kommt an die Stelle mit dem meisten freien Material (bei mehreren gleich guten
  Stellen die mittigste) und wird so weit verkleinert, dass sie mit dem *Abstand zum Rand* vollständig ins
  Teil passt – auch in L-Formen und neben Löchern. Passt selbst die *Mindesthöhe* nicht, bleibt das Teil ohne
  Nummer; die Statusleiste nennt diese Teile.
- **Ebene:** Die Nummern landen standardmäßig auf einer neuen Füll-Ebene *Nummern* (gravieren). Sie
  gehören zum jeweiligen Teil und wandern beim Verschieben mit.
- **Erneut nummerieren:** Mit *Vorhandene Nummern auf dieser Ebene ersetzen* werden die alten Nummern
  vorher entfernt – dabei werden **alle** Pfade dieser Ebene in den gewählten Teilen gelöscht, also nur
  mit der Nummern-Ebene verwenden.

| Einstellung | Wirkung |
|---|---|
| Vorsatz | Text vor der Zahl, z. B. „T“ für T1, T2 … (leer = nur die Zahl) |
| Erste Nummer | Mit dieser Zahl beginnt die Zählung |
| Gleiche Teile bekommen dieselbe Nummer | Aus: jedes Teil bekommt eine eigene Nummer |
| Gespiegelte Teile gelten als gleich | Bei Teilen, die man umdrehen kann. Aus: linke und rechte Variante bekommen verschiedene Nummern |
| Toleranz beim Vergleich | So weit dürfen die Konturen zweier „gleicher“ Teile voneinander abweichen |
| Schrifthöhe (höchstens / mindestens) | Größte Schrifthöhe; kleiner wird nur, wenn der Platz nicht reicht – aber nie unter die Mindesthöhe |
| Abstand zum Rand | Freier Abstand zwischen Nummer und Kanten des Teils |
| Ebene | Ebene für die Nummern (Füllen) |

---

<!-- hilfe: nesting -->

---
← [6. Objekte bearbeiten](06-Objekte-bearbeiten) · [Übersicht](Home) · [8. Nesting – Teile automatisch anordnen](08-Nesting-Teile-automatisch-anordnen) →
