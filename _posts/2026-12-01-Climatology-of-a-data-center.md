---
layout: single
title: "Climatology of a Data Center: Water, Watts and Warming from 1.5 to 4°C"
date: 2026-12-01 12:00:00 +0100
categories: [Weather, HPC, Climate]
tags: [DataCenters, Water, Cooling, Climate, ERA5, CMIP6, Koppen, Aqueduct, EIA, Poland, Finland, Arizona]
header:
  teaser: /assets/images/datacenter-climatology/header_the_dalles.jpg
  overlay_image: /assets/images/datacenter-climatology/header_the_dalles.jpg
  overlay_filter: "0.6"
  caption: "Cooling towers at Google's data center in The Dalles, Oregon. Photo: [Tony Webster](https://commons.wikimedia.org/wiki/File:Google_Datacenter_-_The_Dalles,_Oregon_%2817832143871%29.jpg), CC BY 2.0"
excerpt: "Data centers are sited for power, fiber and land. A climatology of 120 siting conflicts shows what that leaves out: water, heat and drought, today and in a warmer world."
---

Data-center siting follows power, fiber, land and promised innovation; water and climate projections enter late, if at all. This is tested in two steps: a climatology of 82 siting conflicts in 28 countries, read through four layers (latitudinal and Köppen-Geiger zonality, Aqueduct 4.0 water stress, IPCC Atlas CMIP6 projections at 1.5-4 degrees C, and hourly ERA5 at each site), and a deep dive into three cases in Poland, Finland and Arizona.

Across the 28 countries with identified conflicts, no national EIA law names data centers; a project is assessed, if at all, as backup generators or as a large site, and only a Chilean court has tested its water against future climate scenarios. Electricity is contested at all latitudes; water sorts by climate: all 12 tropical and arid sites contest it, 27 of 65 temperate and continental sites, and 15 of 21 in high baseline water stress basins. Climate moves under the sites: 20 of 77 change Köppen zone by 2041-2070 under SSP2-4.5, stressed basins go from 21 to 27 by 2050, and summer rain falls 6% at 2 degrees C and 16% at 4 degrees C over West-Central Europe. With hourly records shifted by regional warming, free-cooling hours fall by a median 1340 hours per year at 4 degrees C and cooling electricity rises by a median 14% at 2 degrees C and 43% at 4 degrees C, but only 5% and 21% with closed-loop dry cooling.

The cases show how the gap opens. Piaseczno's full assessment never examined local water, though its utility already asks residents to curb peak use; at Muhos, ~330 ha were felled or prepared mid-assessment until a regulatory halt; Project Blue needed no impact assessment and, after Tucson declined annexation, moved its water demand into electricity. Cooling electricity rises 12/50% (Piaseczno) and 25/61% (Tucson) at 2/4 degrees C.

<aside class="side-panel" markdown="1">

#### The Mordor economy: key concepts

The term is Nate Hagens'. He unpacked it in ["The Mordor Economy"](https://natehagens.substack.com/p/mordor-economy-frankly-23) (Frankly 23, 27 January 2023) and came back to it in the essay ["Mordor to the Long Repair"](https://natehagens.substack.com/p/essay-mordor-to-the-long-repair-how) (July 2026). In his words:

- **Growth that eats its base.** "We have a Mordor economy, which means continued growth at the expense of the biosphere." It is "spending down the principal instead of living off the interest."
- **Gross is not net.** He sees "a system where higher energy/extraction costs and complexity require us to devote more and more energy to providing the same amount of energy we've had historically."
- **Repair takes a share.** Once ecological limits are passed, "we'll have to devote more energy/materials to environmental remediation."
- **Costs are moved, not removed.** The gains concentrate, "since money comes from dumping the cost onto people, ecosystems, and the future."
- **The gauges miss it.** Markets and GDP "are basically measuring blood flow to a tumor and calling the patient healthy." And: "It is stable the way cancer is stable: it keeps going until it kills the host."
- **The way out.** He calls it the Long Repair, "a world of managed contraction." "If we step out of Mordor Persists with some foresight, we could move toward The Long Repair. But if we wait until it breaks, there will be fewer options available to us."

"Closed-loop" in the abstract is my word, not his.

</aside>

Closed-loop cooling, waste-heat reuse, and hourly carbon-free power are in operation or pilot. A screening ledger per MW of IT puts the operator's savings at EUR 18-96K per year an order of magnitude below the water, noise, and unpriced CO2 it externalizes (EUR 1.2-5.1M per year on Poland's grid), all rising with warming. I propose scenario-based approval: water budget first, neighbors' quality of life second, tested at 1.5-4 degrees C climate predictions; permits on measured performance, not promised innovation; and a contribution duty in stressed basins. Will this energy and water feed Hagens' Mordor economy or a closed-loop one?

## Plain-language Summary

Data centers are built where power, fiber and land are cheap and governments welcome "innovation"; whether the local climate can spare the water, now and decades from now, is rarely asked. This is checked two ways. First, we collected 82 local disputes over data centers in 28 countries and described each site's climate: its climate zone, how stressed its river basin already is, how much the region is expected to warm and dry, and its hourly weather record. Second, we examined three cases: a suburb of Warsaw, two Google sites in Finland, and a desert site outside Tucson. No country's environmental-assessment law mentions data centers; projects are assessed, if at all, because of their diesel back-up generators or their size. Water is fought over wherever the climate is hot or dry, and electricity everywhere. As the world warms, many sites shift into a different climate, summers get drier, and the energy needed to keep servers cool rises by about 40% at 4 degrees C of warming, far less with water-free cooling. I propose approving data centers on a water budget tested against future climate, on measured performance rather than promises, and with a duty to give back in water-short basins.

*Extended text of my AGU26 poster in the session "Data Centers, AI, and the Environment". Michał Brennek, Institute of Geophysics, Polish Academy of Sciences, Department of Atmospheric Physics.*
{: style="clear: both"}

The abstract above was written in October 2026. The extended text below carries the final counts of December 2026, after the conflict inventory was re-checked and extended: 120 conflicts in 32 countries. Where the two differ, the December counts apply.

## Key findings

A data center is approved in one climate and operates in another. I collected 120 siting conflicts in 32 countries and described the climate of 77 contested sites in four layers: climate type, basin water stress, warming of 1.5 to 4 degrees C, and thirty years of hourly weather.

- No national environmental-assessment law names data centers. None of the 32 instruments adopted since 2025 tests a site against future climate.
- Water is contested at 17 of 19 tropical and arid sites and at 40 of 96 others. Electricity is contested in every climate type.
- With warming, free cooling shrinks by a median 1338 hours a year at +4 degrees C. Cooling electricity rises by 43%, or by 21% with closed-loop cooling.
- A screening test built on basin water stress alone passed a site whose basin had severe drought in 7 of the last 10 years. With the open drought record and the neighboring basins included, 11 of 77 sites can go, 27 must adapt and 39 should be reconsidered.
- I propose a seven-step approval tested over the site's lifetime, with a matching list of questions for the neighbors.

## 1. Problem

Data centers go where power, fiber and land are available and where governments promise "innovation" a fast track. Water and climate come late, if at all.

### 1.1 The build-out

Data centers used 360 TWh of electricity in 2023, 416 TWh in 2024 and 485 TWh in 2025. The International Energy Agency's central case is 945 TWh in 2030 and about 1200 TWh in 2035, with installed capacity rising from 97 GW in 2024 to 226 GW in 2030. Half of that electricity stays fossil: coal and gas supplied 56% in 2024 and are projected at 52% in 2030, while emissions grow from 180 to about 320 million tonnes of CO2 a year. That is under 1% of global emissions, but it is concentrated in few places.

![Electricity used by data centers and its sources]({{ '/assets/images/datacenter-climatology/fig5_electricity.png' | relative_url }})
*Figure 1. Electricity used by data centers, and where it comes from. Source: IEA 2025, 2026.*

### 1.2 One prompt is not one prompt

The demand behind the build-out is changing in kind. Published figures for a text answer cluster around a third of a watt-hour. Long reasoning answers take roughly ten times as much. An agent that writes and tests code makes about a dozen model calls for one typed request.

| Kind of use | Electricity per prompt | CO2 at the average US grid | Prompts with the CO2 of one liter of gasoline |
|---|---|---|---|
| Text answer | 0.24-0.34 Wh | 0.08-0.12 g | 20 000-28 000 |
| Reasoning answer | 2-7 Wh | 0.8-2.5 g | 950-3100 |
| Coding agent task | 60-290 Wh | 21-100 g | 23-110 |

The text figures are Google's median Gemini prompt (0.24 Wh) and OpenAI's average ChatGPT query (0.34 Wh); a Microsoft study in *Joule* finds a median of 0.31 Wh and puts reasoning answers at 2.15 to 7.05 Wh (interquartile range, median 3.91 Wh). The agent figure is one careful estimate from a user's own logs, about 150 Wh per request; a laboratory measurement with an open model gives 348 Wh per agent query. CO2 is counted at the average United States grid, 0.350 kg per kWh; a liter of gasoline emits 2.35 kg when burned.

I found no published water figure for reasoning or agent tasks.

![Electricity for one prompt]({{ '/assets/images/datacenter-climatology/fig9_prompt_energy.png' | relative_url }})
*Figure 2. Electricity per prompt for three kinds of use, on a logarithmic axis. The agent figure is an estimate from one user's logs, not a measurement.*

### 1.3 The law does not see the building

I reviewed 38 legal systems: the 32 countries with documented conflicts and six large build-outs without them. In law in force on 30 November 2026, no national environmental-assessment annex names data centers. A project is reviewed, if at all, as a set of backup generators or as a large site.

Some rules below or beside the national assessment law do name them. Scotland has required an assessment report for every data center above 50 MW since September 2026. New South Wales adopted data-center guidelines and planning rules in August 2026. Kenya's communications regulator issued assessment guidelines for ICT projects in 2025 that list data centers. Austria has a draft that would add a data-center category to its assessment law, reported at 100 MW.

Since January 2025, 32 new instruments have been adopted or have entered into force: 16 make approval faster, 11 make it stricter, 5 do both. None tests the site against future climate. England's draft national policy for data centers, open for consultation until January 2027, would ask for adaptation to the most severe credible climate scenario.

So far only a court has asked for it. In February 2024 Chile's Second Environmental Court sent the approval of Google's Cerrillos data center back, so that its draw on the aquifer would be assessed under climate change. What happened next is instructive. The company dropped the water-cooled design and refiled an air-cooled one. In October 2026, according to press reports, the environmental service ruled that the new design needs no environmental assessment.

### 1.4 The costs land locally

The revenue of a data center leaves town. The water use, the night noise of cooling fans, the diesel generators and the grid works stay. The median contested site has 5800 people within 1 km, the range of noise, and 690 000 within 20 km, the range of shared water and power.

### 1.5 Two questions

Was the local climate, present or future, part of the decision? And can a simple test, built on open data and repeatable by anyone, put it there?

## 2. Data

| Layer | Source | What it gives |
|---|---|---|
| Conflicts | Author's inventory, re-checked 1 December 2026 | 120 records in 32 countries: issue, actors, outcome, sources; 115 mapped |
| New law | Author's law scan, 1 December 2026 | Instruments since January 2025, by direction |
| Data-center locations | OpenStreetMap, PeeringDB, Epoch AI, Data Center Map | 12 166 sites, weighted to national counts |
| Climate type | Köppen-Geiger maps (Rubel et al. 2017; Beck et al. 2023) | Type today and in 2041-2070 |
| Basin water stress | WRI Aqueduct 4.0 | Withdrawals over supply, today and 2050, three scenarios |
| Warming | IPCC WG1 Atlas, CMIP6 | Regional change at +1.5, +2, +3, +4 degrees C |
| Weather | Copernicus ERA5, hourly, 1991-2020 | Temperature, humidity, rain at each site |
| Drought | SPEI Global Drought Monitor and SPEIbase v2.11 (CSIC) | 12-month drought index, 1991 to July 2026 |
| Basins | HydroBASINS level 6 | Outlines and neighbors; the units Aqueduct uses |
| People | Wang, Meng and Long 2022 | Population within 1 km and 20 km |

**The inventory.** It began in October 2026 with 84 records in 30 countries. The December refresh re-checked them against current sources, changed the outcome of 14 and added 36 records, bringing in Canada and Italy. Each record holds the project, the actors, the issues raised, the outcome with its date, and the sources.

**The 77 sites.** The climate description covers 77 sites of the October set. The newer sites still have to pass through the climate scripts.

**Where data centers stand.** Three quarters of the mapped data centers stand in temperate climates, 12% in continental, 8% in tropical and 5% in arid ones. Two thirds (68%) lie between 35 and 55 degrees N.

![Where data centers are, on climate types]({{ '/assets/images/datacenter-climatology/fig6_map_climate.png' | relative_url }})
*Figure 3. Upper map of the poster: data centers per hexagon on Köppen-Geiger climate types, with the climatology of the contested sites.*

## 3. Methods

### 3.1 Coding the conflicts

Each record carries six yes-or-no flags: water, electricity, noise, air, land and procedure. For the map each site is counted once, under its first issue in this order: water, power and grid, noise and air, land and procedure. Outcomes are grouped into five classes: still open; stopped (refused, withdrawn or annulled by a court); changed (approved with conditions, redesigned or moved); paused; approved as filed.

### 3.2 Cooling in a warmer world

For each site the hourly ERA5 record of 1991-2020 is shifted by the regional, seasonal CMIP6 warming at +1.5, +2, +3 and +4 degrees C. Dew point is shifted by the same amount. Every hour then falls into one of three modes.

1. **Free cooling.** Outside air is at most 25.5 degrees C with a dew point of at most 15 degrees C, which keeps the server inlet at the recommended 27 degrees C or below. Only fans run: 0.05 kW per kW of servers.
2. **Evaporative assist.** Above that, while the wet-bulb temperature is at most 21 degrees C. Fans, pumps and spray take 0.08 kW per kW, and water evaporates.
3. **Chillers.** Otherwise. The chiller's coefficient of performance falls with outside temperature, from 5.8 at 0 degrees C to 2.7 at 41 degrees C (Depoorter et al. 2015).

The closed-loop design has no second mode. Dry coolers carry a warm-water loop up to 30 degrees C outside; chillers take over above. It evaporates no water.

Heat for the neighbors is counted as hours above 29 degrees C and nights above 20 degrees C. Results are medians across sites unless stated.

### 3.3 The local water balance

Annual rain minus potential evaporation, from ERA5, today and at each warming level.

### 3.4 The drought record

Drought is measured with the 12-month Standardized Precipitation-Evapotranspiration Index (SPEI). A month is in severe drought at -1.5 or below, which covers about 7% of months in the reference period by construction. For each HydroBASINS level-6 basin the index is averaged over the grid cells whose centers lie inside it. A year counts as a drought year if any of its months is severe. Neighbors are basins that share a border with the site's basin.

The test uses the Global Drought Monitor, which runs to July 2026; the last 10 years are 2017-2026. SPEIbase, which its authors recommend for long-term analysis, ends in December 2024 and serves as a check.

### 3.5 The climate test

Each site gets one of three verdicts.

- **Can go**, if all four hold: the river basin stays below high water stress today and in 2050 under all three Aqueduct scenarios; supply is steady from year to year (Aqueduct's interannual variability below "medium-high"); rain still covers potential evaporation at +2 degrees C; and outside air cools the servers at least half the year at +2 degrees C.
- **Reconsider**, if any holds in the site's basin or a neighboring one: extremely high basin stress today or in every 2050 scenario; severe drought in at least 5 of the last 10 years; or a shortage confirmed by a utility or public body.
- **Must adapt**: everything in between.

"Reconsider" does not mean "forbid". It means the project should not proceed as filed.

### 3.6 Statistics

Shares of sites where water is contested are compared between groups with two-sided Fisher's exact tests, treating sites as independent.

## 4. Results

### 4.1 What the conflicts are about

Counting each of the 115 mapped sites once, water comes first at 57, power and the grid at 28, land and procedure at 17, noise and air at 13. Sites often raise more than one issue: land is raised at 71, electricity at 65, procedure at 48, noise at 39 and air at 25. Water and electricity are raised together at 37.

Of the 115 mapped conflicts, 38 are still open, 28 projects were stopped, 23 were changed, 17 are paused and 9 were approved as filed. The other five records are not mapped; national or regional pauses in the Netherlands, Denmark and Taiwan are among them.

Water sorts by climate. It is contested at 17 of 19 tropical and arid sites, and at 40 of 96 temperate and continental ones (p < 0.001). Electricity is contested in every climate type.

![Main issues, and water by climate]({{ '/assets/images/datacenter-climatology/fig4_conflicts.png' | relative_url }})
*Figure 4. Main issue of each conflict, and the share of sites where water is contested.*

![Geography of the conflicts]({{ '/assets/images/datacenter-climatology/fig7_map_conflicts.png' | relative_url }})
*Figure 5. Lower map of the poster: conflicts by main issue, countries by the direction of new law, and the three case studies.*

### 4.2 The climate moves under the sites

- 20 of 77 sites change Köppen-Geiger zone by 2041-2070 (SSP2-4.5).
- Sites in basins that withdraw over 40% of their supply rise from 21 to 27 by 2050; water is already contested at 15 of the 21.
- Summer rain over West-Central Europe falls by 6% at 2 degrees C and by 16% at 4 degrees C.
- Nights above 20 degrees C, when windows are open and cooling runs at full speed, rise on average from 33 to 73 a year at temperate sites and from 27 to 68 at continental ones by +4 degrees C.

### 4.3 Cooling gets harder, and the choice of technology matters

Free cooling is lost everywhere: a median 534 hours a year at +2 degrees C and 1338 hours at +4 degrees C. Cooling electricity rises by a median 14% at +2 degrees C and 43% at +4 degrees C. With closed-loop dry cooling the rise is 5% and 21%.

In absolute terms the two designs cross.

| Cooling electricity, kWh per kW of servers a year (median of 77 sites) | Today | +1.5 degrees C | +2 degrees C | +3 degrees C | +4 degrees C |
|---|---|---|---|---|---|
| Evaporative-assisted | 576 | 658 | 716 | 835 | 949 |
| Closed loop, no water | 640 | 659 | 679 | 723 | 773 |

Under today's climate the closed-loop design costs 11% more electricity. At +1.5 degrees C the two are level. At +4 degrees C the closed loop uses 19% less, and it takes no water from the town.

![Free cooling and cooling electricity against warming]({{ '/assets/images/datacenter-climatology/fig3_cooling_warmer_world.png' | relative_url }})
*Figure 6. Left: hours of free cooling by climate type. Right: change in cooling electricity, median of 77 sites.*

### 4.4 A water test that passed the wrong site

The first version of the test read one number: Aqueduct's basin water stress. It let 40 of 77 sites through, Piaseczno near Warsaw among them, although its utility already asks residents to curb their water use at peak times.

The number was not an error. Aqueduct reports that 2.2% of the available supply is withdrawn in Piaseczno's basin, almost the same as in northern Finland (2.3%). Three properties of the indicator explain it.

- **Scale.** Supply is the renewable water available to a basin, including everything that flows in from upstream. On the main stem of the Vistula that is the whole river. The data center would draw from a municipal network.
- **Time.** The figure is a long-term mean. Rationing is a matter of hot days and peak hours.
- **Purpose.** Aqueduct's authors say that the model "is limited in its local precision" and recommend local data for local assessments.

Three additions changed the picture.

1. **Steady supply and the local balance.** Requiring a steady supply and rain that covers evaporation at +2 degrees C cut "can go" from 40 to 24. Piaseczno fell to "must adapt": its supply varies from year to year, and its water balance turns negative at +2 degrees C.
2. **The drought record.** In Piaseczno's basin, 7 of the last 10 years brought severe drought. The basin counted 4 severe months in 1991-2005 and 38 since 2011, and stood at -1.78 in July 2026.
3. **Neighbors.** A site is judged with the basins around it, because water problems do not stop at a divide. Of the 36 sites flagged by drought, 10 are flagged through a neighboring basin alone.

The test now on the poster gives 11 sites that can go, 27 that must adapt and 39 to reconsider. Extreme basin stress accounts for 11 of the 39, the drought record for 36, a confirmed shortage for 6; the triggers overlap. Without the drought record, 23 of the 39 would not be flagged at all.

![Four versions of the water test]({{ '/assets/images/datacenter-climatology/fig1_water_test_versions.png' | relative_url }})
*Figure 7. The verdict depends on what the test is allowed to see.*

| Climate type | Can go | Must adapt | Reconsider |
|---|---|---|---|
| Tropical | 0 | 5 | 1 |
| Arid | 0 | 0 | 7 |
| Temperate | 10 | 13 | 21 |
| Continental | 1 | 9 | 10 |
| All 77 | 11 | 27 | 39 |

![The climate test by climate type]({{ '/assets/images/datacenter-climatology/fig8_test_by_climate.png' | relative_url }})
*Figure 8. Verdicts by climate type. Every arid site is one to reconsider; the temperate sites split three ways.*

**Who passes.** The eleven sites that can go are five in Ireland (three in Clondalkin, Blanchardstown, Athenry), two in Japan (Akishima, Nagareyama), one in New Zealand (Makarewa) and three in the United States (Southaven, Seattle, Cleveland). Passing is a statement about water and cooling only. All five Irish sites are contested over electricity.

**Who does not.** The 39 sites to reconsider lie in 19 countries: six in the United States, five in the Netherlands, four in South Korea, three each in Poland and Germany. Among the 27 sites that must adapt, rain no longer covers evaporation at +2 degrees C at 15, supply is unsteady at 11, basin stress reaches "high" at 9, and free cooling falls under half the year at 7; the reasons overlap.

**Does the test follow the conflicts?** Partly. Water is contested at 3 of the 11 sites that can go, at 14 of the 27 that must adapt and at 22 of the 39 to reconsider.

**The drought signal is broad.** In July 2026, 27 of the 77 basins were in severe drought. Summed over the 77 sites, severe-drought months number 878 in 1991-2005 and 1646 from 2011 to July 2026, two windows of almost equal length. At 44 sites the later window has more.

**How firm is the threshold?** The table gives the number of sites to reconsider, out of 77, for different thresholds and for both drought records.

| Drought years asked for, of the last 10 | SPEIbase, 2015-2024, grid cell at the site | Drought monitor, 2017-2026, basin mean |
|---|---|---|
| 4 | 39 | 54 |
| 5 (used) | 33 | 39 |
| 6 | 29 | 39 |
| 7 | 28 | 33 |

On the record used for the poster, five and six years give the same result. The columns differ in three ways: the product, the ten years covered and the sampling (grid cell or basin mean). Where the two products overlap they agree: on 2015-2024, read at the grid cell of each site, they average 2.9 and 3.0 drought years, with 21 and 19 sites at five or more, though single sites differ by up to two years.

**Can news replace the record?** I also tried a list of shortages taken from the conflict records. Of the eight entries that decided a verdict, sources bore out three, partly supported three and did not support two, which described preventive measures. The open drought record applies one yardstick to every site; the confirmed list is kept only as a third trigger.

### 4.5 Three cases, the same gap

| | Piaseczno, Poland | Muhos and Kajaani, Finland | Tucson, Arizona |
|---|---|---|---|
| Climate type, 2050s | Dfb -> Cfb | Dfc -> Dfb | BSh, unchanged |
| Basin water stress | low (2.2%) | low (2.3%) | extremely high |
| Variability of supply from year to year | medium-high | low-medium | high |
| Drought years, 2017-2026 | 7 of 10 | 5 of 10 | 6 of 10 |
| Severe months, 1991-2005 -> since 2011 | 4 -> 38 | 12 -> 26 | 13 -> 53 |
| Drought index, July 2026 | -1.78 | -1.54 | -1.92 |
| Rain minus evaporation, mm a year (today -> +2 -> +4 degrees C) | +2 -> -40 -> -113 | +240 -> +237 -> +228 | -1423 -> -1487 -> -1589 |
| Free cooling, % of year (today -> +2 -> +4 degrees C) | 91 -> 84 -> 72 | 97 -> 95 -> 88 | 67 -> 62 -> 55 |
| Cooling electricity at +2, +4 degrees C | +12%, +50% | +3%, +13% | +25%, +61% |
| Hours above 29 degrees C (today -> +4 degrees C) | 53 -> 343 | 2 -> 37 | 1264 -> 2259 |
| Nights above 20 degrees C (today -> +4 degrees C) | 1 -> 26 | 0 -> 2 | 85 -> 134 |
| People within 1 km / 20 km | 7300 / 1.7 million | 100 / 17 000 | 2 / 300 000 |
| Climate test | reconsider | reconsider | reconsider |

*The two Finnish sites share one basin. Site values in the Finnish column are those of Muhos; Kajaani differs little, except for fewer people within 20 km (3700). Rain is from ERA5.*

**Piaseczno, Poland.** A full environmental review in 2024 covered 49 diesel backup generators (118.6 MW) and never examined local water; the mayor confirmed this in writing in September 2026. The site is supplied from the municipal network, with a cap of 286 cubic meters a day. The neighboring municipality's utility asked residents on 1 July 2026 to limit watering because of drought and pressure drops. Works continue while the amended building permit is under a legality check.

**Muhos and Kajaani, Finland.** Google's sites were reviewed only because of their backup generators. About 330 hectares were felled or prepared before the assessment was finished; work has been suspended since October 2026 until it is. Basin stress is low and free cooling still covers 88% of the year at +4 degrees C, yet the basin had severe drought in 5 of the last 10 years, with a neighboring basin at 6.

**Project Blue, Tucson, Arizona.** No impact assessment was required. The city refused annexation and water; the project turned to air cooling, and the conflict moved into electricity, where the state's Attorney General challenges the power contract.

![Drought since 1991 at the three cases]({{ '/assets/images/datacenter-climatology/fig2_drought_three_cases.png' | relative_url }})
*Figure 9. Twelve-month drought index at the grid cells nearest the three sites. Titles give the basin means used in the test.*

## 5. Discussion

### 5.1 Global indicators answer a different question

Basin water stress answers "how much of this river system is already used?". A community asks "will there be water in my tap on a hot evening in a dry year?". The first can be low while the second is already no. A screening test has to carry both: a chronic indicator for the basin and an event record for drought. Neither sees the waterworks, which is why the approval process needs a local step on documents.

### 5.2 The conflict moves, it does not end

Three projects in the inventory answered a water conflict by switching to air cooling: Tucson, Cerrillos near Santiago, and Talavera de la Reina in Spain. The switch removes the draw on the town's water. Under today's climate it also adds electricity, 11% in the model above. In Cerrillos the new design was then reported exempt from assessment; in Tucson none had been required. A redesign is a good outcome only if the review follows it.

### 5.3 Heat and drought also reach the grid

Water and power are not separate risks. On 10 August 2015 Poland's grid operator imposed the highest stage of supply restrictions from 10:00 to 17:00, citing the heat wave, low rivers and trouble cooling power plants. Under Polish rules such restrictions fall on sites contracted for 300 kW or more. Households, hospitals and transport are protected; data centers are not named among the protected.

A large campus answers with backup diesel. The Piaseczno permit allows 49 generators with tanks of up to 1280 cubic meters. At full load they would burn about 22 600 liters an hour and emit about 61 tonnes of CO2 an hour; the tanks last about 57 hours.

### 5.4 My own data were too wet

ERA5 gives Piaseczno 706 mm of rain a year; the IMGW station normal for Warsaw is 549.7 mm. With gauge rain, the local water balance is not near zero but about 150 mm a year in deficit. Reanalysis rain should be checked against gauges before it enters a water budget.

### 5.5 What the test is and is not

The climate test is a first screen that anyone can repeat with open data. It is not a permit decision. Its value is in the order of the questions: it asks about water and drought before the site is cleared, not after.

It is also sensitive to recent months. The Finnish sites passed on the record to December 2024, with 2 drought years in 10. On the record to July 2026 they are sites to reconsider: at Muhos, 13 of the 19 months since January 2025 were in severe drought. A permit lasts decades, so the test should be rerun at each stage of approval.

## 6. Recommendations

### 6.1 Approval in seven steps, tested over the site's lifetime

| Step | The authority | The neighbors should ask |
|---|---|---|
| 1. Trigger | Every large data center gets a full review. Nothing is cleared or built before the decision. | How big is it at full build: megawatts, water per day, generators, land? |
| 2. Lifetime | Judge the whole campus over the 30 years it will run. To stay longer, it is tested again, for up to 4 degrees C. | Who runs it in 30 years, and who removes it? Is there a bond for the clean-up? |
| 3. Water budget | Count what the water source can give in a dry year, and everyone who already depends on it. | Where does its water come from in a dry summer, and who is cut first? |
| 4. Scenarios | Test three futures: mild, likely and severe. | What are the site's water, noise and power numbers at +2, +3 and +4 degrees C? |
| 5. Power and carbon | Count the real emissions of its electricity, hour by hour. The dirtier the power, the harder the approval. | Who pays for the new lines? Who is switched off first in a shortage? How often will the diesels run? |
| 6. Neighbors | Check noise on hot nights, when cooling runs flat out and windows are open. Also heat and generator fumes. | How loud is it at my window on a hot night? Who measures, and what if it is too loud? |
| 7. Permit and price | Set limits, measure them, publish them. Water in dry basins and carbon carry a price. | What does the town get each year, and what does it give? |

### 6.2 A boost for sites that give back

A project moves up the queue when it recycles or stores water, brings new clean power or heats homes with its waste heat. Closed-loop cooling, heat reuse and hourly clean power are in use today.

### 6.3 Count who pays

A screening ledger per megawatt of servers puts the operator's saving at EUR 18-96 thousand a year, against EUR 1.2-5.1 million a year of water, noise and unpriced CO2 left to others in Poland. It assumes full load, a power usage effectiveness of 1.2, the 2025 grid and public carbon values net of the emissions-trading price; it is a screening estimate, not a cost-benefit analysis.

### 6.4 A water check a community can repeat

1. Find the site's river basin and the basins that touch it (HydroBASINS level 6).
2. Read the basin's water stress today and in 2050 (Aqueduct). High stress is a warning; low stress is not a pass.
3. Read the 12-month drought index for the basin and its neighbors. Count the years, of the last 10, with a month at -1.5 or below. Five or more is a reason to reconsider.
4. Ask the water utility for its restriction notices of the last summers, and the project for its water use on the peak day.
5. Check the rain figure in the project's documents against the nearest gauge.
6. Put the seven questions of 6.1 to the authority, in writing.

Steps 1 and 3 run from one script on open data; step 2 is a lookup in Aqueduct's public data.

### 6.5 Use the drought record, not only the basin average

The open data exist for every site on Earth. A permit that ignores them is written for a climate that is already gone.

## 7. Limits

- **The inventory covers contested sites; it is not a sample of all data centers.** It records sites where a dispute was documented. Sites built without one are absent, so its shares describe conflicts, not data centers in general.
- **The climate layers cover 77 sites of the October inventory, not all 120.** The sites added in December have not been through the climate scripts. Every climate result and every verdict of the test therefore rests on 77 sites.
- **The climate test is a first screen. It does not replace a check of the local waterworks and the power mix.** It reads open data on basins, drought and weather, and sees neither the waterworks nor the grid. A "can go" verdict is a statement about water and cooling only.
- **The drought index for 2025-2026 rests on preliminary rain data and a temperature-only evaporation formula, and may be revised.** These are the months that moved the Finnish sites from "can go" to "reconsider". The verdict rests on 2025 and 2026, the two preliminary years; it would change only if a revision took both out of severe drought, at the site's basin and its neighbor.
- **The threshold of five drought years in ten is a choice.** Nothing in the data singles out five. On the record used here, asking for four years gives 54 sites to reconsider, six gives 39 and seven gives 33 (section 4.4).
- **ERA5 rain is wetter than gauges in central Poland; the same may hold elsewhere.** ERA5 gives Piaseczno 706 mm a year against 549.7 mm at the Warsaw gauge, which turns a balance near zero into a deficit of about 150 mm. This text compares the two at Piaseczno only, so the water balances of the other sites carry the same open question.
- **The cooling model is generic: one efficiency curve and fixed thresholds for every site.** Every site gets the same chiller curve and the same temperature limits, whatever is built there. The model ranks sites and designs under warming; it does not predict the bill of a given building.
- **Data-center locations are a provisional open-data snapshot.** The 12 166 locations come from four open sources and are weighted to national counts. Read the map as the pattern of where data centers stand, not as a census.
- **The per-prompt figure for agents comes from one user's logs and one laboratory study.** The range of 60 to 290 Wh rests on about 150 Wh from the logs and 348 Wh from the laboratory measurement with an open model. Text answers have vendor figures behind them; I found none for agent tasks.
- **The ledger in 6.3 is a screening estimate.** It assumes full load, a power usage effectiveness of 1.2, the 2025 grid and public carbon values net of the emissions-trading price. It shows the order of magnitude of who pays; it is not a cost-benefit analysis.

## 8. Data and sources

Open data used here:

- [WRI Aqueduct 4.0, data FAQ](https://github.com/wri/Aqueduct40/blob/master/data_FAQ.md)
- [HydroBASINS (HydroSHEDS)](https://www.hydrosheds.org/products/hydrobasins)
- [SPEI Global Drought Monitor (CSIC)](https://spei.csic.es/map/maps.html) and [SPEIbase](https://spei.csic.es/database.html)
- [IMGW-PIB climate normals 1991-2020](https://klimat.imgw.pl/pl/climate-normals/OPAD_SUMA)
- [EPA eGRID summary data](https://www.epa.gov/egrid/summary-data)
- [IEA, Key Questions on Energy and AI](https://iea.blob.core.windows.net/assets/3179f7f8-01f6-4dd6-bffa-c9f7b73f1dc9/KeyQuestionsonEnergyandAI.pdf)

Studies and records cited:

- [Oviedo et al., Energy use of AI inference, *Joule* 2026 (preprint)](https://arxiv.org/abs/2509.20241v1), doi 10.1016/j.joule.2026.102430
- [Hausfather, The real energy use of agentic AI, 2026](https://www.theclimatebrink.com/p/the-real-energy-use-of-agentic-ai)
- [KAIST, the hidden energy cost of AI agents, IEEE HPCA 2026](https://news.kaist.ac.kr/newsen/html/news/?mode=V&mng_no=64090)
- [Konstancin-Jeziorna utility notice, 1 July 2026](https://www.konstancinjeziorna.pl/print/pdf/node/7038)
- [Scottish Government, direction on environmental assessment of data centers above 50 MW, 2026](https://www.gov.scot/publications/chief-planner-letter-eia-direction-on-data-centres/)
- [UK Government, draft National Policy Statement for Data Centres, 2026](https://www.gov.uk/government/consultations/draft-national-policy-statement-for-data-centres)
- Depoorter et al. 2015, *Applied Energy* 140 (chiller efficiency, as tabulated in Petrovic et al. 2020, *Energy* 194)
- Polish regulation on restrictions of electricity supply, Dz.U. 2021 poz. 2209
- Copernicus ERA5 (Hersbach et al. 2020); IPCC WG1 Interactive Atlas (Iturbide et al. 2020); Köppen-Geiger maps (Rubel et al. 2017; Beck et al. 2023); gridded population (Wang, Meng and Long 2022); IEA, *Energy and AI* (2025).

The poster, the scripts and the site tables are available on request: mbrennek@igf.edu.pl
