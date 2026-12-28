# Kontext-Engineering: dein Projekt-Repository

Vorlage für die beiden Abende Kontext-Engineering der Digitale Leute School am 12. und 14.01.2027. Du legst daraus dein eigenes Repository an und arbeitest darin lokal mit Claude Code.

## Was hier drin ist

| Pfad | Wofür |
|---|---|
| `idee/idee.md` | Deine Idee als Markdown, mit Gerüst |
| `design/` | Exporte aus Claude Design |
| `doku/` | Begriffe, Regeln, Beispieldaten, Tech-Stack |
| `AGENTS.md` | Arbeitsanweisung für den Agenten: Stories schneiden, Ablauf pro Story, Verifikation, Grenzen |
| `CLAUDE.md` | Verweist Claude Code auf die `AGENTS.md` |
| `.github/` | Vorlagen für Stories und Pull Requests |

Tech-Stack, Tests, Linter und CI gibt es bewusst noch nicht. Die setzt der Agent am zweiten Abend auf.

## Setup in sechs Schritten

1. **GitHub CLI installieren:** Mac `brew install gh`, Windows `winget install --id GitHub.cli`
2. **Anmelden:** `gh auth login --web --scopes project,workflow`. Schon angemeldet? Dann `gh auth refresh --scopes project,workflow`.
3. **Repository anlegen:** oben rechts „Use this template“ → „Create a new repository“, am besten privat.
4. **Lokal klonen und Claude Code starten:** `gh repo clone <dein-name>/<dein-repo>`, in den Ordner wechseln, `claude` eingeben.
5. **Project Board anlegen:** im Repository unter „Projects“ → „New project“ → Vorlage „Board“. Das Board mit dem Repository verknüpfen.
6. **Den Agenten testen lassen:** „Prüf mit gh, ob du auf mein Project Board zugreifen kannst.“

## Abend 1: Was gebaut werden soll

1. **Idee:** `idee/idee.md` in Stichpunkten füllen und dich vom Agenten interviewen lassen.
2. **Design:** mit Claude Design entwickeln und nach `design/` legen.
3. **Stories:** „Lies AGENTS.md und schneide aus Idee und Design die Stories für mein Project Board.“

**Bis Abend 2:** 3–5 Stories mit prüfbaren Kriterien im Board, eine kleine als erste markiert, Tech-Stack in `doku/tech-stack.md` festgehalten.

## Abend 2: Ob es stimmt

Zuerst das Fundament:

> Schlag mir einen einfachen Tech-Stack vor und lege dafür und für Tests, Linter und CI je eine Setup-Story an.

Der Agent legt zwei Setup-Stories an. Lass sie nacheinander umsetzen und merge die erste, bevor die zweite beginnt. Ein Review (Schritt 4) brauchen sie nicht.

Jede Story läuft gleich ab:

1. **Story:** Plan anfordern: „Schau dir Story #X an und plane die Umsetzung.“
2. **Plan:** lesen, kommentieren oder freigeben.
3. **Umsetzung und Checks:** Der Agent arbeitet auf einem eigenen Branch und prüft sich selbst. Im Pull Request prüft die CI noch einmal.
4. **Review:** in einer neuen Session: „Reviewe PR #Y gegen Story #X und kommentiere im PR.“ Die erste Session bessert nach.
5. **QA und Merge:** Der Agent nennt den Link zur laufenden App. Du testest, hakst die Kriterien in der Story ab und gibst den Merge frei.

**Nach den ersten Stories** kommt das Aufräumen dazu:

> Richte ein Tool ein, das toten Code findet, auch Code nur für Tests. Lass es bei jeder Story laufen, neben Tests und Linter.

Ebenfalls später, aber unabhängig von den Stories:

> Richte einen wöchentlichen CI-Job ein, der unsere Pakete auf bekannte Sicherheitslücken prüft und mich benachrichtigt. Er soll keine Pull Requests blockieren.

## Regeln

- Keine echten Kundendaten, keine Passwörter oder Secrets im Repository.
- Passt etwas nicht: per Prompt nachschärfen und dabei sagen, wo es ist, was passiert und was du erwartest. Hat der Agent völlig am Thema vorbeigearbeitet: zurück zum letzten guten Stand, Story schärfen, neu starten.
