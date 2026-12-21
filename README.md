# HVAC Energy Analytics & Predictive Intelligence

![HVAC Energy Analytics and Predictive Intelligence — conceptual architectural illustration](assets/readme/hvac-hero.png)

> Turning building operational data into actionable intelligence for energy efficiency and occupant comfort.

![Tableau](https://img.shields.io/badge/Tableau-Analytics-1F477E?logo=tableau&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Status](https://img.shields.io/badge/Status-Research%20Prototype-64748B)

An award-winning applied research project developed by the Data Analytics program at Langara College in collaboration with **Langara Facilities and Prism Engineering**. The project combines building telemetry, spatial visualization and predictive modelling to support energy management in Building B and inform Langara's Net-Zero 2030 objectives.

**[Official research website](https://ai4hvac.notion.site/) · [Project video](https://youtu.be/9vXKoMCCj0o) · [Dashboard demonstration](https://youtu.be/Hm_bfI5oNlw)**

## Project Snapshot

- **Scope:** 5 air-handling units (AHUs) and 117 building zones
- **Analytics:** Building, equipment and room-level performance monitoring
- **Forecasting:** 60-minute historical input window → 15-minute supply-air temperature forecast
- **Model:** Hybrid convolutional neural network and long short-term memory (CNN–LSTM)
- **Recognition:** Innovation Award, Langara Applied Research Day 2025; First Prize, Present Around Vancouver 2025

## The Challenge

HVAC systems generate large volumes of operational measurements, but understanding where inefficiencies occur and why they recur requires connecting equipment behaviour, room conditions, schedules and spatial context. Conventional reactive control responds to deviations after they occur. Facilities teams need ways to identify patterns earlier, prioritize investigation and explore more proactive control strategies without compromising comfort.

## The Solution

The research team developed an interactive monitoring dashboard and investigated machine-learning forecasting as a foundation for predictive control. Together, these research components connect three complementary levels of decision support:

- **Descriptive:** Monitor temperature, airflow and equipment behaviour across building zones.
- **Diagnostic:** Compare actual temperatures against setpoints, locate deviations and examine their relationship with HVAC measurements over time.
- **Predictive:** Forecast short-term supply-air temperature changes and explore opportunities for proactive adjustment.

The aim is to support facilities professionals in assessing operating conditions and identifying potential energy-saving opportunities. The predictive control concept remains a research prototype; verified operational energy savings and production deployment are not established here.

## Dashboard Experience

<a href="https://youtu.be/Hm_bfI5oNlw"><img src="assets/readme/dashboard-video-cover.webp" alt="HVAC Monitoring Dashboard — watch the walkthrough" width="520"></a>

[Watch the interactive dashboard walkthrough](https://youtu.be/Hm_bfI5oNlw) to see how the spatial and time-based views work together.

### Building and Zone Monitoring

Interactive floor-plan heatmaps make temperature deviations visible in their physical context. Facilities teams can compare supply-air temperature with deviation from room setpoint, select a floor or time period, and identify zones that may require attention.

<p align="center"><img src="assets/readme/building-heatmap.jpg" alt="Actual Tableau dual heatmap for supply-air temperature and room temperature deviation" width="580"></p>

*Original dashboard view comparing supply-air temperature and temperature deviation at a selected hour.*

### Room-Level Diagnostics

Users can examine room temperature, supply-air temperature, setpoints, damper position and airflow over time. Detailed tooltips and hourly navigation help connect changes in thermal conditions with equipment behaviour.

<p align="center"><img src="assets/readme/room-detail.png" alt="Actual room-level dashboard with heatmaps and temperature, airflow and damper trends" width="720"></p>

*Original room-level dashboard export combining spatial and time-series analysis.*

### Operational Context

The Tableau workbook organizes the experience into overview, building heatmap, building detail and room-detail/schedule dashboards. The visualizations are designed to support investigation and communication rather than replace engineering judgment.

## System Architecture

The research integrates building-control measurements and spatial reference data for monitoring, with a parallel forecasting pathway using historical measurements and weather information.

```mermaid
flowchart TD
    A[Building controls and HVAC measurements] --> D[Data preparation and integration]
    B[Room coordinates and usage metadata] --> D
    C[Weather data] --> E[Historical forecasting inputs]
    D --> F[Tableau monitoring dashboard]
    D --> E
    F --> G[Spatial heatmaps and diagnostics]
    E --> H[CNN–LSTM model]
    H --> I[15-minute supply-air temperature forecast]
    G --> J[Facilities decision support]
    I --> J
```

*Conceptual research architecture; predictive control recommendations were explored as a future operational application.*

## Predictive Modelling

The hybrid CNN–LSTM approach uses a one-hour window of historical observations to forecast supply-air temperature over the next 15 minutes. Convolutional layers help extract patterns from input sequences, while LSTM layers model temporal dependencies. The research poster compares predicted and observed temperatures and discusses further refinement of the model.

See the [research poster and original project documentation](https://ai4hvac.notion.site/#1e0d0293edbb8026aad7f24fa25f3267) for the research methodology and reported findings.

## My Contributions

**Diego Ernesto Díaz Iturbe** — Data Analytics capstone team member

- Designed and developed interactive Tableau dashboards for building and room-level analytics.
- Developed spatial mapping and dynamic building heatmaps.
- Designed the user interface and visualization experience for facilities decision support.
- Contributed to the collaborative development of the CNN–LSTM predictive model.
- Prepared technical documentation and dashboard usage guidance.
- Presented the research and its applications to academic and professional audiences.

## Technology Stack

| Area | Technologies and methods |
| --- | --- |
| Data integration | PostgreSQL, CSV and Excel reference data |
| Visualization | Tableau, spatial heatmaps, time-series dashboards |
| Predictive modelling | Python, CNN–LSTM, short-horizon forecasting |
| Applied analytics | HVAC performance monitoring, anomaly investigation, energy management |

## Research Recognition

- **Innovation Award** — Langara Applied Research Day 2025
- **First Prize** — Present Around Vancouver 2025
- Research presentation — Langara Mini Conference 2025
- [Langara College news feature](https://langara.ca/news-and-events/langara-news/2025/20250422-bbuilding-ai-optimization.html)
- [Prism Engineering project recognition](https://www.linkedin.com/posts/prismengineeringlimited_energymanagement-ai-dataanalytics-activity-7328827912411930624-95x1)

## Research Team & Acknowledgments

Developed by Adam Jinghao Chen, Diego Ernesto Díaz Iturbe, Phuc Nguyen and Sandra Enubuzor under the guidance of instructor Monica Nguyen, with support from Langara College's Facilities Department and Prism Engineering. The research and its recognition are collective achievements.

## Repository Scope

This portfolio repository documents the research methodology, dashboard experience and my contribution. Original building telemetry, extracts, database connection details and the full packaged Tableau workbook are not redistributed. The original model training notebooks are not currently available in this repository. Accordingly, this is a research showcase rather than a fully reproducible implementation. The dashboard captures come from original project documentation; the banner is a conceptual illustration, not a photograph of Building B.

For full project context, visit the [official research website](https://ai4hvac.notion.site/).

---

[Portfolio](https://impactomex.wixsite.com/eportfolio) · [LinkedIn](https://linkedin.com/in/diaziturbe/)
