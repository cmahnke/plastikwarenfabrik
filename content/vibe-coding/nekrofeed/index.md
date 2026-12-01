---
title: "NekloFeed: Nekrolog-Aggregator als RSS-Feed"
date: 2026-12-01T21:43:17+01:00
---

![NekloFeed Logo](logo.jpeg)

Wikipedia pflegt mit dem [deutschen Nekrolog](https://de.wikipedia.org/wiki/Nekrolog_2026) und der englischen Seite [Deaths in 2026](https://en.wikipedia.org/wiki/Deaths_in_2026) zwei sehr aktive Listen verstorbener Persönlichkeiten. Wer die Entwicklungen lieber in seinem Feed-Reader liest statt die Seiten manuell zu durchstöbern, bekommt mit **NekloFeed** einen einzigen, deduplizierten RSS-Feed.

Live ist das Ganze unter

* [https://cmahnke.github.io/nekrofeed/](https://cmahnke.github.io/nekrofeed/)
* [https://cmahnke.github.io/nekrofeed/feed.xml](https://cmahnke.github.io/nekrofeed/feed.xml)

Die Startseite parst den Feed direkt mit JavaScript (`fetch` + `DOMParser`) und bietet Abonnieren- und Kopieren-Buttons — ganz ohne Framework.

## Wie es funktioniert

1. **Holt** die aktuelle Monatsseite beider Sprachversionen über die MediaWiki-API (`action=query`, `prop=revisions`). „Aktueller Monat“ ist `Europe/Berlin` — deutsche Seite `Nekrolog_{Monat}_{Jahr}`, englische Seite `Deaths_in_{Jahr}` mit dem jeweiligen Monatsabschnitt.
2. **Parst** die deutsche Tabelle (`Tag | Name | Beruf | Alter | Beleg`) und die englischen Tages-Aufzählungen und überführt beides in einen einheitlichen Eintrag.
3. **Dedup** via Wikidata-QID (`prop=pageprops`, `wikibase_item`). Deutsche und englische Varianten derselben Person fallen in eine Zeile zusammen. Seiten ohne Artikel (Redlinks) bekommen einen Fallback-Key aus Name + Todestag und werden bei jedem Lauf erneut versucht.
4. **Speichert** in eine SQLite-Datenbank (`data/nekrofeed.db`, das „Backlog“ aller verarbeiteten Personen), ein menschenlesbares Archiv (`data/archive/<YYYY-MM>.json`) und `data/state.json` mit den Seiten-Revisionen.
5. **Erzeugt** `docs/feed.xml` (RSS 2.0). GUID ist das Wikidata-Item, `pubDate` der Todestag um 12:00 Uhr Berliner Zeit — dadurch bleibt die Sortierung stabil und der Feed springt nicht bei jedem Lauf um. Wenn keine der beiden Quellseiten sich geändert hat, beendet sich der Lauf früh (`changed_since`-Check) und es gibt keinen leeren Commit.

## Automatik

Ein GitHub-Actions-Workflow läuft alle zwei Stunden (`0 */2 * * *`, plus manueller Dispatch), führt `python -m nekrofeed` aus und committet `data/` und `docs/`. Ein weiterer Workflow deployt `docs/` auf GitHub Pages. Weibere: Die CI läuft Lint (`ruff`) und Tests (`pytest`) bei jedem Push und Pull Request — und auch manuell.

## Technik im Detail

* Reines Python (Standardbibliothek, kein `pip install` nötig) — `urllib`, `sqlite3`, `json`, `xml.etree`.
* Wikimedia-Respekt: identifizierbarer User-Agent (`NekloFeed/1.0 (…; User:CMahnke)`), Retries mit exponentiellem Backoff und Beachtung von `Retry-After` bei 429/503, Fail-fast bei 4xx-Fehlern.
* Getestet: 13 Offline-Unit-Tests (Parser inkl. Pipelinks, QID-Merge, RSS-Wohlgeformtheit/-Sortierung, Retry-Verhalten).

## Attribution

Wikipedia-Inhalte stehen unter [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.de). NekloFeed verlinkt auf Wikipedia und Wikidata und republishiert keine Artikeltexte über kurze, faktische Beruf-/Altersfelder hinaus. Der Code steht unter MIT — der Repository-Link steht im NekloFeed-Projekt selbst.
