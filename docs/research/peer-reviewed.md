# Peer-reviewed forskning: AI i mjukvaruutveckling

> Tillförlitlighetsbedömning: ●●●●● = RCT/peer-reviewed, ●●●○○ = konsultuppskattning, ●●○○○ = marknadsföringsdata

---

## GitHub Copilot — MSR 2023
**Tillförlitlighet:** ●●●●○  
**Källa:** Peng et al., arXiv:2302.06590, presenterad MSR 2023  
**Fynd:** 55,8 % snabbare på isolerad, väldefinierad uppgift (HTTP-server i JavaScript)  
**Caveat:** Isolerad uppgift, ej komplex befintlig kodbas. Finansierad av Microsoft/GitHub.

## METR RCT — juli 2025 ⚠ VIKTIGAST
**Tillförlitlighet:** ●●●●●  
**Källa:** arXiv:2507.09089, oberoende  
**Fynd:** Erfarna devs i mogna kodbaserna var **19 % LÅNGSAMMARE** med AI  
**Fynd 2:** Perception-gap — devs trodde sig vara 24 % snabbare  
**Konsekvens:** AI hjälper på väldefinierade uppgifter; kan skada i komplexa system utan god testinfrastruktur

## DORA 2024 (n=3 000)
**Tillförlitlighet:** ●●●●○  
**Källa:** dora.dev/research/2024, Google-sponsrad  
**Fynd:** AI-adoption → -7,2 % delivery stability, -1,5 % throughput  
**Fynd 2:** Andelen high-performing teams minskade från 31 % → 22 %  
**Hypotes:** AI utan stödjande testinfrastruktur skapar större kodpaket, fler review-bottlenecks

## DORA 2025 (n=5 000)
**Tillförlitlighet:** ●●●●○  
**Källa:** dora.dev/dora-report-2025  
**Fynd:** Positiv vändning — 90 % AI-adoption, AI länkas nu till förbättrad throughput  
**Nyckelinsikt:** "AI är en förstärkare — starka team blir starkare, svaga team får sina problem förstärkta"

## McKinsey Economic Potential of GenAI — juni 2023
**Tillförlitlighet:** ●●●○○  
**Källa:** McKinsey, konsultanalys  
**Fynd:** 20–45 % produktivitetspotential i software engineering  
**Caveat:** Potentialuppskattning, ej empiriskt mätt

## Anthropic kompetensstudie — februari 2026
**Tillförlitlighet:** ●●●●●  
**Källa:** arXiv:2601.20245, RCT, n=52 juniordevs  
**Fynd:** Devs som delegerade kodgenerering till AI presterade **17 % sämre** på förståelseprov  
**Fynd 2:** Devs som använde AI för konceptuell förståelse ("hur fungerar detta?") presterade bra (65 %+)  
**Konsekvens:** Agenter ska inte ersätta lärande — devs måste förstå vad agenten byggt

## GitClear 2025 (211M kodrader)
**Tillförlitlighet:** ●●●●○  
**Källa:** LeadDev-rapport  
**Fynd:** 8x mer kodduplikation med AI-genererad kod  
**Fynd 2:** 10x vanligare copy-paste-praktik  
**Konsekvens:** Code review måste aktivt leta efter duplicering

## ROI-tidslinje (aggregerad, n=135 000+ devs)
**Tillförlitlighet:** ●●●○○  
**Källa:** Master of Code 2026, Faros AI  
**Fynd:** Bara 6 % ser ROI under ett år. Median: 2–4 år.  
**Fynd 2:** 42 % av bolag övergav AI-initiativ under 2025 (upp från 17 % 2024)
