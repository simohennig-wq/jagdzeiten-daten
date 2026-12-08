# Jagdzeiten-Daten

Öffentliche Datendateien der Jagdzeiten-App. Die App lädt sie beim Start nach, so dass geprüfte
Änderungen ohne App-Update bei allen Nutzern ankommen.

- `daten/jagdzeiten_niedersachsen.csv`: Jagd- und Schonzeiten Niedersachsen, Rechtsstand 06.10.2026,
  fachlich geprüft am 02.12.2026.
- `daten/jagdzeiten_hamburg.csv`: Jagd- und Schonzeiten Hamburg, Rechtsstand 03.12.2026,
  fachlich geprüft am 03.12.2026.
- `daten/jagdzeiten_<land>.csv` für die übrigen 14 Bundesländer (Baden-Württemberg bis Thüringen):
  Rechtsstand 03.12.2026, fachlich geprüft am 03.12.2026. Rheinland-Pfalz muss zum 01.04.2027
  (neues Landesjagdgesetz) neu erfasst werden.

- `daten/bundeslaender.csv`: Liste der Bundesländer, die die App anbietet. Ein neues Land kommt
  ohne App-Update dazu: geprüfte CSV nach `daten/` legen, eine Zeile hier ergänzen
  (`name;datei;landesrecht;bundesrecht_gilt_nicht`, Landesrecht als `Kürzel=Name|Kürzel=Name`), mergen.
  `bundesrecht_gilt_nicht` nennt Kürzel aus `staaten.csv`, die in dem Land nicht gelten und auf der
  Quellen-Seite ausgeblendet werden (z. B. `JagdzeitV` in Bayern und NRW, `BJagdG|JagdzeitV` in BW).
  Ältere App-Versionen ignorieren die Spalte.

- `daten/staaten.csv`: Staaten, die die App bedienen kann (DE, AT, CH), je mit eigener Regionsliste
  (`liste`), Begriff (`region`/`regionen`: Bundesland/Kanton), Bundesrecht (`Kürzel=Name|…`),
  Gratis-Wildarten (`A|B|C`, so benannt wie in den Daten des Staats), Ersatzpreis und zuständiger
  Behörde für den Haftungshinweis. Ein Staat erscheint in der App erst, wenn seine Liste eine
  Region enthält.
- `daten/bundeslaender_at.csv` (Österreich) und `daten/kantone_ch.csv` (Schweiz): noch leer.
  Eine Region kommt dazu wie bei Deutschland: geprüfte CSV nach `daten/` legen (Dateiname mit
  Staatskürzel, z. B. `jagdzeiten_at_tirol.csv`, `jagdzeiten_ch_graubuenden.csv`), eine Zeile in
  die Liste des Staats, mergen. Regionsnamen müssen über alle Staaten eindeutig sein.

Österreich und Schweiz, Hinweise für die Erfassung:

- Spalte `rechtsgrundlage` ist Freitext: in der Schweiz „Art. 5 Abs. 1 lit. d JSG“, in Österreich
  z. B. „§ 1 Tiroler Jagdverordnung“.
- Schweiz: Das JSG nennt Schonzeiten, in `zeitraeume` stehen wie überall die Jagdzeiten
  (Gegenstück). Kantone können Schonzeiten verlängern und legen die Jagd oft jährlich fest
  (Jagdbetriebsvorschriften): `stand_recht` dann aufs Jagdjahr setzen und jährlich prüfen.
  Steinbock und Wolf nur als `sonderregel` (Regulierung mit Zustimmung des Bundes).
- Österreich: Jagdrecht ist Landessache (9 Gesetze). Jagdjahr in Bgld, Ktn, NÖ, Sbg, Wien =
  Kalenderjahr, sonst 1. April bis 31. März. Schalenwild (außer Schwarzwild) nur im Rahmen des
  Abschussplans: als `hinweis` vermerken.

Änderungen werden erst nach fachlicher Prüfung eingespielt. Alle Angaben ohne Gewähr; maßgeblich ist
der jeweils geltende Verordnungstext.
