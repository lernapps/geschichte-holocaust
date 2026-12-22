---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: code
prePushFailures: 1
failedChecks: { checks-pass: 3 }
---

# Plan: geschichte-holocaust, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-21. Explore, Plan, Code, Commit.*

## Goal

Lernende lesen und prüfen Quellen zur Ausgrenzung, Entrechtung und Ermordung der Verfolgten (Opfer zuerst, mit Namen und belegten Lebensgeschichten) und urteilen, warum und wie wir heute erinnern. Explainer de+en, ohne Klassenstufe, Branch work.

## Key decisions

- Archetyp explainer (Auftrag des Orchestrators, Issue lernapps/apps#523; Regeln: konzepte/epic/regeln.md, Nachträge 3-5 im Branch vorgaben).
- Strand geschichte/nationalsozialismus; Sprachen [de, en].
- Hauptfamilie: Margot Friedländer (geb. Bendheim), Mutter Auguste, Bruder Ralph, Vater Arthur, Berlin; belegt in .vibe/research-holocaust.md.
- Weitere Lebenswege: Ernst Lossa, Zilli Schmidt, August Dickmann. Kein Karl Gorath (Quellenkritik); Homosexuelle als Gruppe ohne Einzelbiografie.
- Komponenten: nur G-01 ZeitstrahlAnzeige (Kopie aus Branch vorgaben, mit Fix zs-name-rechts). Keine Karte (Issue verlangt keine).
- Keine Zahl in ordering-Optionen; keine Rollenspiele; Rückmeldungen sachlich.

## Notes

Kapitel 1 ausgrenzung (Seiten: wiederholung[recap], antisemitismus, entrechtung, novemberpogrom, weitere-verfolgte); Kapitel 2 holocaust (Seiten: holocaust, erinnerung).
Kompetenzen: antisemitismus, entrechtung-der-juden, novemberpogrom-1938, weitere-verfolgte, holocaust, erinnerung-an-den-ns. Recap: ns-ideologie, ermaechtigungsgesetz, terror-und-verfolgung, juden-im-19-jahrhundert (revolutionen), vernichtungskrieg.
Quellen: .vibe/research-holocaust.md. Bilder: Bilder-Session (Nachtrag 4). Offen: Rechteinhaber Zitat Z1 (Kleinzitat), Z2 CC BY-NC-ND unverändert.
Pro Kompetenz: Lernende leiten aus einer Quelle ab (Quellenkärtchen, Einordnung, Urteil); Rückmeldungen fangen die Fehlvorstellung 'alles wurde 1933 sofort verboten' / 'Pogrom war spontaner Volkszorn' / 'nur Juden wurden verfolgt' ab.
Umfang: Auswahl, keine Vollständigkeit; Zahlen nur mit Quelle und Spanne.

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] (skipped: Orchestrator-Auftrag liefert Antworten, Recherche in .vibe/research-holocaust.md) Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] (skipped: Orchestrator-Auftrag liefert Antworten, Recherche in .vibe/research-holocaust.md) Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] (skipped: Orchestrator-Auftrag liefert Antworten, Recherche in .vibe/research-holocaust.md) Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] (skipped: Orchestrator-Auftrag liefert Antworten, Recherche in .vibe/research-holocaust.md) Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] (skipped: Orchestrator-Auftrag liefert Antworten, Recherche in .vibe/research-holocaust.md) Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] (skipped: Orchestrator-Auftrag liefert Antworten, Recherche in .vibe/research-holocaust.md) Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] (skipped: Orchestrator-Auftrag liefert Antworten, Recherche in .vibe/research-holocaust.md) Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] (skipped: Orchestrator-Auftrag liefert Antworten, Recherche in .vibe/research-holocaust.md) Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Orchestrator-Auftrag (nicht Mensch): Arbeite autonom bis zum Vorschau-PR; Checkpoints per send_message melden, nicht warten.

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: what learners do in the app, what they learn.
- Learners: subject, school year, prior knowledge.
- Model and focus: an app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
- Hurdles: misconceptions and mistakes of the learners; the creator's examples and experiments.
- Content: who writes it (creator, you, from sources); own material (worksheets, tests).
- Amount: how much content in the first version; what comes later.
- Languages: German only, or German and English. Never English only.
- Look and feel: calm like a worksheet, or like a game (colours, praise, effects); dark mode.
- Terms: the creator's words for the main things in the app, used everywhere.
- Finding the app: what teachers and parents would search for.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] (skipped: Orchestrator-Auftrag: autonom) Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] (skipped: Orchestrator-Auftrag: autonom) Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] (skipped: Orchestrator-Auftrag: autonom) Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] (skipped: Orchestrator-Auftrag: autonom) Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] (skipped: Orchestrator-Auftrag: autonom) Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] (skipped: Orchestrator-Auftrag: autonom) Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Orchestrator-Auftrag: autonom bis PR, melden statt warten.

### Content method

Seiten: siehe Notes. Jede Seite: Leitfrage/Einstieg mit Lebensweg, Quelle mit Kärtchen (table), Einordnung, Übung (Quellen einordnen, Stufen ordnen ohne Zahlen, Perspektiven vergleichen), Gegenwartsbezug am Ende des Explainers.
Muster: Quellenkärtchen (Was? Wer? Wann? Für wen? Warum?), Leitfrage und Urteil (Kapitel 1 Ende, Kapitel 2 Ende).
Komponenten: nur ZeitstrahlAnzeige (G-01, Kopie): Lernhandlung = Einordnen des Abschnitts 1933-1945 im langen Strahl; Test in der Komponente; Text ohne JS als nojs. Kein Block ersetzt ihn (prefer-built-in-block: Epochenstrahl).
Daten: src/data/entrechtung.yaml (Zeitleiste-Ereignisse, timeline-Block wächst von Kapitel 1 zu Kapitel 2).
Bilder: Bilder-Session, Einbau mit source/author/licence; Text als Beschreibung wenn kein freies Bild.
Hinweis am Kapitelanfang: ein sachlicher Satz als note-Block. Sprache der Täter in Anführungszeichen mit Erklärung.

<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->
<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [ ] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [ ] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [ ] Load skill `lernapps-explainer`.
- [ ] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [ ] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [ ] Muster: Seite entrechtung (Zeitstrahl, Quellen, Übungen) komplett bauen, prüfen, pushen, Orchestrator melden
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [ ] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [ ] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [ ] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
- [ ] Gerüst: create, G-01 kopieren, app.yaml, Kapitelstruktur, Glossar
- [ ] Seiten antisemitismus, novemberpogrom, weitere-verfolgte, wiederholung
- [ ] Kapitel 2: holocaust, erinnerung; Gegenwartsbezug
- [ ] Bilder einbauen; Prüfer Lernende und Fach; PR
<!-- tasks: pages (4 added): the other pages or screens, after the pattern -->
- [ ] Update the content guide so that it describes the app as built (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [ ] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [ ] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [ ] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
