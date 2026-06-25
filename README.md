# Cricket vs Football: Capturing Sports Mindshare in India

A self-initiated case study examining whether and how Indian football (ISL / I-League) can build a sustainable revenue base in a market structurally dominated by cricket.

## Repo structure

- `README.md` — case study writeup (this file)
- `data/` — source CSVs (`sports_economy_fy24`, `ipl_vs_isl_5yr`) and `sources.md`
- `notebooks/01_sports_economy_sizing.ipynb` — revenue decomposition + global-share comparison
- `notebooks/02_ipl_vs_isl_benchmark.ipynb` — viewership vs monetisation gap projection
- `charts/` — `revenue_decomposition.png`, `ipl_vs_isl_growth.png`

## Context

Indian sports media revenue crossed ₹13,000 crore in 2023. Cricket accounted for around 85% of that. The IPL alone generates ₹6,138 crore annually in media rights — roughly ₹47 Cr per match, second only to the NFL globally. Football, by comparison, runs at a fraction: the ISL's 2024 media rights deal with Viacom18 is reportedly under ₹450 Cr over five years.

Football engagement, though, is rising. India became the third-largest market for Premier League viewership in 2023. The FIFA World Cup 2022 final drew 32 million Indian viewers, a record for any non-cricket sporting event in the country.

The question I worked through: how does Indian football close the engagement-to-revenue gap, and what is a realistic 5-year strategy for ISL to double its viewership?

## Approach

I broke this into three steps:

1. Sized the Indian sports economy by revenue pool (media, sponsorship, merchandise, gate, fantasy / OTT)
2. Benchmarked IPL vs ISL across viewership CAGR, sponsorship CAGR, and broadcast revenue per match
3. Identified structural gaps for football: grassroots pipeline, broadcast slot allocation, regional brand affinity

## Market Sizing

Indian sports economy in FY24, decomposed by revenue stream:

| Revenue stream | Cricket | Football | Other | Total |
|---|---|---|---|---|
| Media rights | ₹8,800 Cr | ₹90 Cr | ₹220 Cr | ₹9,110 Cr |
| Sponsorship | ₹2,200 Cr | ₹160 Cr | ₹520 Cr | ₹2,880 Cr |
| Gate + merchandise | ₹620 Cr | ₹95 Cr | ₹180 Cr | ₹895 Cr |
| Fantasy / OTT | ₹1,400 Cr | ₹40 Cr | ₹95 Cr | ₹1,535 Cr |
| **Total** | **₹13,020 Cr** | **₹385 Cr** | **₹1,015 Cr** | **₹14,420 Cr** |

Cricket holds about 90% of the pie. Football's 2.7% share is well below its global benchmark (around 25% in most major sports markets).

## IPL vs ISL: Five-Year Benchmark

| Metric | IPL (5-yr CAGR) | ISL (5-yr CAGR) | Gap |
|---|---|---|---|
| Cumulative viewership | +9% | +14% | ISL leading |
| Sponsorship revenue | +18% | +6% | IPL leading |
| Media rights value | +25% | +3% | IPL leading |
| Avg broadcast slot | Prime evening | Late evening | Structural |
| Brand recall (top-of-mind) | 87% | 23% | Wide |

The key insight here actually surprised me: ISL viewership is growing faster than IPL. The bottleneck isn't fan interest. It's commercial infrastructure.

## Structural Gaps for Football

**1. Grassroots pipeline.** India has roughly 12,000 football academies. Germany has 30,000+ (with one-fifth of India's population). The conversion funnel from school football to professional contracts breaks at the U-17 stage, where dropouts spike to about 78% due to lack of academy slots.

**2. Broadcast conflict.** The ISL runs September through April, overlapping with multiple cricket windows (IPL, BCCI internationals, Women's IPL). Premium prime-time slots are not available. About 62% of ISL matches end up airing after 10 pm or before 6 pm.

**3. Regional gap.** Cricket has IPL franchise affinity (Mumbai Indians, CSK, RCB function as cultural assets). Of 11 ISL clubs, only 3 (Kerala Blasters, Mohun Bagan, FC Goa) have built sustained regional fan economies. The remaining 8 read as corporate-owned commodities to most fans.

**4. Tier-2 demand untapped.** Football engagement in Tier-2 cities (Indore, Vizag, Kochi, Bhubaneswar) has grown 31% in three years. The ISL still has zero teams in these cities. Cricket, by contrast, has 10 IPL franchises that already cover most of urban India.

## Recommendation: 3-Pillar Strategy

**Pillar 1 — Calendar restructuring.**
Shift the ISL to an April–June + September–November split season. This carves out non-IPL broadcast windows in September–November and creates summer counterprogramming when IPL ends. The model projects +35% prime-slot inventory and +18% sponsorship CPM.

**Pillar 2 — School-academy franchise partnerships.**
ISL clubs commit a fixed share of revenue (proposal: 3%) into recognised school-academy networks in their region. This is tied to a broadcaster pricing benefit: broadcasters get a discount structure if academy KPIs (player conversion rates, U-17 retention) are hit. The goal is to close the U-17 dropout gap and build a regional fan pipeline.

**Pillar 3 — Tier-2 expansion.**
Add four new franchises in Indore, Kochi, Bhubaneswar, and Vizag by Year 3. Estimated franchise fees: around ₹400 Cr, recoupable via media and sponsorship over five years. This expands the addressable fan base by roughly 85 million.

## Projected Outcome

If all three pillars are executed, the 5-year projection looks like:

- Viewership: 2.1x growth (from current ~190M cumulative to ~400M)
- Media rights value at next renewal: ~₹1,200 Cr (vs current ~₹90 Cr/yr)
- Sponsorship base: ~₹450 Cr (vs current ~₹160 Cr)
- ISL share of total sports economy: 4.5% (vs current 2.7%)

## Risks

- The BCCI controls international cricket windows. Any ISL calendar shift will need broadcaster negotiation, since broadcasters pay higher CPM for IPL slots.
- New Tier-2 franchises depend on regional sponsors, not central ad dollars. If one or two of the new clubs fail in Years 2–3, the expansion narrative collapses.
- AFC qualification cycle performance materially affects football's mindshare in India. A poor 2026 qualification cycle could set the strategy back by a couple of years.

## Sources

- KPMG, "Business of Sports India" 2024
- FICCI-EY Media & Entertainment report, 2023 and 2024
- AIFF strategic roadmap, "Vision 2047"
- Broadcast Audience Research Council (BARC) weekly reports
- ESPN and Sportskeeda viewership data
- The Hindu BusinessLine and Mint, sports business desk coverage

---

Work in progress. Numbers are best-effort from public sources — corrections welcome.
