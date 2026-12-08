# 13. Vorschau und Simulation

![Werkzeugweg-Vorschau](images/10_vorschau.png)

*Ansicht → Werkzeugweg-Vorschau* (Strg+P) erzeugt den G-Code und zeigt:

- **Brennwege** in der Farbe der Ebene,
- **Leerfahrten** gestrichelt grau (abschaltbar über *Leerwege* in der Werkzeugleiste).

Die Statusleiste zeigt die **geschätzte Dauer** und die Zeilenzahl. Die Schätzung berücksichtigt keine
Beschleunigung; reale Aufträge dauern meist etwas länger.

![Simulation](images/11_simulation.png)

**Simulation:** Bei eingeschalteter Vorschau mit ▶ abspielen oder den Schieberegler ziehen. Ein roter Kreis
zeigt den Laserkopf, bereits gelaserte Wege erscheinen kräftig. Die Abspielgeschwindigkeit (1× bis 500×) ist
daneben wählbar.

<!-- hilfe: gelasert -->
### Gelaserte Bereiche

Während ein Auftrag läuft, zeichnet TiLaser auf der Arbeitsfläche mit, **was schon gelasert ist** – als
breiter, **durchsichtiger Streifen über der Zeichnung**, die darunter sichtbar bleibt. Die **Farbe zeigt, wie
oft** eine Stelle gelasert wurde:

| Farbe | Gelasert |
|---|---|
| Grün | 1× |
| Blau | 2× |
| Magenta | 3× |
| Orange | 4× und öfter |

So sieht man bei **mehreren Durchgängen** (Ebene mit 2× oder 3×), wie weit der Laser ist, und nach einem
**erneuten Start** desselben Auftrags (z. B. weil er nicht ganz durchgeschnitten hat), welche Stellen schon
zweimal dran waren. Auch ein mit *Fortsetzen* weitergeführter Auftrag wird mitgezählt.

- TiLaser verfolgt dazu, welche Zeilen die Steuerung angenommen hat, und gleicht das mit der gemeldeten
  **Kopfposition** ab (die Steuerung puffert einige Zeilen im Voraus). Ohne Positionsmeldung wird mit etwas
  Verzögerung markiert; am Ende des Auftrags ist alles markiert.
- Der Auftragsversatz (*Ursprung: Aktuelle Position*) wird herausgerechnet – die Markierung liegt immer auf
  den Objekten.
- *Ansicht → Gelaserte Bereiche markieren* blendet die Markierung aus oder ein (Standard: an).
  *Ansicht → Markierung gelaserter Bereiche löschen* fängt neu an, z. B. bei neuem Material. Bei *Neu* und
  beim Öffnen eines Projekts wird die Markierung ebenfalls gelöscht.
- Bei einem Abbruch bleibt markiert, was bis dahin gelasert war.

![Gelaserte Bereiche: einmal (grün), zweimal (blau), gerade in Arbeit](images/gelasert.png)

---

<!-- hilfe: kamera -->

---
← [12. Lasern: Rahmen, Start, Pause, Stopp, Fortsetzen](12-Lasern-Rahmen-Start-Pause-Stopp-Fortsetzen) · [Übersicht](Home) · [14. Kamera](14-Kamera) →
