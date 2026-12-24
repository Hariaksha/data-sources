# Global Agro-Ecological Zones (GAEZ)

**Theme:** Climate / Agriculture and Land Suitability
**Source:** Food and Agriculture Organization of the United Nations (FAO) and the International Institute for Applied Systems Analysis (IIASA)
**Coverage:** Global; about 70 crops. Historical climate, a 2020 baseline for actual production, and projections to 2100
**Unit of observation:** Grid cell, by crop, input level, water supply (rainfed or irrigated), climate scenario, and period
**Temporal granularity:** Crop suitability and yield layers are 20-year averages (1981–2000, 2001–2020, 2021–2040, 2041–2060, 2061–2080, 2081–2100). Many climate indicators are also annual. Actual yields and production are for about 2020 (2019–2021 statistics)
**Format:** GeoTIFF rasters (nearly 225,000 layers); summary tables on the platform
**Access:** [GAEZ v5 platform](https://data.apps.fao.org/gaez/?lang=en) · [Project page](https://www.fao.org/gaez/en/) · [Model documentation](https://github.com/un-fao/gaezv5/wiki) — free
**License:** CC BY 4.0 for the GAEZ v5 layers in FAO's data catalog; check the metadata of the layer you use
**Last verified:** December 2026

---

## What It Is

GAEZ is a model-based dataset estimating how suitable each place on Earth is for growing each crop, and what yield it could attain there given climate, soil, terrain, and farm management. It covers crops whether or not they are currently grown in a place, which is why economists use it to study crop switching, trade, and climate change.

The name is Agro-*Ecological* Zones (FAO now also writes "Zoning"). It is sometimes miswritten as "Agro-Economic."

The current version, GAEZ v5, was launched in April 2025. It uses AgERA5 historical climate, HWSD v2 soils, and five CMIP6 climate models under three scenarios (SSP1-2.6, SSP3-7.0, SSP5-8.5).

---

## Data Themes

| Theme | Contents | Modeled or observed? |
|-------|----------|----------------------|
| 1. Land and water resources | Soil, terrain, land cover, irrigated land share, protected areas, zone classification | Compiled from other datasets |
| 2. Agro-climatic resources | Growing period length, temperature, rainfall, evapotranspiration, hot-day counts | Derived from climate data |
| 3. Agro-climatic potential yield | Potential yield based on climate, before soil and terrain limits | Modeled |
| 4. Suitability and attainable yield | Crop suitability and attainable yield after soil and terrain limits | Modeled |
| 5. Actual yields and production | Harvested area, yield, and production, about 2020 | National statistics spread across grid cells |
| 6. Yield and production gaps | Actual compared with attainable | Theme 5 compared with Theme 4 |

---

## Key Variables

- Crop suitability (class and continuous index)
- Attainable yield and agro-climatic potential yield
- Input level (high or low management) and water supply (rainfed or irrigated)
- Crop water deficit / net irrigation requirement
- Length of growing period; days with maximum temperature above 35, 40, and 45°C
- Harvested area, production, and yield achievement ratio (about 2020)

---

## Potential Research Questions

- Did farmland losses after the 2023 Kakhovka Dam collapse concentrate where GAEZ shows the largest gap between irrigated and rainfed attainable yield?
- Do crop price shocks raise conflict more in places naturally suited to the affected crop (GAEZ suitability × world price, with events from [UCDP](../peace-conflict/ucdp.md))?
- Beyond maize in the US, where does GAEZ misstate how yields respond to heat, and which published climate-damage estimates change once that is corrected? (Decker 2026 and Hultgren et al. 2025 already cover part of this; see Notes.)

---

## Notes & Quirks

- **Modeled, not observed.** Suitability and attainable yields (Themes 3–4) are model output. Don't use them as an outcome measuring what farmers produced.
- **Theme 5 isn't independent field data.** It spreads national statistics across grid cells partly using GAEZ potential yields, so using it to test GAEZ is partly circular.
- **May understate heat damage to maize.** [Decker (Dec 2026)](https://nicholasdecker.substack.com/p/basically-all-estimates-of-climate) finds GAEZ broadly accurate except for maize: US county yields fall about 0.42% per degree-day above 29°C, against about 0.16% in GAEZ. Decker attributes this to the model leaving out pollination; the v5 online documentation never mentions pollination, which fits that explanation but doesn't prove it.
- **This can change published results.** Farmers in these models often switch into maize as it warms, so the maize error carries through. Decker's re-run of [Costinot, Donaldson & Smith (2016, *JPE*)](https://doi.org/10.1086/684719), assuming frictionless trade and correcting only maize, gives climate damages 1.6 to 1.9 times the original.
- **How much weight to give that critique.** It is a blog post, not peer reviewed, and the analysis was run with an AI tool. The heat response comes from US counties and short-run temperature shocks, so it may not carry over to other regions or to gradual warming that farmers can adapt to. Decker says [Hultgren et al. (2025, *Nature*)](https://doi.org/10.1038/s41586-025-09085-w) did essentially the same exercise; cite that paper rather than the post where possible, after checking what it says about GAEZ.
- **Weak for historical work.** Decker reports that a 2024 conference presentation by Paul Rhode found many key parameters are unsourced round numbers, and that GAEZ has almost no power to predict historical yields because crop varieties have changed so much. (Presentation not checked directly.)
- **Parameters are not direct yield trials.** The same post argues that GAEZ is built from experiments on individual crop processes and is never systematically tested against real yields, although papers often describe it as based on field experiments. FAO's documentation itself says some constraint assumptions would benefit from more data collection and verification.
- **Suitability is not automatically a valid instrument.** It is related to climate, terrain, and other geography that can affect outcomes directly. It also barely changes over time, so panel designs usually interact it with a time-varying shock such as prices or a policy date.
- **Resolution varies by layer.** Key suitability and attainable yield layers come at about 1 km (30 arc-seconds) and 10 km (5 arc-minutes); most others are only about 10 km. The climate inputs are on the 10 km grid, so the 1 km layers don't add finer climate detail.
- **CO₂ fertilization matters in projections.** The model can adjust yields for higher CO₂. Check which assumption a future layer uses.
- **Input levels.** The documentation describes high, medium, and low inputs, but the platform's file codes list only high and low.
- **Record the version.** v4 used a 2010 baseline and different climate, soil, and scenario data. Don't mix v4 and v5, or read differences between them as real change.

---

## How to Access

1. Browse and map layers: [https://data.apps.fao.org/gaez/?lang=en](https://data.apps.fao.org/gaez/?lang=en)
2. Find file names and codes in the [Platform User Guide](https://github.com/un-fao/gaezv5/wiki/21.-GAEZ-v5-Platform-User-Guide)
3. Download GeoTIFFs from the Google Cloud Storage links in each layer's metadata, or in bulk with `gsutil` from `gs://fao-gismgr-gaez-v5-data/DATA/GAEZ-V5/`
4. Older version: [GAEZ v4](https://www.fao.org/gaez/gaezv4/en)
5. Cite FAO and IIASA, the version (GAEZ v5), and the access date
