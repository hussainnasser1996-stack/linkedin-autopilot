# Nvidia still sells most AI chips. Are custom chips catching up, and what should a Gulf compute buyer do about it?

Monthly deep dive · 2027-01 · Pillar 1 (AI compute & chips) · Written 2027-01-01

## Question
Nvidia still takes most of the money spent on AI chips. How fast are custom chips (designed for one customer, mostly built with Broadcom) catching up, and what does that mean for a Gulf buyer of compute like HUMAIN?

## Answer in 3 lines
1. Nvidia is still far bigger: $107.6bn of data-centre revenue in its latest quarter, about 4.8 times Broadcom's $22.3bn of AI chip revenue. A year earlier the ratio was about 7.9 to 1.
2. Custom chips are growing faster (Broadcom AI +245% vs Nvidia data centre +110%), but only a handful of very large buyers (hyperscalers and frontier model labs) can design their own. Forecasters expect custom chips to outship GPUs in 2027 or 2028, while GPUs keep the larger revenue.
3. Gulf buyers cannot order a custom chip the way Google or Anthropic can; HUMAIN is spreading its buying across Nvidia, AMD and Qualcomm. My reading (opinion, not a sourced fact): the practical hedge is software that can move between vendors, and contracts priced per unit of inference.

## Market size & growth
- Realistic spend, latest reported quarter (different quarter ends, so compare shape, not exact timing):
  - Nvidia data centre $107.6bn, +110% YoY (Q3 FY27, to 25 Oct 2026; total revenue $115.8bn, +103%) — Nvidia release, 17 Nov 2026, https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027 (primary; same figures at Guru3D https://www.guru3d.com/story/nvidia-q3-fy2027-usd-1158-billion-revenue-data-center-usd-1076-billion-usd-130-billion-q4/)
  - Broadcom AI semiconductors $22.3bn, +245% YoY (Q4 FY26, to 1 Nov 2026; total revenue $35.4bn, +97%) — Broadcom 8-K exhibit, 9 Dec 2026, https://www.sec.gov/Archives/edgar/data/0001730168/000173016826000089/avgo-11012026x8kxex99.htm (primary; also StockAnalysis https://stockanalysis.com/news/avgo-q4-fy2026-earnings-beat/)
  - AMD data centre $8.5bn ($8,546m), +97% YoY (Q3 2026); includes EPYC server CPUs as well as Instinct GPUs; AMD does not break out Instinct — AMD 8-K, 3 Nov 2026, https://www.sec.gov/Archives/edgar/data/0000002488/000000248826000188/q32026991.htm (primary)
  - Marvell data centre +75% YoY (Q3 FY27, to 31 Oct 2026; total revenue $3.155bn, +52%) — Grafa https://grafa.com/en/news/united-states/marvell-q3-fiscal-2027-revenue-rises-52-percent ; Let's Data Science https://letsdatascience.com/news/marvell-guides-q4-revenue-to-39-billion-after-record-quarter-e3bc7ea4 . A $2.65bn dollar figure appears only in search summaries; I couldn't open a page with it, so it is left out.
- Year-ago base (calculated from the reported growth rates): Nvidia data centre ≈ $51.2bn ($107.6bn / 2.10); Broadcom AI ≈ $6.5bn ($22.3bn / 3.45). Ratio ≈ 7.9 to 1 then, 4.8 to 1 now.
- Next quarter guidance: Nvidia total revenue $130.0bn ±3% (gross margin 71–72%, down from 74.8%); Broadcom Q1 FY27 AI revenue $26.0bn (primary releases above); AMD Q4 2026 revenue ~$17bn ±3% (AMD 8-K).
- Broadcom FY2027 AI revenue target raised to $125bn from $115bn — SDxCentral https://www.sdxcentral.com/news/broadcom-posts-record-q4-revenue-driven-by-booming-ai-chip-and-software-demand/ (from the earnings call; single page opened, "reported"). Not used in the post.
- Hype TAM vs realistic spend: AMD's CEO put the data-centre market at $1 trillion by 2030 (Financial Analyst Day, 11 Nov 2025; scope covers CPUs, networking and accelerators, not AI chips alone) — Yahoo Finance https://finance.yahoo.com/news/amd-ceo-lisa-su-says-ai-data-center-market-will-be-worth-1-trillion-by-2030-192809510.html . A company target, older than the window; background only. The realistic number is today's run rate: Nvidia, Broadcom and AMD alone reported about $138bn of data-centre/AI revenue in one quarter ($107.6bn + $22.3bn + $8.5bn).
- Key assumption behind the growth story: inference demand keeps rising fast enough to absorb both GPU supply and new custom capacity, and buyers keep paying GPU prices (Nvidia gross margin near 75%).

## Value chain & margins
| Layer | Who | How they earn | Evidence |
|---|---|---|---|
| Merchant GPU | Nvidia, AMD | Sell full systems (GPU, CPU, networking, software) to anyone | Nvidia GAAP gross margin 74.8%, operating income $77.5bn on $115.8bn revenue (~67%); AMD data-centre operating income $2.88bn on $8.55bn (~34%) |
| Custom chip design partner | Broadcom, Marvell | Co-design and build one customer's chip (XPU), plus networking | Broadcom XPU revenue ~75% of AI revenue, +270% YoY (SDxCentral; Futurum reported ~3/4 in Dec, see history 2026-12-15); four XPU customers deployed or about to deploy (SDxCentral, "reported") |
| Chip owner / buyer | Google (TPU), Amazon, Meta, OpenAI, Anthropic | Own the design, avoid the merchant margin, lock in supply | Anthropic–Google–Broadcom: "multiple gigawatts" of next-gen TPU capacity from 2027 (Anthropic, 6 Apr 2026, https://www.anthropic.com/news/google-broadcom-partnership-compute); about 3.5GW per a Broadcom filing (heise, 7 Apr 2026, https://heise.de/-11247457) |
| Compute reseller | HUMAIN, neoclouds | Rent GPU hours or tokens | Buys merchant chips; margin depends on price paid for chips, power and capital (see Nov 2026 deep dive) |

What the table says:
- The merchant GPU keeps the richest margin in the chain, which is exactly why the largest buyers design their own chips.
- Concentration: custom chips need scale. Broadcom names four XPU customers; Omdia says custom growth comes from "a small number of very large projects", most at gigawatt scale for 2027–28 (Omdia, Aug 2026, https://omdia.tech.informa.com/blogs/2026/aug/2028-the-year-of-the-custom-asic-transition).
- Barriers to entry: software ecosystem and full-rack systems (merchant GPU); multi-year design programmes and volume commitments (custom).

## Key players
| Company | What it does | Latest fact | Source |
|---|---|---|---|
| Nvidia | Merchant GPUs and full AI systems | Q3 FY27 data centre $107.6bn (+110%); Q4 guide $130.0bn; Vera Rubin NVL72 shipping | Nvidia release 17 Nov 2026 (above) |
| Broadcom | Custom AI chips (XPUs) and networking | Q4 FY26 AI revenue $22.3bn (+245%), Q1 FY27 guide $26.0bn | Broadcom 8-K 9 Dec 2026; SDxCentral |
| AMD | Merchant GPUs (Instinct) and server CPUs | Q3 2026 data centre $8.5bn (+97%); Anthropic, Meta, Microsoft, OpenAI, OCI running first Helios racks (MI450) | AMD 8-K 3 Nov 2026 |
| Marvell | Custom chips and optical networking | Q3 FY27 revenue $3.155bn (+52%), data centre +75% | Grafa; Let's Data Science |
| Google (with Broadcom) | TPU, sold through Google Cloud and to Anthropic | Multi-GW TPU deal with Anthropic from 2027 (~3.5GW per Broadcom filing) | Anthropic; heise |
| Qualcomm | Inference racks (AI200/AI250) | HUMAIN targeting 200MW starting 2026 | Qualcomm 27 Oct 2025 https://www.qualcomm.com/news/releases/2025/10/humain-and-qualcomm-to-deploy-ai-infrastructure-in-saudi-arabia- |

## Trends
Tailwinds (for custom chips)
1. Faster growth from a smaller base: Broadcom AI +245% vs Nvidia data centre +110% (primary releases).
2. Frontier model builders want their own chips: Broadcom expects all five frontier model customers to be scaling XPUs with it by 2028 or 2029 (SDxCentral, "reported").
3. Units cross over soon: DigiTimes Research projects custom accelerators to outship AI GPUs for the first time in 2027, with 25m+ high-end cloud accelerators shipped (GadgetReview, 23 Dec 2026, https://www.gadgetreview.com/custom-ai-chips-are-projected-to-outsell-gpus-by-2027-heres-what-that-actually-means); Omdia puts the crossover in 2028 (10.5m ASICs vs 10.1m GPUs).

Headwinds (for custom chips)
1. Revenue stays with GPUs: Omdia expects GPU revenue to stay well ahead of custom-chip revenue through 2032, narrowing from 2029 (Omdia).
2. Only a few buyers can do it: custom programmes are multi-year and gigawatt-scale (Omdia; four Broadcom XPU customers).

Regulation
- Advanced-chip shipments to the Gulf need US export approvals; The National notes HUMAIN's Vera Rubin phase "remains subject to final agreements and deployment plans". Kept out of the post (GUIDANCE: no geopolitics).

## GCC angle
- HUMAIN–Nvidia (GTC Berlin, Oct 2026): up to 84MW, about 27,000 GPUs in two phases: 14MW of Blackwell HGX B300 (~6,000 GPUs) from Q4 2026, then 70MW of Vera Rubin (~21,000 GPUs) from mid-2027, of which 50MW for a US client; Vera Rubin phase subject to final agreements — The National, 22 Oct 2026 (updated 18 Nov), https://www.thenationalnews.com/future/technology/2026/10/22/saudi-arabias-humain-expands-nvidia-deal-with-84mw-ai-computing-plan/ (Reuters-based)
- HUMAIN–AMD–Cisco joint venture: MI355X infrastructure live in Saudi Arabia and serving HUMAIN customers (31 Aug 2026); next phase up to 250MW of MI400-series from 2027, online in H2 2027; JV on track for up to 1GW by 2030 — AMD IR https://ir.amd.com/news-events/press-releases/detail/1298/amd-cisco-and-humain-expand-saudi-arabias-ai-infrastructure-as-amd-instinct-systems-go-live (primary; also Morningstar/PR Newswire https://www.morningstar.com/news/pr-newswire/20260831ln36943/amd-cisco-and-humain-expand-saudi-arabias-ai-infrastructure-as-amd-instinct-systems-go-live)
- HUMAIN–Qualcomm: targeting 200MW of AI200/AI250 racks for inference, starting 2026 — Qualcomm (primary, above). I couldn't find a confirmed energized figure.
- UAE: Khazna finished the first 200MW of Stargate UAE's 1GW (see history 2026-12-17); Nvidia GB300 systems planned for the cluster (Gulf News / Reuters, search results; background only).
- So what (opinion): Gulf buyers are merchant-chip buyers with two or three vendors. Custom chips matter to them indirectly: they pull down the price of tokens from the largest clouds, which is what Gulf compute competes against (see OpenRouter post, 2026-12-25).

## Bull vs bear
- Bull (for a multi-vendor Gulf buyer): custom chips and AMD pressure Nvidia's pricing, the Gulf's cost per unit of compute falls, and software portability makes switching cheap.
- Bear: Nvidia's lead in full systems and software holds, custom chips stay inside a few hyperscalers, and second-vendor capacity (AMD, Qualcomm) sees less demand than planned.
- What would settle it: Nvidia's gross margin trend (guided 71–72% for Q4 from 74.8%), Broadcom's AI revenue vs its $26.0bn guide, and whether HUMAIN's AMD and Qualcomm capacity signs named customers.

## Catalysts (dated)
- Early Feb 2027 (date not yet announced; last year 3 Feb): AMD Q4 2026 results vs ~$17bn guide — AMD 8-K.
- Late Feb 2027 (date not yet announced; last year 25 Feb): Nvidia Q4 FY27 results vs $130.0bn ±3% guide — Nvidia release.
- Early Mar 2027 (date not found): Broadcom Q1 FY27 results vs $26.0bn AI guide; Marvell Q4 FY27 results vs $3.9bn guide.
- 2027-03-15 to 2027-03-18: Nvidia GTC, San Jose (keynote 15 Mar) — https://www.nvidia.com/gtc/home.html
- Q1 2027 (target): HUMAIN's first AI campus, up to 250MW in phases (CEO, 17 Dec 2026) — https://www.arabnews.com/business/saudi-arabias-humain-targets-early-2027-opening-for-ai-campus-3016822
- Outside the window: LEAP 2027, Riyadh, 12–15 Apr 2027 (MCIT https://www.mcit.gov.sa/en/node/256381, search result).

## Sources
- https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-third-quarter-fiscal-2027
- https://www.guru3d.com/story/nvidia-q3-fy2027-usd-1158-billion-revenue-data-center-usd-1076-billion-usd-130-billion-q4/
- https://www.sec.gov/Archives/edgar/data/0001730168/000173016826000089/avgo-11012026x8kxex99.htm
- https://stockanalysis.com/news/avgo-q4-fy2026-earnings-beat/
- https://www.sdxcentral.com/news/broadcom-posts-record-q4-revenue-driven-by-booming-ai-chip-and-software-demand/
- https://www.sec.gov/Archives/edgar/data/0000002488/000000248826000188/q32026991.htm
- https://grafa.com/en/news/united-states/marvell-q3-fiscal-2027-revenue-rises-52-percent
- https://letsdatascience.com/news/marvell-guides-q4-revenue-to-39-billion-after-record-quarter-e3bc7ea4
- https://omdia.tech.informa.com/blogs/2026/aug/2028-the-year-of-the-custom-asic-transition
- https://www.gadgetreview.com/custom-ai-chips-are-projected-to-outsell-gpus-by-2027-heres-what-that-actually-means
- https://www.anthropic.com/news/google-broadcom-partnership-compute
- https://heise.de/-11247457
- https://www.thenationalnews.com/future/technology/2026/10/22/saudi-arabias-humain-expands-nvidia-deal-with-84mw-ai-computing-plan/
- https://ir.amd.com/news-events/press-releases/detail/1298/amd-cisco-and-humain-expand-saudi-arabias-ai-infrastructure-as-amd-instinct-systems-go-live
- https://www.morningstar.com/news/pr-newswire/20260831ln36943/amd-cisco-and-humain-expand-saudi-arabias-ai-infrastructure-as-amd-instinct-systems-go-live
- https://www.qualcomm.com/news/releases/2025/10/humain-and-qualcomm-to-deploy-ai-infrastructure-in-saudi-arabia-
- https://finance.yahoo.com/news/amd-ceo-lisa-su-says-ai-data-center-market-will-be-worth-1-trillion-by-2030-192809510.html
- https://www.nvidia.com/gtc/home.html
- https://www.arabnews.com/business/saudi-arabias-humain-targets-early-2027-opening-for-ai-campus-3016822
- https://www.mcit.gov.sa/en/node/256381
