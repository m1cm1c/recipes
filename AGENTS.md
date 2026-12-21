# Hinweise zur Rezeptsammlung

## Aufbau und Bearbeitung

- Die Website ist eine persönliche deutschsprachige Sammlung von Kochrezepten und Getränken für ihren Besitzer. Seine üblichen Zutaten und Abläufe können vorausgesetzt werden. Die Quelldatei ist `src/recipes.org` (Emacs Org Mode). Änderungen an Rezepten erfolgen dort.
- Die vorhandene Gliederung beibehalten: Kategorien mit `*`, Rezeptnamen mit `**`, Abschnitte mit `***`. Neue Rezepte innerhalb der passenden Kategorie alphabetisch einsortieren.
- Übliche Abschnitte sind `*** Zutaten` und `*** Zubereitung` in dieser Reihenfolge. Tatsächlich relevante Alternativen oder Varianten können unter `*** Alternativen` oder `*** Varianten` folgen.
- Kurze, sachliche Rezeptnamen und direkte Zubereitungsanweisungen auf Deutsch verwenden. Keine werblichen Einleitungen, Emojis, dekorativen Überschriften oder zusätzlichen Angaben zur Nährwertberechnung. Bekannte Portionsangaben direkt unter dem Rezeptnamen nennen. Garzeiten in den Zubereitungsschritten angeben.

## Zutaten

- Die Zutaten als zweispaltige Org-Tabelle mit den Überschriften `*Menge*` und `*Zutat*` angeben. Tabellen mit `|` und der Org-Trennzeile mit `+` schreiben, Spalten sauber ausrichten.
- Zutaten in der Reihenfolge ihrer ersten Verwendung bei der Zubereitung auflisten. Jede Zutat nur einmal aufführen, auch wenn sie in mehreren Schritten verwendet wird.
- Mengen in g, kg, ml, l, Tassen, Zehen, Esslöffeln oder Teelöffeln angeben. `Esslöffel` und `Teelöffel` ausschreiben. Bei Stückzahlen genügt die Zahl. Gewichte in Gramm eignen sich besonders für Wasser und abwiegbare Zutaten.
- Bei Zutaten, deren Menge nach Geschmack oder Bedarf bestimmt wird (z. B. Salz, Pfeffer, Muskatnuss), das Mengenfeld leer lassen. Den Zutatennamen ohne Zusätze wie „nach Bedarf“ angeben. Eine ausdrücklich benötigte oder erprobte Gewürzmenge hingegen beibehalten.
- Zutaten möglichst knapp bezeichnen. Bei Reis ist die ungekochte Menge selbstverständlich. Der Besitzer verwendet standardmäßig Basmatireis, daher in Rezeptnamen und Zutaten einfach `Reis` schreiben, solange keine andere Reissorte ausdrücklich benötigt wird. Verarbeitungsschritte wie Würfeln, Schneiden und Kochen in die Zubereitung schreiben. Unterscheidungen wie TK, geröstet, gesalzen oder besondere Sorten nur angeben, wenn sie für das Rezept relevant sind.
- Bei tatsächlich verwendeten speziellen Fertigprodukten den Händler oder die Marke bei Bedarf in Klammern ergänzen, z. B. `TK-Rahmspinat (Penny)`. Keine Bezugsquellen erfinden.
- Gemüsebrühe in der Regel als zwei Zutaten angeben: Wasser und Gemüsebrühenpulver, jeweils mit konkret benötigter Menge. Der Nutzer verwendet üblicherweise Gut & Günstig Klare Gemüsebrühe von Edeka oder Gemüsebrühenpulver von Aldi. Das Pulver besteht zu ca. 50 % aus Salz. Bei der Dosierung berücksichtigen, dass z. B. 2 g Pulver ca. 1 g Salz enthalten. Besonders bei bereits gewürzten Zutaten sparsam dosieren und erst am Ende bei Bedarf nachsalzen. Die Pulvermenge auf das jeweilige Gericht abstimmen.

## Zubereitung

- Nummerierte Schritte mit kurzen, konkreten Sätzen im Infinitiv formulieren, z. B. „Die Zwiebeln würfeln.“ oder „Die Sahne hinzugeben und vermischen.“
- Die Reihenfolge der Zutatenliste mit den Schritten abgleichen und sicherstellen, dass alle Zutaten verwendet werden. Bei Bedarf Mengen, Temperaturen und Garzeiten in den Schritten nennen. Zusätzliche Hinweise können als eingerückte Aufzählung unter dem betreffenden Schritt stehen. Länger dauernde Arbeitsschritte früh beginnen und parallel ausführen, soweit praktisch möglich. Offensichtliche Anrichte- oder Verteilanweisungen weglassen.
- Bei Änderungen an bestehenden Rezepten die bestätigten Mengen, die verwendeten Produkte und den wesentlichen Zubereitungsablauf beibehalten, soweit keine Änderung gewünscht ist. Unbekannte Mengen nicht als erprobte Angaben ausgeben.
- Andere Rezepte, vorhandene Kapitel und die Org-Dokumentkopfzeilen bei einer Einzeländerung unverändert lassen.

## Website und Überprüfung

- `make html` erzeugt aus `src/recipes.org` mittels Emacs die Datei `build/index.html`. Generierte Dateien nicht von Hand bearbeiten oder committen.
- Bei verfügbarer Build-Umgebung den HTML-Export mit `make html` prüfen. Ansonsten den Org-Quelltext, die Tabellenstruktur, die Sortierung und die Übereinstimmung von Zutaten und Zubereitung prüfen.
- Der Workflow `.github/workflows/build_and_deploy.yml` baut und veröffentlicht die Website bei Pushes auf `master` mit `make all`. `make publish` und `make all` sind daher keine rein lokalen Build-Prüfungen.

## Commits

- Unterschiedliche Aufgaben nach Möglichkeit in separaten Commits abbilden.
- Bei durch einen KI-Assistenten erstellten Commits diesen mit einem `Co-authored-by`-Trailer aufführen.
