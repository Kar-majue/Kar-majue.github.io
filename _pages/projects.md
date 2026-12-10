---
layout: page
title: projects
permalink: /projects/
nav: true
nav_order: 3
---

An overview of my research projects.

<div class="card mt-4">
<div class="card-body" markdown="1">

## Population Estimation and Simulation under Demographic Decline

{% include figure.html path="assets/img/projects/population-framework.svg" title="Project framework" class="img-fluid rounded z-depth-1 mx-auto d-block" %}

Japan is experiencing sustained population decline and rapid aging, yet the population data available for planning remains surprisingly coarse: forecasts are published at the municipal level, and household composition is known only in aggregate. Compact-city policies — location normalization plans, infrastructure consolidation, vacant-house measures — cannot be evaluated with averages. This project builds the missing disaggregated layer.

We work at four levels. First, we **understand** the structure of shrinkage: our studies of Japan's city-size distribution show that shrinking cities are not local failures but a systemic outcome of urbanization itself — an "urban growth divide" in which large cities keep growing while smaller ones contract, amplified by demographic decline. Second, we **estimate** who lives where: by reconstructing housing inventories and allocating households through choice-based models, we generate dwelling-level synthetic populations from unlinked urban data. Third, we **simulate** what comes next: household-level agent-based microsimulation forecasts how population distribution, vacant houses, and disappearing villages evolve, providing an evidence base for evaluating compact-city policy before it is implemented. Fourth, we **apply** the estimated population data to research across domains — including mobility analysis and urban planning — wherever fine-grained population distribution is the missing input.


**Selected publications**

- Zhang, X., **Ma, J.**, & Sekimoto, Y. (2026). Dwelling-Level Synthetic Populations from Unlinked Urban Data: Housing Inventory Reconstruction and Choice-Based Household Allocation in Tokyo. *IEEE International Conference on Big Data (BigData)*, Special Session on Neo Urban Metabolism.
- Xu, X., **Ma, J.**, Sho, K., & Seta, F. (2025). [Urban Growth Divides: The inevitable structure of shrinking cities in urbanization evolution](https://doi.org/10.1016/j.cities.2024.105638). *Cities*, 158, 105638.
- Xu, X., **Ma, J.**, Sho, K., & Seta, F. (2024). [Are East Asian "shrinking cities" falling into a loop? Insights from the interplay between population decline and metropolitan concentration in Japan](https://doi.org/10.1016/j.cities.2024.105445). *Cities*, 155, 105445.
- Kajiwara, K., **Ma, J.**, Seto, T., Sekimoto, Y., Ogawa, Y., & Omata, H. (2022). [Development of current estimated household data and agent-based simulation of the future population distribution of households in Japan](https://doi.org/10.1016/j.compenvurbsys.2022.101873). *Computers, Environment and Urban Systems*, 98, 101873.

<p style="color: #B509AC !important; font-weight: bold;"><em>* We welcome research assistants interested in this topic — please feel free to <a href="mailto:majue@csis.u-tokyo.ac.jp" style="color: #B509AC !important; text-decoration: underline;">contact me</a>.</em></p>

</div>
</div>

<div class="card mt-4">
<div class="card-body" markdown="1">

## Mobility Analytics and Digital Twins with People-Flow Data

{% include figure.html path="assets/img/projects/mobility-framework.svg" title="Project framework" class="img-fluid rounded z-depth-1 mx-auto d-block" %}

Cities generate continuous traces of how people move — GPS trajectories, mobile app usage, transit records — but turning these traces into planning evidence requires care: observed data are biased samples, and future policies cannot be observed at all. This project works on both sides of that gap, combining analytics of real mobility data with synthetic people-flow simulation.

First, we **sense** how people move: mining GPS and mobility survey data to classify activities, identify consumer behaviour, link urban morphology to human activity patterns, and forecast tourism demand. Second, we **analyze** who benefits and who is exposed: mobility-based measures of real accessibility, urban segregation, and socioeconomic disparities in heat exposure reveal how transport systems distribute opportunities and risks unevenly. Third, we build mobility **digital twins** for decisions that have not happened yet: using [pseudo people flow data](https://pflow.csis.u-tokyo.ac.jp/home/) — synthetic, privacy-preserving population movement — together with GTFS transit schedules, our [MyCityMobility platform](https://mcm.mycityforecast.net/) evaluates public transport scenarios, supporting planning under depopulation and aging where service cuts and redesigns must be tested before they are implemented.


**Selected publications**

- **Ma, J.**, Sun, C., Garcia Gabilondo, S., Torbjörnsson, C., Guo, Q., Shibuya, Y., & Sekimoto, Y. (2026). [Socioeconomic Disparities in Heat Exposure in India: A Mobility-Based Analysis](https://doi.org/10.1016/j.scs.2026.107437). *Sustainable Cities and Society*.
- **Ma, J.**, Pang, Y., Omata, H., & Sekimoto, Y. (2026). MyCityMobility: A Scenario-Based Public Transport Evaluation Platform with GTFS and Synthetic People Flow. *ACM SIGSPATIAL*.
- Fu, J., Zhong, Z., Wang, X., **Ma, J.**, & Sekimoto, Y. (2025). [Linking Urban Morphology and Human Activity Patterns: An Empirical Study Based on Mobility Survey Data from the Paris Region](https://doi.org/10.1109/BigData66926.2025.11402166). *IEEE International Conference on Big Data (BigData)*.
- Chen, K., **Ma, J.**, Zhao, C., & Sekimoto, Y. (2025). Temporal Convolutional Network Forecasting of Tourism Demand Indicators Based on GPS Data: A Case Study in Japan. *NetMob*.

</div>
</div>

<div class="card mt-4">
<div class="card-body" markdown="1">

## Generative AI and Digital Twins for Urban Planning

{% include figure.html path="assets/img/projects/genai-framework.svg" title="Project framework" class="img-fluid rounded z-depth-1 mx-auto d-block" %}

Urban planning decisions depend on data that are scattered across news archives, planning documents, and incompatible databases, and on models that non-expert stakeholders cannot easily inspect. This project uses generative AI and digital-twin methods to close both gaps.

First, we **structure** unstructured urban data: large language models turn raw news archives into precise regional event data that can be linked to places and time. Second, we **build** the physical layer of the digital twin: predicting building height from footprints and urban planning information supplies the three-dimensional city model that simulation requires. Third, we support **decisions**: cost-and-effect simulation models and citizen-oriented planning tools let stakeholders compare compact-city and regional planning scenarios — population, administrative cost, visitors, and traffic — before implementation, making the planning process more transparent and participatory.

**Selected publications**

- Hovhannisyan, A., **Ma, J.**, & Sekimoto, Y. (2026). From Chaos to Structure: Building Precise Regional Event Data from Raw News Archives with Large Language Models. *IEEE International Conference on Big Data (BigData)*.
- **Ma, J.**, Zhao, C., Ogawa, Y., & Sekimoto, Y. (2025). [Predicting Building Height from Footprint and Urban Planning Information for Digital Twin Generation](https://doi.org/10.5194/isprs-archives-XLVIII-4-W15-2025-107-2025). *ISPRS Archives*, XLVIII-4/W15-2025, 107–112.
- **Ma, J.**, Shibuya, Y., Pang, Y., Omata, H., & Sekimoto, Y. (2024). [A cost-and-effect simulation model for compact city approaches: A case study in Japan](https://doi.org/10.1016/j.cities.2024.105212). *Cities*, 152, 105212.

</div>
</div>
