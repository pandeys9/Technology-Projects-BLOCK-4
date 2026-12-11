
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
this report examines the environmental impacts of google data centre and instagram as a digital platform.
Google operates large data centers that consume electricty and water to support cloud computing, search, AI and other online services. its 2026 environmental report states that google contracted more than 12GW of additional clean energy in 2025 and replenished approximately 78% of its freshwater consumption.
instagram owned by meta depends on large scale data center infrastructure to deliver photos, videos, messages and recommendations. meta's 2026 sustainablity report highlights its renewable energy procurement and improvements in data centre water efficiency.

---

## 2) Case A — Data‑centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)
clean energy:Google is one of the largest corporate purchasers of clean energy in the world. it signed agreements to purchase over 12 GW of net-new clean energy in 2025—the largest annual total in our history and more than our total procurement from the previous two years combined.
avoided emmissions: In 2025 alone, initiatives like machine hardware efficiencies, software and compute efficiencies, and clean energy procurement collectively avoided over 58 million tCO2e.
water consumption: Google increased water stewardship portfolio to 165 projects5 spanning 97 watersheds, which replenished approximately 7.7 billion gallons of water in 2025 alone, roughly 78% of our 2025 total freshwater consumption.

### 2.2 LB vs MB in practice (2–4 sentences)
Google's 2026 Environmental Report provides insights into its emissions and energy use. In 2025, Google's ambition-based greenhouse gas footprint rose 18% to about 14.5 million tonnes of carbon dioxide equivalent. Its market-based operational emissions fell 2% over the same year, despite a 37% increase in electricity demand. The report distinguishes between operations and the wider value chain, with operational emissions (Scope 1 plus Scope 2 on a market-based basis) falling 2% and ambition-based emissions rising 18% from 2024 and 81% from the 2019 base year. Direct emissions, which are a small share of the total footprint, fell 3% year on year, driven mainly by supply-chain activity supporting rapid business expansion.
source: https://theplanetbrief.com/esg/google-2025-environmental-report/
### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
google must balance data centre location, network latency electricity availability and environmental impact. locating facilities closer to users can reduce latency but the local electricity grid may depend heavily on fossil fuels. moving worklloads to cleaner regions can reduce emmissions although network delays and inffrastructure limitations must be considered.
Water is another important concern. Evaporative cooling can reduce electricity consumption but increases water demand ,partoicularly during hot weather. air based or alternative cooling systems can reduce direct water consumption, although they may require additional electricity. Google should therefore report both annual water consumption and peak day water demand, especially in areas experiencing water  stress.


---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
renewable electricity: 100% of meta's annual electricity use matched with clean and renewable energy.
clean energy contracted: 30+ GW of clean and renewable energy contracted to date and 10+ GW of clean and renewable energy contracted in 2025 alone.
water restoration: 2.9 gallons of water restored to high and medium water stress regions since 2017.
* these are metas whole data rater thaninstagram only.
### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
video delivery  is particularly important because instagram continuously transfers large amounts of visual content between daa centre and user devices. one realistic improvement would be to optimize background processing through carbon aware scheduling. npn urgent activities such as analytics procesing and certain data management tasks could be scheuled when electricity grids have lower carbon intensity. this would reduce location based emmission without delaying normal uploads, messages or video playback.

### 3.3 Water awareness (3–5 sentences)
nstagram relies on meta data centre infrastructure to store, process and deliver contentent. these facilities require cooling systems to maintainsuitable operating temperatures. meta reports a data-center wue of 0.14for 2025 showing improvements in water efficency. 

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
