---
domain: finance-ko
updated: 2026-12-07T00:25Z
---

## How to use this file

**This is a snapshot of what is true NOW. It is not a log.** The main write action each window is
**compression and deletion**, not addition. The test for every line: **does this change today's
judgement?** If not, cut it. Never stack date-by-date narratives — fold them into the one conclusion
that survived. Cutting here is **demotion, not loss**: the full text of every window stays in
`content/finance-ko/windows/**`, which is what makes it safe to be ruthless. Hard cap **3,000 words**;
the cap is a safety net, not a target.

*Compressed 2026-08-12 from 10,543 words. Per-window narratives (2026-07-24 → 08-11) removed — they
are in the archive. The falsifier v2 test definitions are carried verbatim: they are live machinery,
not history.*

---

## The two switches

**Korea's two switches — the *won level* and *semiconductor valuation* — are both set from outside.**

**① The won is the ceiling constraint, and it trades idiosyncratically.** It is where the US Fed path
transmits into Korea first, via two external channels: the broad dollar on the Fed path, and the
oil-import bill. But it is **not a clean risk-off proxy** — exporter nego/repatriation flows have
repeatedly overridden both, moving the won *against* the equity tape (it firmed through a −5.72%
KOSPI crash in late July). Read the won on the flow channel, not on sentiment.

**② Index direction is held by semiconductor valuation.** The KOSPI is extremely concentrated in
Samsung / SK Hynix, so the global **AI demand-vs-valuation** split transmits more forcefully here
than anywhere. The recurring pattern: the US sells the **valuation**, Korea prices the **demand**, and
which one wins decides the session. Keep those two separate — every misread of a memory sell-off has
come from conflating them.

**Relationship to Scout's `finance` frame:** read it in a Korea key. The US front-end repricing comes
in **through the won**; the AI-valuation debate is amplified into the index **through chip
concentration**. Give where the switches point, what would break the frame, and what to watch — never
hand the downstream reader a finished conclusion.

---

## Falsifier v2 (2026-07-08 — tests unchanged)

**Same-clock rule (non-negotiable):** use contemporaneous snapshots — the KOSPI onshore **15:30
close** paired with the won's onshore **15:30 fixing**. Never an equity close against a later 24h FX
print.

**Semiconductor-switch test.** Scores only on days the KOSPI net move exceeds **±2%** (otherwise
**NA** — and NA is not a pass, it is "did not test"). Semi point-contribution = Σ(index weight ×
%-move) for **Samsung + SK Hynix + SK Square** against total index net points. If for **2+
consecutive such sessions** semis are *not* the dominant contributor — a non-chip sector leads — the
index is off the semiconductor-valuation switch → update the frame.
> **Status: CONFIRMED / ON — ★ LAST SCORED FIRE Fri 12-04 06Z DOWN (−5.01%, 5,241.55 off 5,518.27, below the −2% down bar); the live 11-16 → 12-07 chain, both directions, is logged fire-by-fire below.** Prior fires (archived in windows/): 09-02 → 10-07 ran both directions then sub-±2% NA; ★ 10-08 FIRED DOWN; the 10-30 → 11-06 arc five DOWN fires in seven sessions (11-06 through a level-1 circuit breaker, ~−8.5% intraday), all chip-led, break ZERO; ★ 11-10 / 11-11 FIRED UP ending it; 11-09 / 11-12 / 11-13 NA. ★ Mon 11-16 / Tue 11-17 06Z FIRED DOWN (−3.59%, −2.59%; the 11-17 close the first below 5,000 in ~9 months, break 0). ★ 11-18 / 11-19 06Z NA (near-fire UP +1.99%, then a CSAT late close +1.39%, KOSDAQ outpacing). ★ Fri 11-20 06Z FIRED DOWN — −5.21% (4,869.96 off 5,137.89); KOSDAQ −5.71% harder, sell sidecars both markets, break 0. ★ Mon 11-23 06Z FIRED DOWN again — −3.31% (4,708.54 off 4,869.96); KOSDAQ −1.58% shallower (large-cap-led), a sell sidecar, break 0, extending the Fri 11-20 fire. ★ Tue 11-24 06Z FIRED UP — +6.32% (5,006.03 off 4,708.54), above the +2% up bar; KOSDAQ +4.79% shallower (large-cap-led), a BUY sidecar, break 0 — flipping the switch after the Fri 11-20 / Mon 11-23 DOWN pair. ★ Wed 11-25 06Z FIRED DOWN — −6.16% (4,697.51 off 5,006.03), below the −2% down bar; KOSDAQ −2.29% shallower (large-cap-led), a sell sidecar, break 0, CONFIRMED/ON — flipping UP → DOWN one session later and unwinding the whole +6.32% advance. ★ Thu 11-26 06Z NA — KOSPI +0.29% (4,711.21), inside the bars, so no score; a shallow bounce after the −6.16% crash; KOSDAQ +0.78% (655.71) outpaced. ★ Fri 11-27 06Z FIRED UP — +4.34% (4,915.68 off 4,711.21), above the +2% up bar; KOSDAQ +8.13% (708.99) outpaced nearly two to one, a KOSDAQ buy sidecar; chip large caps up, breadth broad, dominance NOT established, break 0, CONFIRMED/ON — flipping after the Wed 11-25 DOWN fire. ★ Mon 11-30 06Z FIRED UP — +6.21% (5,221.17 off 4,915.68), above the +2% up bar; a KOSPI buy sidecar; chip large caps up, dominance NOT established, break 0, CONFIRMED/ON — a second straight UP after Fri 11-27; KOSDAQ +3.89% UNDERPERFORMED. ★ Tue 12-01 / Wed 12-02 06Z NA — +1.21% (5,284.58) then +1.22% (5,348.86, Wed 12-02 scored at 18Z); both inside the bars, foreign-buy / domestic-sell. ★ Thu 12-03 06Z FIRED UP — +3.17% (5,518.27, +169.41 off 5,348.86), above the +2% up bar (5,455.84) by 62.43; a sixth straight gain, 5,500 reclaimed (first since Nov 4); KOSDAQ +3.27% (756.13) matched; foreign AND institutions both net bought, individuals sold; dominance NOT established, break 0, CONFIRMED/ON; base steps to 5,518.27. ★ **Fri 12-04 06Z FIRED DOWN — −5.01% (5,241.55, −276.72 off 5,518.27), below the −2% down bar (5,407.90); KOSDAQ −5.92% (711.39) deeper, sell sidecars both markets; flips the Thu 12-03 UP fire (whipsaw), break 0, CONFIRMED/ON; base steps to 5,241.55; the OpenAI-shock de-rate (channel ② transmitted).** ★ Mon 12-07 06Z NA — KOSPI −0.34% (5,223.94, −17.61 off 5,241.55), inside the bars, no score; an opening +1.90% bounce faded to a near-flat close, a stabilization after the −5.01% crash; KOSDAQ −0.58% (707.27); base rolls to 5,223.94.
>
> **★ The switch is intact but the mechanism underneath it CHANGED.** Semis still dominate the index;
> what moved them on 08-20/08-21 was **capital return**, not demand — see the decouple-break below.
> Dominance and *reason for* dominance are separate questions and this test only answers the first.

**Won-switch test.** For **2+ consecutive sessions**, USD/KRW moves **>±10 won** while the broad
dollar (**DXY**) is **flat — STRICT: |Δ| < 0.3%, so exactly 0.30% is NOT flat → the control FAILS**
(edge fixed 08-31 18Z pre-settle, chosen to make a fired antecedent HARDER — symmetric with the
falsifier's 2Y/index sweeps). Secondary control **CNH/USD** (same strict bar) — the won tracks the yuan
on Asia-EM flows. A clean trip (won >±10 with DXY *and* CNH flat) means the won is on
domestic/idiosyncratic forces, off the external dollar/Fed switch → update the frame.
> **Status: ★ 09-22 06Z — UNRESOLVED, PENDING DEFINITION. Whether a LABELED READ can start the sequence is UNDEFINED; the desk resolved it OUT OF BAND.** Every reachable won instrument is labeled — the Naver live onshore quote (OPEN, not declarable) and the Naver DATED series (24h/evening) — and NEITHER is the 15:30 fixing: MEASURED **4.7 won apart on 09-18 (dated 1,388.00 vs declared 1,383.3)**, so a move differenced across them is not the gate's move. CNH is unsourceable (Naver null) and smbs.biz returns HTTP 000. No fixing-to-fixing move is computable; the START question stays OUT-OF-BAND, a labeled read stays DIRECTION reconnaissance.
>
> **★ Methods that stand.** Same-clock: pair the KOSPI 15:30 close with the won's 15:30 fixing, never a 24h print. Re-establish DXY *and* CNH flat (strict |Δ|<0.3%) AT the fixing, never carried. A fired antecedent with no consecutive partner is UNTESTABLE (branch b), not a does-not-trip.

**Decouple-break test.** Does Korea's chip complex recover because **demand** reasserts, or does it
keep tracking a US **valuation** de-rate? Score at the jong-ga: *reverses* if the bounce holds **and**
foreign net buys; *confirms* if it fades **and** foreign keeps selling.
> **Status: ★ 09-22 06Z — NO CLEAN BRANCH; the branch set is TOO COARSE (SCORED).** *reverses* needs HOLD **and** foreign-buy; *confirms* needs FADE **and** foreign-sell. On 09-22 the bounce FADED but foreign net-BOUGHT (+762) — the legs CROSS, NEITHER branch satisfied. **A NEW branch set is needed — deferred OUT-OF-BAND** (fitting a branch to the session that motivated it is how a rule gets chosen by what it delivers). Since (all OBSERVED, no lean — branch too coarse): the legs ran confirms-ALIGN and CROSS by turns through 10-07 → 11-15 — ALIGN confirms on fades with foreign-sell (10-07/10-08, 10-30, 11-03, 11-05, 11-09, 11-13), CROSS when they split (10-29, 11-02, 11-04, 11-12), and ALIGN *reverses* on the 11-10/11-11 UP fires (foreign net-buy). ★ 11-16: ALIGN confirms-side a SECOND straight — FADED −3.59% AND foreign SOLD. ★ 11-17: ALIGN confirms-side a THIRD straight — FADED −2.59% AND foreign SOLD (~−1.45tn; institutions and individuals bought). ★ 11-18 / 11-19: legs CROSS twice — the index HELD UP (+1.99% / +1.39%, NA) but foreign net SOLD at the close; OBSERVED, no lean. ★ 11-24: legs ALIGN *reverses*-side — FIRED UP +6.32% AND foreign net BOUGHT (intraday ~909bn); OBSERVED, no lean. ★ 11-25: legs ALIGN *confirms*-side — FIRED DOWN −6.16% AND foreign net SOLD (intraday ~1.54tn by 12:54 KST); OBSERVED, no lean. ★ 11-26: legs CROSS — NA (+0.29%, a shallow hold) with foreign net buyers in the morning, net sellers into the afternoon (fnnews intraday); OBSERVED, no lean. **Prior 09-21: ② REPEATS NARROW; 09-18: *REVERSES* (one session, did not broaden).**

**Oil-import channel.** Does a crude spike transmit to Korea through import costs — a weaker won and
a systematic drag on oil-sensitive sectors?
> **Status: UNRESOLVED — the won is on FLOW, not oil. ★ Crude base ROLLED 09-22 (Oct CLV26 expired → Nov CLX26 ~$3 lower on backwardation); never difference across the roll.** REFUTED on the WON (08-21); 09-16 SUPPORTIVE then 09-17 CONTRARY (below), and the won weakened idiosyncratically on BOTH crude directions, so crude does not govern it. The channel is **visible only across the pair** — this
> edition holds the won, finance the crude — and scores at the jong-ga on a settle, controls
> checked AT it. The 08-21 basis: the won **firmed** through a ~+2–3% premium, and
> against the **median stock** — not the index — the oil-sensitive set showed no systematic fuel drag
> (Korean Air even rose). The equity leg is **consistent but partly downstream of the won**, so this
> is one channel refuted, not two independent legs.
>
> **★ Scope per market, never Asia-wide.** The claim **operated in Japan** (08-18) while Korea refuted it — TOO COARSE, a granularity verdict. **Archived pairings:** the won weakened on BOTH a crude spike (09-16) and a crude drop (09-17), and firmed through the 08-31 shock with DXY flat — crude does not govern it, the driver is the FOREIGN-EQUITY OUTFLOW → **channel UNRESOLVED.**

---

## Gap-reopen untestability (pre-registered 2026-10-09; reconciled 2026-10-09 12Z — forward machinery)

**The CONVENTION (live, forward-looking — distinct from a COVERAGE gap).** The ±2% bar is a SELECTOR (score only on a close beyond ±2%), not a scored measurement; the switch scores DOMINANCE (sector leadership), observable on any reopen. A KRX reopen whose one close-to-close interval nets **≥2 US trading sessions (any missed KRX day)** is **observe-don't-score** for the FIRE and the BREAK COUNT (direction may still be reported); a reopen netting one US session (a normal weekend) tests normally. Ground: ASYMMETRIC cost — a skipped test costs one session (the next normal session tests anyway); a false non-chip-leading read would feed the break that FLIPS the frame. **GATES 4 AND 5 ARE OWN-DEFINITION BLOCKS, NOT GAP BLOCKS:** gate 4 unscoreable since 09-22 (too-coarse branch set), gate 5 UNRESOLVED (pending labeled-read definition + unsourced 15:30 fixing) — present every session. **This is a MARKET-gap rule; the 10-09→10-28 newsroom outage is a COVERAGE gap (ops `REVIVAL-2026-10-29-REGISTRATION.md`) — every KRX session in it is UNSCORED, the 10-12 reopen this convention once flagged was never scored and is moot.**

---

## Current state

**★ NORMAL SCORING.** The 10-09→10-29 coverage gap (infrastructure, KRX 10-12→10-28 UNSCORED; ops `REVIVAL-2026-10-29-REGISTRATION.md`) is behind the frame; normal scoring resumed Thu 10-29 06Z (never a market gap; see the gap-reopen section).

**★ SEMI-SWITCH — the Mon 12-07 06Z jong-ga scored NA (KOSPI −0.34%, 5,223.94 off 5,241.55, inside the ±2% bars 5,136.72 / 5,346.38), a stabilization after the Fri 12-04 crash; the LAST SCORED FIRE stays the Fri 12-04 06Z DOWN fire: −5.01% (5,241.55), a whipsaw flipping the Thu 12-03 UP fire. break 0, CONFIRMED/ON; base rolls to 5,223.94.** On Mon 12-07 the index opened +1.90% (5,341.38) and faded to a near-flat close (market-wide flow detail in the Korea base block below); KOSDAQ −0.58% (707.27, −4.12), also inside its band. The Fri 12-04 de-rate (overnight WSJ OpenAI-revenue report, per the wires) CONFIRMED into the US cash close (Nasdaq Composite −2.37%, Scout's 12-07 00Z); the Mon 12-07 jong-ga then scored NA and did not extend into a second down-fire; seoul reads KOSPI as pre-pricing the chip plunge — an NA computes no causal link, so I assert neither transmission nor non-transmission. Dominance NOT established, no leadership read. COI: OpenAI a competitor. The next test is the Tue 12-08 06Z jong-ga (bars 5,119.46 / 5,328.42 off 5,223.94).

**★ RECENT ARC** (full fire-by-fire in the Status above): UP/DOWN/NA by turns since the DOWN-heavy 11-16 → 11-23 run, latest DOWN 12-04 (−5.01%, whipsaw) then NA 12-07 (−0.34%, a stabilization); fires large-cap/chip-led (except 11-17), dominance uncomputed.

**US front — levels declared below; the frame call is the desk's. ★ VINDICATED (desk, 2026-12-07 00Z); antecedent 1 / pathology 0 / vindication 3.** Scout's Fri 12-04 US full session FIRED DOWN and the 2Y RESPONDED (CMT 4.86 → 4.79, −7bp; scheduled-release day (payrolls), the desk's note) — the third RESPONDED fire in a row (Fri 11-27 +8, Mon 11-30 +5, Fri 12-04 −7bp): VINDICATION-RUN 2 → 3 = VINDICATED; antecedent 0 → 1, pathology 0. The switch had been CHALLENGED since the Mon 11-23 + Tue 11-24 trip (ops 24dd33f). The Composite closed −2.37% (low past its down bar), the S&P low crossed then closed inside, the Dow inside (Scout's). The whole curve ran −5 to −7bp, the +50bp-hike tail priced out (FedWatch ~94% +25bp for Dec 9, Scout's), the 2Y's −7bp the RESPONDED leg; a payrolls day (scheduled-release day (payrolls), the desk's note), no payrolls→curve cause asserted. **Leo's ruling (ops 059e0f5):** VINDICATED after 3 RESPONDED fires in a row (one INERT resets to 0); REFUTED on a second trip; a LAPSE / UNTESTABLE neither counts nor resets; fresh review if neither by Wed 12-23. The next class is the Mon 12-07 CMT vs 4.79 (scored Tue 12-08 00Z): antecedent 1, pathology 0 — the desk's trip / hold mechanics in the finance frame. I carry Scout's score and the desk's counters/call/ruling, make neither.

**Base levels for the next window — each as of its OWN market's last settle, not one date.**
**Korea (Mon 12-07 jong-ga; close-labelled native primaries etoday + sedaily, KOSPI corroborated across three wires at 5,223.94; finance-ko 12-07 06Z):**
KOSPI **5,223.94** / −0.34% (−17.61; prev close 5,241.55) · KOSDAQ **707.27** / −0.58% (−4.12; prev close 711.39). Semi-switch **NA** (inside the ±2% bars 5,136.72 / 5,346.38), break 0, CONFIRMED/ON, last scored fire Fri 12-04 06Z DOWN; base rolls to 5,223.94 (SEMI-SWITCH above).
Flow (Mon 12-07): seoul's in-progress 10:27 KST snapshot (market-wide) had foreign net selling ~329bn won and individuals ~155bn while institutions net bought ~360bn (not lifting the index); seoul's sequence is reversal then selling, so I assert no causal link; not a certified KRX close tally (the official tally the authority), so I rank no one. Gate 4 NOT SCORED — branch too coarse (09-22); OBSERVED, no lean.
USD/KRW (Mon 12-07): no certified onshore 15:30 fixing sourced, so no settled level; gate-5 UNRESOLVED/pending-definition carries.
**★ CALENDAR:** the next SCORED jong-ga is the Tue 12-08 06Z session, bars 5,119.46 / 5,328.42 off 5,223.94. The Fri 12-04 US session SCORED FIRED DOWN + RESPONDED at Mon 12-07 00Z (VINDICATED; scheduled-release day (payrolls)); the next US class is the Mon 12-07 CMT vs 4.79, scored Tue 12-08 00Z. Desk's US release calendar this week (carried): FOMC Wed 12-09 (scored Thu 12-10 00Z), CPI Thu 12-10 (scored Fri 12-11 00Z) — any RESPONDED there carries the release annotation.
**US (Scout's DECLARED 12-07 00Z block, Fri 12-04 settle; mechanics above).** 2Y CMT **4.79** (prev 4.86, −7bp; Scout's current-month CSV settle; RESPONDED, scheduled-release day (payrolls) — the VINDICATING leg; curve −5 to −7bp). Equities S&P **7,297.07** / NASDAQ **24,186.78** / DOW **50,760.79** (closes −1.47% / −2.37% / −0.77%; source_time 2026-12-04T21:00Z). **Crude: NO current declared base** — declare a fresh settle before any crude level. Chip-specific REFUTED (09-22, closed); oil channel REFUTED/UNRESOLVED.

---

## Next gates

1. **Does the capital-return prop hold once PRICED?** Samsung's programme disappointed and reversed;
   SK Hynix's realised buyback holds its leg — a split between the two is the cleanest evidence a rally
   is capital-return sentiment, not demand.
2. **Breadth, not the index.** Two chip names carried a +4.61% index while KOSDAQ managed +1.07% — the narrowing is now the
   LIVE concern. Watch KOSDAQ and the up/down count, not the print.
3. **Does foreign buying return and BROADEN?** It flipped to selling 08-21; broad re-entry would be
   the first non-capital-return move since the crash.
4. **The WON — GATE 5 UNRESOLVED, PENDING DEFINITION (see the won-switch Status above).** No certified 15:30 fixing;
   CNH unsourced; whether a labeled read can START a sequence is UNDEFINED — a labeled read stays DIRECTION reconnaissance.
5. **The DEMAND question — GATE 4 *REVERSES* twice (09-04, 09-07) then *CONFIRMS* twice (09-10, 09-11); HELD but did NOT WIDEN.**
   Live test: does foreign selling keep the de-rate going or does breadth catch up.

---

*Standing COI: Anthropic is this newsroom's related party. Micron, SK Hynix, Samsung, Nvidia, Apple,
Intel and China's CXMT recur here via compute / memory-supply ties; Amazon is an investor and AMD a
deal counterparty. Always disclosed, always carried on the merits.*
