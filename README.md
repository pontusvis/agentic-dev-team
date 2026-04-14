# Agentiskt Utvecklingsteam

> 3 personer. Agentisk kapacitet. Mätbar leverans.

## Vad är detta?

Ett system för att orkestrera AI-agenter som bygger mjukvara — autonomt, parallellt och med human-in-the-loop vid varje PR-merge.

**Team:** 2 devs + 1 PO  
**Stack:** Node.js/TypeScript · Google Cloud Run · Cloud SQL · GitHub Actions · Claude Code (Opus 4.6)  
**Princip:** PO matar sprint-backlog → Orchestrator fördelar issues → Agenter bygger parallellt → Dev approvar PR

## Snabbstart

```bash
# Läs roadmapen först
cat docs/roadmap.md

# Sedan börja med fas 1
cat docs/roadmap.md | grep -A 30 "FAS 1"
```

## Projektstruktur

```
docs/
├── roadmap.md          # 4-fas implementationsplan (14 veckor)
├── knowledge-base.md   # SOTA-kunskap om agentiska team
├── research/
│   ├── peer-reviewed.md    # Verifierade studier med källhänvisningar
│   └── conference-notes.md # Visma AI Conference 2026 insikter
├── spec/               # Designspecifikationer (skapas under fas 1)
└── adr/                # Architecture Decision Records

src/
├── orchestrator/       # Cloud Run Service — tar issues, klassificerar, delegerar
├── agents/             # Agent-logik och loop
├── providers/          # IssueProvider-interface + adaptrar (Jira, GitHub)
├── tools/              # MCP-tools för agenter
└── shared/             # Delade typer och utilities

AGENT.md                # Instruktioner för AI-agenter som arbetar i detta repo
```

## Fas-översikt

| Fas | Veckor | Mål |
|-----|--------|-----|
| 1 — Grund | 1–2 | Orchestrator, IssueProvider, klassificerare, AGENT.md |
| 2 — Pilot | 3–5 | En agent, 10 issues, mät allt. Go/no-go vid > 50 % PR-godkännandegrad |
| 3 — Parallellism | 6–9 | N agenter parallellt, Pub/Sub, reviewer sub-agent |
| 4 — Skala | 10–14 | SLO:er satta, PO kan köra sprint utan dev-inblandning |

## Framgångsmått (kalibrerade mot forskning)

- **PR-godkännandegrad:** Mål > 67 % (Devins nivå efter 18 mån)
- **Issue → PR-tid:** Mål < 20 min för enkla bugfixar
- **Deploy-framgång:** 100 % (human gate garanterar)
- **Sprint-velocity:** +20–40 % baserat på McKinsey/DORA-interval

> Inga kapacitetsmål sätts förrän vi har data från 10 riktiga agent-körningar i sprint 1.

## Forskning och underlag

All forskning är källhänvisad och tillförlitlighetsbedömd. Se `docs/knowledge-base.md` och `docs/research/`.

Viktigaste kontraindikationen: **METR RCT (juli 2025)** visar att erfarna devs i mogna kodbaserna var 19 % LÅNGSAMMARE med AI utan god testinfrastruktur. Investera i tester innan ni skalar agenter.
