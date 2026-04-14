# Design Spec: Agentiskt Utvecklingsteam

**Datum:** 2026-04-14  
**Status:** Godkänd  
**Fas:** Design → Implementering

---

## Syfte

Bygga ett system där 2–3 personer (2 devs + 1 PO) levererar mjukvara i en takt som annars kräver ett team på 50 personer. Agenter tar GitHub Issues, implementerar, kör tester och öppnar PRs. Humans approvar alltid innan merge.

---

## Vald arkitektur: Model C — Hybrid Autonomous Sprint Pipeline

```
PO skapar issue → backlog → orchestrator → issue classifier
                                                ↓
                               [agent-eligible?]
                              ja ↓           nej → mänsklig dev
                    parallel Cloud Run Jobs (N st)
                              ↓
                    var och en: läs issue → implementera → tester → öppna PR
                              ↓
                    human review → approve → CI/CD → deploy
```

**Rationale:** Asynkron task queue (Pub/Sub) ger horisontell skalning utan N8N-sekvensiering som bottleneck. Stateless Cloud Run Jobs ger isolering och kostnadseffektivitet. Human gate vid PR-approve bevarar kvalitetskontroll.

---

## Komponenter

### 1. IssueProvider (abstraktion)

TypeScript interface som isolerar orchestratorn från Jira/GitHub/Linear.

```typescript
interface IssueProvider {
  getSprintIssues(sprintId: string): Promise<Issue[]>
  getIssue(id: string): Promise<Issue>
  updateIssueStatus(id: string, status: IssueStatus): Promise<void>
  postComment(id: string, body: string): Promise<void>
  createIssue(data: CreateIssueInput): Promise<Issue>
  transitionIssue(id: string, transition: IssueTransition): Promise<void>
}

enum IssueStatus { TODO, IN_PROGRESS, IN_REVIEW, DONE, BLOCKED }
```

**Adapters i fas 1:** GitHubIssueProvider (via REST API + Octokit)  
**Adapters i fas 2+:** JiraIssueProvider (Jira On-Prem REST API)

### 2. Issue Classifier

Pre-agent filter: avgör om ett issue är "agent-eligible" innan en Job startas.

Kriteria för agent-eligible:
- Inga blockers eller oklar scope
- Begränsat till ett subsystem (inga arkitekturförändringar)
- Klar acceptance criteria i issue-texten
- Prioritet ≤ P2

Returnerar: `{ eligible: boolean, reason: string, estimatedTokens: number }`

### 3. Orchestrator

Huvudprocess som koordinerar sprintflödet:

1. Hämtar issues via IssueProvider
2. Klassificerar via Issue Classifier
3. Publicerar eligible issues till Pub/Sub-kö
4. Startar Cloud Run Jobs som konsumerar från kön
5. Spårar status per job (token-förbrukning, tid, resultat)

### 4. Agent Runner (Cloud Run Job)

Stateless container som körs per issue:

1. Läser in issue från Pub/Sub meddelande
2. Skapar ny branch: `agent/issue-{id}-{kort-beskrivning}`
3. Kör Claude Code (Opus 4.6) med AGENT.md som kontextfil
4. Max 3 iterationer av: implementera → testa → fixa
5. Öppnar PR med standardmall
6. Uppdaterar issue-status via IssueProvider
7. Loggar token-förbrukning och kostnad

**Token budget:** 200k tokens per issue-körning (Opus 4.6, ~$3/issue)

### 5. Monitoring & Metrics

- Per-issue: tokens in/out, kostnad, tid, resultat (success/draft/fail)
- Per sprint: total kostnad, antal agent-skapade PRs, approve-rate
- Alert vid: token-budget-överskridning, hög draft-rate (>30%)

---

## Dataflöde

```
1. PO skapar issue i GitHub
2. Webhook → Orchestrator (Cloud Run Service, always-on)
3. Orchestrator: klassificera → publicera till Pub/Sub
4. Cloud Run Job startar (via Pub/Sub push subscription)
5. Job: git clone → ny branch → claude code → tester → git push → gh pr create
6. PR notifiering → human reviewer
7. Approve + merge → CI/CD trigger (befintlig GitHub Actions pipeline)
```

---

## Infrastruktur (GCP — återanvänder befintlig Kontek-stack)

| Komponent | Tjänst | Notering |
|-----------|--------|----------|
| Orchestrator | Cloud Run Service | Always-on, webhook-receiver |
| Agent Runner | Cloud Run Job | Startas per issue, stateless |
| Task queue | Cloud Pub/Sub | Asynkron, retry-hantering |
| Secrets | Google Secret Manager | GitHub token, API-nycklar |
| Auth | Workload Identity Federation | GitHub Actions → GCP, inga long-lived keys |
| Region | europe-north2 | GDPR-compliant (Stockholm/Finland) |
| Container | Artifact Registry | Docker images |

---

## Felhantering

- **Max 3 iterationer:** Agent försöker max 3 gånger att fixa testfel
- **Draft PR vid misslyckande:** Öppnar alltid PR, märkt `draft` + label `needs-human-review`
- **Token-budget-överskridning:** Job avbryts, draft PR öppnas med logg
- **Pub/Sub retry:** Max 5 leveransförsök med exponential backoff
- **Dead letter queue:** Misslyckade meddelanden hamnar i DLQ för manuell inspektion

---

## Testning

- **Unit-tester:** Vitest, strict TypeScript
- **Integration:** Riktiga adaptrar mot GitHub test-repo (ej mocks)
- **E2E Fas 1 validering:** 10 riktiga agent-körningar på verkliga issues
- **Testkrav:** `npm test` måste passera utan exceptions före PR

---

## Säkerhet

- Agenter kör aldrig som root
- GitHub token: minimala rättigheter (repo read + PR create)
- Ingen long-lived credential i kod eller environment — Secret Manager alltid
- AGENT.md definierar vad agenter ALDRIG gör (push till main, ändra .env etc.)
- Human gate: merge kräver mänsklig approve

---

## Fasfaser

### Fas 1 (vecka 1–3): Grund
- IssueProvider interface + GitHub adapter
- Issue Classifier (regelbaserad)
- Orchestrator minimal (webhook → Pub/Sub → Job)
- Claude Code integration i container
- 10 riktiga körningar → samla baseline-data

### Fas 2 (vecka 4–6): Skalning
- Jira adapter
- Parallella jobs (N > 1)
- PR auto-review bot (BugBot/Cursor pattern)
- Monitoring dashboard

### Fas 3 (vecka 7–10): Intelligens
- ML-baserad Issue Classifier
- Spec-driven development pipeline (requirements.md → tasks.md → implementering)
- Kontextdelning mellan agenter (löser context-waste-problemet)
- Token-optimering

### Fas 4 (vecka 11–14): Produktion
- GitOps integration
- Kapacitetsmätning (riktiga sprint-data)
- Team change management
- Dokumentation och onboarding

---

## Framgångsmätning

| Metrik | Fas 1 mål | Fas 4 mål |
|--------|-----------|-----------|
| Agent-eligible issues | Baseline | 40–60% av backlog |
| PR approve-rate | Baseline | >70% utan mänsklig fix |
| Kostnad per issue | Baseline | <$5 (Opus 4.6) |
| Genomlöptid (issue → PR) | Baseline | <60 min |

**Observera:** Inga kapacitets- eller velocity-mål sätts förrän vi har data från 10 riktiga körningar i Fas 1. (Källa: METR RCT — perceived speedup är ofta fel utan mätning.)

---

## Kända risker

| Risk | Sannolikhet | Åtgärd |
|------|-------------|--------|
| Agenter skriver duplicerad kod | Hög (GitClear: 8x) | Code review checklist |
| Team-adoption | Medel | Visa data, inte löften; intern ambassador |
| Komplexa issues tar längre tid med AI | Medel (METR RCT) | Classifier filtrerar bort komplexa issues |
| Token-kostnad eskalerar | Låg | Budget per job, alert vid överskridning |

---

## Källor

- METR RCT (arXiv:2507.09089) — erfarna devs 19% långsammare med AI i mogna kodbaserna
- DORA 2025 — "AI är en förstärkare: starka team starkare, svaga team sämre"
- Visma AI Conference 2026 — Gilhuly (Cursor): 30%+ asynkron idag, prognos 90% vid årets slut
- GPT o3 validering — IssueProvider interface, asynkron task queue rekommendation
- Perplexity research — framework-jämförelser, SWE-bench benchmarks
