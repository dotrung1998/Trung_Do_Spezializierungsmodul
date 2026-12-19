---
titel: Status
stand: 2026-11-29
---

# Status

## Meine Einzelarbeit — 3.2 Aktualität und Veraltung

**Die Rolle:** Zugeteilt ist **3.2 Aktualität und Veraltung** — Priorität 2 aus Mail 1, nach
Entscheidung der Betreuung. Frage: *Wie alt sind die Informationen tatsächlich, und lässt
sich Veraltung je Dokumenttyp vorhersagen?* Arbeitsnotiz: [[3.2 Aktualität]].

**Beleg.** Die Zuteilungstabelle der Betreuung (Stand 27.11.2026, Spalte „Finale Zuteilung“)
führt für diese Person **3.2 – Aktualität und Veraltung**; Themenwunsch 1 war 3.1, Wunsch 2
war 3.2. 3.1 ging an eine andere Person im Team. Die Agenda vom 27.11. nennt 3.1 und 3.2
nicht mehr als offen — dazu passt die Tabelle ([[2026-11-27 agenda (Quelle)]]).

**Bestätigung.** Das Ergebnisprotokoll des Termins liegt vor
(`Project JLU/protokolle/2026-11-27_jour-fixe.md`, eingelesen am 29.11.2026); es bestätigt
Start und Zuteilung. Verbleibend ist die Eintragung auf der SPZ-Plattform. Ein Wechsel
auf ein offenes Thema (2.2, 2.3, 2.4, 3.3, 1.5, 2.5) wäre laut Agenda möglich, ist aber
nicht geplant.

**Team.** Team Gamma hat vier Personen. Vergeben sind 3.1, 3.2, 3.4 und 3.5; 3.3 ist
offen (Themenzuteilung WiSe 2026/27, Stand 27.11.2026, lokal in
`gitlab/project-jlu/themenzuteilung/wise-2026-27.md`).

**Was daran hängt — wichtig.** `report/` (22 Seiten, 13 Textseiten), `report/expose.tex` und
[[E-Mail 2 – Kurzexposé]] sind **für 3.1 geschrieben**. Der Korpus bleibt derselbe, aber
Fragestellung, Hypothesen, Kapitel 3–8, Anhang A.1 (Faktkatalog) und A.3 sind auf Aktualität
und Veraltung umzustellen. Nichts davon geht unverändert an die Betreuung ([[Entscheidungen]]).

## Fristen

Bezugsdatum: Sa 21.11.2026. Tage in Klammern ab Bezugsdatum.

| Wann | Was | Tage | Erledigt |
|---|---|---|---|
| sofort | Einmal im JLU-GitLab anmelden, HRZ-Kennung per Mail an die Betreuung | — | ☑ 24.11. (Kennung in Mail 1) |
| Do 26.11.2026 | Zwei Themenwünsche (P1, P2) per Mail an die Betreuung | 5 | ☑ 24.11. gesendet |
| vor Di 01.12.2026 | Prüfungsleistung mitteilen: **Bericht 10–15 S. + Code, kein Vortrag** | 10 | ☑ 24.11. (in Mail 1) |
| Fr 27.11.2026, 11:00 | Zuteilung der Einzelarbeiten + erster Jour fixe, Raum <https://webconf.hrz.uni-giessen.de/rooms/dfm-ur5-jl1> | 6 | ☑ zugeteilt: **3.2** |
| Di 01.12.2026 | Offizieller Start für alle; frühere Abgabe möglich | 10 | — |
| Fr 18.12.2026, 11:00 | Gesamtmeeting; bis dahin Projektplan/Projektskizze im Arbeitsrepo mit mindestens einer Hypothese | 27 | ☐ |
| Fr 29.01.2027, 11:00 | Großer Jour fixe aller Teams, **verbindlich** | 69 | ☐ |
| Fr 26.02.2027, 11:00 | Großer Jour fixe aller Teams, **verbindlich** | 97 | ☐ |
| Do 25.03.2027 | Zieltermin für die Abgabe (Puffer vor der Frist) | 124 | ☐ |
| Fr 26.03.2027, 11:00 | Abschlussgespräch, optional | 125 | ☐ |
| Do 01.04.2027 | Abgabe im Abgaberepo der Betreuung (voraussichtlich; finales Datum folgt) | 131 | ☐ |

## ZAD-Workspace (27.11.2026)

Die Betreuung hat den Workspace eingerichtet (Mail vom 27.11.2026, Wortlaut in
[[Korrespondenz mit Busse]]):

- **Zugang:** <https://desktop--trung-do-vm--sebastianbusse.code.zad-giessen.de/> — am
  27.11.2026 geprüft: **HTTP 401**, also Host erreichbar und Anmeldung nötig (kein 404).
- **Beta-Stand.** Fehler und technische Probleme sind möglich; Support und jedes Feedback
  laufen über **Christian Uhl**, den Verantwortlichen für das Cluster (im Cc).
- **Laufzeit:** zunächst **24 Stunden**, dann fährt das System automatisch herunter und
  **speichert den Zustand**. Außerhalb einer Schedule ist der Workspace nicht erreichbar.
- **Schedule:** gewünscht **Mo–Fr 12:00–21:00**, kein Wochenende. Die Betreuung
  konfiguriert sie (Beispiele in seiner Mail: 09:00–17:00 oder Abendstunden).
- **Hardware:** genaue Spezifikationen oder Erhöhung direkt bei Busse bzw. Uhl erfragen.

Damit ist die Rechenumgebung nicht mehr nur Rückfallebene (so stand es in Mail 1), sondern
der Ort für Statuscheck, Wayback-Auswertung und Modellrechnung. Der eigene Rechner bleibt
Arbeitsplatz. Wegen des Beta-Stands braucht der Stichtagslauf einen zweiten Termin als
Rückfall.

## Gesamtrepo und neue Vorgaben (29.11.2026)

Das Gesamtrepo ist lokal geklont: `gitlab/project-jlu` (in `.gitignore`, Commit `a2a6acc`,
Branch `main`). Neu darin: das **Ergebnisprotokoll** vom 27.11. und die
**Themenzuteilung**; die Agenda wurde im Punkt 01.12. korrigiert („Offizieller Start“,
ohne den Zusatz „keine Termine“). Quelle: `gitlab/project-jlu/`; das Protokoll liegt
zusätzlich als `Project JLU/protokolle/2026-11-27_jour-fixe.md` im Vault.

Was daraus folgt:

- **Eigenes Arbeitsrepo:** Jede Person legt im eigenen GitLab-Account ein Projekt an,
  getrennt vom Gesamtrepo, und lädt die Betreuung als Reporter oder Gast ein. Das
  Abgaberepo legt die Betreuung später an.
- **Hypothese:** Bis 18.12. genügt **eine** klar formulierte Hypothese, ein Satz; H0/H1
  ist nicht nötig, die Betreuung gibt sie nicht vor. Entwürfe dürfen vorab zur
  Rückmeldung geschickt werden.
- **Team Gamma:** vier Personen, 3.1, 3.2, 3.4 und 3.5 vergeben; 3.3 offen.
- **Workspace:** bis 24 CPU-Kerne, 32 GB RAM, GPU auf Anfrage, lokale und externe
  Modelle, Zugang ohne VPN. Testbetrieb; Backups legt jede Person selbst an.
- **Abrufe:** Die JLU-IT sperrt bei zu vielen oder ungewöhnlich getakteten Anfragen.
  Umfang und Zeitpunkt planen, robots.txt beachten, einige Sekunden zwischen Anfragen,
  Datenkorpus selbst erstellen.
- **Fristen:** Der 27.11. trägt in `fristen.json` jetzt `erledigt`; Discord zeigt ihn
  als „erledigt“ statt „überfällig“.
- **Glance:** Der JLU-Tab hat die Untertabs Tổng quan · JLU Spez · JLU Vis. JLU Spez
  zeigt den detaillierten 3.2-Zeitplan; der Klon erscheint mit seinen letzten Commits.
  Die Karte „Việc cần làm“ ist direkt abhakbar; der Haken landet in
  `ops/data/jlu-spez-plan-done.json` und in `30 Plan/3.2 Aufgaben (auto).md`.
  Schreibfehler an der Notiz rollen den Haken zurück und werden auf der Karte
  gemeldet; die Untertabs blitzen beim Wechsel nicht mehr in der Hauptnav auf.

## Nächste Aktion

**Neu am 29.11.2026:** Gesamtrepo geklont, Protokoll und Themenzuteilung gelesen
(Abschnitt „Gesamtrepo und neue Vorgaben“). Offen und als Nächstes: (a) eigenes
Arbeitsrepo anlegen und die Betreuung einladen; (b) Antwortmail an die Betreuung mit den
Nutzungszeiten Mo–Fr 12:00–21:00; Entwurf steht in [[Korrespondenz mit Busse]], gesendet
ist nichts; (c) die richtige Lösung als neuere Version in StudIP hochladen; (d) erster
Login im Workspace und prüfen, ob Python/R vorhanden sind und ob Abrufe nach außen
erlaubt sind; (e) Projektplan und eine Hypothese bis 18.12. im Arbeitsrepo.

**Stand 29.11.2026 — Arbeitsrepo lokal fertig.** `gitlab/gamma-3-2-aktualitaet`
(Branch `main`, Commit `6c7e080`) trägt die Pflichtstruktur des Leitfadens und die
Fragestellung 3.2; Rohdaten, `.env` und die PDFs mit Titelblatt sind ignoriert. Offen ist
nur der Remote: Projekt privat im eigenen Namensraum anlegen, Betreuung als Reporter
einladen, `git remote add` und `git push -u origin main`. Schritte:
[[GitLab-Zugang und Repo-Anlage]].

**Erledigt am 24.11.2026:** [[E-Mail 1 – Themenwünsche]] ist gesendet — zwei Themenwünsche,
Variante A, HRZ-Kennung, ZAD-Workspace als Rückfallebene. Wortlaut: [[Korrespondenz mit Busse]].

**Jetzt (27.11.2026): zugeteilt ist 3.2 Aktualität und Veraltung.** Die Agenda der Betreuung
ist eingelesen ([[2026-11-27 agenda (Quelle)]]), die Zuteilungstabelle bestätigt 3.2;
offen sind nur noch 2.2, 2.3, 2.4, 3.3, 1.5, 2.5. Stand der Schritte: ☑ (1) Zuteilung in
[[Korrespondenz mit Busse]] eingetragen; ☑ (2) `report/expose.tex` auf 3.2 umgestellt und
gebaut: **1 Seite**, 0 Overfull, 0 Missing character, Textprobe gelesen. **Offen:**
(3) [[E-Mail 2 – Kurzexposé]] — Mailtext und die drei Fragen sind noch 3.1, das Exposé
selbst steht; (4) Kapitel 3–8 und Anhang A.1/A.3 auf Aktualität und Veraltung umschreiben.
Der Bericht ist derzeit für 3.1 geschrieben — er darf so nicht raus. Raum (Mail vom 20.11.2026):
<https://webconf.hrz.uni-giessen.de/rooms/dfm-ur5-jl1>.

**26.11.2026, 23:30 — Sprechzettel verschickt.** Die Sätze für den Termin sind als zwei
Discord-Nachrichten im Kanal (HTTP 204 je Nachricht): Begrüßung, Zuteilung, Frage zur
Kombination, Frage zu VPN und GitLab, Vorschlag an Team Gamma, Prüfungsvariante,
Abschluss. Quelle bleibt [[Jour fixe 2026-11-27]]; der Sprechzettel ist nur die
Kurzfassung zum Vorlesen. Dauer des Termins ist nicht angekündigt — mit 60 Minuten
rechnen, Zuteilung zuerst.

**Danach:** [[E-Mail 2 – Kurzexposé]] senden, **aber erst nach dem Umbau auf 3.2**. Datum
des Jour fixe (27.11.2026) und Dimension (3.2) stehen fest; der Platzhalter `[Datum]` kann
gefüllt werden, `[3.1 Konsistenz über Quellen]` wird zu `[3.2 Aktualität und Veraltung]`.
Die drei Fragen der Mail (Faktkatalog, Goldstandard für Widersprüche) sind 3.1-Fragen und
müssen ersetzt werden. Vorlage: `E-Mail-2-versandfertig.txt` im Projektordner.

**GitLab (27.11.2026): kein VPN nötig.** `https://gitlab.ub.uni-giessen.de/` antwortet vom
eigenen Anschluss mit HTTP 302; die Sperre vom 23.11. (TCP 443 Timeout) ist weg. Der
VPN-Antrag entfällt. Offen ist nur die Einladung ins Gesamtrepo `project-jlu`, danach das
eigene Projekt. Befund und Schritte: [[GitLab-Zugang und Repo-Anlage]].

**Erledigt am 27.11.2026:** Raum-Link und Cloudspeicher-Link aus der Mail vom 20.11. sind
geprüft und im Vault eingetragen ([[Korrespondenz mit Busse]]).

## Formatvorgaben geklärt (24.11.2026)

- **Berichtssprache: Deutsch.** Steht so in der Mail; `report/` bleibt deutsch.
- **Seitenrahmen: 10 bis 15 Seiten für den Textteil.** Titelblatt, Inhaltsverzeichnis,
  Literaturverzeichnis und Anhang zählen nicht mit (Antwort der Betreuung, 24.11.2026).
  Der Stand vom 21.11. — **13 Textseiten** bei 22 Seiten gesamt — liegt damit **im Rahmen**,
  mit zwei Seiten Polster für die Messkapitel. Die zwischenzeitlich geplante Kürzung um
  sieben Seiten entfällt. Budget: [[Prüfungsleistung ohne Vortrag]].
- **Themen-Mail geht ohne Rückfragen raus.** Frage 1 (Kombination) entfällt und wandert in
  den Jour fixe am 27.11. Pflichtangabe ist nur die Variante. Die Seitenangabe ist nach der
  Antwort der Betreuung aus der Mail entfallen, die Berichtssprache steht als ein Satz
  darin. Grund: [[Entscheidungen]].
- **Kick-off am 20.11.2026 nicht besucht** (familiäre Gründe). Protokoll und Unterlagen
  gelesen; die Abwesenheit steht offen in der Mail.

## E-Mail 2 — layoutgeprüft und versandfertig (21.11.2026)

- **Dateien:** `E-Mail-2-versandfertig.txt` (Projektordner) + `report/expose.pdf` (genau 1 Seite).
- **Geprüft:** Seite als Bild gerendert (150 dpi) und gelesen; Text zusätzlich über
  `pdftotext -bbox` auf Positionen geprüft. Inhalt innerhalb der Ränder, keine
  Überlappungen, keine abgeschnittenen Zeilen, Tabelle P1–P6 vollständig, Umlaute und
  deutsche Anführungszeichen korrekt, Abschnitte in der Reihenfolge
  Fragestellung → Daten → Methode → Zeitplan. Build: 0 Warnungen, 0 Overfull,
  0 Missing character, 1 Seite.
- **Verbleibende Platzhalter:** `[Datum]` und `[3.1 Konsistenz über Quellen]`.
- **Sperrdatum:** **nicht vor Fr 27.11.2026, 11:00** senden — erst nach der Zuteilung im
  Jour fixe. Anhang `expose.pdf` nicht vergessen.

## Repository (21.11.2026)

- **GitHub:** `dotrung1998/Trung_Do_Spezializierungsmodul`, Branch `main`. Seit
  23.11.2026 **öffentlich** (vorher privat). Nach dem Rewrite heißt der Wurzel-Commit
  `399febf`; die alten SHAs (`aa763b2` …) sind nur noch über direkte Abfrage erreichbar.
- **Commit-Regel** in `AGENTS.md` festgehalten: **keine Bot-Attribution** — keine
  `Co-Authored-By`-Zeile, kein „Generated with …“, keine Trailer. Gilt für jede Sitzung.
- **Seitenprüfung:** alle 12 Seiten von `main.pdf` am 21.11. als Bild gerendert und
  gelesen. Zwei stille Fehler gefunden und behoben: ß wurde als „SS“ gesetzt
  (XeTeX/T1, jetzt über `newunicodechar` auf `\ss{}` umgebogen) und in Anhang A.1 fehlte
  ein Leerzeichen („Änderungsrate,Quellen“). Danach 0 Overfull, 0 Missing character,
  12 Seiten. **Gegenprobe am 24.11.2026** mit `./build.sh`: 22 Seiten gesamt, davon
  13 Textseiten (Seite 1–13), Anhang 14–16, Literatur 17, Erklärung 18; **0 Overfull,
  0 Underfull, 0 Missing character**. Die 22/13 sind damit gemessen, nicht geschätzt.
  Die frühere Overfull-Zeile von 56 pt im Literaturverzeichnis ist behoben, URLs
  dürfen umbrechen (`report/preamble/packages.tex`).

## Quellenprüfung (21.11.2026)

Alle 13 im Bericht zitierten Einträge wurden am Original geöffnet (ACL Anthology, ACM, PLOS,
Taylor & Francis, ISO, arXiv, Sage) und gegen den Satz geprüft, an dem sie hängen. Metadaten
waren bis auf fehlende DOIs korrekt. Zwei inhaltliche Fehlzuschreibungen sind korrigiert:

- **Pielka u. a. 2022** belegte nicht, was im Text stand; das Zitat folgt jetzt dem Abstract
  (sprachliche Phänomene, an denen Widerspruchsmodelle scheitern), der Eintrag ist auf die
  arXiv-Fassung umgestellt, erfundene Seitenzahlen sind entfernt.
- **Cho & Garcia-Molina 2000** stand für Änderungsraten nach Domain und Seitentyp; das ist
  Fetterly u. a. 2003. Cho & Garcia-Molina liefern jetzt die Refresh-Policy.

Ergänzt: DOIs für Thorne, Bowman, Conneau, Wang & Strong; FEVER-Band (Vol. 1, Long Papers);
Literaturverzeichnis wieder vollständig auf einer Seite (`\small`-Versuche verworfen,
stattdessen Einträge entrümpelt). Details: [[Literatur#Prüfprotokoll 21.11.2026 — alle 13 zitierten Einträge am Original]].

## Berichtstext (21.11.2026, zweiter Durchgang)

Der Textteil ist auf **13 Seiten** geschrieben (Budget 10–15 ohne Anhang). Von den
ursprünglich 38 `\todo`-Lücken sind **29 geschlossen**; **9 bleiben**, jede einzeln begründet:

| Lücke | warum offen |
|---|---|
| 6.1 | Abweichungsrate je Typ mit Wilson-Intervall — entscheidet, ob das Profil steil oder flach ist (H1) |
| 6.2 | Precision/Recall/F1 je Verfahrensvariante und Recall-Differenz (H2) |
| 6.3 | Häufigkeit je Fehlerklasse aus A.4 — zeigt den Engpass des Verfahrens |
| 6.4 (Fall 2) | Versionsartefakt aus dem klassifizierten Fundbestand des eingefrorenen Korpus; ein von Hand gewählter Fall würde die Methode umgehen |
| 7.2 | Urteil je Hypothese, gebunden an die entscheidende Zahl aus Kapitel 6 |
| 8 | die eine Zahl mit Intervall, die man sich merken soll |
| Zusammenfassung | dieselbe Zahl in einem Satz |
| A.1 | **Nutzerentscheidung**: Festlegung der zwölf Faktentypen mit dem Team |
| A.3 | **Nutzerentscheidung**: Modell, Prompt-Version, Umgebung, Datum |

Sieben Lücken sind damit messzahlgebunden, zwei sind Entscheidungsbedarf. Jede Messzahl-Lücke
ist im Quelltext mit „Fehlt: …" eröffnet und sagt, was die fehlende Zahl zeigen wird.

In diesem Durchgang neu geschrieben: Kapitel 6 (Auswertungslogik je Abschnitt und ein
vollständig belegter Fall — der Geltungsbeginn der 1. Änderungsfassung, mit der
Prüfregel-Kette aus 5.4), Kapitel 7.1 (vier Interpretationsmuster mit ihren Folgen),
7.2 (Folgen je Hypothese, Urteil offen), Kapitel 8 (zwei Absätze), Zusammenfassung (vier
von fünf Bausteinen), **A.2 Extraktionsschema** (16 Felder, Pflichtfelder, Validierung,
Bezug zu 5.1 und 5.3), **A.4 Fehlertaxonomie** (fünf Klassen mit Folge für Precision/
Recall, Abgrenzung zur Abweichungstypologie), **A.5 Code-Verzeichnis** (nur real
vorhandene Dateien: `build.sh`, `main.tex`, `literatur.bib`, `preamble/`, `frontmatter/`,
`chapters/`, `backmatter/`, `figures/`, `tables/`, `expose.tex`, `README.md`,
`.gitignore`; ausdrücklich vermerkt, dass Korpus-, Code- und Testverzeichnisse noch fehlen).

**Keine neue Quelle.** Der gesamte Text steht auf den 13 am 21.11. geprüften Einträgen;
die Reserve-Einträge in `literatur.bib` bleiben unbenutzt. Das Korpus-Beispiel wurde an
der Übersichtsseite 7.36.07 Nr. 11 und der PDF-Titelseite selbst nachgelesen.

Bau: **22 Seiten gesamt, 13 Textseiten**, 0 Overfull, 0 Missing character, 0 undefined,
Literaturverzeichnis 13/13 auf einer Seite.

**URL-Umbruch gelöst (21.11.2026).** Die beiden ISO-Einträge trennten die Adresse nach
`https:`. Ursache war nicht url.sty oder hyperref (beide brechen korrekt nach `/`), sondern
die Feldformatierung von biblatex, die die URL mitten in der Zeile setzt. Lösung in
`preamble/packages.tex` nach dem Laden von biblatex:
`\DeclareFieldFormat{url}{URL\addcolon\space\mbox{\url{#1}}}`. Die Adresse ist damit
unteilbar; passt sie nicht mehr in die Zeile, rutscht sie geschlossen in die nächste. Label
bewusst als normales `URL` statt `\mkbibacro` — sonst standen die beiden Einträge einmal in
Kapitälchen und einmal in Normalbuchstaben. Geprüft am gerenderten PDF (200 dpi): beide
Adressen stehen vollständig, 0 Overfull. Nebenbefund: `\UrlBreaks`/`\UrlBigBreaks` und ein
eigenes `\biburlsetup` wirken nicht, weil biblatex sie pro Eintrag neu setzt.

## Board und Tageslauf — Kette (21.11.2026)

Board: [[Board]] (`Obsidian/30 Plan/Board.md`), Spalten **To Do · Doing · Done**.
Karten tragen `#person`, `#team` oder `#ai` und optional `braucht: <IDs>`; Karten ohne
Abhängigkeit bekommen keine solche Angabe. Jede Karte verweist am Zeilenende mit
`→ [[…]]` auf die Notiz, in der die Arbeit liegt.

**Kette.** Jede erledigte Karte gibt frei, was von ihr abhängt:

| Karte | gibt frei |
|---|---|
| KORPUS | GOLD, 6.1, 6.3, 6.4 |
| GOLD | 6.2 |
| 6.1, 6.2 | 7.2 |
| 7.2 | 8 |
| 8 | ZUS |

Regeln im Lauf (`Obsidian/_tools/board_sync.py`, gestartet über `_tools/daily.sh`,
08:00 über GitHub Actions; der lokale launchd-Job `com.projectjlu.daily` ist seit
23.11.2026 entladen und deaktiviert):

- `\todo` offen → Karte nicht in Done; `\todo` verschwunden → Done mit Datum.
- Blocker offen → Vermerk `· blockiert: X offen`. Blocker erledigt → `#ai` wandert von
  To Do nach Doing mit `· freigegeben durch X (Datum)`; `#person` und `#team` werden nur
  markiert, nie entschieden und nie verschoben.
- `#ai` in Doing mit erledigten Blockern → Folgearbeit in `_tools/jobs.py`. Sie setzt
  ausschließlich ein, was `report/data/ergebnisse.json` liefert (`latex` je Karte, `summary`
  fürs Board). Fehlt Datei, Eintrag oder Anker, bleibt das `\todo` stehen und die Karte
  trägt `· wartet: <Grund>`. Es gibt keinen Schätzwert und keine erfundene Zahl.
- Ein Häkchen an einer Berichtskarte, deren `\todo` noch steht, wird sichtbar
  zurückgenommen: Kästchen wieder leer, Vermerk `· offen: \todo steht noch`.
  Eine Karte gilt nur dann als erledigt, wenn die Stelle im Bericht wirklich gefüllt ist.
- Manuell nach Doing gezogene Karten mit offenem `\todo` bleiben dort.
- Ohne Änderung wird keine Notiz und keine `.tex`-Datei geschrieben; `board.log` bekommt
  höchstens eine Bestätigungszeile pro Tag. Ein zweiter Lauf am selben Tag ist identisch.

Neun Karten sind an genau eine `\todo`-Stelle gebunden:

| Karte | Datei | Zeile |
|---|---|---|
| 6.1 Abweichungsraten | `report/chapters/06_ergebnisse.tex` | 29 |
| 6.2 Verfahrensvergleich | `report/chapters/06_ergebnisse.tex` | 53 |
| 6.3 Fehleranalyse | `report/chapters/06_ergebnisse.tex` | 73 |
| 6.4 Fall 2 (Versionsartefakt) | `report/chapters/06_ergebnisse.tex` | 98 |
| 7.2 Urteil je Hypothese | `report/chapters/07_diskussion.tex` | 49 |
| 8 Fazit-Zahl | `report/chapters/08_fazit.tex` | 15 |
| ZUS Ergebnissatz | `report/frontmatter/abstrakt.tex` | 18 |
| A.1 Faktkatalog | `report/backmatter/anhang.tex` | 9 |
| A.3 Modell/Prompt/Umgebung | `report/backmatter/anhang.tex` | 67 |

Geprüft am 21.11. auf Vault-Kopien mit demselben Einstiegspunkt `daily.sh`:

| Szenario | Ergebnis |
|---|---|
| KORPUS abgehakt | GOLD `freigegeben`, 6.1/6.3/6.4 nach Doing, Log „keine Messdaten", `\todo` bleibt |
| zusätzlich `ergebnisse.json` (Testdaten) | 6.1/6.3 eingesetzt, Karten Done mit `· Ergebnis`, `\todo` weg; 6.4 loggt fehlenden Eintrag |
| A.3-`\todo` entfernt | A.3 Done, kein Job, A.1 unberührt |
| 7.2 manuell nach Doing | bleibt Doing, `blockiert: 6.1, 6.2 offen` |
| zweiter Lauf | keine Notiz und keine `.tex` geändert (md5 identisch) |

Protokoll: `Obsidian/_tools/board.log` — Ereignisse immer, sonst höchstens eine
Bestätigungszeile pro Tag. Solange `report/data/ergebnisse.json` fehlt,
bleiben alle Messzahlen offen — die Kette ist scharf, aber ohne Daten tut sie nichts.

## Stand der Arbeitspakete

| Paket | Stand | Notiz |
|---|---|---|
| Themenwahl | Empfehlung fertig, Entscheidung offen | [[Vergleich und Empfehlung]] |
| Literatur | **13 zitierte Einträge am 21.11. am Original geprüft**, 2 Fehlzuschreibungen korrigiert; Reserve-Einträge und 3.5-Quelle offen | [[Literatur]] |
| Methodik | Messdesign entworfen | [[Methodik]] |
| Datenquellen | Adressen und Fassungen erfasst | [[Datenquellen]] |
| Hypothesen | drei Kandidaten, falsifizierbar | [[Hypothesen 3.1]] |
| Projektplan | 17-Wochen-Raster | [[Projektplan]] |
| GitLab | Gesamtrepo geklont (29.11.); eigenes Arbeitsrepo `gamma-3-2-aktualitaet` **lokal fertig** (29.11., `6c7e080`), Remote und Einladung offen | [[GitLab-Zugang und Repo-Anlage]] |
| Kommunikation | E-Mail 1 versandfertig; **E-Mail 2 inkl. Exposé layoutgeprüft und versandfertig** (2 Platzhalter, Sperrdatum 27.11.) | [[Kommunikationsplan]] · [[E-Mail 2 – Kurzexposé]] |
| Satz | `report/` baut mit tectonic: Bericht 22 Seiten (13 Textseiten), Exposé 1 Seite; **9 `\todo` offen** (7 Messzahlen, 2 Entscheidungen) | [[LaTeX-Bericht]] |

## Was in dieser Woche zählt

1. Eigenes Arbeitsrepo anlegen und die Betreuung als Reporter oder Gast einladen
   (Pflicht aus dem Protokoll vom 27.11.).
2. Antwortmail mit den Workspace-Zeiten senden; danach erster Login und prüfen, ob
   Python/R vorhanden sind und Abrufe nach außen erlaubt sind.
3. Projektplan und **eine** klar formulierte Hypothese bis 18.12. im Arbeitsrepo;
   parallel den Bericht von 3.1 auf 3.2 umstellen.

## Automatisch (Fristen und Board)

Dieser Block wird bei jedem Tageslauf aus `Obsidian/_tools/fristen.json` und dem Board
neu geschrieben. Nicht von Hand bearbeiten — Änderungen gehören in `fristen.json`.

<!-- AUTO:START -->
**Fristen (automatisch, Stand 2026-12-19)**

| Termin | Was | Abstand | Wer |
|---|---|---|---|
| 2026-11-27, 11:00 | Zuteilung der Einzelarbeiten, erster Jour fixe (online) | ☑ erledigt 27.11.2026 | team |
| 2026-12-01 | Offizieller Start des Bearbeitungszeitraums | **überfällig seit 18 T.** | team |
| 2026-12-18, 11:00 | Gesamtmeeting vor Weihnachten (online) | **überfällig seit 1 T.** | team |
| 2027-01-29, 11:00 | Großer Jour fixe aller Teams, verbindlich | in 41 Tagen | team |
| 2027-02-26, 11:00 | Großer Jour fixe aller Teams, verbindlich | in 69 Tagen | team |
| 2027-03-25 | Zieltermin für die Abgabe | in 96 Tagen | person |
| 2027-03-26, 11:00 | Abschlussgespräch (optional) | in 97 Tagen | team |
| 2027-04-01 | Abgabe im Abgaberepo der Betreuung | in 103 Tagen | person |

Board: 4 von 17 Karten erledigt; Quellenstand in [[Abgaben (auto)]].
<!-- AUTO:END -->

## Automatik, Repo und Datenschutz (23.11.2026)

- **GitHub Actions läuft.** Run 45099269485 (Tageslauf, 23.11.) war erfolgreich:
  10 Steps, echter Runner, `Bestätigt: Discord: gesendet (HTTP 204)`. Der Lauf hat
  seinen Commit selbst gepusht (`Tageslauf 2026-11-23: Quellen eingelesen, Board
  fortgeschrieben`). Der Author-Guard ist nach dem Fix für Force-Pushes grün
  (`dd6d854`).
- **Repo öffentlich.** `dotrung1998/Trung_Do_Spezializierungsmodul` ist seit 23.11.2026
  public (vorher privat).
- **Geschichte bereinigt.** Matrikelnummer und HRZ-Kennung stehen überall nur noch als
  `[Matrikelnummer]` / `[HRZ-Kennung]`. Die beiden gebauten PDFs (das Titelblatt druckte
  die Nummer) sind aus Baum und Geschichte entfernt, ebenso alle alten Commits per
  Force-Push (`+ e65d683...4196ea8`). Geprüft über alle 13 Commits von `origin/main`:
  **0 Treffer** für beide Werte, **0 PDF-Objekte**.
  **Grenze:** Die alten SHAs antworten über die API weiterhin; restlos weg sind sie erst
  nach einem Purge durch den GitHub-Support. Wegen der öffentlichen Phase ist die
  HRZ-Kennung als bekannt zu behandeln.
- **Titelblatt lokal.** `report/private.tex` (ignoriert, chmod 600) definiert
  `\matrikelnummer`. `main.tex` und `expose.tex` binden die Datei nur ein, wenn sie
  existiert; sonst bleibt der Platzhalter. Geprüft: mit Datei steht die Nummer im PDF,
  ohne sie baut es mit Platzhalter (rc=0).
- **Lokal.** Der LaunchAgent `com.projectjlu.daily` bleibt entladen und deaktiviert; es
  läuft nur der Cron in Actions.
- **Discord.** Das Secret `DISCORD_WEBHOOK` funktioniert (HTTP 204 im Run). Kommt im
  Channel nichts an, zeigt der Webhook auf einen anderen Kanal als den beobachteten.

## Discord-Bericht (24.11.2026)

`_tools/discord_notify.py` sendet seit dem 24.11. mehrere Nachrichten statt einer:
Lage (Quellen, Board, Änderungen), alle Fristen mit Begründung, offene Karten und
Entscheidungen, danach jede fällige Mail als **ein** Codeblock mit Kopierknopf.
Discord setzt an Codeblöcke einen Kopierknopf; Betreff und Mailtext stehen deshalb
zusammen in einem Block.

Geprüft mit `--dry-run`: 4 Nachrichten, längste 1953 von 2000 Zeichen; mit `--all`
6 Nachrichten (alle drei Mails). Matrikelnummer und HRZ-Kennung bleiben Platzhalter,
`shield()` entfernt lange Zahlenfolgen vor dem Senden. Die Quellen-Notiz wird nur bei
Änderung neu geschrieben; ältere „Geändert“-Listen erscheinen deshalb nicht als heutige
Änderung.

**Webhook (24.11.2026).** Der Kanal wurde gewechselt. Das GitHub-Secret
`DISCORD_WEBHOOK` trägt den Stand 24.11., 18:56; die lokale Datei
`~/.config/projektjlu/discord-webhook` wurde am Abend aus der Zwischenablage neu gesetzt
(chmod 600, Wert nicht im Vault). Testversand an den neuen Kanal: 4 Nachrichten,
HTTP 204 je Nachricht. Beide Wege — Actions und Mac — sind damit aktualisiert.
