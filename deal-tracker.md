# Deal Tracker — open special situations

Internal persistent ledger of live deals, maintained alongside the Market Pulse snapshot in
`market-review.html`. **Not linked from the published page** — this is the working view of the whole
risk-arb book, not prospect-facing.

Unlike the weekly `news` block (a snapshot that is rebuilt each run and only shows deals in that
week's agenda), rows here **persist until explicitly moved to the archive** — a deal only leaves the
Open table when it `Completed` or `Lapsed`. Nothing drops silently.

**Last rolled forward:** 20 November 2026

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
| PTC | Schneider Electric — agreed acquisition | ~$23bn | Live | 23 Oct 2026 | BB Agenda 23 Oct / BB Agenda 16 Oct / 9 Oct | Schneider's largest deal ever; engineering software for auto/aero/medtech. Analysts cautious on size, mostly-debt financing, AI-disruption risk. BI: case rests on ~€800m revenue synergies, Cognite as integration layer over PTC + AVEVA. Schneider raised €6bn via overnight placing (25m sh at €240, ~5% discount) toward funding — BB 23 Oct |
| Shelly Group | Schneider Electric — cash tender | €70/sh (~€1.2bn) | Live | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct / Natixis 1 Oct | Announced 24 Sep; 27% premium to Jul 28 undisturbed; 95% min acceptance (squeeze-out). Regulatory approval required; offer doc not yet out. Exp. close 31 Mar 2027 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Axalta Coating Systems | Akzo Nobel — all-share merger | $25bn (0.6539 AKZA/sh) | Live | 13 Nov 2026 | BB Agenda 13 Nov / BB Agenda 6 Nov / JPM 19 Oct | Both shareholder votes passed 5 Aug. Akzo to offer EU remedies (vehicle-refinish overlaps), filing expected week of 12 Oct. Akzo special dividend €2.5bn less 2026 ordinaries. Exp. close 31 Jan 2027 UK CMA Phase 1 deadline was 11 Nov (BB 6 Nov; outcome not in source); deadline for remedies acceptable to the CMA 18 Nov (BB 13 Nov). Combined group to be named Axanzo (BB 16 Oct) |
| Monte dei Paschi | Intesa Sanpaolo — exchange offer | €1.00 + 1.60 ISP per BMPS | Live | 13 Nov 2026 | BB Agenda 13 Nov / BB Agenda 6 Nov / JPM 19 Oct | Intesa will launch a mandatory ~€2.8bn offer for Mediobanca's remaining listed shares if this takeover succeeds (BB 13 Nov). Italian antitrust has cleared the Intesa offer (Repubblica, via BB 6 Nov); offer document approval was due 9 Nov — outcome not in any PDF ⚠. Intesa adds €0.25 cash per share if the OPAS continues; conditions tied to the MPS EGM outcome (29 Oct — result not in any PDF ⚠). Financial approvals required; exp. close 31 Mar 2027 (JPM) |
| Banco BPM | Monte dei Paschi — exchange offer | 1.567 BMPS per BAMI | Contested | 19 Oct 2026 | JPM 19 Oct / BB Agenda 16 Oct / JPM 9 Oct | MPS defence bid, announced 21 Aug. Caltagirone plans to reject; ISS and Glass Lewis recommend voting against (16 Oct). Needs two-thirds at the EGM. MPS EGM 29 Oct (BB 23 Oct). Exp. close 15 Feb 2027 ⚠ MPS EGM 29 Oct outcome not in any PDF — confirm. Crédit Agricole has now tabled a rival merger proposal that BPM's board is examining (BB 13 Nov — see separate row) |
| Banca Generali | Monte dei Paschi — exchange offer | 6.958 BMPS per BGN | Contested | 19 Oct 2026 | JPM 19 Oct / BB Agenda 16 Oct / JPM 9 Oct | Twin of the BPM bid; same EGM (29 Oct, two-thirds needed), Caltagirone, ISS and Glass Lewis opposed. Axa expects to lose its MPS distribution partnership next year. Exp. close 15 Feb 2027 ⚠ MPS EGM 29 Oct outcome not in any PDF — confirm |
| Mediobanca | Monte dei Paschi — merger by incorporation | 2.45 BMPS per MB | Live | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | ECB approved (BB 4 Sep). Ratio not adjustable; effective by end-2026. MPS EGM 29 Oct ⚠ MPS EGM 29 Oct outcome not in any PDF — confirm. Intesa plans a mandatory offer for the remaining listed shares if it wins MPS (BB 13 Nov — see separate row) |
| Commerzbank | UniCredit — exchange offer | 0.485 UCG per CBK | Live | 20 Nov 2026 | BB Agenda 20 Nov / JPM 19 Oct / BB Agenda 16 Oct | ECB approved the higher stake (above 30%, up to 100%) — BB 16 Oct. EC and EU FSR still required (JPM 19 Oct); the 16 Nov EC date carried earlier is not in any PDF re-opened this run ⚠. Klingbeil coordinating stance with Hesse and Frankfurt. Exp. close 31 Dec 2026 UniCredit agreed with the German government (BB 20 Nov): CBK stays listed and HQ'd in Frankfurt, expands SME lending, keeps adequate capital. CBK managing client attrition; Deutsche Bank winning some departing mandates. Exchange ratio and close date still from JPM 19 Oct. |
| Recordati | CVC — cash tender | €53/sh | Live | 6 Nov 2026 | BB Agenda 6 Nov / BB M&A Watch 26 Oct / JPM 19 Oct | Respighi (CVC) reached 74.58%, passing the control/delisting threshold (BB 26 Oct). Reopened acceptance period ended 9 Nov (BB 6 Nov) ⚠ result not in any PDF — confirm, then archive. All antitrust, FDI and FSR clearances obtained |
| Delivery Hero | Uber Technologies — voluntary public cash offer | €41.50/sh cash | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct | Boards recommend acceptance. Main acceptance period ended 5 Nov (JPM) — result not in any PDF ⚠; additional acceptance period opened 11 Nov (BB 6 Nov) ⚠ no PDF since. Antitrust + FDI required; exp. close 31 Dec 2027 (JPM) |
| Cirsa Enterprises | Lottomatica — all-share takeover | €1.56 + 0.668 LTMC per Cirsa (~€2.8bn) | Recommended | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Lottomatica EGM 23 Nov; Cirsa EGM Nov 2026. Regulatory approvals required. Exp. close 30 Jun 2027 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved Lottomatica AGM and EGM listed for 23 Nov in BB 20 Nov (deal not named there). |
| Bodycote | Veritas Capital — scheme | 932.8p cash (+7.2p interim div) | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct / BB Agenda 16 Oct | Court and general meetings 21 Oct (outcome not in source ⚠). EC Phase 1 deadline for the Veritas offer 13 Nov (BB 6 Nov; 23 Oct agenda had 29 Oct) ⚠ decision not in any PDF. Antitrust + FDI required; exp. close 31 Mar 2027 |
| easyJet | Apollo — scheme | 715p/sh | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct | Scheme doc dated 15 Oct; shareholder approval 11 Nov (JPM 19 Oct). Antitrust cleared in Germany/UK, FDI cleared in France/Malta; others pending. Antitrust, FDI, aviation licences required. Exp. close 31 Mar 2027 Scheme meeting and vote 11 Nov (BB 6 Nov) ⚠ result not in any PDF — confirm |
| Segro | Prologis — cash + shares | 258p + 0.069 PLD (alt. 0.092 PLD) | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct | Segro shareholders approved 28 Sep. Antitrust/FDI, PLD LSE admission and NYSE listing pending. Exp. close 30 Jun 2027 UK CMA invitation to comment closes 10 Nov (BB 6 Nov) |
| Subsea 7 | Saipem — merger | 6.688 SPM per SUBC + cash components | Live | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | US cleared (HSR). EC and ACCC in Phase 2; CADE under appeal. Exp. close 31 Dec 2026 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Żabka Group | Alimentation Couche-Tard — tender | PLN 32/sh | Recommended | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | ~58% irrevocables. EC, Romania FDI and EU FSR still required. Exp. close 31 Dec 2026 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Gamma Communications | Epiris — scheme | 1,120p/sh | Recommended | 19 Oct 2026 | JPM 19 Oct / BB Agenda 16 Oct / JPM 9 Oct | Scheme doc 25 Sep; court and general meetings 20 Oct. Antitrust, FDI, Dutch telecom approvals. Exp. close 31 Mar 2027 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Spire Healthcare | Toscafund — scheme | 250p/sh | Recommended | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Firm offer 7 Sep. Scheme meetings 30 Oct (BB 23 Oct). FCA condition pending. Exp. close 31 Mar 2027 ⚠ 30 Oct meetings outcome not in any PDF |
| Evolution AB | Candle Lake Ltd — mandatory cash offer | SEK 695/sh | Live | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Tender ran 17 Aug–15 Sep; acceptance result not in source. Stock trades ~17% above the offer — procedural bid. Confirm outcome, then archive ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Allfunds Group | Deutsche Börse — cash + shares | €5.94 + 0.01 DB1 per share | Recommended | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Allfunds holders approved 12 Mar. Antitrust + FDI pending; FSR cleared. Cash cut by a pro-rated share of the 2026 DB1 dividend if completion falls after its record date. Exp. close 31 Mar 2027 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Argan | Warehouses De Pauw — cash + shares | €11.00 + 3.00 WDP per ARG | Recommended | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Voting commitments ~52% Argan / ~19% WDP; both EGMs Nov 2026; French tax ruling required. Exp. close 31 Jan 2027 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved WDP EGM listed for 24 Nov in BB 20 Nov (deal not named there). |
| BlueNord | Var Energi — cash + shares | NOK 76.83 + 9.7153 VAR per BNOR | Recommended | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Approved by BlueNord holders 24 Aug. Antitrust, FDI and Danish energy-ministry approvals pending. Exp. close 31 Dec 2026 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Ceconomy | JD.com — cash offer | €4.60/sh | Live | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct | EU FSR Phase 2; Austrian FDI pending (JPM). Expected deal close 12 Nov (BB 6 Nov); JPM shows 10 Nov ⚠ completion not confirmed in any PDF — confirm, then archive |
| Exail Technologies | Thales — block + mandatory offer | €134/sh | Live | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Gorgé family 35.51% stake purchase guided to H2 2027, then mandatory offer. Exp. close 31 Jan 2028 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Intertek | EQT — scheme | 6,000p/sh | Recommended | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Shareholders approved 6 Aug. Antitrust + FDI pending. Exp. close 31 Mar 2027 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Mitie Group | OCS — scheme | 218.5p/sh | Recommended | 20 Nov 2026 | BB Agenda 20 Nov / JPM 19 Oct | Vote 16 Sep. EC Phase 1 expiry 27 Oct (BB 23 Oct); UK CMA and NSIA pending. Exp. close 15 Feb 2027 ⚠ EC Phase 1 expiry 27 Oct — decision not in any PDF UK CMA has launched a merger probe into the OCS acquisition (BB 20 Nov). Mitie ex-div 26 Nov. Price still from JPM 19 Oct. |
| Nagarro | Persistent Systems — cash tender | €81/sh | Live | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Tender ran to 17 Sep. Antitrust, FDI and RBI (FEMA) pending; closing guided Q4 2026/Q1 2027 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| OCI | NNS — cash tender | €4.10/sh | Live | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | No minimum acceptance; launched 15 Sep, expires 17 Nov ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved ⚠ Tender expired 17 Nov — result not in any PDF. |
| OCI | Orascom Construction — share exchange | 0.46 ORAS per OCI | Live | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | OCI vote still required; JPM shows a wide headline spread with withholding-tax caveat. Exp. close 31 Dec 2026 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| PolyPeptide | Samsung Biologics — cash tender | CHF 44.31/sh | Live | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Tender expired 12 Oct; additional acceptance period ends 30 Oct (BB 23 Oct) — result of main period still not in any PDF. Antitrust + FDI pending. Exp. close 31 Dec 2026 ⚠ additional period ended 30 Oct — result not in any PDF |
| Rotork | ABB — scheme | 503p/sh | Recommended | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | Shareholders approved 3 Sep. Antitrust + FDI pending. Exp. close 30 Jun 2027 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Tate & Lyle | Ingredion — scheme | 595p + interim div up to 7p | Recommended | 6 Nov 2026 | BB Agenda 6 Nov / JPM 19 Oct | Approved 28 Jul. Antitrust + FSR pending. Exp. close 31 Dec 2027. EU FSR provisional deadline 10 Nov (BB 6 Nov) ⚠ outcome not in any PDF |
| Teck Resources | Anglo American — merger | 1.33 AAL per TECK | Recommended | 19 Oct 2026 | JPM 19 Oct / JPM 9 Oct | China antitrust the last outstanding approval. Anglo pre-completion special dividend ~$4.5bn. Exp. close 31 Dec 2026 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Fnac Darty | EP FR Holdco — tender offer | — | Live | 6 Nov 2026 | BB Agenda 6 Nov / Natixis 1 Oct | Acceptance period closed 9 Nov, expected settlement 12 Nov (BB 6 Nov) ⚠ result not in any PDF — confirm, then archive. Offer covers shares and OCEANEs; acquirer EP FR Holdco and terms per Natixis 1 Oct |
| SThree | Circle8 — possible offer | — | Rumoured | 13 Nov 2026 | BB Agenda 13 Nov / BB Agenda 16 Oct | PUSU deadline now 18 Nov (BB 13 Nov; original 21 Oct deadline evidently extended); terms not in source ⚠ PUSU passed; outcome not in the 20 Nov agenda — confirm or archive next run. |
| Irish Continental | Management buyout — scheme | — | Recommended | 13 Nov 2026 | BB Agenda 13 Nov / BB Agenda 6 Nov | Scheme effective date 20 Nov (BB 13 Nov) — archive as completed next run once confirmed. PUSU 9 Nov and High Court sanction 10 Nov (BB 6 Nov; outcomes not in source). (€1.2bn first reported 27 Jul — not re-sourced) ⚠ Effective date 20 Nov not confirmed in the 20 Nov agenda. |
| Qiagen | EQT-led consortium (with ADIA, CPP Investments) — cash offer | €46.50/sh (~€9.6bn / $10.7bn) | Recommended | 23 Oct 2026 | BB Agenda 23 Oct | Board approved. Ends years of bid speculation (archived 16 Oct as unsourced EQT/KKR DD situation). BI expects no rival bid — formal strategic review |
| Octus | London Stock Exchange Group — from Permira | $3.5bn cash | Recommended | 23 Oct 2026 | BB Agenda 23 Oct | Target private — no arb. >$300m 2026 revenue; earnings-neutral year one. Exp. close H1 2027 |
| Advanced Medical Solutions | HB Fuller — scheme | 285p/sh | Recommended | 19 Oct 2026 | JPM 19 Oct | AMS holders approved 12 Aug; antitrust cleared, FDI required. Exp. close 31 Dec 2026 ⚠ JPM 19 Oct source now 4½ weeks old — archive next run unless a newer survey is saved |
| Vesuvius | RHI Magnesita — possible offer | — | Rumoured | 20 Nov 2026 | BB Agenda 20 Nov / BB Agenda 23 Oct | PUSU deadline now 24 Nov (BB 20 Nov; was 27 Oct per BB 23 Oct, evidently extended); terms not in source |

| ABB — robotics unit | SoftBank — sale blocked by China | ~$4.8bn expected net proceeds | Contested | 6 Nov 2026 | BB Agenda 6 Nov | Chinese authorities blocked the disposal. Citi: ABB firepower roughly halved to ~$5bn. BI: proceeds not needed for Rotork / buybacks (0.2x ND/EBITDA); cost is lost flexibility, clean exit harder. Impasse unresolved |
| Rhythm Pharmaceuticals | AstraZeneca — reported approach | $124/sh (~$10bn) | Rumoured | 6 Nov 2026 | BB Agenda 6 Nov (citing WSJ) | Approach made last month per WSJ; three months after reported BMS combination talks. US target — outside the JPM EMEA list |
| KNDS | German government — 50% stake | ~€6.5bn ($7.3bn) | Live | 6 Nov 2026 | BB Agenda 6 Nov (citing Finance Ministry document) | Berlin to match the French state's 50%. Signing targeted Nov, completion Dec. Makes an IPO less likely (IPO postponement first logged 14 Jul). Target private — no arb |
| Hugo Boss | Frasers Group — control via stake build | €38/sh | Live | 26 Oct 2026 | BB M&A Watch 26 Oct | Frasers bought at €38 and now holds 50.08%, consolidating Hugo Boss as a subsidiary. No tender offer announced — watch for a mandatory-offer question |
| BPER Banca | Unipol — stake above 30% | — | Live | 26 Oct 2026 | BB M&A Watch 26 Oct | Unipol crossed the 30% threshold (BB 26 Oct); terms / offer implications not in source |
| TK Elevator | Kone — agreed acquisition | €29.4bn ($33.9bn, first reported 14 Aug) | Live | 26 Oct 2026 | BB M&A Watch 26 Oct (citing FT) | Re-added from the archive. Kone plans €4–5bn of asset sales to secure EU clearance. Target private — no arb |
| 80 Mile | Greenland Energy — possible offer | — | Rumoured | 13 Nov 2026 | BB Agenda 13 Nov / BB Agenda 6 Nov | PUSU deadline now 17 Nov (BB 13 Nov; was 10 Nov per BB 6 Nov); terms not in source ⚠ PUSU passed; outcome not in the 20 Nov agenda — confirm or archive next run. |
| Atlantic Lithium | Scheme — acquirer not stated | — | Live | 6 Nov 2026 | BB Agenda 6 Nov | Deadline for publication of the scheme booklet 12 Nov ⚠ passed, not confirmed; acquirer and terms not in source |
| Kesko | Rights issue | — | Live | 6 Nov 2026 | BB Agenda 6 Nov / BB Agenda 23 Oct | EGM approved 30 Oct (23 Oct agenda); record date 9 Nov, subscription and rights trading from 12 Nov, interim shares from 13 Nov (BB 6 Nov). Size not in source. Not an arb |

| Mediobanca | Intesa Sanpaolo — mandatory offer for the remaining listed shares | ~€2.8bn ($3.1bn) | Live | 13 Nov 2026 | BB Agenda 13 Nov | Conditional: launched only if Intesa's takeover of MPS succeeds. Sits on top of the MPS / Mediobanca merger by incorporation (separate row) |
| Banco BPM | Crédit Agricole — merger proposal (its Italian banking operations) | — | Live | 13 Nov 2026 | BB Agenda 13 Nov | Proposed this week; BPM board examining. Would create Italy's third-largest bank; CA below 50%, combined entity stays listed in Milan. BI: BPM 2028 underlying EPS €1.73 (+18% vs standalone consensus), CA stake to ~45%, Italian businesses contributed at 9.6x P/E vs the group's 6.4x; capital, insurance perimeter and integration costs are the swing factors. Competes with the MPS exchange offer for BPM (separate row) |
| Arcus Infrastructure Partners | Strategic options incl. a possible sale | — | Rumoured | 13 Nov 2026 | BB Agenda 13 Nov | London-based, >€12.4bn ($13.8bn) AUM; working with advisers. Private-capital consolidation theme. Target private — no arb |
| Metro Bank | Strategic review — formal sale process | — | Live | 13 Nov 2026 | BB Agenda 13 Nov | Board reviewing options incl. commencing a formal sale process; Morgan Stanley lead financial adviser. No bidder named |
| Teréga Holding — 18% stake | Enagás — from EDF Invest | €311m | Live | 13 Nov 2026 | BB Agenda 13 Nov | Agreement signed. Minority stake sale — no arb |
| Eramet | Share sale + asset divestments | €500m | Live | 13 Nov 2026 | BB Agenda 13 Nov | €500m share sale launched to shore up the balance sheet; similar sum targeted from disposals. Shares slumped. Not an arb |
| Orbit Boy | IPO / ~€300m raise | ~€300m ($332m) | Rumoured | 13 Nov 2026 | BB Agenda 13 Nov | Ukrainian rocket-launch start-up looking at options incl. an IPO. Not an arb |
| Kenmare Resources | IRH — possible offer | — | Rumoured | 13 Nov 2026 | BB Agenda 13 Nov | PUSU deadline 17 Nov; terms not in source ⚠ PUSU passed; outcome not in the 20 Nov agenda — confirm or archive next run. |
| First Tin | MLX — possible offer | — | Rumoured | 13 Nov 2026 | BB Agenda 13 Nov | PUSU deadline 20 Nov; terms not in source ⚠ PUSU passed; outcome not in the 20 Nov agenda — confirm or archive next run. |
| Egetis Therapeutics | Offer — acquirer not stated | — | Live | 13 Nov 2026 | BB Agenda 13 Nov | Acceptance period opens 20 Nov; acquirer / terms not in source |
| Insmed | Sanofi — acquisition under consideration | — | Rumoured | 20 Nov 2026 | BB Agenda 20 Nov | Would be pharma's largest deal since Pfizer / Seagen ($43bn, late 2023); addresses Dupixent loss of exclusivity. Sanofi CFO: large deals possible without hurting dividend or rating (Jefferies). US target — outside the EMEA arb list |
| Athora — Belgian unit | Sale under consideration | — | Rumoured | 20 Nov 2026 | BB Agenda 20 Nov | Apollo-backed Athora refocusing on its largest markets. Target private — no arb |
| PayPo | IPO — Warsaw | — | Live | 20 Nov 2026 | BB Agenda 20 Nov | Polish BNPL fintech has selected underwriters. Not an arb |
| Accor | Parvus — activist | — | Contested | 20 Nov 2026 | BB Agenda 20 Nov | Parvus (key holder) calls for CEO Bazin to resign; shares down four sessions. CIC: risk of management change or break-up |
| Grainger / Derwent London (UK REITs) | Saba Capital — activist buying | — | Rumoured | 20 Nov 2026 | BB Agenda 20 Nov | Saba plans substantial purchases of discounted UK REITs; Grainger and Derwent named top picks. No bid |
| Anglo American — Brazil assets | MMG — planned acquisition | — | Contested | 20 Nov 2026 | BB Agenda 20 Nov | EU opposing the deal on competition grounds; terms not in source |
| AUSC / JUGI | Proposed combination | — | Live | 20 Nov 2026 | BB Agenda 20 Nov | AUSC first general meeting and JUGI general meeting 23 Nov; terms not in source |
| ACG Metals / Blue Moon Norway | Proposed transaction | — | Live | 20 Nov 2026 | BB Agenda 20 Nov | Provisional shareholder meeting 25 Nov; terms not in source |
| Walkers Deli & Sausage | Pilgrim's — acquisition | — | Live | 20 Nov 2026 | BB Agenda 20 Nov | UK CMA invitation-to-comment deadline 25 Nov; terms not in source |
| Eleco | Avocet Bidco (Accel-KKR) — takeover | — | Recommended | 20 Nov 2026 | BB Agenda 20 Nov | Last dealing / transfer day 27 Nov; terms not in source — archive as completed next run once confirmed |
| Orexo | Rights issue | — | Live | 20 Nov 2026 | BB Agenda 20 Nov | Subscription period ends 26 Nov, result 27 Nov. Size not in source. Not an arb |

## Completed / lapsed (archive)

Move rows here with the resolution date and outcome when a deal closes or breaks.

| Target | Acquirer / vehicle | Outcome | Resolved | Notes |
|---|---|---|---|---|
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
