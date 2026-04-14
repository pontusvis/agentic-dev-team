# Roadmap: Agentiskt Utvecklingsteam
**Version:** 1.0 | **Datum:** 2026-04-14 | **Status:** Utkast för teamgranskning

> Underlag: Visma AI Conference 2026 (transkript), peer-reviewed forskning (METR, DORA, MSR), GPT o3-validering, Perplexity-forskning, intern kunskapsdatabas (7 586 poster).

---

## TL;DR

Vi bygger ett agentiskt mjukvaruutvecklingsteam i fyra faser över 14 veckor. Målet är att ett team på tre personer (2 devs + 1 PO) levererar signifikant mer per sprint — **inte** med orealistiska löften, utan med mätbara steg och data som grund.

**Ärligt löfte:** Vi sätter inga kapacitetsmål förrän vi har data från 10 riktiga agent-körningar i sprint 1.

---

## Varför nu?

### Tre-fas-modellen för AI-adoption (Visma AI Conference 2026)

Branschen rör sig längs en tydlig kurva:

```
Fas 1 → AI-assisterad        Humans hjälper agents, copilot-verktyg
Fas 2 → Human-agent teams    Samarbetande team, agenter tar egna issues       ← vi siktar hit
Fas 3 → Human-led, agent-operated   Agenter kör majoriteten, humans orkestrerar
```

*"De flesta av oss är nu mellan fas 1 och 2."*
— Keynote, Visma AI Conference 2026

**Vi är i fas 1. Roadmapen tar oss till fas 2 under 2026.**

### Vad forskningen faktiskt säger

| Studie | Fynd | Tillförlitlighet |
|--------|------|-----------------|
| GitHub Copilot MSR 2023 | 55,8 % snabbare på isolerade, väldefinierade uppgifter | Hög — peer-reviewed |
| METR RCT, juli 2025 | Erfarna devs 19 % **långsammare** i mogna kodbaserna | Mycket hög — oberoende RCT |
| DORA 2024 (n=3 000) | -7 % stabilitet, -1 % throughput vid tidig AI-adoption | Hög |
| DORA 2025 (n=5 000) | Positiv vändning när testinfrastruktur finns, 90 % AI-adoption | Hög |
| McKinsey 2023 | 20–45 % produktivitetspotential | Medel — konsultuppskattning |
| GitClear 2025 (211M rader) | 8x mer kodduplikation med AI-genererad kod | Hög |
| Anthropic 2026 (RCT, n=52) | Junior-devs 17 % sämre kodförståelse vid överdelegering | Mycket hög |
| Visma intern | 26 % effektivare med AI-verktyg | Medel — intern data |

**Kritisk insikt (Marcus Johansson, Google Cloud, Visma Conference):**
> *"Flaskhalsen är verifieringen av koden — inte att skriva den. Universumet av dålig kod som agenter kan producera är enormt."*

**Konsekvens:** Investera i testautomation *innan* ni skalar agenter. Utan det förvärras situationen.

---

## Arkitektur: Modell C — Hybrid autonom sprint-pipeline

Vald modell baserat på GPT o3-validering och konferensdata:

```
PO → Sprint backlog (GitHub Issues / Jira)
         ↓
[Orchestrator]  ←  klassificerar issues: agent-eligible?
         ↓ (asynkron task queue)
  ┌──────┼──────┐
Agent A  Agent B  Agent C   ← parallellt, isolerade feature branches
Issue #1 Issue #2 Issue #3
  ↓        ↓        ↓
  PR       PR       PR       ← alla med tester, linting, beskrivning
         ↓
[Human Checkpoint Gate]      ← auto-block vid testfail
         ↓
GitHub Actions CI/CD → Cloud Run deploy
```

**Trigger:** Automatisk — när ett issue byter status till "To Do" i Jira/GitHub, spinnar orchestratorn upp ett Cloud Run Job.

*"Whenever a ticket moves into To Do state, our agent automatically spins up in a cloud VM and starts working."*
— John Gilhuly, Cursor, Visma AI Conference 2026

---

## Teknikstack

| Lager | Teknologi | Motivering |
|-------|-----------|-----------|
| AI-agenter | Claude Code (Opus 4.6) | 80,9 % på SWE-bench, Agent Teams native |
| Orchestrering | Cloud Run Jobs (GCP) | Redan i er infrastruktur, skalar till 0 |
| Task queue | Cloud Tasks / Pub/Sub | Event-driven, asynkront, GCP-native |
| Issue-källa | IssueProvider-interface | Abstraktion: Jira-adapter idag, Plane/Linear imorgon |
| CI/CD | GitHub Actions (befintlig) | WIF-auth, deploy pipeline finns redan |
| State | Cloud SQL PostgreSQL (befintlig) | issue → branch → agent-status → PR |
| Kunskapsbas | pgvector (befintlig) | Semantisk sökning i koddokumentation |
| Secrets | Google Secret Manager (befintlig) | Claude API-nyckel, GitHub-token |
| Monitoring | Cloud Logging + custom dashboard | Tokens/issue, latens, PR-godkännandegrad |
| Protokoll | MCP (Model Context Protocol) | USB-C för AI — 10 000+ servrar, enterprise-standard |

---

## Backlog — Fas för fas

### FAS 1: Grund & infrastruktur (Vecka 1–2)

> Mål: Orchestratorn kan hämta issues och klassificera dem. Ingen agent-kod ännu.

| # | Task | Typ | Estimat |
|---|------|-----|---------|
| F1-01 | Definiera `IssueProvider`-interface (TypeScript) med `getIssues`, `updateStatus`, `postComment`, `createIssue`, `transitionIssue` | Kod | 1 dag |
| F1-02 | Implementera `GitHubAdapter` — hämta issues via GitHub REST API, filtrera på labels | Kod | 1 dag |
| F1-03 | Implementera `JiraAdapter` — Jira on-prem REST API, sprintbaserat (JWT/basic auth via Secret Manager) | Kod | 2 dagar |
| F1-04 | Lägg Claude API-nyckel + GitHub-token i Google Secret Manager | Ops | 2 timmar |
| F1-05 | Issue-klassificerare: GPT/Claude avgör "agent-eligible?" baserat på issue-text (tydliga krav? < 200 rader ändring? finns tester?) | Kod | 1 dag |
| F1-06 | Orchestrator som Cloud Run Service — tar issues, klassificerar, loggar beslut | Kod | 1 dag |
| F1-07 | Databas-schema i Cloud SQL: `agent_tasks` (issue_id, branch, status, pr_url, tokens_used, cost_usd) | DB | 4 timmar |
| F1-08 | AGENT.md — projektinstruktioner för agenter (kodstandarder, testkonventioner, forbidden patterns) | Dok | 4 timmar |
| F1-09 | Baseline-mätning: hur lång tid tar manuell lösning av 10 slumpmässiga issues? | Process | 1 dag |

**Fas 1 klar när:** Orchestratorn kan hämta 10 issues, klassificera dem och logga "eligible / not eligible" med motivering.

---

### FAS 2: Pilot — En agent, en issue-typ (Vecka 3–5)

> Mål: En enda agent löser bugfixar end-to-end. Mät allt.

| # | Task | Typ | Estimat |
|---|------|-----|---------|
| F2-01 | Agent-loop: checkout branch → läs relevant kod (AST-baserat, ej hela repot) → implementera fix | Kod | 3 dagar |
| F2-02 | Agent-testloop: kör `npm test` → om rött, fixa → iterera max 3 gånger → ge upp och flagga | Kod | 1 dag |
| F2-03 | Linting i varje loop: ESLint + TypeScript check + Prettier | Kod | 4 timmar |
| F2-04 | PR-skapande: branch → commit → push → öppna PR med standardbeskrivning (issue-länk, vad ändrades, risknivå) | Kod | 1 dag |
| F2-05 | Cloud Run Job per agent-körning (isolerad, stateless, Docker) | Ops | 1 dag |
| F2-06 | Human checkpoint-gate: auto-block vid testfail, auto-close PR vid säkerhetsflag | Kod | 4 timmar |
| F2-07 | Loggning: tokens/issue, latens, PR-godkännandegrad, kostnad/issue i USD | Kod | 4 timmar |
| F2-08 | **Pilot:** Kör 10 riktiga bugfix-issues med agenten. Mät allt. Jämför mot baseline. | Process | 1 vecka |
| F2-09 | Retrospektiv: vad fungerade, vad misslyckades, vilka issues klarade agenten inte? | Process | 4 timmar |

**Fas 2 klar när:** 10 issues körda, data insamlad, PR-godkännandegrad > 50 % (Devins baseline år 1 var 34 %).

**Go/No-go-beslut efter fas 2:** Om < 40 % godkännandegrad → stanna, analysera, förbättra klassificeraren och AGENT.md innan fas 3.

---

### FAS 3: Parallellism — Multi-agent sprint (Vecka 6–9)

> Mål: Orchestratorn kör N agenter parallellt under en hel sprint.

| # | Task | Typ | Estimat |
|---|------|-----|---------|
| F3-01 | Orchestratorn skapar N Cloud Run Jobs parallellt, hanterar race conditions på samma filer | Kod | 2 dagar |
| F3-02 | Pub/Sub för event-driven triggering: Jira webhook / GitHub webhook → Pub/Sub → orchestrator | Ops | 1 dag |
| F3-03 | Branch-strategi: varje agent arbetar på `agent/issue-{id}` — aldrig direkt på main eller develop | Process | 2 timmar |
| F3-04 | Reviewer sub-agent: kallar 3 parallella sub-agenter (security check, test coverage check, style check) | Kod | 2 dagar |
| F3-05 | Token-budget per issue: max X tokens, avbryt och flagga om budget överskrids | Kod | 4 timmar |
| F3-06 | Kostnadsdashboard: daglig budget-alert om token-kostnad överstiger tröskel | Ops | 4 timmar |
| F3-07 | GDPR-åtgärd: pseudonymisera persondata i issue-text innan prompt skickas till Claude API | Kod | 1 dag |
| F3-08 | **Sprint-pilot:** Kör en hel sprint (2 veckor) med agenter på alla eligible issues | Process | 2 veckor |
| F3-09 | Jämförelse: sprint-velocity med agenter vs. manuell baseline | Process | 4 timmar |

**Fas 3 klar när:** En hel sprint körts med agenter. Data visar tydlig trend. Teamet känner sig tryggt med processen.

---

### FAS 4: Skala & förfina (Vecka 10–14)

> Mål: Stabilt, produktionsklart system. PO kan köra en sprint utan devs inblandade i agent-arbetet.

| # | Task | Typ | Estimat |
|---|------|-----|---------|
| F4-01 | Fler issue-typer: lägg till feature-tillägg, test-coverage, linting som agent-eligible | Process | 1 dag |
| F4-02 | PO-guide: "Så skriver du agent-eligible issues" (tydliga acceptanskriterier, avgränsad scope) | Dok | 1 dag |
| F4-03 | Observability-dashboard: PR-godkännandegrad, issue→PR-tid, kostnad/issue, tokens/sprint | Ops | 2 dagar |
| F4-04 | MCP-server för IssueProvider: paketera adaptrarna som MCP-server (framtidssäkring) | Kod | 2 dagar |
| F4-05 | Plane-pilot: utvärdera Plane (self-hosted, native MCP) som Jira-ersättare | Utredning | 1 vecka |
| F4-06 | npm audit i varje agent-loop: flagga nya beroenden med säkerhetsproblem | Kod | 4 timmar |
| F4-07 | Retrospektiv & kalibrering: sätt realistiska SLO:er baserat på 3 sprintar med data | Process | 4 timmar |
| F4-08 | Onboarding-rutin för nya teammedlemmar: hur man arbetar med agentteamet | Dok | 1 dag |

**Fas 4 klar när:** System är stabilt, PO kan lägga in issues och se PRs utan att devs behöver guida processen. SLO:er satta.

---

## Vad som INTE är med

För att undvika scope-creep — dessa saker är medvetet utanför roadmapen:

- **Arkitekturförändringar** i kodbasen (agenter gör inte om systemdesign)
- **Säkerhetskritiska implementationer** (granskas alltid av mänsklig dev)
- **Issues utan tydliga acceptanskriterier** (klassificeras som "not eligible")
- **Auto-merge till main** (human gate alltid)
- **Legacy-refaktorering** (för komplex för agenter i MVP)
- **Fullständig ersättning av devs** — agenter är förstärkare, inte ersättare

---

## Framgångsmått

| Mått | Baseline | Mål fas 2 | Mål fas 4 | Källa för jämförelse |
|------|----------|-----------|-----------|----------------------|
| PR-godkännandegrad | Mäts sprint 1 | > 50 % | > 67 % | Devins år 1: 34 %, år 2: 67 % |
| Issue → PR-tid | Mäts sprint 1 | < 45 min (bugfix) | < 20 min | Cursor: cloud agents |
| Deploy-framgång | 100 % (human gate) | 100 % | 100 % | Human gate garanterar |
| Token-kostnad/issue | Mäts fas 1 | Budget satt | Under budget | — |
| Sprint-velocity | Mäts sprint 1 | +20 % | +40 % | McKinsey/DORA-interval |
| Bugrate i agent-kod | Mäts fas 2 | < 41 % (Visma-baseline) | < 20 % | Visma intern data |

> **Notering om 50-pers-målet:** Forskning (METR 2025, DORA 2024) visar att orealistiska kapacitetslöften skadar förtroendet. Vi presenterar intervall baserade på oberoende studier (20–55 % produktivitetslyft) och mäter vår specifika kontext. Ni är inte ett genomsnitt — ni är era egna data.

---

## Risker och hantering

| Risk | Sannolikhet | Konsekvens | Åtgärd |
|------|-------------|------------|--------|
| Agenter producerar dålig kod (41 % bugrate, Visma-data) | Hög | Medel | Human gate + automatiska tester kompenserar |
| Token-kostnader eskalerar | Medel | Hög | Budget per issue + daglig alert |
| GDPR-läckage (issue-data till extern LLM) | Medel | Hög | Pseudonymisering i fas 3 |
| Devs tappar kodförståelse vid överdelegering (Anthropic 2026) | Medel | Hög | Agenter gör aldrig arkitektur; devs äger designbeslut |
| Jira on-prem nåbar från Cloud Run | Okänd | Hög | Verifiera nätverksåtkomst i fas 1 |
| Claude API nere | Låg | Medel | Fallback-flöde: issue → human dev direkt |
| Team-motstånd | Medel | Hög | Visa data, ej teori. Involvera devs i fas 1-design. |

---

## Change management

Baserat på Visma-konferensens insikter om adoption:

**Vad som fungerar:**
- Börja med devs som är nyfikna — de blir interna ambassadörer
- Visa data, inte löften. Sprint 1 är bevis, inte PowerPoint.
- Devs bestämmer vilka issues som är agent-eligible — agenter tar aldrig ifrån dem ägandeskap
- Definiera tydligt: agenter är *verktyg*, inte ersättare

**Vad som inte fungerar:**
- Top-down-mandat utan förklaring
- Överlova kapacitet innan data finns
- Tvinga agenter på issues devs vill lösa själva

*"Only 20% of teams are 'harmonious high achievers' that see the best effects from AI tools."*
— Marcus Johansson, Google Cloud, Visma AI Conference 2026

---

## Tre saker ni måste ha på plats INNAN fas 2

Baserat på DORA 2024 (AI förvärrar situationen utan dessa):

1. **Automatiserad testsvit** — `npm test` måste passa utan manuell inblandning. Agents kör tester i varje loop.
2. **Linting och type-check i CI** — ESLint + TypeScript som blockers i GitHub Actions.
3. **Branch protection** på `main` — ingen agent pushar direkt, alltid via PR.

---

## Tidslinje

```
Vecka 1–2    FAS 1: Grund (IssueProvider, klassificerare, schema, AGENT.md)
Vecka 3–5    FAS 2: Pilot (en agent, 10 issues, mät allt)
              ↳ GO/NO-GO: Fortsätt om PR-grad > 40 %
Vecka 6–9    FAS 3: Parallellism (multi-agent sprint, Pub/Sub, reviewer sub-agent)
Vecka 10–14  FAS 4: Skala (fler issue-typer, MCP-server, Plane-pilot, SLO:er)
```

---

## Källförteckning

### Primärforskning (hög tillförlitlighet)
- **METR RCT, juli 2025** — erfarna devs 19 % långsammare i mogna kodbaserna: [arXiv:2507.09089](https://arxiv.org/abs/2507.09089)
- **GitHub Copilot MSR 2023** — 55,8 % snabbare på isolerade uppgifter: [arXiv:2302.06590](https://arxiv.org/abs/2302.06590)
- **DORA 2024** — AI-adoption korrelerar med -7 % stability: [dora.dev/research/2024](https://dora.dev/research/2024/dora-report/)
- **DORA 2025** — positiv vändning, 90 % AI-adoption: [dora.dev/dora-report-2025](https://dora.dev/dora-report-2025/)
- **Anthropic 2026 (RCT)** — junior-devs 17 % sämre kodförståelse: [arXiv:2601.20245](https://arxiv.org/html/2601.20245v1)
- **GitClear 2025** — 8x kodduplikation: [LeadDev-rapport](https://leaddev.com/software-quality/how-ai-generated-code-accelerates-technical-debt)

### Konferensdata (Visma AI Conference 2026)
- John Gilhuly (Cursor): automatisk agent-triggering på board-state, BugBot som enda code reviewer
- Marcus Johansson (Google Cloud): verifiering som flaskhals, 20 % harmonious teams
- Keynote: tre-fas-modellen för AI-adoption
- Multi-agent demo: reviewer agent med 3 parallella sub-agenter

### Enterprise-case (bolagets egna data — måttlig tillförlitlighet)
- **Cognition/Devin** — 67 % PR-merge-rate (upp från 34 %): [cognition.ai/blog](https://cognition.ai/blog/devin-annual-performance-review-2025)
- **Salesforce + Cursor** — > 30 % velocity-förbättring, 90 % adoption: [cursor.com/blog/salesforce](https://cursor.com/blog/salesforce)
- **JPMorgan Chase** — 65 000 devs, ~20 % effektivitetslyft: [jpmorgan.com/technology](https://www.jpmorgan.com/technology/technology-blog/senatus-ai)

---

*Dokument skapat 2026-04-14. Baseras på Visma AI Conference 2026-transkript (2,8 MB), peer-reviewed forskning, GPT o3-validering och Perplexity-djupforskning. Nästa steg: teamgranskning → skriv implementationsplan (fas 1).*
