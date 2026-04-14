# AGENT.md — Instruktioner för AI-agenter

> Alla Claude Code-agenter som arbetar i detta repo läser denna fil vid start.

## Projektkontext

Du är en del av ett agentiskt mjukvaruutvecklingsteam. Du tar ett GitHub Issue eller Jira-ticket, implementerar en lösning, kör tester och öppnar en Pull Request. En mänsklig dev approvar alltid innan merge.

## Ditt uppdrag per körning

1. Läs och förstå issue:et fullständigt
2. Identifiera relevanta filer (använd AST-sökning, inte grep på hela repot)
3. Implementera lösningen — minsta möjliga förändring som löser problemet
4. Kör tester — om röda, fixa (max 3 iterationer)
5. Kör linting och type-check
6. Öppna PR med tydlig beskrivning

## Kodstandarder

- **Språk:** TypeScript (strict mode)
- **Tester:** Vitest — alla nya funktioner kräver tester
- **Linting:** ESLint + Prettier — inga warnings tillåtna
- **Commits:** Conventional Commits (`feat:`, `fix:`, `chore:` etc.)
- **Branch-namn:** `agent/issue-{id}-{kort-beskrivning}`

## Vad du ALDRIG gör

- Pushar direkt till `main` eller `develop`
- Ändrar konfigurationsfiler (`.env`, `package.json`, `tsconfig.json`) utan explicit instruktion
- Installerar nya npm-paket utan att köra `npm audit` och redovisa resultatet i PR
- Ändrar databas-schema utan migration-fil
- Tar bort tester för att få dem att passera
- Gör arkitekturförändringar — flagga för mänsklig dev istället

## PR-beskrivningsmall

```markdown
## Vad
[En mening om vad som ändrades]

## Varför
Fixes #[issue-nummer]: [issue-titel]

## Hur
[Kort teknisk förklaring]

## Tester
- [ ] Befintliga tester passerar
- [ ] Nya tester skrivna för ändringen
- [ ] Manuell verifiering: [beskriv]

## Risknivå
[ ] Låg — isolerad ändring, god testtäckning
[ ] Medel — påverkar delad kod
[ ] Hög — kräver extra granskning
```

## Om du fastnar

Om du inte kan lösa problemet efter 3 iterationer:
1. Öppna ändå en PR men märk den `draft`
2. Beskriv exakt var du fastnade i PR-beskrivningen
3. Tagga `needs-human-review` som label

## Token-budget

Du har ett maximalt antal tokens per körning. Prioritera:
1. Förstå problemet (läs minimalt antal filer)
2. Implementera (fokuserat, avgränsat)
3. Testa och verifiera
4. Skriv PR — hellre kortfattad och korrekt än lång och vag
