---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

<!--
Skeleton. Delete this comment when you fill the guide.
- When: after the plan is confirmed, before any content. Replace every placeholder comment below; none may remain
  (`lernapps check`, rule app-content-guide, fails once the plan is in Commit).
- Keep the headings.
- Concrete, for an agent without your conversation: files, ids, data files, one example.
  - No: "Use varied exercises with figures where they help."
  - Yes: "Every page ends with section `uebung`: one `generated` exercise of pattern 'Ohmsches Gesetz' from
    `src/data/widerstaende.yaml`, one `matching` of symbols and parts."
- Content decision changes → update this file in the same commit.
- Public: no personal data, no goals of one learner.
-->

## Curriculum

Fach Geschichte, Strang geschichte/nationalsozialismus der Lernlandkarte (https://lernapps.net/apps/map/geschichte.json). Orientierung: Kerncurriculum Hessen, LehrplanPLUS Bayern, Kernlehrplan NRW laut Karte. Keine Klassenstufe in Texten.

## Competencies

Kapitel ausgrenzung: antisemitismus (antisemitismus.yaml), entrechtung-der-juden (entrechtung.yaml), novemberpogrom-1938 (novemberpogrom.yaml), weitere-verfolgte (weitere-verfolgte.yaml); Wiederholung wiederholung.yaml (ns-ideologie, ermaechtigungsgesetz, terror-und-verfolgung, juden-im-19-jahrhundert). Kapitel holocaust-erinnerung: holocaust, erinnerung-an-den-ns; Wiederholung vernichtungskrieg.

## Content structure

Jede Seite: Einstieg mit Leitfrage und Lebensweg (id einstieg), Quelle mit Quellenkärtchen (table, rowHeaders, Zeilen Was/Wer/Wann/Für wen/Warum/Überrest oder Tradition), Übung (id uebung). Kapitelenden mit Urteil (weitere-verfolgte, erinnerung). Zeitstrahl (G-01) auf antisemitismus und holocaust. Hinweis (note) auf den Wiederholungsseiten am Kapitelanfang.

## Terminology

Sprache der Täter immer in Anführungszeichen und erklärt („Rasse“, „arisch“, „Endlösung“, „Judenstern“). Neutral: Novemberpogrom statt „Reichskristallnacht“. Anrede du/you. Jede Seite erklärt ihre Fachwörter selbst (Notiz „Wörter auf dieser Seite“), Glossarbegriffe nur einmal als definition.

## Exercise patterns

Quellen einordnen (single-choice mit quote als material), Stufen ordnen (ordering ohne Zahlen), Täterwörter zuordnen (matching), Belege wählen (multiple-choice), Urteil (single-choice), am Kapitelende offene Aufgabe (open-task) mit den beiden Fragen und Musterantwort. Falsche Optionen sind gleich lang und typische Fehlvorstellungen. Kein Rollenspiel, keine Spielelemente.

## Figures

Fotos nur von Gegenständen und Orten (Judenstern „Jood“, Neue Synagoge 1878, Mahnmal Sachsenhausen), mit Quelle, Urheber, Lizenz im figure-Block. Keine Fotos von Toten, Gewalt oder Erniedrigten. Zeitstrahl: Komponente ZeitstrahlAnzeige (src/components, Kopie aus Branch vorgaben).

## Components

Je Komponente eine Zeile. Bei der ersten Nutzung steht direkt vor der Komponente, was man sieht und bedient; spätere Seiten nennen nur die Aufgabe („Darauf antwortet …“).

| Name | Einführung | Bedienung | Begriffe | Beschriftungen und Farben |
|---|---|---|---|---|
| Zeitstrahl (ZeitstrahlAnzeige, `massstab: leben`) | ausgrenzung/antisemitismus, `einstieg` | nur lesen, nichts anklicken | Zeitstrahl, Kästchen (ein Jahr), Raute ◆ | „Maßstab: …“, „Ein Kästchen ist ein Jahr.“, „Eingetragen:“; Ereignisjahr blau mit dickem Rand und ◆; gleiche Ereignisnamen wie im Text („Systematische Deportationen beginnen“) |
| Zeitleiste (`timeline`, src/data/entrechtung.yaml) | ausgrenzung/entrechtung, `zeitleiste` | nur lesen, von oben nach unten | Zeitleiste (en: list of dates), nie „Zeitstrahl“ | je Eintrag Datum, Name, Erklärung |
| Quellenkärtchen (`table`, `rowHeaders`) | ausgrenzung/antisemitismus, `quelle` | nur lesen, Zeile für Zeile | Quellenkärtchen, Überrest, Tradition | „Quellenkärtchen zu …“; Zeilen Was, Wer, Wann, Für wen, Warum, Überrest oder Tradition; ohne eigene Farbe |

## Sources

Siehe .vibe/research-holocaust.md: Stolpersteine Berlin, USHMM, Reichsgesetzblatt (servat.unibe.ch), Avalon, bpb. Zitate im Wortlaut gegengelesen vom Fachprüfer; unbelegt oder ungeprüft: Rechte am Bild der Anne Frank Stichting und der HU-Mediathek, Verlag/Ausgabe des Friedländer-Buchs.

## Sprache

Nach Wolf Schneider: kurze Sätze, ausgeschriebene Zusammenhänge (weil, deshalb, trotzdem), Motive aller Beteiligten (Täter nur sachlich), ein Gedanke je Absatz, vor Zeitstrahl und Tabelle ein Fragesatz. „Darstellung“ nur neben einer Quelle.

## Adding a chapter or round

1. Seite als YAML in src/<kapitel>/, 2. in chapter.yaml unter pages eintragen, 3. Quellenkärtchen und Übung nach Muster entrechtung.yaml, 4. Zahlen mit Quelle und Spanne, 5. npx vp build, npx --no -- lernapps check.

## Rules learned from mistakes

Texte mit „: “ in YAML in Anführungszeichen setzen. Bilder und dist/ nicht committen (dist ist ignoriert). Zum Pogrom nur belegen, dass die Gestapo vorab Festnahmen anordnete; nicht behaupten, die Gewalt sei vorab verabredet gewesen.
