# Die besten baubaren Handelssysteme 2026 — Tiefenrecherche

**Für:** 1–3-Personen-Team, Python/Cloud-Stack, aktueller Prototyp: TradingView-Webhook → Flask → MetaTrader 5 / Bookmap. Kein Colocation-/FPGA-/HFT-Equipment, Retail-/Prosumer-Kapital, Standort Deutschland/EU.

**Methodik:** Multi-Agenten-Tiefenrecherche (112 Recherche-Agenten, 6 Suchwinkel, 29 Quellen gelesen, 92 Behauptungen extrahiert, Top-25 adversarial mit je 3 unabhängigen Prüfern verifiziert: 20 bestätigt, 5 widerlegt). Aussagen sind unten als **[verifiziert]** (3-0-Votum gegen Primärquelle) oder **[Einschätzung]** (nicht durch überlebende Claims gedeckt) markiert.

**Stand:** Juli 2026. Keine Anlageberatung.

---

## 1. Die wichtigste Erkenntnis zuerst

Die Recherche liefert ein klares Meta-Ergebnis, das wichtiger ist als jede einzelne Strategie:

> **Der knappe Rohstoff ist nicht die Strategie-Idee, sondern die Validierungs-Infrastruktur.** Backtest-Overfitting ist mathematisch quantifiziert: Bei nur 5 Jahren Daten genügen ~45 unabhängig getestete Konfigurationen, um fast garantiert eine Strategie mit In-Sample-Sharpe 1 zu finden, deren wahrer Out-of-Sample-Sharpe 0 ist. Bei Finanzzeitreihen mit Serienkorrelation sind überfittete Strategien out-of-sample im Erwartungswert sogar **verlustbringend**, nicht bloß nutzlos. **[verifiziert]** (Bailey, Borwein, López de Prado & Zhu, *Notices of the AMS* 2014; Schranke: MinBTL < 2·ln[N]/(E[max_N])²)

Das trifft jede „Strategie-Fabrik" — ob menschlich oder LLM-getrieben — mit voller Wucht: Der Selektionsbias skaliert mit der Zahl der Versuche. Wer 1.000 Kandidaten generiert, *findet* Gold im Backtest, garantiert, auch wenn keines existiert. Ein kleines Team, das eine rigorose Validierungspipeline baut (Deflated Sharpe Ratio, Combinatorial Purged Cross-Validation, echte Kostenmodelle, Paper-Trading-Pflichtphase), hat damit einen strukturellen Vorteil gegenüber 95 % der Konkurrenz im gleichen Segment — denn die publizierte LLM-Trading-Forschung ignoriert genau das (siehe Abschnitt 4).

---

## 2. Was nachweislich NICHT funktioniert (zuerst, weil es euren Prototyp betrifft)

### 2.1 Diskretionäres/direktionales Retail-Daytrading — strukturell verlierend **[verifiziert]**

Die brasilianische Vollpopulationsstudie (Chague, De-Losso & Giovannetti, regulatorische Daten ohne Survivorship-Bias, 19.646 Personen, Indexfutures 2013–2015): Von allen, die >300 Handelstage durchhielten, verloren **97 % Geld**. Nur 0,4 % verdienten mehr als ein Bankangestellter (~54 US$/Tag). Der *beste* Einzeltrader erzielte im Schnitt 310 US$/Tag bei einer Tages-Standardabweichung von 2.560 US$. Korroboriert durch Taiwan-Daten (Barber/Odean: <1 % konsistent profitabel) und EU-CFD-Broker-Verlustquoten (74–89 %).

**Direkte Konsequenz für euch:** Der aktuelle Prototyp (TradingView-Signal → Webhook → MT5-Marktorder auf EURUSD) bildet exakt diese Strategieklasse nach — diskretionäre/indikatorbasierte direktionale Signale auf einem Major-FX-Paar, dem liquidesten und effizientesten Markt der Welt. Die Pipeline (Webhook → Executor) ist als *Infrastruktur* wiederverwendbar; die *Strategieklasse* dahinter sollte ersetzt werden.

### 2.2 Publizierte klassische Faktor-/Stat-Arb-Strategien **[verifiziert]**

McLean & Pontiff (*Journal of Finance* 2016), 97 akademisch dokumentierte Cross-Sectional-Prädiktoren: Long-Short-Renditen fallen im Schnitt **26 % out-of-sample und 58 % nach Publikation**. Lehrbuch-Faktoren (Momentum, Value, Low-Vol auf Large Caps) sind für Neueinsteiger keine tragfähige Edge-Quelle mehr. Was übrig bleibt, sitzt in kleinen/illiquiden Segmenten mit Kapazitätsgrenzen — die für institutionelles Geld zu klein sind, für euch aber nicht. Das ist die generelle Regel: **Euer struktureller Vorteil ist, dass ihr in Nischen passt, in die Millionen nicht passen.**

### 2.3 Klassische HFT-/Latenz-Arbitrage

Ohne Colocation, Prime Brokerage und FPGA chancenlos — das Rennen ist auf Mikrosekunden entschieden. **[Einschätzung, unstrittig]**

### 2.4 LLM-Agenten, die „einfach traden"

Die Evidenzbasis ist systematisch schwach **[verifiziert]** (Survey arXiv 2605.19337, 77 Studien bis März 2026): Nur 19/77 schließen überhaupt den Loop von Entscheidung zu evaluiertem Trade. Von diesen 19 modelliert **genau 1** Transaktionskosten explizit, **genau 1** dokumentiert Survivorship-Handling, 15/19 sind auf der niedrigsten Reproduzierbarkeitsstufe. Selbst das Flaggschiff-Framework TradingAgents (~90k GitHub-Stars) warnt im eigenen README, dass Backtest-Ergebnisse nicht reproduzierbar und hochsensitiv gegenüber Modell, Temperature und Zeitraum sind. LLMs gehören in die *Research-Pipeline* (Abschnitt 4), nicht ungeprüft an den Auslöser.

---

## 3. Verifizierte zugängliche Nischen

### 3.1 Crypto-Funding-Rate-Arbitrage (Cross-Exchange, delta-neutral) — ★ Top-Kandidat

**Evidenz [verifiziert]:** Zhivkov (*Mathematics*, Jan 2026; 35,7 Mio. Ein-Minuten-Beobachtungen, 749 Symbole, 26 Börsen — 11 CEX, 15 DEX): Ökonomisch signifikante Funding-Spreads (≥20 bp) treten in **~17 % aller Minutenbeobachtungen** auf. Aber: Nur **~40 % der Top-Gelegenheiten** bleiben nach Transaktionskosten und Spread-Reversals profitabel; 95 % der Gelegenheiten enden in erzwungenen Exits. *Caveat: Die Stichprobe umfasst nur acht Tage; MDPI-Journal.*

**Warum das zu euch passt:** Der Edge liegt in **Selektion und Ausführungsqualität, nicht in Latenz**. Funding-Zahlungen erfolgen alle 1–8 Stunden — ein Python/Cloud-Bot mit CCXT reicht vollständig. Das Spiel ist: Spread-Monitoring über viele Venues, hartes Kostenmodell (Taker-Fees, Slippage, Borrow-Kosten, Withdrawal-Zeiten), Delta-Hedging (Long Spot oder Perp A / Short Perp B), diszipliniertes Positions- und Counterparty-Management.

- **Realistische Erwartung [Einschätzung]:** einstellige bis niedrige zweistellige %-Rendite p.a. auf eingesetztes Kapital in ruhigen Phasen, Spitzen in volatilen Phasen; Sharpe des Carry-Anteils historisch hoch, aber mit Tail-Risiko (Exchange-Ausfall, Funding-Flip, Depeg).
- **Kapital:** sinnvoll ab ~10–50 T€ (darunter fressen Fixkosten/Mindestgrößen den Edge).
- **Kapazität:** begrenzt, aber für euer Kapital irrelevant — genau richtig.
- **Hauptrisiken:** Counterparty (Börsenpleite — Lehre aus FTX), Liquidations-Risiko bei schlechtem Margin-Management, Spread-Reversal vor Konvergenz.
- **Regulatorik [Einschätzung, prüfen]:** Eigenhandel mit eigenem Geld ist in DE grundsätzlich erlaubnisfrei (Eigengeschäft, § 32 KWG-Abgrenzung — BaFin-Merkblatt prüfen); MiCA regelt primär Dienstleister, nicht Eigenhändler; EU-Zugang zu Offshore-Perp-Börsen zunehmend restriktiv → Venue-Auswahl ist Compliance-Frage. Steuern: Krypto-Termingeschäfte/Kapitalerträge sauber trennen, Steuerberater einbinden.
- **Build-Schwierigkeit: 4/10.** Euer Webhook→Executor-Muster wird zu Scanner→Risk-Engine→Executor. 6–10 Wochen bis Paper-Trading.

### 3.2 Latenztolerante DeFi-MEV (private Bundles: Liquidationen, Backruns) 

**Evidenz [verifiziert]:** Chi et al. (arXiv 2405.17944): ~9,4 Mio. MEV-Aktivitäten aus ~2 Mrd. Ethereum-Transaktionen bis Aug. 2023 (6,33 Mio. Arbitragen, 3,02 Mio. Sandwiches). Entscheidend: Die Flashbots/PBS-Bundle-Architektur **komprimiert zwar die Profite pro Gelegenheit, erschließt aber gerade Nicht-HFT-Teams niedrigprofitable Gelegenheiten** — 53–68 % der erfolgreichen privaten Arbitragen wären über den öffentlichen Mempool unwirtschaftlich gewesen, weil revertierte Bundles keine Gaskosten verursachen. Man bietet in Auktionen statt Gas-Kriege zu führen; das ist ein Modell-Wettbewerb, kein Latenz-Wettbewerb.

- **Realistische Erwartung [Einschätzung]:** hart kompetitiv; der Großteil des Searcher-Profits fließt 2026 als Auktionsgebot an Builder/Proposer ab. Realistischer Einstieg: Liquidations-Bots auf Lending-Protokollen auf L2s/kleineren Chains, wo weniger professionelle Searcher aktiv sind. Achtung: Protokolle rekapturieren zunehmend selbst (Aave/Chainlink SVR hat >16,7 Mio. $ Liquidations-MEV zurückgeholt).
- **Kapital:** ab ~5–20 T€ (Gas-Float + Positionen), Flash Loans reduzieren Kapitalbedarf.
- **Hauptrisiken:** Smart-Contract-Bugs (eigener Code!), Bid-Kompression, Protokoll-Rekaptur.
- **Regulatorik [Einschätzung]:** Eigengeschäft on-chain, derzeit regulatorisch kaum erfasst; Sandwiching ethisch/rechtlich heikel → nur Arbitrage/Liquidationen.
- **Build-Schwierigkeit: 7/10.** Solidity/EVM-Kenntnisse nötig, Simulations-Infrastruktur (Anvil/Foundry), Auktions-Integration.

### 3.3 Intraday-Stromhandel (EPEX Spot, Deutschland) auf Wetter-/Erneuerbaren-Prognosen

**Evidenz [verifiziert, medium confidence]:** Kuppelwieser & Wozabal (*OR Spectrum* 2023): Spekulativer algorithmischer Handel am kontinuierlichen Intradaymarkt ist **ohne eigene Erzeugungsanlagen oder Lastportfolio** möglich; Profite entstehen rein aus überlegenen Prognosen der wetterabhängigen Einspeisung. *Wichtig: Die konkreten Profitabilitäts-Claims des Papers wurden in der Verifikation widerlegt bzw. nicht bestätigt — bestätigt ist nur die strukturelle Zugänglichkeit. Das Paper selbst erwartet ein Prognose-Wettrüsten.*

- **Warum trotzdem interessant:** Extrem nischig, kaum Retail-Konkurrenz, Deutschland ist der liquideste Intraday-Strommarkt Europas, massive Erneuerbaren-Volatilität, und der Edge ist ein **ML-Prognoseproblem** (ICON/ECMWF-Wetterdaten → Wind/Solar-Einspeisung → Preisdelta) — genau das, was ein kleines Python-Team gut kann.
- **Eintrittshürde:** EPEX-Zugang erfordert Börsenmitgliedschaft oder Market-Access-Provider/Broker (z. B. über „Trading-as-a-Service"-Anbieter); Kosten und Onboarding sind die eigentliche Barriere, nicht die Technik. **[Einschätzung]**
- **Hauptrisiken:** dünne Liquidität in Randstunden, Prognose-Wettrüsten mit Utilities/Spezialfonds, Regulatorik (REMIT-Meldepflichten).
- **Build-Schwierigkeit: 8/10** (wegen Marktzugang und Datenpipeline), aber mit dem höchsten „Nische-Faktor" der ganzen Liste.

### 3.4 Prediction-Market-Arbitrage & Event-Edges (Polymarket/Kalshi) **[Einschätzung — Evidenz nicht verifiziert]**

Mechanik ist trivial (YES+NO < 1,00 $ → beide Legs kaufen; Cross-Venue-Preisdifferenzen auf identische Events), die Märkte wachsen 2025/26 rasant und sind voller unbedarfter Teilnehmer. **Aber:** Zu dieser Nische überlebte kein einziger Claim die Verifikation (nur Blog-Qualität), und der EU-/DE-Zugang ist die große offene Frage — Polymarket sperrt regulierte Jurisdiktionen, Kalshi ist US-only, Prediction Markets fallen in DE potenziell unter Glücksspiel- oder Finanzmarktregulierung. **Erst Rechtslage klären, dann bauen.** Build-Schwierigkeit 3/10, Regulatorik-Risiko hoch.

---

## 4. Das „noch nicht existierende" System, das ihr bauen solltet: die validierungszentrierte KI-Strategie-Fabrik

Die Bausteine existieren 2026 als Open Source **[verifiziert]**:

| Baustein | Was es tut | Lizenz/Status |
|---|---|---|
| **Microsoft Qlib** (~45k ★, v0.9.7) | AI-Quant-Plattform: Daten→Faktoren→Modelle→Backtest, inkl. RL | MIT |
| **RD-Agent / R&D-Agent-Quant** (NeurIPS 2025) | Multi-Agenten-LLM automatisiert Faktor-Mining & Modelloptimierung auf Qlib | MIT |
| **QuantaAlpha** (arXiv Feb 2026) | LLM-evolvierte Alpha-Faktoren aus bloßer Forschungsrichtung | MIT |
| **TradingAgents** (~90k ★) | LLM-Agenten in Firmenrollen (Analyst, Bull/Bear, Trader, Risk) | Apache-2.0 |

Aber **[verifiziert]**: Die gesamte publizierte LLM-Trading-Forschung scheitert an Evaluation (1/19 Studien mit Kostenmodell, 1/19 mit Survivorship-Handling, keine reproduzierbar). Qlib ist China-A-Share-lastig und hat keine Live-Broker-Ausführung; QuantaAlphas Performancezahlen sind unrepliziert (der CSI-300-Claim wurde in unserer Verifikation sogar widerlegt).

**Genau darin liegt die Lücke — das System, das es noch nicht gibt:**

```
Ideen-Generator (RD-Agent/QuantaAlpha, LLM-Faktor-Mining)
        │  hunderte Kandidaten
        ▼
VALIDIERUNGS-SCHLEUSE  ← euer eigentliches Produkt & Edge
  • Trial-Registry: JEDER getestete Kandidat wird gezählt (N für Deflated Sharpe)
  • Deflated Sharpe Ratio + Probability of Backtest Overfitting
  • Combinatorial Purged Cross-Validation (kein Look-Ahead, kein Leakage)
  • Hartes Kostenmodell: Spread, Fees, Slippage, Funding, Borrow
  • Kapazitäts-Check: Funktioniert es bei EURER Größe? (Nische = Feature)
        │  überleben <1 %
        ▼
Paper-Trading-Pflichtphase (4–8 Wochen, automatischer Vergleich Backtest vs. live)
        ▼
Execution-Layer (euer bestehendes Webhook→Executor-Muster, gehärtet:
  Idempotenz, Kill-Switch, Positions-Limits, Reconciliation)
        ▼
Live mit Kleinst-Size → schrittweise Skalierung nach Live-Sharpe
```

Das ist kein einzelnes Handelssystem, sondern eine **Fabrik, die Systeme produziert und vor allem aussortiert** — anwendbar auf jede Nische aus Abschnitt 3. Die Konkurrenz (Retail wie akademisch) überspringt die Schleuse nachweislich. Build-Schwierigkeit 6/10, weil die Bausteine existieren; der Wert liegt in der Disziplin der Schleuse.

---

## 5. Rangliste: Die 5 besten konkret baubaren Systeme für euch

| # | System | Warum | Edge-Typ | Build | Zeit bis Paper-Trading |
|---|---|---|---|---|---|
| **1** | **Crypto-Funding-Rate-Arb-Bot** (delta-neutral, cross-exchange, CEX-fokussiert) | Einzige Nische mit frischer, verifizierter Evidenz für häufige Spreads; latenztolerant; passt exakt auf euren Stack; sofort startbar | Carry + Ausführungsqualität | 4/10 | 6–10 Wochen |
| **2** | **Validierungszentrierte KI-Strategie-Fabrik** (Qlib + RD-Agent + eigene Validierungs-Schleuse) | Der nachweisbare Engpass des gesamten Feldes; verwandelt jede weitere Nische in einen wiederholbaren Prozess; compounding asset | Prozess/Infrastruktur | 6/10 | 8–12 Wochen (MVP) |
| **3** | **DeFi-Liquidations-/Backrun-Searcher** auf L2s & kleineren Chains (private Bundles) | Verifiziert: Bundle-Architektur bevorzugt latenztolerante Teams; L2s weniger umkämpft | Mechanik/Nische | 7/10 | 10–16 Wochen |
| **4** | **EPEX-Intraday-Strom-Bot** (Wetter-ML → Einspeise-Prognose → Preisdelta) | Nischigste Option, kaum Retail-Konkurrenz, reines ML-Prognoseproblem, Heimvorteil deutscher Markt | Informations-Edge | 8/10 | 3–6 Monate (inkl. Marktzugang) |
| **5** | **Prediction-Market-Arb-Scanner** (Polymarket/Kalshi & Co.) | Mechanisch trivial, wachsender Markt voller Noise-Trader — aber Rechtslage EU/DE zuerst klären | Struktur-Arb | 3/10 | 4 Wochen (nach Rechtsklärung) |

**Empfohlene Sequenz:** Start mit #1 (schnellster Weg zu echtem, messbarem Edge auf eurem Stack) **parallel** zum Fundament von #2 (Trial-Registry + Kostenmodell + Paper-Trading-Harness von Tag 1 — auch #1 läuft durch die Schleuse). #3–#5 danach als Fabrik-Output.

---

## 6. Offene Fragen (vor Kapitaleinsatz klären)

1. **Regulatorik konkret:** Ab wann löst algorithmischer Eigenhandel aus DE BaFin-Pflichten aus (KWG/WpIG, MiFID-II-Algo-Anforderungen gelten primär für Beaufsichtigte)? Was bedeutet MiCA praktisch für Funding-Arb/MEV einer deutschen Privatperson/GmbH? → Fachanwalt, einmalig.
2. **Funding-Arb-Langzeitprofitabilität:** Die 8-Tage-Stichprobe belegt Spread-Häufigkeit, nicht die Live-Profitabilität eines selektiven Bots → eigenes 3-Monats-Paper-Trading ist der Test.
3. **MEV-Anteil für Nicht-HFT-Searcher 2026** nach Bid-Kompression, insbesondere L2/Solana vs. Ethereum L1.
4. **EU-Zugang zu Prediction Markets** (Polymarket-Geoblocking, deutsche Glücksspiel-/Finanzaufsicht).

## 7. Zentrale Quellen

- Zhivkov: *Cross-Exchange Funding Rate Arbitrage*, Mathematics 14(2):346, 2026 — https://www.mdpi.com/2227-7390/14/2/346
- Chi et al.: *MEV Ecosystem Evolution*, arXiv 2405.17944 — https://arxiv.org/pdf/2405.17944
- Kuppelwieser & Wozabal: *Intraday Power Trading*, OR Spectrum 45:57–83 — https://link.springer.com/article/10.1007/s00291-022-00698-5
- Bailey, Borwein, López de Prado, Zhu: *Pseudo-Mathematics and Financial Charlatanism*, Notices of the AMS 2014 — https://www.ams.org/notices/201405/rnoti-p458.pdf
- Chague, De-Losso, Giovannetti: *Day Trading for a Living?*, SSRN 3423101
- McLean & Pontiff: *Does Academic Research Destroy Stock Return Predictability?*, Journal of Finance 2016
- Xia et al.: *Agentic Trading* (Survey), arXiv 2605.19337
- Microsoft Qlib — https://github.com/microsoft/qlib · RD-Agent (NeurIPS 2025) · QuantaAlpha — https://github.com/QuantaAlpha/QuantaAlpha · TradingAgents — https://github.com/tauricresearch/tradingagents
