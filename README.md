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
  (`name;datei;landesrecht`, Landesrecht als `Kürzel=Name|Kürzel=Name`), mergen.

Änderungen werden erst nach fachlicher Prüfung eingespielt. Alle Angaben ohne Gewähr; maßgeblich ist
der jeweils geltende Verordnungstext.
