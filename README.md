## Prüfungsaufgabe 1: Recomender Systems
## Starten der Umgebung
Das Notebook kann per mybinder (https://mybinder.org/) geöffnet werden.
Folgende Daten müssen in die Felder eingetragen werden:
* Github Repo: https://github.com/simon1805/Recomender-Systems.git
* Git ref: main
* File to open: index.ipynb 
## Dokumentation
- Ziel ist es ein Empfehlungssystem zu erstellen. Es sollen in dem Fall Filme empfohlen werden, die möglichst ähnlich zu einem bestimmten Film sind
- Dazu folgt zuerst eine "Explorative Daten Analyse"
- Um später herauszufinden welche Filme dem einen Film ähneln wird eine Matrix erstellt, mit der user_id auf der einen Achse und Filmtitel auf der anderen. In jeder Zelle steht dann die Bewertung, somit können die Korrelationen bestimmt werden
- Durch Bearbeitung der Daten kann ein besseres Empfelungssystem erstellt werden.
## Erwartetes Ergebnis

- Die explorative Datenanalyse zeigt erste Muster im Nutzerverhalten sowie Zusammenhänge zwischen Filmratings.
- Die erstellte Nutzer‑Film‑Matrix ermöglicht es, Korrelationen zwischen Filmen zu berechnen und damit Ähnlichkeiten zu bestimmen.
- Das Empfehlungssystem liefert eine Liste von Filmen, die dem ausgewählten Referenzfilm am ähnlichsten sind.
- Typische Ausgaben des Systems umfassen:
  - Berechnete Korrelationswerte zwischen Filmen
  - Gefilterte und sortierte Empfehlungslisten
- Die Ergebnisse sind reproduzierbar, wenn alle Zellen des Notebooks vollständig ausgeführt werden.