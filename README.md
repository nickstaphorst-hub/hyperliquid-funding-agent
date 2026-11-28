# Hyperliquid Funding Trading Agent

Duurzame **paper-trading-FUNDING-agent** voor Hyperliquid perpetuals, gebouwd als stateful
[Mistral Workflow](https://docs.mistral.ai). De agent draait als één langlopende
executie op een managed deployment, houdt een papieren (paper) account bij in
workflow-state en doorloopt elke cyclus: marktdata ophalen → funding-opbouw boeken →
carry-exits forceren → model-beslissing → deterministische risico-engine → rapport.

> ⚠️ **Alleen paper trading.** Live orders plaatsen is bewust niet geïmplementeerd.
> Er bestaan nergens exchange-credentials in deze code. Geen financieel advies.

## Funding-stijl (markt-neutraal oogsten)

Deze agent speculeert **niet op prijsrichting**. Hij oogst funding-rates met
delta-neutrale carry-posities (perp-lijn + spot-hedge), naast de directionele
v1- (uurlijks) en swing-agent:

- **4-uurlijkse cyclus**, uitgelijnd op vaste slots (00:05, 04:05, 08:05, 12:05,
  16:05, 20:05 UTC).
- **Entry-drempel**: alleen openen als |funding| >= `funding_entry_threshold`
  (standaard 1,5e-05 per uur ~ 13% per jaar). Positieve funding → short-perp,
  negatieve → long-perp; de engine weigert de verkeerde kant.
- **Fee-throttle**: verwachte funding-inkomsten over `funding_min_hold_hours`
  (standaard 72 uur) moeten boven de round-trip taker fees (0,09% van notional)
  liggen, anders is de harvest niet de moeite waard.
- **Forced exits** door de engine: sluiten zodra |funding| onder de
  `funding_exit_threshold` zakt (normalisatie) of van teken wisselt tegen de
  positie in (tegenwind). Het model kan altijd eerder sluiten.
- **Funding-simulatie**: inkomsten = rate per uur × notional × verstreken uren,
  geboekt per cyclus op open carry-posities (cap: 24 uur per meting).
  Prijs-PnL is per aanname nul (delta-neutraal); SL/TP zijn voor carries
  betekenisloos en bestaan in deze modus niet.
- **Funding-historie**: per coin worden de laatste 12 metingen (48 uur bij 4h)
  bijgehouden; het model ziet de trend, het rapport toont een funding-tabel
  met jaarrendement per coin.
- **Max 3x leverage, max 2 carry-posities, max 10% marge per trade.**
- Days zonder actie zijn normaal: als alle rates dicht bij nul liggen, is
  geen enkele coin het oogsten waard.

## Hoe het werkt

1. **Marktdata** (publiek, geen API-key nodig): Hyperliquid `allMids` +
   `metaAndAssetCtxs` (prijs, funding, open interest, max leverage) en
   `candleSnapshot` (4h candles) voor het universum (standaard BTC/ETH/SOL);
   Fear & Greed en RSS-nieuws als bijcontext.
2. **Funding-boeking**: open carry-posities krijgen hun funding-inkomsten
   bijgeschreven; daarna forceren de exits bij normalisatie of omslag.
3. **Model-beslissing**: een Mistral-model ziet markt, funding-historie,
   nieuws en de volledige accountstatus en stelt `open`/`close`/`none` voor.
4. **Risico-engine** (deterministisch, in `hl_analysis.py`) valideert élke
   actie en simuleert de fill tegen de live mid-prijs; voorstellen buiten
   de regels worden geweigerd en als zodanig gerapporteerd.

### Risicoregels (engine-afgedwongen)

| Regel | Standaard |
|---|---|
| Max leverage per positie | 3x (of lager als de coin minder toestaat) |
| Max marge per trade (fraction van equity) | 10% |
| Max open carry-posities (1 per coin) | 2 |
| Entry-drempel funding (per uur) | 1,5e-05 (~13%/jaar) |
| Exit-drempel funding (per uur) | 7,5e-06 (normalisatie) |
| Fee-throttle (inkomsten over 72u > round-trip fees) | aan |
| Dagverlieslimiet (circuit breaker) | -5% per UTC-dag |
| Taker fee per open/close | 0,045% van notional |
| Liquidatie | n.v.t. voor carries (delta-neutraal) |

### Leren van trades (in-context)

Elke cyclus berekent de engine deterministisch prestatie-statistieken uit het
handelsjournaal (win-rate, resultaat per coin, exit-redenen, verliesreeksen)
plus automatisch afgeleide lessen. Die komen als blok `PRESTATIEVERLEDEN` in
de prompt en als sectie in het cyclusrapport. De lessen zijn context; de
harde risicoregels blijven altijd engine-afgedwongen.

## Structuur

```
apps/worker/src/worker/workflows/
├── hl_analysis.py        # pure core: parsers, indicators, funding-engine, paper-engine, prompt, rapport
└── hyperliquid_agent.py  # stateful workflow: activities (HTTP), loop, queries, updates
apps/worker/tests/
└── test_hl_analysis.py   # stdlib-only unittests (incl. funding-stijl)
```

Queries op de draaiende agent: `get_account` (balans, posities, trades,
funding-historie, halt-status) en `get_last_cycle` (laatste cyclusrapport in
Markdown). Updates: `reset_account` en `set_entries_halted`.

## Lokaal testen

```bash
cd apps/worker/tests
python3 -m unittest test_hl_analysis.py        # geen netwerk nodig
python3 dryrun_live.py                         # live dry-run tegen Hyperliquid/F&G/RSS (geen model)
```

## Inputs (executie)

`universe` (BTC/ETH/SOL), `interval` (4h), `trading_style` ("funding"),
`funding_entry_threshold` (1.5e-05), `funding_exit_threshold` (7.5e-06),
`funding_min_hold_hours` (72), `model` (mistral-medium-latest),
`risk_profile` (balanced), `max_leverage` (3), `max_margin_fraction` (0.10),
`max_open_positions` (2), `daily_loss_limit_pct` (5), `start_balance_usd`
(1000), `cycle_seconds` (14400), `align_to_hour`/`cycle_minute` (elke 4 uur
op :05), `guard_seconds` (0), `trading_mode` (alleen "paper").

## Deployment

Managed deployment vanaf `main` met `deploy/docker/Dockerfile.worker`
(build-directory `.`), daarna de workflow één keer starten via
`execute_workflow`; de loop draait daarna vanzelf door.

**Run-lifetime:** de workflow-definitie heeft `execution_timeout=timedelta(days=365)`
opt-in. De loop continue-as-new met het account als seed zodra de event-history
bijna vol is (alleen zonder open posities), waardoor het geheugen bewaard blijft.
