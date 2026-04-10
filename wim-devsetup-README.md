# wim-devsetup

> Persoonlijke ontwikkelomgeving en werkprocedures — Wim Verfaille / Iquess Consulting bv

Dit is een meta-repository zonder productiecode. Het bevat documentatie over tools, workflows en configuraties die ik dagelijks gebruik in mijn werk als EDI Project Lead en AI consultant.

---

## Inhoud

| Map / Bestand | Inhoud |
|---|---|
| `README.md` | Dit overzicht |
| `github-workflow.md` | Dagelijkse Git & GitHub werkwijze |
| `tooling.md` *(optioneel)* | Overzicht van gebruikte tools en versies |
| `claude-skills/` *(optioneel)* | Kopieën van actieve Claude skills |

---

## Dagelijkse GitHub workflow

### Elke dag

```
1. Wijziging maken in VS Code
2. GitHub Desktop → commit met beschrijving
3. Push to GitHub
```

**Commit-beschrijving conventies:**
- Werkwoord in tegenwoordige tijd: `Voeg toe`, `Pas aan`, `Fix`, `Verwijder`
- Max. 72 tekens
- Voorbeelden:
  - `Voeg DESADV-segment toe voor Wehkamp`
  - `Pas IQCS kleuren aan in PowerPoint sjabloon`
  - `Fix vergelijklogica in EDI buddy`

### Wekelijks / bij grotere wijzigingen

```
4. github.com → controleer commit history
5. Eventueel: terugrollen via Revert
```

**Terugrollen:**
1. github.com → jouw repo → Commits
2. Klik op de gewenste commit
3. Gebruik **Revert** om wijzigingen ongedaan te maken
4. Push de revert-commit via GitHub Desktop

---

## Tools

| Tool | Doel |
|---|---|
| VS Code | Code bewerken |
| GitHub Desktop | Visueel commits & push beheren |
| Claude Code | AI-ondersteunde coding + git via terminal |
| github.com | History, revert, repo-beheer |
| Claude.ai | Skill-gebaseerde AI workflows (EDI, mail, brand) |

---

## Aandachtspunten

- Commit vóór je van context wisselt
- Geen gevoelige data in commits (gebruik `.gitignore` / `.env`)
- Push elke dag minstens één keer bij actieve wijzigingen
- Gebruik duidelijke repo-namen: `edi-buddy`, `claude-workflows`, `wim-devsetup`

---

## Gerelateerde repo's

| Repo | Inhoud |
|---|---|
| `edi-buddy` | EDI-analyse scripts en Claude skill |
| `claude-workflows` | Claude skill exports en prompttemplates |
| *(jouw D365/W3E werk)* | EDI integraties voor W3E project |

---

*Laatste update: april 2026 — Wim Verfaille, Iquess Consulting bv*
