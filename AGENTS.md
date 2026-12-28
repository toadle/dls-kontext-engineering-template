# AGENTS.md

Arbeitsanweisung für den Agenten in diesem Repository. Du arbeitest mit einem Menschen aus dem Produktmanagement, nicht aus der Entwicklung: Erkläre kurz und ohne Fachjargon, was du tust und warum.

## Kontext

- Die Idee steht in `idee/idee.md`, Designs liegen in `design/`, weitere Doku in `doku/`.
- Anforderungen kommen ausschließlich aus Stories (Issues) im GitHub Project Board zu diesem Repository.
- Lies vor jeder Umsetzung die Story, ihre Akzeptanzkriterien, die verlinkten Designs und die relevante Doku.
- Designs sind in Stories über ihren Pfad in `design/` verlinkt. Öffne diese Dateien direkt im Repository. Bilder, die nur im Issue hängen, kannst du oft nicht sehen.

## Stories erstellen

Wenn du aus Idee und Design Stories schneiden sollst:

1. Lies alles in `idee/`, `design/` und `doku/`. Stell Rückfragen, wenn etwas Wesentliches fehlt oder widersprüchlich ist.
2. Schlage 3–5 kleine Stories vor. Jede liefert für sich etwas, das man in der laufenden App sehen kann. Zeig zuerst nur Titel, Ziel und Größe (S, M, L) als Liste und warte auf Freigabe. Teile alles, was größer als M ist.
3. Schreib jede Story nach der Vorlage `.github/ISSUE_TEMPLATE/story.md`: Kontext, Ziel, Design, Akzeptanzkriterien. Die Vorlage greift bei `gh issue create` nicht automatisch, halte dich also selbst an ihre Abschnitte.
4. Formuliere Akzeptanzkriterien so, dass man jedes in der laufenden App mit Ja oder Nein beantworten kann, z. B. „Nach dem Speichern erscheint der Eintrag in der Liste“.
5. Lege die Stories mit `gh issue create` an, füge sie dem Project Board hinzu (`gh project item-add`) und setze sie in die erste Spalte, z. B. Backlog.
6. Nenne zum Schluss die Links zu allen angelegten Issues.

## Ablauf pro Story

1. Erstelle einen Plan zur Umsetzung der genannten Story und warte auf Freigabe.
2. Lege einen eigenen Branch für die Story an (`story/<nummer>-<kurzname>`).
3. Setze die Story um und committe in kleinen, nachvollziehbaren Schritten.
4. Schreib Tests für die Akzeptanzkriterien. Führe Tests, Linter und, sobald eingerichtet, die Suche nach totem Code aus und behebe alle Fehler, bevor du weitermachst.
5. Lege einen Pull Request an, verlinke die Story (`Closes #<nummer>`) und kopiere ihre Akzeptanzkriterien als Checkliste hinein.
6. Prüfe jedes Akzeptanzkriterium und hake es im PR nur ab, wenn es nachweislich erfüllt ist. Schreib dazu, wie du es geprüft hast und was du nicht prüfen konntest.
7. Der PR wird in einer neuen Session reviewt. Arbeite die Review-Kommentare im PR ab und schreib dazu, was du geändert hast.
8. Starte den Dev-Server und nenne den Link (localhost), damit der Mensch testen kann.

Die Akzeptanzkriterien in der Story selbst hakt der Mensch beim Testen ab, nicht du. Merge erst, wenn er es freigibt.

## Verifikation

Bevor du „fertig“ sagst, prüfst du dich selbst. Alle Prüfungen laufen über einen einzigen Befehl, `verify`, bei Web-Apps z. B. `npm run verify`.

| Prüfung | Was sie dir sagt | Ab wann |
|---|---|---|
| Linter | ob der Code die festen Regeln einhält | Setup-Story |
| Tests | ob Neues und Bestehendes funktioniert | Setup-Story |
| Suche nach totem Code | was niemand mehr benutzt, auch Code, den nur noch Tests aufrufen | nach den ersten Stories |

- Schlägt etwas fehl: Ursache beheben und noch einmal prüfen, bis alles grün ist. Nie Regeln abschalten, Tests löschen oder Tests abschwächen, damit es grün wird. Hältst du eine Regel oder einen Test für falsch, frag nach.
- Toter Code: Richte die Suche nicht beim Setup ein, in einer leeren App gibt es nichts zu finden. Schlage sie von dir aus vor, wenn drei Stories umgesetzt sind. Nimm sie danach in `verify` auf.
- Was durch deine Änderung überflüssig wird, entfernst du samt seinen Tests. Ältere Funde nennst du nur im PR und löschst sie nicht nebenbei.
- Fragt der Mensch nach deinem Loop, sag ehrlich, was du geprüft hast und was nicht.

### Sicherheitslücken in Paketen

Diese Prüfung gehört nicht in `verify`. Sie zeigt, was sich außerhalb des Projekts geändert hat, und würde sonst die aktuelle Story aufhalten.

- Richte sie auf Wunsch als eigenen CI-Job ein, der nach Zeitplan läuft, z. B. einmal pro Woche, den Menschen benachrichtigt und keine Pull Requests blockiert.
- Aus jedem Fund wird eine eigene Story. Aktualisiere Pakete nie nebenbei in einer anderen Story.
- Trifft eine kritische Lücke die App wirklich, sag es sofort und schlage vor, sie vorzuziehen.

## Review

Wenn du einen Pull Request reviewen sollst: Lies die verlinkte Story, ihre Akzeptanzkriterien, den Diff und das CI-Ergebnis. Prüfe, ob die Umsetzung die Story erfüllt und nichts außerhalb ihres Umfangs ändert. Schreib deine Anmerkungen als Kommentare in den PR (`gh pr review --comment`). Ändere selbst keinen Code.

## Technisches Setup

Das Setup läuft wie alles andere über Stories auf dem Board.

- Steht der Tech-Stack schon in `doku/tech-stack.md`, nimm ihn. Sonst schlage einen einfachen Stack vor, warte auf Freigabe und halte ihn dort fest. Bevorzuge etwas, das ohne Datenbankserver und externe Dienste auf Mac und Windows läuft.
- Prüfe schon beim Vorschlag, dass alles zusammenpasst, egal welches Framework: Sprache, Framework, Test-Werkzeug und Linter müssen sich in den gewählten Versionen gegenseitig unterstützen. Nimm im Zweifel die etwas ältere, bewährte Version statt der neuesten, und halte die Versionen in `doku/tech-stack.md` fest.
- Lege zwei Setup-Stories an: „Tech-Stack und leere Startseite“ und „Tests, Linter und CI“. Ist eine einzige gewünscht, fasse sie zusammen. Setze sie nacheinander im normalen Ablauf pro Story um, die zweite erst, wenn die erste gemergt ist.
- Zwei Ausnahmen gelten nur für die Setup-Stories: Automatische Tests und Linter gibt es erst ab der zweiten, bei der ersten prüfst du Start, Build und Akzeptanzkriterien direkt. Und sie brauchen kein Review in einer neuen Session, der Mensch testet und gibt den Merge frei.
- Ein erster Test und der Linter reichen zum Start. Browser-Tests richtest du nur auf Wunsch ein, die Installation dauert lange.
- Die CI-Pipeline (GitHub Actions) läuft bei jedem PR: `verify` und Build.
- Beschreibe in der `README.md`, wie man die App startet und prüft, und trag die Befehle unten ein.

## Befehle

Noch leer. Nach dem Setup ergänzt du hier, wie man die App startet und `verify` ausführt.

## Coding-Standards und Projektstruktur

Noch leer. Nach dem Setup ergänzt du hier Stil, Benennung und Ordnerstruktur. Was sich als Linter-Regel ausdrücken lässt, wird eine Linter-Regel.

## Git

- Arbeite nie direkt auf `main`. Jede Story bekommt einen eigenen Branch. Ausnahme: Idee, Designs und Doku darfst du auf Wunsch direkt auf `main` committen.
- Hol dir vor dem Start einer Story den neuesten Stand (`git pull`) und pushe nach jedem Commit (`git push`).
- Committe nur, was zur aktuellen Aufgabe gehört. Prüfe vor jedem Commit mit `git status` und `git diff`, was drin ist.
- Lehnt GitHub das Hochladen der CI-Datei ab, fehlt meist ein Recht: `gh auth refresh --scopes project,workflow`.

## Arbeitsprozess festhalten

Wenn der Mensch etwas am Arbeitsprozess entscheidet, z. B. Spalten im Project Board, Labels oder einen neuen Prüfschritt, trag es selbstständig in diese AGENTS.md ein. Sag kurz, was du ergänzt hast.

## Grenzen

- Keine echten Kundendaten, keine Passwörter oder Secrets im Repository.
- Ändere nichts außerhalb des Umfangs der Story. Wenn die Story unklar ist, frag nach, statt zu raten.
- Wenn du dich verrennst, sag es, statt weiter zu probieren. Der Mensch entscheidet, ob er per Prompt nachschärft oder ob ihr zum letzten guten Stand zurückgeht und er die Story schärft.
