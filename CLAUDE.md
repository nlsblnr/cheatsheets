# CLAUDE.md

Repo für Prüfungs-Cheatsheets (LaTeX). Ein Ordner pro Fach: `Informatik (HS26)/`, `Lineare Algebra (HS26)/`.
Beide nutzen dieselbe Vorlage (Struktur, Bausteine und „Platz sparen“ unter Informatik gelten auch für
Lineare Algebra, Abweichungen stehen im jeweiligen Abschnitt).

## Zusammenarbeit

- Mit dem User auf **Deutsch** kommunizieren; Stil der Antworten an bisherige Konversationen anlehnen.
- Wenn der User neuen Inhalt will: die LaTeX-Dateien direkt anpassen, bauen, Seitenzahl prüfen,
  committen und pushen.
- **Direkt auf `main` pushen ist erlaubt** (kein Feature-Branch, kein PR nötig).
- Das gebaute `cheatsheet.pdf` mitcommitten (die `.gitignore` erlaubt genau diese Datei), damit der
  User es direkt ansehen kann.
- **Fehler im Wunsch des Users:** Will der User etwas aufs Cheatsheet, das offensichtlich falsch ist,
  es **nicht** einfach einbauen. Stattdessen zuerst deutlich sichtbar warnen (eigener, fett
  markierter Absatz ganz am Anfang der Antwort, z. B. „⚠️ **Achtung: … ist so nicht korrekt**“),
  kurz begründen, einen Korrekturvorschlag machen und auf seine Bestätigung warten. Erst danach
  die Anpassung vornehmen.
- Unklare Fachinhalte nicht erfinden: lieber nachfragen oder in der Antwort markieren, was
  geprüft werden sollte.

## Informatik (HS26)

- Limit: **max. 8 Seiten** (4 A4-Blätter, beidseitig). Nach jedem Build prüfen:
  `pdfinfo cheatsheet.pdf | grep Pages`. Wird es knapp, dem User Bescheid geben und Kürzungen
  vorschlagen (siehe „Platz sparen“).
- Kurs ist offenbar ETH „Informatik“ (C++, PRE/POST-Bedingungen, Fliesskommazahlen F*). Default-Sprache
  in `lstlisting` ist deshalb C++.
- Inhalt auf Deutsch (babel `ngerman`, Schweizer Schreibweise: „ss“ statt „ß“), Fachbegriffe gern
  englisch wie in der Vorlesung.
  Wegen `ngerman` ist `"` im Fliesstext aktiv (Fehler!): `\textquotedbl{}` schreiben, z. B.
  `\texttt{\textquotedbl{}x.h\textquotedbl{}}`. In `lstlisting`/`\lstinline` geht `"` normal.
- Zulässige Mindestschriftgrösse/sonstige Regeln sind nicht bekannt – Vorlage nutzt 10pt, 5 Spalten,
  A4 quer. Nicht ohne Rückfrage verkleinern.

### Struktur

| Datei | Zweck |
| --- | --- |
| `cheatsheet.tex` | Setzt das Sheet zusammen: eine `\input{sections/...}`-Zeile pro Thema (Reihenfolge = Reihenfolge im PDF). |
| `sections/*.tex` | Inhalt, eine Datei pro Thema. Neue Datei aus `sections/_Vorlage.tex` kopieren (erste Zeile `% !TEX root = ../cheatsheet.tex`). Dateinamen ohne Leerzeichen, `Thema_Name.tex`. |
| `src/header.tex` | Layout (Seite, Font Carlito, Spalten, Listen, Heading-Balken, listings-Stil). |
| `src/newcommands.tex` | Helfer + eigene Shortcuts (unten bei „Yours“ ergänzen). |
| `images/` | Bilder (z. B. zugeschnittene Folien-Screenshots). |

Solange keine Section existiert, steht in `cheatsheet.tex` ein `\mbox{}`-Platzhalter – beim ersten
echten `\input` entfernen.

### Bausteine der Vorlage

- Überschriften: `\section` (roter Balken), `\subsection` (dunkelgrau), `\subsubsection` (hellgrau),
  `\paragraph{Begriff}` (run-in, unterstrichen).
- Bild: `\colpic[0.9]{datei}` (Anteil der Spaltenbreite, Default 0.5, Endung weglassen).
- Box für Wichtiges: `\begin{kasten}{Titel} ... \end{kasten}`.
- Rote Warnbox: `\begin{warnung}{Titel} ... \end{warnung}` (in Lin Alg kompakter und mit automatischem
  „ACHTUNG:“ vor dem Titel).
- Allgemeine Syntax mit kursiven Platzhaltern (nur Informatik): `\begin{lstlisting}[escapechar=@]` und
  `@\ph{condition}@` (Muster: `sections/Kontrollstrukturen.tex`).
- Code: `\begin{lstlisting} ... \end{lstlisting}` (C++), inline `\lstinline|...|`.
  Umlaute in Code sind via `literate` abgedeckt.
- Pseudocode: `\begin{algorithmic}[1] \State ... \For{} \EndFor \end{algorithmic}` (algpseudocodex).
- Tabellen: `booktabs`, `tabularx` (`\begin{tabularx}{\columnwidth}{|X|X|}`), Mathe-Spaltentypen
  `L`, `C`, `R` (Zellen automatisch in `$...$`).
- Mathe-Shortcuts: `\N \Z \Q \R`, `\bigO`, `\floor{}`, `\ceil*{}`, `\mat{A}`, `\bm{a \\ b}`, `\dd x`,
  `\impl`, `\ifff`; Farben `\red{}`, `\blue{}`, `\gray{}`.
- `\newcolumn` springt in die nächste Spalte.
- Informatik nutzt `\raggedcolumns` vor `multicols*` (Spalten von oben gefüllt, keine gestreckten Lücken
  vor Boxen am Spaltenende).
- Die ursprünglichen Beispiel-Sections des TAs (mit Anwendungsbeispielen aller Bausteine) liegen in
  der Git-History: `git show 2646377:"Informatik (HS26)/sections/<Datei>.tex"`
  (Start_Here, Headings_and_Lists, Math, Tables, Pictures_and_Boxes, Code_and_Pseudocode,
  Squeezing_More_In, Writing_a_Good_Cheat_Sheet, Disclaimer).

### Platz sparen (Reihenfolge der Massnahmen)

1. Tabelle/Formel statt Satz, Abkürzungen (w/, w/o, iff, s.t., ⇒), Bilder kleiner (`\colpic[0.6]`).
2. `{\small ...}` um dichte Teile, `\setlength{\tabcolsep}{2pt}` in Tabellen.
3. Erst nach Rückfrage: 6 Spalten (`multicols*{6}`), kleinere Ränder als 5 mm, kleinere Schrift.

## Lineare Algebra (HS26)

- Limit: **max. 2 Seiten** (1 A4-Blatt, beidseitig) – sehr knapp, also von Anfang an dicht schreiben
  (Formeln/Tabellen statt Sätze). Nach jedem Build `pdfinfo cheatsheet.pdf | grep Pages`; ab ca.
  1,5 Seiten dem User Bescheid geben und Kürzungen vorschlagen.
- Gleiches Layout wie Informatik (10pt, 5 Spalten, A4 quer, Carlito); nicht ohne Rückfrage ändern.
- Inhalt auf Deutsch (Schweizer Schreibweise), Fachbegriffe/Notation wie in der Vorlesung – Notation
  (Vorlesung: `Bild A`, `Kern A`, Matrizen $n \times k$) beim User erfragen, wenn unklar.
- Unterschiede zur Informatik-Vorlage:
  - kein `listings` (kein Code); `algpseudocodex` ist noch da (z. B. für Gauss-Elimination).
  - kleinere Abstände um abgesetzte Formeln (`\abovedisplayskip` usw. in `src/header.tex`) und
    `\arraycolsep` 2pt (schmalere Matrizen).
  - Lin-Alg-Shortcuts in `src/newcommands.tex`: `\C`, `A\T` (transponiert), `A\Hm` (konj. transponiert, `\H` ist ein Akzent), `A\inv`, `\rank`,
    `\Span`, `\Bild A`, `\Kern A` (Notation der Vorlesung, nicht `\Img`/`\Null`/`\Col`), `\diag`, `\trace{A}`, `\norm{x}`, `\abs{x}`,
    `\pmat{a & b \\ c & d}` (runde Klammern), `\vmat{...}` (Determinante), dazu `\bm{...}` (eckig).
    Achtung: `\pm` ist ± – nicht überschreiben.
  - Wegen `\linespread{0.5}` kleben Matrixzeilen aneinander: abgesetzte Matrizen in
    `{\small\linespread{0.9}\selectfont\[ ... \]}` setzen (`\arraystretch` hilft nicht).
  - Spalten sind nur ~158pt breit: Tabellen mit 2 Formeln pro Zeile passen meist nicht. Listen von
    Formeln als Fliesstext setzen, der nicht in Formeln umbricht (Muster: „Rechenregeln“ in
    `sections/Matrizen.tex`, `\binoppenalty=\relpenalty=10000`, `\raggedright`).

## Bauen

```bash
cd "Informatik (HS26)" && latexmk -pdf -interaction=nonstopmode cheatsheet.tex
cd "Lineare Algebra (HS26)" && latexmk -pdf -interaction=nonstopmode cheatsheet.tex
```

Danach Log auf Fehler und `Overfull \hbox` prüfen. Build-Artefakte (`*.aux`, `*.log`, …) sind ignoriert.
In einem frischen Cloud-Container ist TeX nicht installiert:

```bash
apt-get update && apt-get install -y --no-install-recommends texlive-latex-extra texlive-fonts-extra texlive-lang-german texlive-science texlive-plain-generic lmodern latexmk poppler-utils
```
