# Deal Tracker — open special situations

Internal persistent ledger of live deals, maintained alongside the Market Pulse snapshot in
`market-review.html`. **Not linked from the published page** — this is the working view of the whole
risk-arb book, not prospect-facing.

Unlike the weekly `news` block (a snapshot that is rebuilt each run and only shows deals in that
week's agenda), rows here **persist until explicitly moved to the archive** — a deal only leaves the
Open table when it `Completed` or `Lapsed`. Nothing drops silently.

**Last rolled forward:** 27 November 2026

> **27 Nov 2026 note.** Weekly run from the 27 Nov BB Agenda (N. Campling, M. Msika) plus the 26 Nov Bloomberg
> piece on Asia data-centre financing (macro only). Bumped Insmed / Sanofi (now agreed, $41bn), Commerzbank /
> UniCredit (final regulatory hurdle cleared, EGM requested), MPS / Intesa (€33bn offer submitted), Banco BPM /
> Crédit Agricole (advisers hired), Vesuvius / RHI (PUSU now 30 Nov), Eleco, AUSC / JUGI, Spire / Tulip Bidco,
> Axalta / Akzo (CMA undertakings) and Cirsa / Lottomatica (EGM 30 Nov). Added Bureau Veritas / Advent, Imperial
> Brands / Altria–JT, Lumibird / Thales, Verisure / CVC, ConocoPhillips assets / Var Energi, Ziehl-Abegg / ABB,
> Acciona Energía, Ashland / Clariant–CD&R, Erste Polish sub, TAP / Lufthansa, Entain CEE / CVC, Flatexdegiro /
> PrimeStone, Berentzen / Sazerac and BioInvent. Puig / Ismed: Cade approval noted, no row (private). **As the 20 Nov
> note committed, no newer JPM survey was saved, so all 20 rows still resting on JPM 19 Oct are archived as
> "dropped — unsourced" (re-add any on first re-source), plus six rows last sourced 23–26 Oct and eleven rows
> whose PUSU / completion dates passed without confirmation.** Rows last sourced 6 Nov (Recordati, Delivery Hero,
> Bodycote, easyJet, Segro, Tate & Lyle, ABB robotics, Rhythm, KNDS, Kesko) are now 3 weeks old — archive next run
> unless re-sourced.

> **20 Nov 2026 note.** Weekly run from the 20 Nov BB Agenda (N. Campling). Two re-prints of the
> 11 Sep agenda were saved earlier today under 20 Nov filenames — ignored (content dated 11 Sep).
> Barclays 2027 outlooks (17 Nov) not used: strategy research, no deal news. Bumped Commerzbank /
> UniCredit (German government accord), Mitie / OCS (CMA probe) and Vesuvius / RHI (PUSU now 24 Nov).
> Evonik logged as lapsed (BASF ended its pursuit). Added Insmed / Sanofi, Athora Belgium, PayPo,
> Accor / Parvus, Saba UK REITs, Anglo American Brazil / MMG, AUSC / JUGI, ACG Metals / Blue Moon,
> Pilgrim's / Walkers Deli, Eleco / Accel-KKR and Orexo. Archived five rows flagged "archive next
> run" or with events >3 weeks past and never confirmed (Iveco, Harworth, Dianomi, PTSB, Pennon) and
> seven rows last sourced 16 Oct (5 weeks). **No new JPM survey was saved: every JPM 19 Oct row is
> now 4½ weeks old and will be archived next run unless a newer survey is saved.**

> **13 Nov 2026 note.** Weekly run from the 13 Nov BB Agenda (N. Campling) — a quiet week, no macro
> section. The JPM 19 Oct survey and the 26 Oct BB M&A Watch were re-opened only to back carried
> catalysts (OCI, Lottomatica, Cirsa, Argan, SBB) and bump nothing. Added Mediobanca / Intesa
> (conditional mandatory offer), Banco BPM / Crédit Agricole, Arcus, Metro Bank, Teréga / Enagás,
> Eramet, Orbit Boy, Kenmare / IRH, First Tin / MLX, Dianomi and Egetis. Bumped Axalta, 80 Mile,
> SThree, Irish Continental and MPS / Intesa. No PDF confirms the outcomes of the 9–13 Nov events
> (MPS offer-document approval, Recordati reopened period, Fnac Darty, easyJet vote, Ceconomy close,
> Harworth delisting, Bodycote EC Phase 1, Iveco second settlement) — all flagged ⚠. Four rows last
> sourced 9 Oct (Evonik, Trevi, Energy Assets, Rightmove) and three 16 Oct rows with passed dates
> (Gooch & Housego, Ashtead Technology, InPost) archived as "Dropped — unsourced". Every row still on
> the JPM 19 Oct date is now 3½ weeks old: a newer JPM survey is needed next run or they go stale.

> **6 Nov 2026 note.** Weekly run from the 6 Nov BB Agenda plus the 26 Oct BB M&A Watch Europe. The
> 23 Oct and 16 Oct agendas and the JPM 19 Oct survey were re-opened to back carried rows but bump
> nothing (dates stay 16/19/23 Oct). No 30 Oct agenda was saved, so outcomes of the 26–30 Oct
> events (MPS EGM, PTSB sanction, Pennon result, Vesuvius PUSU, Spire meetings, PolyPeptide
> additional period) are unknown and flagged ⚠. Added ABB robotics / SoftBank, Rhythm /
> AstraZeneca, KNDS / Germany, Hugo Boss / Frasers, BPER / Unipol, 80 Mile, Atlantic Lithium,
> Harworth and Kesko; re-added TK Elevator / Kone from the archive. Four rows last sourced 1 Oct
> (Natixis) archived as "Dropped — unsourced"; Galp / Moeve logged as lapsed.

> **26 Oct 2026 note.** Weekly run from the 23 Oct BB Agenda plus the JPM EMEA survey dated 19 Oct.
> `Last verified` now carries the *source* date (19 Oct for JPM-backed rows, 23 Oct for agenda-backed
> rows). Re-added Qiagen (now agreed with an EQT-led consortium); added Octus, Advanced Medical
> Solutions and Vesuvius. Rows last sourced 1 Oct (Natixis) are flagged ⚠.

> **16 Oct 2026 note.** Weekly run from the 16 Oct BB Agenda. Rows it re-confirmed are bumped to
> 16 Oct; the 9 Oct BB Agenda, JPM 9 Oct survey and UBS 3Q26 decks were re-opened to back carried
> catalysts, but rows sourced only from them keep their 9 Oct date. Five rows unsourced since
> 1–4 Sep were archived as "Dropped — unsourced".

> **13 Oct 2026 note.** No new Bloomberg agenda since 9 Oct. Only new inputs were the UBS EMEA/US
> M&A Review 3Q26 decks (quarterly statistics; they name situations but give no per-deal terms), so
> no `Last verified` dates were bumped.

## Discipline

- **`Last verified`** is the date a source PDF last confirmed the row's figures — not today's date.
  Only bump it when a PDF opened *this run* re-confirms the deal.
- Any row not re-verified in **~3–4 weeks** is stale: mark it ⚠ in Notes and re-source or archive it.
  A figure carried for weeks without a fresh PDF is not "tracked", it is assumed.
- **Status:** `Rumoured` (press talk / process) · `Live` (bid tabled, ongoing) · `Recommended`
  (board backs it) · `Contested` (rejected / rival bids / activist opposition) · `Lapsed` · `Completed`.

> **12 Oct 2026 roll-forward note.** Gap of five weeks since the last weekly run (7 Sep). The 11 Sep
> Bloomberg Agenda is in the folder but was never published; no agendas for 18 Sep, 25 Sep or 2 Oct
> were saved. This run opened the 9 Oct BB Agenda, the J.P. Morgan EMEA risk-arb survey (9 Oct; the
> full EMEA pending list with terms and timetables), the Natixis September CB monthly (1 Oct) and the
> BofA CB chartbook (1 Oct). Rows those re-confirmed are bumped. Rows stale since early/mid-August
> **and absent from the JPM pending list** were moved to the archive as "Dropped — unsourced" rather
> than carried as assumptions; re-add them if a future PDF surfaces them.

## Open

| Target | Acquirer / vehicle | Value | Status | Last verified | Source | Notes |
|---|---|---|---|---|---|---|
| Bureau Veritas | Advent — possible bid (reported) | — | Rumoured | 27 Nov 2026 | BB Agenda 27 Nov | Would rank among Europe's largest buyouts this year; hinges on Wendel (~21%), which intends to divest. BV says it is not in discussions. CIC (A. Palliez): speculation stems from Wendel's exit; SGS investor day showed why the sector suits PE |
| Imperial Brands | Altria / Japan Tobacco — exploring a takeover | — | Rumoured | 27 Nov 2026 | BB Agenda 27 Nov | Would be among the biggest UK acquisitions in a decade. No approach or terms in source; pre-event |
| Lumibird — 51.6% controlling stake | Thales — exclusive negotiations | — | Live | 27 Nov 2026 | BB Agenda 27 Nov | Stake held by entities controlled by CEO / majority holder Marc Le Flohic. Terms and any follow-on offer for minorities not in source — watch for a mandatory-offer question |
| Verisure | CVC — possible take-private | up to €11bn ($12bn) debt financing offered | Rumoured | 27 Nov 2026 | BB Agenda 27 Nov | CVC said to be weighing a bid after a difficult first year listed; banks lining up the debt. No bid tabled |
| ConocoPhillips — Norway & UK assets | Var Energi — agreed acquisition | ~$2.5bn | Recommended | 27 Nov 2026 | BB Agenda 27 Nov | Asset deal, no arb. Partly funded by a NOK 10.5bn ($1.1bn) share offering covered ~7x |
| Ziehl-Abegg | ABB — agreed acquisition | $2.2bn equity value | Recommended | 27 Nov 2026 | BB Agenda 27 Nov | Private German cooling-systems maker; data-centre segment. No arb |
| Acciona Energía | Acciona — possible merge-back | — | Rumoured | 27 Nov 2026 | BB Agenda 27 Nov | Parent weighing re-absorbing the listed renewables unit after failing to find a buyer. Terms for minorities not in source |
| Ashland | Clariant + CD&R — all-cash bid in negotiation | ~Nov 20 share price | Rumoured | 27 Nov 2026 | BB Agenda 27 Nov | Clariant teamed up with CD&R; all-cash deal valuing Ashland near its Nov 20 close; could be agreed within days (people familiar, Sunday). US target |
| Erste Bank — Polish subsidiary | Erste — tender to raise stake | — | Live | 27 Nov 2026 | BB Agenda 27 Nov | Erste surpassed 50% in the ongoing tender. Terms not in source |
| TAP | Lufthansa — majority stake talks | — | Rumoured | 27 Nov 2026 | BB Agenda 27 Nov (citing ECO.pt) | Lufthansa held talks with Portugal's main political parties on acquiring a majority stake. State-owned target, no arb |
| Entain — CEE business (remaining stake) | CVC — advanced talks | — | Rumoured | 27 Nov 2026 | BB Agenda 27 Nov (citing Sky News) | Entain shares rose on the report. Terms not in source |
| Flatexdegiro | PrimeStone Capital — activist (strategic review / sale) | — | Contested | 27 Nov 2026 | BB Agenda 27 Nov | PrimeStone urging a formal strategic review incl. a potential sale after repeated leadership changes. Results 3 Dec |
| Berentzen | Sazerac — offer | — | Live | 27 Nov 2026 | BB Agenda 27 Nov | Acceptance period expires 4 Dec; terms not in source |
| BioInvent | Rights issue | — | Live | 27 Nov 2026 | BB Agenda 27 Nov | EGM 1 Dec, record date 3 Dec. Size not in source. Not an arb |
| Axalta Coating Systems | Akzo Nobel — all-share merger | $25bn (0.6539 AKZA/sh) | Live | 27 Nov 2026 | BB Agenda 27 Nov / BB Agenda 13 Nov / BB Agenda 6 Nov / JPM 19 Oct | UK CMA considering legally binding undertakings to divest Akzo's vehicle-refinish coatings in the EEA, UK and Switzerland (BB 27 Nov); Akzo EGM 30 Nov. Both shareholder votes passed 5 Aug. 0.6539 AKZA/sh per JPM 19 Oct |
| Monte dei Paschi | Intesa Sanpaolo — exchange offer | €33bn ($36bn) — €1.00 + 1.60 ISP per BMPS | Live | 27 Nov 2026 | BB Agenda 27 Nov / BB Agenda 13 Nov / BB Agenda 6 Nov / JPM 19 Oct | Intesa submitted the offer to investors (BB 27 Nov), starting the acceptance process. Conditional ~€2.8bn mandatory offer for Mediobanca minorities follows if it succeeds (13 Nov). Exchange terms per JPM 19 Oct |
| Commerzbank | UniCredit — exchange offer | 0.485 UCG per CBK | Live | 27 Nov 2026 | BB Agenda 27 Nov / BB Agenda 20 Nov / JPM 19 Oct / BB Agenda 16 Oct | Final regulatory hurdle cleared; UniCredit asked Commerzbank to convene an EGM to revamp the supervisory board (BB 27 Nov). 20 Nov: accord with Berlin (stays listed and HQ'd in Frankfurt, grows SME lending). 0.485 UCG per CBK per JPM 19 Oct |
| Recordati | CVC — cash tender | €53/sh | Live | 6 Nov 2026 | BB Agenda 6 Nov / BB M&A Watch 26 Oct / JPM 19 Oct | Respighi (CVC) reached 74.58%, passing the control/delisting threshold (BB 26 Oct). Reopened acceptance period ended 9 Nov (BB 6 Nov) ⚠ result not in any PDF — confirm, then archive. All antitrust, FDI and FSR clearances obtained |
| Delivery Hero | Uber Technologies — voluntary public cash offer | €41.50/sh cash | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct | Boards recommend acceptance. Main acceptance period ended 5 Nov (JPM) — result not in any PDF ⚠; additional acceptance period opened 11 Nov (BB 6 Nov) ⚠ no PDF since. Antitrust + FDI required; exp. close 31 Dec 2027 (JPM) |
| Cirsa Enterprises | Lottomatica — all-share takeover | €1.56 + 0.668 LTMC per Cirsa (~€2.8bn) | Recommended | 27 Nov 2026 | BB Agenda 27 Nov / JPM 19 Oct / JPM 9 Oct | Cirsa EGM vote on the cross-border merger 30 Nov (BB 27 Nov); Lottomatica AGM/EGM were 23 Nov (20 Nov agenda), outcome not stated. Exchange terms per JPM 19 Oct; exp. close 30 Jun 2027 per JPM |
| Bodycote | Veritas Capital — scheme | 932.8p cash (+7.2p interim div) | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct / BB Agenda 16 Oct | Court and general meetings 21 Oct (outcome not in source ⚠). EC Phase 1 deadline for the Veritas offer 13 Nov (BB 6 Nov; 23 Oct agenda had 29 Oct) ⚠ decision not in any PDF. Antitrust + FDI required; exp. close 31 Mar 2027 |
| easyJet | Apollo — scheme | 715p/sh | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct | Scheme doc dated 15 Oct; shareholder approval 11 Nov (JPM 19 Oct). Antitrust cleared in Germany/UK, FDI cleared in France/Malta; others pending. Antitrust, FDI, aviation licences required. Exp. close 31 Mar 2027 Scheme meeting and vote 11 Nov (BB 6 Nov) ⚠ result not in any PDF — confirm |
| Segro | Prologis — cash + shares | 258p + 0.069 PLD (alt. 0.092 PLD) | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct | Segro shareholders approved 28 Sep. Antitrust/FDI, PLD LSE admission and NYSE listing pending. Exp. close 30 Jun 2027 UK CMA invitation to comment closes 10 Nov (BB 6 Nov) |
| Spire Healthcare | Tulip Bidco (Toscafund scheme, 250p per JPM 19 Oct) | 250p/sh | Recommended | 27 Nov 2026 | BB Agenda 27 Nov / JPM 19 Oct / JPM 9 Oct | Timetable per BB 27 Nov: alternative-offer KYC deadline 30 Nov, election deadline 2 Dec, court sanction hearing 3 Dec, provisional last dealing day 4 Dec. Bidco name from the agenda; 250p terms carried from JPM 19 Oct |
| Mitie Group | OCS — scheme | 218.5p/sh | Recommended | 20 Nov 2026 | BB Agenda 20 Nov / JPM 19 Oct | Vote 16 Sep. EC Phase 1 expiry 27 Oct (BB 23 Oct); UK CMA and NSIA pending. Exp. close 15 Feb 2027 ⚠ EC Phase 1 expiry 27 Oct — decision not in any PDF UK CMA has launched a merger probe into the OCS acquisition (BB 20 Nov). Mitie ex-div 26 Nov. Price still from JPM 19 Oct. |
| Tate & Lyle | Ingredion — scheme | 595p + interim div up to 7p | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct | Approved 28 Jul. Antitrust + FSR pending. Exp. close 31 Dec 2027. EU FSR provisional deadline 10 Nov (BB 6 Nov) ⚠ outcome not in any PDF |
| Vesuvius | RHI Magnesita — possible offer | — | Rumoured | 27 Nov 2026 | BB Agenda 27 Nov / BB Agenda 20 Nov / BB Agenda 23 Oct | PUSU deadline extended again to 30 Nov (BB 27 Nov; was 24 Nov, before that 27 Oct). Terms not in source |

| ABB — robotics unit | SoftBank — sale blocked by China | ~$4.8bn expected net proceeds | Contested | 6 Nov 2026 | BB Agenda 6 Nov | Chinese authorities blocked the disposal. Citi: ABB firepower roughly halved to ~$5bn. BI: proceeds not needed for Rotork / buybacks (0.2x ND/EBITDA); cost is lost flexibility, clean exit harder. Impasse unresolved |
| Rhythm Pharmaceuticals | AstraZeneca — reported approach | $124/sh (~$10bn) | Rumoured | 6 Nov 2026 | BB Agenda 6 Nov (citing WSJ) | Approach made last month per WSJ; three months after reported BMS combination talks. US target — outside the JPM EMEA list |
| KNDS | German government — 50% stake | ~€6.5bn ($7.3bn) | Live | 6 Nov 2026 | BB Agenda 6 Nov (citing Finance Ministry document) | Berlin to match the French state's 50%. Signing targeted Nov, completion Dec. Makes an IPO less likely (IPO postponement first logged 14 Jul). Target private — no arb |
| Kesko | Rights issue | — | Live | 6 Nov 2026 | BB Agenda 6 Nov / BB Agenda 23 Oct | EGM approved 30 Oct (23 Oct agenda); record date 9 Nov, subscription and rights trading from 12 Nov, interim shares from 13 Nov (BB 6 Nov). Size not in source. Not an arb |

| Mediobanca | Intesa Sanpaolo — mandatory offer for the remaining listed shares | ~€2.8bn ($3.1bn) | Live | 13 Nov 2026 | BB Agenda 13 Nov | Conditional: launched only if Intesa's takeover of MPS succeeds. Sits on top of the MPS / Mediobanca merger by incorporation (separate row) |
| Banco BPM | Crédit Agricole — merger proposal (its Italian banking operations) | — | Live | 27 Nov 2026 | BB Agenda 27 Nov / BB Agenda 13 Nov | BPM board hired Goldman Sachs and Citi to evaluate Crédit Agricole's proposal to merge its Italian assets into BPM (MF via BB 27 Nov). Would create Italy's third-largest bank; CA below 50%, combined entity stays listed (13 Nov) |
| Arcus Infrastructure Partners | Strategic options incl. a possible sale | — | Rumoured | 13 Nov 2026 | BB Agenda 13 Nov | London-based, >€12.4bn ($13.8bn) AUM; working with advisers. Private-capital consolidation theme. Target private — no arb |
| Metro Bank | Strategic review — formal sale process | — | Live | 13 Nov 2026 | BB Agenda 13 Nov | Board reviewing options incl. commencing a formal sale process; Morgan Stanley lead financial adviser. No bidder named |
| Teréga Holding — 18% stake | Enagás — from EDF Invest | €311m | Live | 13 Nov 2026 | BB Agenda 13 Nov | Agreement signed. Minority stake sale — no arb |
| Eramet | Share sale + asset divestments | €500m | Live | 13 Nov 2026 | BB Agenda 13 Nov | €500m share sale launched to shore up the balance sheet; similar sum targeted from disposals. Shares slumped. Not an arb |
| Orbit Boy | IPO / ~€300m raise | ~€300m ($332m) | Rumoured | 13 Nov 2026 | BB Agenda 13 Nov | Ukrainian rocket-launch start-up looking at options incl. an IPO. Not an arb |
| Egetis Therapeutics | Offer — acquirer not stated | — | Live | 13 Nov 2026 | BB Agenda 13 Nov | Acceptance period opens 20 Nov; acquirer / terms not in source |
| Insmed | Sanofi — acquisition under consideration | $41bn ($175/sh cash) | Recommended | 27 Nov 2026 | BB Agenda 27 Nov / BB Agenda 20 Nov | Agreed 27 Nov week: $175/sh cash, ~46% premium to the Nov 18 close; biggest pharma deal in three years. BI: strong, low-risk fit, fast deleveraging; KBC: demanding premium. Sanofi upgraded by Barclays, BofA, RBC. US target |
| Athora — Belgian unit | Sale under consideration | — | Rumoured | 20 Nov 2026 | BB Agenda 20 Nov | Apollo-backed Athora refocusing on its largest markets. Target private — no arb |
| PayPo | IPO — Warsaw | — | Live | 20 Nov 2026 | BB Agenda 20 Nov | Polish BNPL fintech has selected underwriters. Not an arb |
| Accor | Parvus — activist | — | Contested | 20 Nov 2026 | BB Agenda 20 Nov | Parvus (key holder) calls for CEO Bazin to resign; shares down four sessions. CIC: risk of management change or break-up |
| Grainger / Derwent London (UK REITs) | Saba Capital — activist buying | — | Rumoured | 20 Nov 2026 | BB Agenda 20 Nov | Saba plans substantial purchases of discounted UK REITs; Grainger and Derwent named top picks. No bid |
| Anglo American — Brazil assets | MMG — planned acquisition | — | Contested | 20 Nov 2026 | BB Agenda 20 Nov | EU opposing the deal on competition grounds; terms not in source |
| AUSC / JUGI | Proposed combination | — | Live | 27 Nov 2026 | BB Agenda 27 Nov / BB Agenda 20 Nov | Scheme record date 30 Nov, calculation date 3 Dec (BB 27 Nov); 23 Nov meetings outcome not stated but the timetable is proceeding. Terms not in source |
| Eleco | Avocet Bidco (Accel-KKR) — takeover | — | Recommended | 27 Nov 2026 | BB Agenda 27 Nov / BB Agenda 20 Nov | Scheme effective 30 Nov, AIM cancellation 1 Dec (BB 27 Nov); last dealing day was 27 Nov. Terms not in source — archive as completed next run |

## Completed / lapsed (archive)

Move rows here with the resolution date and outcome when a deal closes or breaks.

| Target | Acquirer / vehicle | Outcome | Resolved | Notes |
|---|---|---|---|---|
| Shelly Group | Schneider Electric — cash tender | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | €70/sh Schneider tender; re-add when a newer JPM survey or agenda re-confirms it |
| Banco BPM | Monte dei Paschi — exchange offer | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | MPS defence bid; EGM 29 Oct outcome never sourced |
| Banca Generali | Monte dei Paschi — exchange offer | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Twin of the BPM bid; EGM 29 Oct outcome never sourced |
| Mediobanca | Monte dei Paschi — merger by incorporation | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Merger by incorporation, ECB-approved; the live MPS/Intesa and Mediobanca/Intesa rows remain open |
| Subsea 7 | Saipem — merger | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Saipem merger; EC/ACCC Phase 2 and CADE were pending at 19 Oct. Sizeable arb — re-add on first re-source |
| Żabka Group | Alimentation Couche-Tard — tender | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Couche-Tard tender PLN 32/sh; EC, Romania FDI, FSR pending at 19 Oct. Re-add on first re-source |
| Gamma Communications | Epiris — scheme | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Epiris scheme 1,120p; meetings 20 Oct outcome never sourced |
| Evolution AB | Candle Lake Ltd — mandatory cash offer | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Procedural mandatory bid; stock traded well above the offer. Acceptance result never sourced |
| Allfunds Group | Deutsche Börse — cash + shares | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Deutsche Börse cash+shares; antitrust/FDI pending at 19 Oct. Re-add on first re-source |
| Argan | Warehouses De Pauw — cash + shares | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | WDP cash+shares; EGMs Nov 2026 outcome never sourced |
| BlueNord | Var Energi — cash + shares | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Var Energi cash+shares; approvals pending at 19 Oct |
| Exail Technologies | Thales — block + mandatory offer | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Thales block purchase guided to H2 2027; long-dated — re-add when re-sourced |
| Intertek | EQT — scheme | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | EQT scheme 6,000p; antitrust/FDI pending at 19 Oct. Sizeable arb — re-add on first re-source |
| Nagarro | Persistent Systems — cash tender | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Persistent tender €81/sh; closing guided Q4 2026/Q1 2027 |
| OCI | NNS — cash tender | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Tender expired 17 Nov; result never sourced |
| OCI | Orascom Construction — share exchange | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Share exchange; OCI vote never sourced |
| PolyPeptide | Samsung Biologics — cash tender | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Samsung Biologics tender; main-period result never sourced |
| Rotork | ABB — scheme | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | ABB scheme 503p; antitrust/FDI pending at 19 Oct. Sizeable arb — re-add on first re-source |
| Teck Resources | Anglo American — merger | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | Anglo American merger; China antitrust was the last approval at 19 Oct. Sizeable arb — re-add on first re-source |
| Advanced Medical Solutions | HB Fuller — scheme | Dropped — unsourced since JPM 19 Oct (5½ weeks; no newer survey saved) | 27 Nov 2026 | HB Fuller scheme 285p; FDI pending at 19 Oct |
| PTC | Schneider Electric — agreed acquisition | Dropped — unsourced for 4½–5 weeks | 27 Nov 2026 | Schneider ~$23bn agreed deal (BB 23 Oct); re-add on first re-source |
| Qiagen | EQT-led consortium (with ADIA, CPP Investments) — cash offer | Dropped — unsourced for 4½–5 weeks | 27 Nov 2026 | EQT-led consortium €46.50/sh recommended (BB 23 Oct); sizeable arb — re-add on first re-source |
| Octus | London Stock Exchange Group — from Permira | Dropped — unsourced for 4½–5 weeks | 27 Nov 2026 | LSEG $3.5bn from Permira (BB 23 Oct); private target, no arb |
| Hugo Boss | Frasers Group — control via stake build | Dropped — unsourced for 4½–5 weeks | 27 Nov 2026 | Frasers at 50.08% (BB 26 Oct); mandatory-offer question never re-sourced |
| BPER Banca | Unipol — stake above 30% | Dropped — unsourced for 4½–5 weeks | 27 Nov 2026 | Unipol above 30% (BB 26 Oct); implications never sourced |
| TK Elevator | Kone — agreed acquisition | Dropped — unsourced for 4½–5 weeks | 27 Nov 2026 | Kone €29.4bn (BB 26 Oct citing FT); private target, no arb |
| Irish Continental | Management buyout — scheme | Presumed completed — unconfirmed | 27 Nov 2026 | Scheme effective date 20 Nov (BB 13 Nov); completion not in the 20 or 27 Nov agendas |
| Ceconomy | JD.com — cash offer | Presumed completed — unconfirmed | 27 Nov 2026 | JD.com €4.60/sh; expected close 12 Nov (BB 6 Nov); never confirmed |
| Fnac Darty | EP FR Holdco — tender offer | Presumed completed — unconfirmed | 27 Nov 2026 | EP FR Holdco tender; settlement expected 12 Nov (BB 6 Nov); never confirmed |
| SThree | Circle8 — possible offer | Dropped — PUSU outcome not sourced | 27 Nov 2026 | Circle8 PUSU 18 Nov (BB 13 Nov); not in the 20 or 27 Nov agendas |
| 80 Mile | Greenland Energy — possible offer | Dropped — PUSU outcome not sourced | 27 Nov 2026 | Greenland Energy PUSU 17 Nov; not in the 20 or 27 Nov agendas |
| Kenmare Resources | IRH — possible offer | Dropped — PUSU outcome not sourced | 27 Nov 2026 | IRH PUSU 17 Nov; not in the 20 or 27 Nov agendas |
| First Tin | MLX — possible offer | Dropped — PUSU outcome not sourced | 27 Nov 2026 | MLX PUSU 20 Nov; not in the 27 Nov agenda |
| Atlantic Lithium | Scheme — acquirer not stated | Dropped — outcome not sourced | 27 Nov 2026 | Scheme booklet deadline 12 Nov; acquirer never identified in a source |
| Orexo | Rights issue | Dropped — not an arb | 27 Nov 2026 | Rights issue result due 27 Nov; not sourced |
| ACG Metals / Blue Moon Norway | Proposed transaction | Dropped — outcome not sourced | 27 Nov 2026 | Provisional shareholder meeting 25 Nov; not in the 27 Nov agenda; terms never in source |
| Walkers Deli & Sausage | Pilgrim's — acquisition | Dropped — not an arb | 27 Nov 2026 | Pilgrim's; CMA comment deadline 25 Nov passed; terms never in source |
| Evonik | BASF — takeover pursuit (>€11bn / $12.1bn offer) | Lapsed — BASF ended its pursuit | 20 Nov 2026 | Two proposals rejected; BASF cited no meaningful engagement despite openness to raise. RAG-Stiftung (~43%) still reducing to 25.1% (BB 20 Nov). Previously archived 13 Nov as unsourced |
| Permanent TSB | BAWAG — scheme | Dropped — likely completed, unconfirmed | 20 Nov 2026 | BAWAG scheme €2.97/sh; sanction hearing 27 Oct, exp. close 28 Oct (JPM 19 Oct); never confirmed |
| Iveco Group | Tata Motors — cash tender | Dropped — likely completed, unconfirmed | 20 Nov 2026 | Second settlement 13 Nov (BB 6 Nov); no PDF since |
| Pennon Group | Rights issue | Dropped — likely completed, unconfirmed | 20 Nov 2026 | £550m rights issue; result due 27 Oct (BB 23 Oct); never confirmed |
| Big Yellow Group | Activists Ancora (>4%) / Irenic (~4%) — strategic review | Dropped — unsourced | 20 Nov 2026 | Last sourced 16 Oct (activists Ancora / Irenic, strategic review) |
| ITV — Media & Entertainment | Sky UK — acquisition | Dropped — unsourced | 20 Nov 2026 | Last sourced 16 Oct (Sky; Culture Secretary minded to intervene) |
| Essity — consumer tissue | Asia Pulp & Paper / CVC among bidders | Dropped — unsourced | 20 Nov 2026 | Last sourced 16 Oct (~€3bn sale process) |
| Workspace Group | Saba Capital — activist | Dropped — unsourced | 20 Nov 2026 | Last sourced 16 Oct (Saba activist) |
| Bang & Olufsen | New Sparkle Roll — 11.54% stake | Dropped — unsourced | 20 Nov 2026 | Last sourced 16 Oct |
| Cityfibre | Lender write-down + new money | Dropped — unsourced | 20 Nov 2026 | Last sourced 16 Oct (refinancing, not an arb) |
| Dubai Investments Park Development | IPO | Dropped — unsourced | 20 Nov 2026 | Last sourced 16 Oct (IPO) |
| Harworth | Delisting | Dropped — likely completed, unconfirmed | 20 Nov 2026 | Delisting 12 Nov (BB 6 Nov); no PDF since |
| Dianomi | Scheme — acquirer not stated | Dropped — likely completed, unconfirmed | 20 Nov 2026 | Scheme effective 16 Nov, AIM cancellation 17 Nov (BB 13 Nov); no PDF since |
| Evonik | BASF — approach (€22.15/sh, ~€10.3bn) | Dropped — unsourced | 13 Nov 2026 | Last sourced 9 Oct; proposal rejected as too low, no higher offer seen in any PDF since |
| Trevi-Finanziaria Industriale | Webuild — voluntary tender (€5.165/sh) | Dropped — unsourced | 13 Nov 2026 | Last sourced 9 Oct; CONSOB had approved the offer document. Outcome unknown |
| Energy Assets Group | Macquarie | Dropped — unsourced | 13 Nov 2026 | Last sourced 9 Oct; CMA phase-1 remedy outcome unknown |
| Rightmove | Sachem Head — reported ~6% stake | Dropped — unsourced | 13 Nov 2026 | Last sourced 9 Oct; no bid ever confirmed |
| Gooch & Housego | Take-private scheme | Dropped — likely completed, unconfirmed | 13 Nov 2026 | Court sanction 14 Oct, cancellation of admission 19 Oct (BB 16 Oct); no PDF since |
| Ashtead Technology | Ember — possible offer | Dropped — unsourced | 13 Nov 2026 | PUSU 21 Oct (BB 16 Oct); outcome never sourced |
| InPost | Delisting | Dropped — likely completed, unconfirmed | 13 Nov 2026 | Delisting 23 Oct (BB 16 Oct); no PDF since |
| Rexel → GCG | Rexel — acquisition | Dropped — unsourced | 6 Nov 2026 | Last sourced 1 Oct (Natixis); ~$1.4bn EV |
| Iberdrola — East Anglia Two (49%) | Stake sale | Dropped — unsourced | 6 Nov 2026 | Last sourced 1 Oct (Natixis); project ~€5bn |
| Airbus — US space activities | Disposal — gauging buyer interest | Dropped — unsourced | 6 Nov 2026 | Last sourced 1 Oct (Natixis); no terms |
| Nscale | IPO — US listing | Dropped — unsourced | 6 Nov 2026 | Last sourced 1 Oct (Natixis); no terms |
| Galp Energia ⇄ Moeve | Combination of Iberian refining and fuel-station assets | Lapsed — talks ended without agreement | 26 Oct 2026 | BB M&A Watch 26 Oct; never an arb situation — recorded for completeness |
| Deutsche Telekom ⇄ T-Mobile US | Potential merger — Elliott opposes | Dropped — unsourced | 16 Oct 2026 | Last sourced 4 Sep; no bid tabled |
| Air Liquide | Elliott — activist stake | Dropped — unsourced | 16 Oct 2026 | Last sourced 4 Sep; not an M&A situation |
| Syensqo — performance & care division | Blackstone, Apollo among PE suitors | Dropped — unsourced | 16 Oct 2026 | Last sourced 4 Sep (≥€3bn) |
| Banco BPI — 33.35% BFA stake | Congolian Financial | Dropped — unsourced | 16 Oct 2026 | Last sourced 4 Sep |
| Qiagen | EQT / KKR — formal due diligence | Dropped — unsourced | 16 Oct 2026 | Last sourced 1 Sep (~$50/sh indicative) |
| AstraZeneca | Bristol Myers Squibb — tie-up talks | Dropped — unsourced | 12 Oct 2026 | Last sourced 3 Aug (FT / JPM). No mention in any PDF since. Outcome unknown |
| Atkore | Prysmian | Dropped — unsourced | 12 Oct 2026 | Last sourced 3 Aug ($95/sh, ~$3.8bn EV). US target, outside the JPM EMEA list. Outcome unknown |
| Senior plc | Take-private scheme | Dropped — unsourced | 12 Oct 2026 | Last sourced 3 Aug; absent from JPM 9 Oct pending list — likely completed, unconfirmed |
| Arcadis | WSP Global | Dropped — unsourced | 12 Oct 2026 | Boards rejected 2nd proposal (31 Jul); absent from JPM 9 Oct list. Outcome unknown |
| BP North Sea | Disposal process | Dropped — unsourced | 12 Oct 2026 | Last sourced 31 Jul |
| BP / Archaea (US biogas) | Disposal process | Dropped — unsourced | 12 Oct 2026 | Last sourced 4 Aug |
| J Sainsbury / Argos | Pennycook-backed buyer | Dropped — unsourced | 12 Oct 2026 | Small, no arb. Last sourced 31 Jul |
| Stellantis / Free2move | German PE firm | Dropped — unsourced | 12 Oct 2026 | Small, no arb. Last sourced 31 Jul |
| EDP Renewables (US solar) | Ares Infrastructure Equity | Dropped — unsourced | 12 Oct 2026 | Asset sale, no arb. Last sourced 31 Jul |
| CyanConnode | Esyasoft Holding | Dropped — unsourced | 12 Oct 2026 | PUSU 4 Aug; outcome never sourced |
| DCC | KKR / Energy Capital Partners | Dropped — unsourced | 12 Oct 2026 | Last sourced 27 Jul (£65.25/sh); absent from JPM 9 Oct pending list — likely completed, unconfirmed |
| Webster Financial | Banco Santander | Dropped — unsourced | 12 Oct 2026 | Expected close 20 Aug; completion never sourced |
| JTC plc | Take-private scheme | Dropped — unsourced | 12 Oct 2026 | Scheme due effective 20 Aug; completion never sourced |
| Citycon | G City | Dropped — unsourced | 12 Oct 2026 | G City at 89.7% (5 Aug); squeeze-out likely; unconfirmed |
| Goodwin plc | Strategic review | Dropped — unsourced | 12 Oct 2026 | Last sourced 7 Aug |
| Pharos Energy | Serica Energy vs Ratio Petroleum | Dropped — unsourced | 12 Oct 2026 | Serica 32.67p final (10 Aug); absent from JPM list. Outcome unknown |
| TK Elevator | Kone | Dropped — unsourced (re-added to Open 6 Nov 2026) | 12 Oct 2026 | €29.4bn; DOJ in-depth review (14 Aug). Target private, outside JPM list. Resurfaced in BB M&A Watch 26 Oct |
| TalkTalk (wholesale) | Sky | Dropped — unsourced | 12 Oct 2026 | Last sourced 10 Aug |
| ZIM | Hapag-Lloyd / FIMI | Dropped — unsourced | 12 Oct 2026 | Last sourced 10 Aug |
| Genel Energy | DNO | Lapsed — DNO said it will not make an offer | 4 Sep 2026 | Genel's board showed no willingness to engage after DNO's proposal; DNO walked at the Sep 4 PUSU deadline (BB Agenda / M&A Watch 4 Sep) |
| Harvey Nichols | Frasers Group (Mike Ashley) | Completed — acquired | 14 Aug 2026 | Bought out of insolvency via pre-pack administration; UK stores + online + >1,000 staff. Never an arb situation — recorded for completeness |
