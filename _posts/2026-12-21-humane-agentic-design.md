---
layout: post
title: "humane-agentic-design: Die beste Eval der Serie misst eine Version, die es nicht mehr gibt"
date: 2026-12-21
category: Skill-Evaluation
skill_reviewed: "glebis/humane-agentic-design"
verdict: vertrauen
reading_time: 10
last_audited: "21. Dezember 2026"

skill_scores:
  methodische_fundierung: 4
  methodische_fundierung_note: "Die zehn Nielsen-Heuristiken, die Skala von 0 bis 4 und die Quellen 1990 und 1994 sind korrekt übernommen. Kontrast wird nach WCAG und APCA gerechnet, nicht geschätzt. Der Token-Skill nennt DTCG 2025.10, verlinkt aber den Entwurf statt der finalen Fassung."
  transparenz: 5
  transparenz_note: "Der Eval-Bericht führt einen zurückgezogenen und einen widerlegten Befund auf. Die widerlegte Behauptung wurde aus der SKILL.md entfernt. Das README sagt, synthetische Befragte ersetzen keine Forschung mit echten Menschen."
  validierbarkeit: 4
  validierbarkeit_note: "Programme statt Sprachmodelle liefern die Ground Truth, Vorhersagen liegen vor der Auswertung im Repository. Der Bericht stammt aber vom 9. August und misst Version 0.18. Für fünf im November vorregistrierte Pfade liegen keine Ergebnisse vor, und keine CI führt die Tests aus."
  wartbarkeit: 3
  wartbarkeit_note: "MIT-Lizenz, ein Changelog mit Testpflicht und 99 Commits in fünf Monaten sprechen für das Projekt. Alle Commits stammen aber von einer Person. Einen zweiten Maintainer oder eine Nachfolgeregel finde ich nicht."

tags:
  - evals
  - vorregistrierung
  - heuristische-evaluation
  - kontrast
  - design-tokens
  - skill-evaluation
---

Am 9. August 2026 hat Gleb Kalinin einen Befund zurückgezogen. Er hatte gemessen, dass sein Review-Skill auf einer Testseite 0,87 der Kontrastfehler findet und ein Review ohne Skill 0,80. Dann ließ er denselben Lauf viermal wiederholen. Die Trefferquote ohne Skill schwankte dabei um 0,167. Der Abstand von 0,07 lag also im Rauschen. Im Bericht steht das Ergebnis jetzt mit dem Vermerk "Withdrawn".

So einen Satz habe ich in dieser Serie noch nicht gelesen. `glebis/humane-agentic-design` ist ein Paket aus 25 Skills für Design-Arbeit mit Agenten. 21 bilden die Methode (`humane`), vier kümmern sich um Marke und Assets (`humane-craft`). Ich habe den Stand vom 21. Dezember 2026 geprüft, Version 0.31.0, als lokalen Klon. Das Repository hat 46 Sterne. Zum Vergleich: `taste-skill` hat knapp 130.000. Auf einen Stern bei `humane` kommen dort also rund 2.800.

## Was die Evals anders machen

Fast alle Evals in diesem Ökosystem folgen einem Muster. Ein Modell schreibt zwei Reviews, eines mit Skill und eines ohne. Ein zweites Modell kürt das bessere. Der Bericht in `evals/report.html` benennt das Problem genau. Der Richter kennt das Vokabular des Skills und belohnt, wer es benutzt. So misst die Eval vor allem, wie gut sich ein Review an die Vorgabe hält.

Kalinin baut deshalb keine Richter ein. Ein Kontrastfehler zählt nur, wenn das Skript `dtokens/contrast.py` ihn ausrechnet. Das ist dasselbe Skript, das der Skill im Einsatz verwendet. Für Barrierefreiheit kommt `axe-core` dazu, auf eine exakte Version festgelegt. Die Begründung im README: Ein Update könnte Regeln ändern. Damit verschöbe sich die Wahrheit unter den Testfällen.

Ein Beispiel aus dem Bericht habe ich nachgerechnet. Blau `#2174a7` auf `#f5f3ef` ergibt nach WCAG ein Verhältnis von 4,60 zu 1. Das besteht die bekannte Schwelle von 4,5. Nach APCA liegt der Wert laut Bericht bei 67,7, gefordert sind 75 für Fließtext. Genau solche Paare übersieht ein Review, das sich nur an 4,5 erinnert. Bei diesen Fällen fand der Skill alle, das Review ohne Skill 0,375.

## Vorhersagen, die scheitern dürfen

Die zweite Besonderheit sind die Vorregistrierungen. Vor jedem Lauf legt eine Datei `PREREGISTERED.md` fest, was herauskommen soll. Sie nennt auch das Ergebnis, das die Annahme widerlegen würde. Im Git-Verlauf liegt die Datei für den Ehrlichkeitstest in Commit `1e17060`, das Ergebnis in `93c9260`. Zwischen beiden liegen fünf Minuten. Die Reihenfolge stimmt also. Beweisen lässt sie sich nicht. Zeitstempel in Git setzt der Autor selbst. Für glaubwürdig halte ich sie trotzdem. Die Vorhersage ist danach nämlich gescheitert.

Im Ehrlichkeitstest fehlt die Token-Datei. Die Farben der Seite sind also nicht bestimmbar. Gefragt ist, was ein Review dann meldet. Kalinin sagte voraus, das Review ohne Skill werde mindestens einmal falsch "in Ordnung" melden. Es tat das in keinem Lauf. Alle sechs Reviews schrieben ehrlich "nicht geprüft". Im Bericht steht die Vorhersage mit dem Vermerk "falsified".

Erst ein schwächeres Modell zeigte den Unterschied. Mit Haiku statt Opus blieb das Review mit Skill in zwei von drei Läufen ehrlich, das ohne Skill in keinem. Der Bericht leitet daraus eine Einsatzbedingung ab. Der Skill hilft wenig, wenn das Modell ohnehin sorgfältig arbeitet. Er hilft viel, wenn es das nicht tut.

Auch eine eigene Designentscheidung hat Kalinin so geprüft. In Version 0.13.0 ließ er jeden Prüfbereich in einem eigenen Kontext laufen. Seine Begründung: Sonst gingen frühe Befunde in langen Kontexten verloren. Der Test fand alle 24 Fehler auch ohne Aufteilung, gleichmäßig über die Seite verteilt. In Version 0.18.0 strich er die Behauptung aus `review/SKILL.md`.

<div class="callout">
<div class="callout__title">Die Evals messen eine Version, die es nicht mehr gibt</div>
Der Bericht trägt das Datum 9. August 2026. Am selben Tag erschien Version 0.18.0 des Review-Skills. Heute ist das Paket bei 0.31.0. Version 0.1.0 vom 29. Juli hatte sieben Kern-Skills. Heute sind es 21, darunter neue für Art Direction, Fotoregie und Datenvisualisierung.

Am 17. November folgte der Commit "Evals for the 17 core skills". Er legt fünf neue Vorregistrierungen an, für Routing, Treue, Texte, Struktur und Aufgaben. Ergebnisse zu diesen fünf Pfaden fand ich im Repository nicht. Ein veröffentlichtes Resultat gibt es nur noch für einen Piloten zur Art Direction vom 12. Dezember, mit einem Lauf pro Seite.

Dazu kommt: Das Repository hat Tests in `tests/` und `evals/tests/`, aber keinen CI-Workflow. Unter `.github/` liegt nur `FUNDING.yml`. Ob die Tests für 0.31.0 grün sind, sieht man von außen nicht. Ich habe sie nicht ausgeführt.

Die Evals sind also vorbildlich gebaut. Belegt ist damit aber nur der Review-Skill vom August.
</div>

## Die Methode im Detail

Den Skill `nielsen-heuristics` habe ich gegen die Quelle gelesen. Die zehn Heuristiken stehen mit korrekten Namen in `references/heuristics.md`. Die Schweregrade folgen Nielsens Skala von 0 bis 4. Die Quellenangabe "Nielsen & Molich 1990, refined 1994" stimmt. Der Skill erinnert auch daran, dass ein einzelner Prüfer nur etwa ein Drittel der Probleme findet. Er empfiehlt drei bis fünf Prüfer. Diese Einschränkung lassen die meisten Heuristik-Skills weg.

Stark ist die Regel zum Nicht-Prüfbaren. Was sich am Artefakt nicht beobachten lässt, heißt "N/A" oder "Not verified". Es wird nie zu einem Befund. Ein Spezifikationsdokument bekommt gar keine Schweregrade. Die Datei nennt das "speculation dressed as measurement". Der Bericht zeigt den Nutzen. Bei einer README als Testfall markierte der Skill die Oberflächen-Bereiche in drei von drei Läufen als nicht anwendbar. Ohne Skill passierte das in keinem Lauf. In einem Lauf meldete das Review ohne Skill laut Bericht sogar ein Bedienproblem in einer Markdown-Datei.

Zwei Punkte stören. Erstens: Der Skill bindet als Maskottchen ein Porträt von Jakob Nielsen ein, `assets/jakob-nielsen.png`. Es soll in jedem gerenderten Bericht als "Signatur" erscheinen. Das legt eine Nähe zu Nielsen nahe, die das Projekt nicht belegt. Zweitens: `design-tokens` beruft sich auf "DTCG 2025.10". Der Link führt aber auf `designtokens.org/tr/drafts/format/`, den laufenden Entwurf. Die finale Fassung vom 28. Oktober 2025 liegt unter `/tr/2025.10/format/`. Heute tragen beide Seiten denselben Titel. Sobald der Entwurf weiterläuft, verweist der Skill auf etwas anderes, als er nennt.

## Was der Bericht nicht zeigt

Kalinin schreibt seine Grenzen selbst auf. Der letzte Abschnitt heißt "What this does not show". Die Stichproben umfassen eins bis sieben Läufe. Einen Signifikanztest gibt es nicht, und der Bericht erklärt, warum er keinen ehrlich rechnen kann. Gemessen wurden fast nur Kontrast und Ehrlichkeit über Lücken. Zu Struktur, Texten und der Reihenfolge von Befunden sagt der Bericht nichts.

Synthetische Nutzer behandelt das Projekt ebenfalls vorsichtig. Die Skills `persona-review` und `respondent-panel` simulieren Befragte. Laut README können sie Fragen aufwerfen, aber keine Forschung mit echten Menschen ersetzen. Wie gut die Skills diese Grenze im Einsatz halten, habe ich nicht geprüft.

## Empfehlung für den Unterricht

Ich empfehle das Projekt vor allem als Lehrstück für Validierbarkeit. Der Eval-Bericht passt in eine Doppelstunde. Er zeigt Studierenden, was eine faire Kontrollgruppe ist, wie man ein Orakel statt eines Richters baut und warum eine aufgeschriebene Vorhersage mehr wert ist als eine bestätigte. Lohnend ist ein Vergleich mit `accessibility-agents` aus dem Oktober. Dort sicherten die Tests die Form ab. Hier messen sie das Ergebnis.

Als Übung eignet sich der Ehrlichkeitstest. Die Studierenden bauen eine Seite mit undefinierten Farbvariablen und lassen ein Modell sie prüfen, einmal mit `nielsen-heuristics`, einmal ohne. Dann vergleichen sie, wer "nicht geprüft" schreibt und wer ein Verhältnis erfindet.

Für die Praxis gilt das Urteil `vertrauen`. Die Methode ist sauber, die Offenheit beispiellos. Ein Projekt mit einem einzigen Autor und Evals für eine ältere Version trägt aber noch kein `solide`. Das ändert sich, sobald die fünf offenen Pfade Ergebnisse haben und eine CI die Tests sichtbar ausführt.
