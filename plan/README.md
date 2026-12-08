# Plan: 3 Jahre in Teilen

Die Reihenfolge ist der 3-Jahres-Plan in `read_plans/3y_plan_de.csv`: 1.095 Schritte, ein Kapitel je Schritt,
die ganze Bibel, ungefähr in der Zeit der Ereignisse. Hier ist er in 189 Teile zu je 1 bis 8 Schritten
eingeteilt, ohne Datum, jeder mit einem Titel und einem Satz, worum es geht. "3 Jahre" ist nur ein Richtwert: jeder geht in
seinem Tempo, der eine in 1 Jahr, der andere in 3, der nächste in 5.

| Datei | Inhalt |
|---|---|
| `TEILE.md` | Die Übersicht zum Lesen: Einleitung für Neulinge, Wörter kurz erklärt, 14 Abschnitte, 189 Teile mit Stellen und Videos |
| `teile.csv` | Die Einteilung: erster und letzter Schritt, Titel, ein Satz je Teil |
| `teile_bauen.py` | Baut `TEILE.md` aus `read_plans/3y_plan_de.csv` und `teile.csv` und prüft, dass jeder Schritt in genau einem Teil steht |

Ändern: `teile.csv` bearbeiten, dann `python plan/teile_bauen.py` (Python 3, keine Zusatzpakete).
`TEILE.md` nicht von Hand ändern.

## Bibeltext

Empfohlen ist die Elberfelder Bibel von 1905 (die Fassung von 1905, nicht die überarbeitete Elberfelder;
gemeinfrei), jede andere deutsche Bibel geht auch. Die Teile enthalten nur Stellenangaben und eigene
Zusammenfassungen, keine Bibelzitate außer zwei kurzen Sprachbeispielen in der Einleitung. Die Kapitelzählung folgt `3y_plan_de.csv` und digitalen Ausgaben der
Elberfelder 1905 wie biblia.com (Joel 3 Kapitel, Maleachi 4). Die meisten deutschen Bibeln zählen dort wie die hebräische Bibel
(Joel 4, Maleachi 3); darum nennen die Schritte 837, 838, 840 und 841 beide Zählungen. Die Verheißung des Geistes
steht in Joel 2,28-32, in vielen Bibeln Joel 3,1-5.

## Geprüft

Jede Fassung prüfen zwei Leser mit Vetorecht: einer auf Bibeltreue (stimmt jede Aussage mit den genannten
Kapiteln, nichts hinzugedichtet, keine Zitate), einer mit dem Blick eines Suchenden ohne Vorwissen (verständlich,
ohne Kirchensprache, kein Druck). Diese Fassung haben beide freigegeben.
