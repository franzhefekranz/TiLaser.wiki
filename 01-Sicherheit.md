# 1. Sicherheit

Laser der Klasse 4 – dazu gehören praktisch alle Diodenlaser ab etwa 5 W – können Augen dauerhaft
schädigen und Brände auslösen.

- **Schutzbrille** passend zur Wellenlänge (bei Diodenlasern meist 445–455 nm, OD 5+) tragen – auch für
  alle Personen im Raum.
- **Nie unbeaufsichtigt** lasern. Ein Feuerlöscher (CO₂ oder Pulver) und eine feuerfeste Unterlage gehören dazu.
  Der [Flammenwächter](14-Kamera#flammenwächter) kann zusätzlich warnen, ersetzt die Aufsicht aber nicht.
- **Absaugung** einschalten. Rauch von Holz, Leder und Kunststoffen ist gesundheitsschädlich.
- **Kein PVC, Vinyl, Kunstleder** oder andere chlorhaltige Materialien lasern (Salzsäure- und Chlorgasbildung).
- **Stopp** (in der Auftragsleiste) hält die Maschine sofort an. Bei GRBL wird dafür ein Soft-Reset gesendet;
  der Laser schaltet sofort ab.
- Bei GRBL muss der **Lasermodus aktiv** sein (`$32=1`), sonst brennt der Laser auch bei Leerfahrten weiter.
  TiLaser warnt beim Verbinden, wenn das nicht der Fall ist, und startet dann keinen Auftrag, der den Laser
  einschaltet. Zusätzlich setzt TiLaser bei GRBL vor jeder Leerfahrt die Leistung ausdrücklich auf `S0`.
- Meldet die Steuerung während eines Auftrags einen Fehler (`error:…`), wird der Auftrag **angehalten**
  statt mit der nächsten Zeile weiterzumachen. In der Konsole steht, bei welcher Zeile; danach *Fortsetzen*
  oder *Stopp*.

---

<!-- hilfe: installation -->

---
[Übersicht](Home) · [2. Installation](02-Installation) →
