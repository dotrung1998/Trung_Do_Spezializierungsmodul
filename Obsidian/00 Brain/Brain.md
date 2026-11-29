---
titel: Brain
stand: 2026-11-29
status: aktiv
---

# Brain — Project JLU

> **Bắt đầu ở đây (VI):** Đọc theo thứ tự [[Status]] → [[Offene Entscheidungen]] →
> [[Vergleich und Empfehlung]]. Ba việc gấp nhất: chọn P1/P2 (đề xuất 3.1 / 3.2),
> gửi mail cho Busse trước **26.11**, đăng nhập GitLab và gửi HRZ-Kennung.

## Worum es geht

Spezialisierungsmodul M.Sc. Data Analytics, WiSe 2026/27. Reserviert ist **Projekt 29**
der SPZ-Plattform: *Project JLU – Informationsqualität. Konsistenz, Aktualität,
Verständlichkeit und Auffindbarkeit der Studieninformationen messen.* Das ist **Team
Gamma** mit fünf Einzelarbeiten (3.1–3.5). Eine davon wird die eigene Arbeit.

Wichtig für die Planung: Projekt 29 ist der Rahmen, nicht die Einzelarbeit. Die
Einzelarbeit entsteht erst durch die Themenwünsche (Priorität 1 und 2) bis Do 26.11.2026
und die Zuteilung am Fr 27.11.2026, 11:00 Uhr.

**Meine Einzelarbeit seit dem 27.11.2026: 3.2 Aktualität und Veraltung** — Priorität 2 aus
Mail 1, so entschieden von der Betreuung (Zuteilungstabelle, Spalte „Finale Zuteilung“);
3.1 ging an eine andere Person im Team. Arbeitsnotiz: [[3.2 Aktualität]]. Der Bericht in
`report/` ist noch für 3.1 geschrieben und muss umgestellt werden, bevor etwas rausgeht.

Gewählte Prüfungsleistung: **kein Vortrag** → Bericht **10–15 Seiten** mit Programmcode
(die Alternative wäre 5–10 Seiten + Vortrag 20–30 Min.). Das ist die Variante mit mehr
Schreib-, aber weniger Redeanteil und passt zum Ziel „höchste Note mit belegter Messung".

## Aktueller Stand

- 03.11.2026: Projekt 29 auf der SPZ-Plattform reserviert.
- 20.11.2026: Kick-off. Rahmen, Fristen und Prüfungsvarianten bekannt ([[2026-11-20 kick-off (Quelle)|Protokoll]]).
- 21.11.2026: Dieses Brain angelegt. Literaturgrundlage für alle fünf Dimensionen
  recherchiert ([[Literatur]]). Empfehlung erarbeitet ([[Vergleich und Empfehlung]]).
- 21.11.2026: Satzordner `report/` angelegt und **bewiesen**: baut mit tectonic 0.17.0
  zu einem 12-seitigen PDF, 0 Fehler, 13/13 Quellen im Literaturverzeichnis. Inhalt ist
  Gerüst — 38 `\todo` stehen noch drin. Details: [[LaTeX-Bericht]].
- 21.11.2026: **Berichtstext, zweiter Durchgang** — 29 von 38 `\todo` geschlossen, 9 bleiben
  (7 Messzahlen, 2 Nutzerentscheidungen A.1/A.3). Neu: A.2 Schema, A.4 Fehlertaxonomie,
  A.5 Code-Verzeichnis, Kapitel 6–8 im Argument. Textteil 13 Seiten, gesamt 22,
  0 Overfull, 0 Missing character. Details: [[Status]] · [[LaTeX-Bericht]].
- 21.11.2026: **[[Board]]** angelegt und zur Kette ausgebaut (To Do / Doing / Done).
  Karten tragen `braucht:`; eine erledigte Karte gibt die abhängige frei, `#ai` läuft
  dann die Folgearbeit (`jobs.py` setzt nur belegte Messwerte ein), `#person` wird nie
  entschieden. Ohne `report/data/ergebnisse.json` bleibt jedes `\todo` stehen. Täglich
  08:00 über `_tools/daily.sh`. Details: [[Status]].
- 23.11.2026: **GitLab-Zugang geprüft.** Der Host ist von außen gesperrt (DNS korrekt,
  TCP 443 Timeout, `www.uni-giessen.de` im selben Netz erreichbar); der Cisco-Client
  5.1.17 ist installiert, hat aber kein Profil. Studierende bekommen VPN nur auf Antrag
  einer Lehrperson. Ablauf und Repo-Namen: [[GitLab-Zugang und Repo-Anlage]].
- 24.11.2026: **Discord-Bericht ausgebaut** — Fristen mit Begründung, offene Karten und
  Entscheidungen, jede fällige Mail als ein Codeblock mit Kopierknopf. Aufbau:
  [[Status]]; Entscheidung: [[Entscheidungen]].
- 24.11.2026: **Formatvorgaben geklärt.** Bericht auf Deutsch. Die 10 bis 15 Seiten gelten
  für den Textteil; Titelblatt, Inhaltsverzeichnis, Literaturverzeichnis und Anhang zählen
  nicht mit. Der Stand von 13 Textseiten ist damit im Rahmen, zwei Seiten Polster bleiben
  für die Messkapitel. Budget in [[Prüfungsleistung ohne Vortrag]]. Die Themen-Mail ist am
  24.11.2026 **gesendet**: zwei Themenwünsche, Variante A, HRZ-Kennung, ZAD-Workspace als
  Rückfallebene; Wortlaut in [[Korrespondenz mit Busse]]. Nächstes Ereignis: Zuteilung am
  Fr 27.11., 11:00; Vorbereitung mit beiden Fragen in [[Jour fixe 2026-11-27]].
- 26.11.2026: **Sprechzettel für den Jour fixe** als zwei Discord-Nachrichten gesendet
  (Begrüßung, Kombinationsfrage, VPN/GitLab, Team-Vorschlag, Prüfungsvariante, Abschluss).
  Inhaltliche Grundlage bleibt [[Jour fixe 2026-11-27]]. Termin: Fr 27.11., 11:00, Dauer
  nicht angekündigt (mit 60 Minuten rechnen), Zuteilung zuerst.
- 27.11.2026: **Raum und GitLab geklärt.** Jour fixe um 11:00 im Raum
  <https://webconf.hrz.uni-giessen.de/rooms/dfm-ur5-jl1>; Unterlagen:
  <https://next.hessenbox.de/index.php/s/x6FFHdC5wzpEjSB> (beide HTTP 200, Quelle:
  [[Korrespondenz mit Busse]]). GitLab antwortet ohne VPN (HTTP 302) — **kein VPN-Antrag**;
  die zweite Frage im Termin betrifft nur noch die Einladung ins Gesamtrepo.
- 27.11.2026: **Agenda des Jour fixe eingelesen** (neuer Ordner `jour-fixe/` im Gesamtrepo,
  Datei als `Project JLU/jour-fixe/2026-11-27_agenda.md` übernommen). Inhalt: Zuteilung
  vorläufig — offen nur 2.2, 2.3, 2.4, 3.3, 1.5, 2.5; **zugeteilt ist 3.2** (Tabelle der
  Betreuung);
  Termine bis zur Abgabe (18.12., 29.01., 26.02., Ziel 25.03., Abschluss 26.03., Frist
  01.04. voraussichtlich); Hinweise zu schonendem Abrufen von Webseiten. Quelle:
  [[2026-11-27 agenda (Quelle)]].
- 27.11.2026: **ZAD-Workspace eingerichtet** (Mail der Betreuung): Zugang
  <https://desktop--trung-do-vm--sebastianbusse.code.zad-giessen.de/> (HTTP 401, also
  erreichbar), Beta-Stand, Support über Christian Uhl, Laufzeit zunächst 24 Stunden mit
  automatischem Stopp und Zustandsspeicherung. Gewünschte Schedule: **Mo–Fr
  12:00–21:00**. Der Workspace ist damit Arbeitsumgebung für Statuscheck, Wayback und
  Modell, nicht mehr nur Rückfallebene. Die falsche StudIP-Datei ist **geklärt**: die
  Betreuung schaut nur die neueste Version an und löscht die `.txt`-Datei (Satz im
  Wortlaut in [[Korrespondenz mit Busse]] — die Mail wurde im Postfach versehentlich
  gelöscht). Antwortmail nennt deshalb nur noch die Zeiten und ist als Entwurf dort
  abgelegt, noch nicht gesendet. Details: [[Status]].
- 29.11.2026: **Gesamtrepo geklont** (`gitlab/project-jlu`, gitignored) und
  **Ergebnisprotokoll + Themenzuteilung** eingelesen. Neu: eigenes Arbeitsrepo mit
  Einladung der Betreuung, eine Hypothese in einem Satz bis 18.12., Team Gamma mit vier
  Personen (3.1, 3.2, 3.4, 3.5; 3.3 offen), Workspace bis 24 Kerne/32 GB. Fristen tragen
  jetzt `erledigt` (Discord zeigt den 27.11. nicht mehr als überfällig); Glance hat im
  JLU-Tab die Untertabs Tổng quan · JLU Spez · JLU Vis, mit dem 3.2-Zeitplan unter
  JLU Spez. Die Karte „Việc cần làm“ ist direkt abhakbar; jeder Haken schreibt
  [[3.2 Aufgaben (auto)]]. Details: [[Status]].
- 29.11.2026: **Arbeitsrepo lokal angelegt** — `gitlab/gamma-3-2-aktualitaet`, Branch
  `main`, Commit `6c7e080`: Pflichtstruktur nach dem Leitfaden, README mit Fragestellung
  3.2, Datenblatt als Gerüst, `.gitignore` für Rohdaten und Titelblatt-PDFs. Der Remote
  im JLU-GitLab fehlt noch (Anmeldung mit der HRZ-Kennung nötig); Schritte in
  [[GitLab-Zugang und Repo-Anlage]].
- Offen: Remote des Arbeitsrepos + Einladung der Betreuung, Antwortmail an die Betreuung,
  erster Workspace-Login, Projektplan und eine Hypothese bis 18.12.; danach erste
  Messung. Das Protokoll liegt vor (29.11.), die Zuteilung 3.2 ist bestätigt.

## Board

[[Board]] (`Obsidian/30 Plan/Board.md`) hält alle Aufgaben als To Do · Doing · Done.
Karten tragen `#person`, `#team` oder `#ai` und optional `braucht: <IDs>`; Karten ohne
Abhängigkeit bekommen keine solche Angabe.

**Kette.** KORPUS → GOLD, 6.1, 6.3, 6.4 · GOLD → 6.2 · 6.1 und 6.2 → 7.2 · 7.2 → 8 ·
8 → ZUS.

Der Lauf (`_tools/daily.sh`, 08:00 über GitHub Actions; der lokale launchd-Job ist seit
23.11.2026 entladen und deaktiviert) ruft `board_sync.py` und darin `jobs.py`:

- `\todo` offen ⇒ Karte nicht Done; ist die Stelle im Bericht gefüllt, wird die Karte Done.
- `#person` und `#team` werden nie automatisch entschieden, nur als freigegeben oder
  blockiert markiert; `#ai` wandert bei erledigten Blockern von To Do nach Doing.
- Ohne `report/data/ergebnisse.json` bleibt das `\todo` stehen und die Karte trägt
  `· wartet: <Grund>`. Eingesetzt wird nur, was dort als `latex` steht — kein Schätzwert.
- Vom Nutzer nach Doing gezogene Karten bleiben dort; ein Häkchen ohne gefüllte
  Berichtsstelle wird zurückgenommen (`· offen: \todo steht noch`).
- Ohne Änderung schreibt der Lauf keine Vault-Datei (nur höchstens eine Log-Zeile pro Tag).

Stand 21.11.2026: 9 `\todo` offen; alle Messkarten hängen mittelbar an KORPUS. Details: [[Status]].

## Landkarte

| Notiz | Inhalt |
|---|---|
| [[Status]] | Fristen, Tage bis zum Termin, nächste Aktion |
| [[Entscheidungen]] | datiertes Entscheidungsprotokoll inkl. verworfener Alternativen |
| [[Offene Entscheidungen]] | was nur die Person entscheiden kann |
| [[Thema 29 – Überblick]] | Projekt, Team, Ablauf, Prüfungsformen |
| [[Team Gamma – gemeinsame Grundlage]] | was in den ersten drei Wochen gemeinsam entsteht |
| [[Vergleich und Empfehlung]] | Bewertung 3.1–3.5, Empfehlung P1/P2 |
| [[3.1 Konsistenz]] · [[3.2 Aktualität]] · [[3.3 Auffindbarkeit]] · [[3.4 Verständlichkeit]] · [[3.5 Mehrsprachigkeit]] | Arbeitsnotizen je Dimension |
| [[Literatur]] | annotierte Bibliographie mit URL/DOI |
| [[Methodik]] | Messdesign: Einheit, Goldstandard, Metriken, Reproduzierbarkeit |
| [[Datenquellen]] | welche Dokumente, welche Fassungen, welche Adressen |
| [[Hypothesen 3.1]] | Kandidaten-Hypothesen, falsifizierbar formuliert |
| [[Projektplan]] | 17 Wochen, Arbeitspakete, Meilensteine |
| [[Prüfungsleistung ohne Vortrag]] | Seitenbudget, Gliederung, Abgabe |
| [[Risiken und Gegenmaßnahmen]] | was schiefgehen kann und was dann passiert |
| [[Automation und Repo-Muster]] | Stufenmodell, `make`-Ziele, Arbeitsteilung Mensch/Agent |
| [[Kommunikationsplan]] | wer wann was schreibt |
| [[E-Mail 1 – Themenwünsche]] · [[E-Mail 2 – Hypothesen]] · [[E-Mail an Team Gamma]] | Entwürfe |
| [[Obsidian einrichten]] | Ribbon, Bases, Graph, täglicher Lauf |
| [[Board]] | Kanban mit Abhängigkeitskette: erledigte Karte gibt Folgearbeit frei, täglich 08:00 |
| [[LaTeX-Bericht]] | Satzordner `report/`: Aufbau, Bauen, Stand |
| [[Person]] · [[Korrespondenz mit Busse]] | Stammdaten und Mailverlauf |
| [[Codekarte]] | automatische Mermaid-Karte des Codes (ab Repo-Anlage) |
| [[GitLab-Zugang und Repo-Anlage]] | VPN, Anmeldung, Projektname, Struktur, Push |

## Arbeitsrhythmus

Wöchentlich, freitags: `ingest.py` laufen lassen, `Status.md` fortschreiben, eine
Entscheidung oder ein Befund in `Entscheidungen.md`, ein Commit im GitLab-Repo.
Der Vault ist das Gedächtnis, das GitLab-Repo ist die Abgabe. Beides getrennt halten.
