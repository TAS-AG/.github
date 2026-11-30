<!--
PR-Vorlage der TAS-AG. Titel: {type}: {Beschreibung}, z. B. "fix: Rundung in der Bonusberechnung".
Im Projekt-Framework folgt am Ende die Issue-Nummer (" #42"); liegt das Issue in einem anderen Repo, steht es nur unter "## Issue".
Jeder PR enthält alle Abschnitte in dieser Reihenfolge. Die Überschriften sind englisch und werden von
Werkzeugen und Prüfungen ausgelesen: nicht umbenennen, nicht löschen. Trifft ein Abschnitt nicht zu,
den angegebenen Platzhalter eintragen ("none"). Repos dürfen eigene Abschnitte ergänzen
(z. B. "## Tasks"), aber keine dieser Abschnitte weglassen.
PR zuerst als Draft öffnen, nach dem KI-Review auf "Ready for review" setzen.
Hinweise in diesen Kommentaren erscheinen nicht im fertigen PR.
Sprache: Überschriften, Feldnamen, Tabellenzeilen und vorbelegte Werte bleiben englisch (sie werden ausgelesen).
Freitext in der Sprache des Repos: im Projekt-Framework Deutsch, sofern das Projekt nichts anderes festlegt.
-->

## Summary

<!-- Was sich ändert und warum, als Stichpunkte. Für Reviewer, die das Ticket nicht gelesen haben. -->

## Issue

<!-- Ein "Closes"-Eintrag je Ticket. Issue im selben Repo: "Closes #123".
     Issue in einem anderen Repo: voll qualifiziert, "Closes TAS-AG/<repo>#123".
     "Refs" statt "Closes", wenn dieser PR das Ticket allein nicht abschließt. -->
Closes #

## Scope

<!-- Was dieser PR abdeckt und was bewusst nicht.
     Änderung über mehrere Repos: alle zugehörigen PRs verlinken. Sonst: "Single repo." -->

## Priority

<!-- Prio 1–4 laut Review-Guideline: Basis-Prio des Repos bzw. Berichts. Höher einstufen ist erlaubt, niedriger nie. -->
- Prio:
<!-- "yes" nur bei reiner Doku-Änderung ohne fachliche oder technische Verhaltensänderung (vereinfachte Prüfung). -->
- Documentation only: no
<!-- Link zum Zendesk-Ticket mit der fachlichen Entscheidung, sonst "none".
     Ob ein fachliches Review nötig ist, entscheidet der technische Reviewer und vermerkt es im PR. -->
- Business review: none

## Risk profile

<!-- Was berührt die Änderung? Alle Zeilen immer ausfüllen, auch die "nein":
     eine fehlende Zeile heißt "nicht geprüft", ein ausdrückliches "no" erlaubt dem Reviewer, sie zu überspringen.
     Wert: "no" oder ein kurzer Befund mit Verweis, z. B. "yes: Migration X, Rollback unter Notes".
     Repos dürfen eigene Zeilen ergänzen (z. B. "Tenant isolation"). -->
| Area | |
|---|---|
| Database / migration | no |
| API contract / interfaces | no |
| Authentication / authorization | no |
| Personal or customer data | no |
| Workflows, infrastructure, AI instructions | no |
| Calculation logic / KPIs | no |

## Review focus

<!-- Wie tief das menschliche Review gehen muss und warum das reicht. Der Autor schlägt vor, der Reviewer prüft.
     Code: none (nur Approval) | spots (nur die Stellen unten) | full (systematisch)
     Testing: none | gaps (was unter "Not covered" steht)
     "Worth a closer look" nur bei Code: spots. -->
Code: full · Testing: none
Why that's enough:

Worth a closer look:
-

## Test plan

<!-- Was bereits geprüft ist, je Punkt mit Ergebnis und Link zum Nachweis, damit der Reviewer es nicht wiederholt.
     Ein Haken nur für das, was am aktuellen Stand (PR-Head) tatsächlich passiert ist.
     Bei Prio 3/4 genügt die Angabe, dass die Tests durchgeführt wurden. -->
- [ ] Build and automated tests: <!-- Befehl und Ergebnis, z. B. 45/45 -->
- [ ] Deployed to test/review environment: <!-- Umgebung, Commit, Link zum Lauf -->
- [ ] Acceptance criteria: <!-- n/n, Status je Kriterium -->

## Not covered

<!-- Alles, was die Nachweise nicht abdecken: ungetestete Rollen, Umgebungen oder Fälle,
     offene Akzeptanzkriterien, Schritte erst nach dem Merge. Nichts erfinden.
     Platzhalter, wenn nichts offen ist: "none known". -->

## AI review

<!-- Second Opinion vor dem Merge: ein anderes Werkzeug als das, mit dem die Änderung entstanden ist.
     Bevorzugt GitHub Copilot, sonst Cursor. Jeder Befund wird als Thread aufgelöst. -->
- Created with: <!-- KI-Werkzeug oder "none" -->
- Second opinion: <!-- Werkzeug, Commit, Ergebnis, z. B. "Copilot auf abc1234, 2 Befunde behoben, Threads aufgelöst" -->

## Reviewer questions

<!-- Offene Punkte oder bewusste Entscheidungen, auf die der Reviewer gezielt schauen soll.
     Neue Abhängigkeiten (Pakete, Actions) hier nennen.
     Wird nie automatisch aufgelöst. Platzhalter, wenn leer: "none". -->

## Notes

<!-- Umsetzungsentscheidungen und alles, was beim Deployment zu beachten ist: Reihenfolge, Konfiguration,
     Migration mit Rollback. Nach dem Admin-Notfallweg: Zendesk-Ticket mit dem Tag ausnahme-vier-augen verlinken.
     Nie Passwörter, Tokens oder Connection Strings. Platzhalter, wenn leer: "none". -->
