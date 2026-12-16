# Project 02 — Advanced Multimodal Transportation Modeling

[← Portfolio home](../README.md) · [Download the four-page technical portfolio (PDF)](docs/Advanced_Multimodal_Assignment_Portfolio.pdf?raw=true)

I reconstructed the Winnipeg teaching network in an independent **Bentley OpenPaths EMME 2026** database and used native Desktop and Modeller tools for static, scheduled, and crowded transit assignment and an independent space-time road assignment. The base network contains **154 traffic analysis zones, 1,047 nodes, 3,027 directional links, and 132 directional transit lines**.

## Completed scenarios

| Scenario | Assignment | Technical focus |
| --- | --- | --- |
| 1000 | Static SOLA and frequency-based Extended Transit Assignment | Established reference road and transit results and refined the SOLA relative gap. |
| 2000 | Schedule-Based Transit Assignment | Added BRT infrastructure and Express service, configured first departures and time-dependent demand, and reported results at five-minute intervals. |
| 3000 | Crowded transit — Default boarding congestion | Combined BPR in-vehicle crowding with the default boarding penalty and diagnosed extreme costs. |
| 3100 | Crowded transit — BPR Only | Isolated in-vehicle crowding by disabling the boarding congestion function. |
| 3200 | Crowded transit — Custom boarding congestion | Kept BPR and tested a custom boarding congestion term capped at 60 equivalent minutes. |
| 4000 | Space-Time Traffic Assignment | Applied three one-hour departure intervals and two clearance intervals, then compared 20- and 30-outer-iteration runs. |

## Selected findings

- **Static reference** — The SOLA relative gap fell from **0.02914% to 0.00998%**, with reported mean auto travel time of **14.86 minutes** in both runs. Frequency-based transit assigned all **18,210.55 modeled passenger trips**.
- **Scheduled transit** — Over 07:00–09:00, the model assigned **17,612.81 weighted trips** (96.72% of input) across **543 runs** (448 regular bus and 95 Express). Assigned trips averaged **34.39 minutes** of elapsed travel time. The **597.74 unassignable trips** had no feasible path under the uncrowded assignment settings.
- **Crowding diagnostics** — The Default boarding congestion penalty reached **999,999 equivalent minutes on 508 segments**. The stored Custom penalty reached its **60-equivalent-minute cap**. Relative to BPR Only at iteration 190, Custom at iteration 200 had **65.7% fewer over-capacity segments** and **88.5% lower excess segment volume**. Residual overload remained in all three treatments.
- **Space-time road assignment** — The run assigned **96.87% of 123,681.8 illustrative vehicle departures** by difference. Increasing the outer iterations from 20 to 30 reduced mean absolute link-volume change from **0.348 to 0.163**, a **53.2%** reduction, while CPU time rose from **43.04 to 67.83 seconds**.

## Portfolio previews

[![Schedule-based transit assignment results and a 3D EMME Scene showing modeled boardings and alightings](docs/images/portfolio-page-02.png)](docs/images/portfolio-page-02.png)

The EMME Scene shows modeled boarding and alighting activity at stops over the playback window. Basemap credits [© MapTiler](https://www.maptiler.com/copyright/) and [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

[![Crowded transit assignment comparison showing the capped boarding penalty, overload charts, and trip report](docs/images/portfolio-page-03.png)](docs/images/portfolio-page-03.png)

## Interpretation and limits

Demand is fixed and the teaching network is uncalibrated. The static and scheduled transit scenarios differ in network, service, and assignment settings. Scheduled transit and space-time road assignment were solved independently.

Crowded trip means cover assigned passengers only, and Default has a different assigned subset. Generalized cost comparisons are descriptive because the penalty function changes across treatments. The crowding experiments did not establish full convergence or hard capacity feasibility. The 3,872 unassigned STTA vehicles match scaled intrazonal demand in aggregate. The assignment totals do not verify arrivals within the modeled horizon.

**Author** · Vahed Barzegari
