# Visma AI Conference 2026 — Nyckelinsikter

> Primärkälla: VISMA-AI-CONFERENCE-2026-ALL-TRANSCRIPTS.md (35 826 rader, 2,8 MB)

---

## Tre-fas-modellen för AI-adoption (Keynote)

```
Fas 1: AI-assisterad       → Humans hjälper agents, copilot-verktyg
Fas 2: Human-agent teams   → Samarbetande team, agenter tar egna issues
Fas 3: Human-led, agent-operated → Agenter kör majoriteten, humans orkestrerar
```
*"De flesta av oss är nu mellan fas 1 och 2."*

---

## John Gilhuly (Cursor, Field Engineering Manager)

**Automatisk triggering på board-state:**
> "Whenever I have a ticket that moves into that To Do state, our agent is actually gonna automatically spin up in a cloud VM and start working through that particular ticket."

**BugBot ersätter all code review:**
> "Almost all of the line-by-line code review now for Cursor internally is actually done by BugBot."

**Autonoma långvariga agenter:**
> "We've had some great experiments here, like having one particular agent work for over a week on its own without any kind of input from our end."

**Fördelning idag:**
- 30 %+ asynkron (automatisk triage, PR-review, merge)
- 70 % lokal IDE-användning
- Prognos: 90 % asynkron vid årets slut

---

## Marcus Johansson (Google Cloud)

**Flaskhalsen är verifiering:**
> "The bottleneck is the verification of all that code because the universe of bad code or you know possible code being written by agents is so large."

**Bara 20 % av team lyckas:**
> "Only 20% of teams can be classified as those harmonious high achievers where we see the best effects."
> "If you're running a very well-oiled machinery, both on the individual and group organization level, then you will see huge benefits."

**Orchestrering av orchestrering:**
> "When you start moving away from just one single agentic dev flow to using multiple dev flows, you're orchestrating the flows — or maybe even orchestrating clusters of clusters of agents."

**AI-kodandel:**
- Big tech idag: 50 % AI-genererad kod (upp från 30 % förra året)
- Prognos: 95 % om några år

---

## Multi-agent demo (Konferensdemonstration)

**Reviewer-agenten kallar sub-agenter parallellt:**
> "At the end of the implementation, hand off the control to this reviewer agent. This reviewer agent is in turn calling three sub-agents in parallel."

**Orchestrator-modell:**
> "We have an orchestrator that's finding the output on what's happening on a high level."

**Kontext-waste-problemet (kritiskt):**
> "The code reader starts — it received the planner summary, but here's the problem: it can't see the files that planner actually read. So what does it do? It reads the same files again."
→ Lösning: Explicit kontext-delning mellan agenter (ej enbart sammanfattningar)

---

## Spec-driven development

Tre faser:
1. **Specify:** Fokus på user value, inte implementation
2. **Technical plan:** Arkitektur, databaser, filer
3. **Implementation:** Agenter implementerar utifrån plan

> "There is not a single time in my life where I received a spec and during implementation there was not some new knowledge that has been discovered."
→ Agenter behöver mekanismer för att flagga när specen inte stämmer med verkligheten

---

## Produktivitetsdata (Visma-konferensen)

| Källa | Siffra | Tillförlitlighet |
|-------|--------|-----------------|
| Visma intern | 26 % effektivare med AI-verktyg | Medel — intern data |
| AI-kod: test-pass-rate | 95,5 % | Okänd metodologi |
| AI-kod: bugrate | +41 % fler buggar | Okänd metodologi |
| Kodtäckning (Visma-team) | 0 % → 60 % på 8 månader | Intern case study |
| Cursor asynkron andel | 30 %+ | Cursor intern |

---

## Säkerhet och privacy

**Cursor Privacy Mode:**
- Legacy mode: inget lagring, ingen träning
- Modern mode: tillfällig lagring för cloud agents
- Många enterprise-kunder kan ej använda cloud agents p.g.a. legacy privacy mode

**AWS Security Agent (demo):**
- Automatisk penetrationstestning
- JWT-sårbarhetsdetektion med radnummer och åtgärdsförslag
- Custom security requirements per organisation

---

## Change management

**Adoption-mönster:**
- AI-forward developers → interna ambassadörer → organisk spridning (Salesforce-modellen)
- Top-down-mandat utan förklaring fungerar inte
- Visa data, inte löften

**Oro i teamet:**
> "Usually it comes from fear and concern that their roles will be eliminated."
→ Kommunicera tydligt: agenter är förstärkare, inte ersättare
