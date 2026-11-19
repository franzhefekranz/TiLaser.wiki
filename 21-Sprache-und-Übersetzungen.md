# 21. Sprache und Übersetzungen

Die Oberfläche gibt es auf **Deutsch** und **Englisch**. Umgestellt wird unter *Ansicht → Sprache / Language*;
die neue Sprache gilt nach einem Neustart von TiLaser. Beim ersten Start wird die Systemsprache verwendet.
Für einen einzelnen Start überschreibt die Umgebungsvariable `TILASER_LANG` (z. B. `TILASER_LANG=en`) die
Einstellung.

**Eine weitere Sprache hinzufügen** geht ohne Programmierkenntnisse, nur mit einem Texteditor:

1. *Ansicht → Sprache / Language → Eigene Übersetzung anlegen / bearbeiten…* und einen Sprachcode eingeben,
   z. B. `fr`.
2. TiLaser legt im Einstellungsordner (siehe [Kapitel 19](19-Speicherorte-und-portable-Version)) die Datei
   `lang/fr.json` an und öffnet den Ordner. In jeder Zeile steht links der deutsche Text und rechts die
   Übersetzung, vorbelegt mit Englisch:

   ```json
   "Projekt speichern": "Save project",
   "{0} Objekte ausgewählt": "{0} objects selected",
   ```

3. Die rechten Texte übersetzen. Platzhalter wie `{0}` (stehen für Zahlen oder Namen), `&` in Menünamen
   (markiert den unterstrichenen Buchstaben) und `\n` (Zeilenumbruch) beibehalten. `_name` ist der Name im
   Sprachmenü.
4. Die Sprache im Menü wählen und TiLaser neu starten.

Noch nicht übersetzte Texte erscheinen auf Englisch (fehlen sie auch dort, auf Deutsch). Beim Beenden schreibt
TiLaser alle Texte, die ihm ohne Übersetzung begegnet sind, nach `lang/fehlend_<code>.json` – diese in die eigene
Sprachdatei übernehmen und übersetzen. Eigene Dateien haben Vorrang vor den mitgelieferten; so lassen sich auch
einzelne englische Texte korrigieren.

Übersetzungen sind willkommen: die Datei als Issue auf GitHub schicken oder per Pull Request nach
`tilaser/data/lang/<code>.json`. Entwickler sammeln alle Texte mit `python tools/i18n_extract.py`
(`--missing en` zeigt fehlende Übersetzungen, `--update` trägt neue Texte in alle Sprachdateien ein).

---

<!-- hilfe: referenz -->

---
← [20. Lizenz und Markenhinweis](20-Lizenz-und-Markenhinweis) · [Übersicht](Home) · [22. Referenz: alle Menüs, Fenster und Bedienelemente](22-Referenz-alle-Menüs-Fenster-und-Bedienelemente) →
