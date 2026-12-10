---
layout: page
title: projects
permalink: /projects/
nav: true
nav_order: 3
---

An overview of my research projects. Each project links the questions I ask, the data and models I build, and the publications that came out of it. For the full list, see my [publications](/publications/).

<div class="card mt-4">
<div class="card-body" markdown="1">

## Population Estimation and Simulation under Demographic Decline

Japan is experiencing sustained population decline and rapid aging, yet the population data available for planning remains surprisingly coarse: forecasts are published at the municipal level, and household composition is known only in aggregate. Compact-city policies — location normalization plans, infrastructure consolidation, vacant-house measures — cannot be evaluated with averages. This project builds the missing disaggregated layer.

We work at four levels. First, we **understand** the structure of shrinkage: our studies of Japan's city-size distribution show that shrinking cities are not local failures but a systemic outcome of urbanization itself — an "urban growth divide" in which large cities keep growing while smaller ones contract, amplified by demographic decline. Second, we **estimate** who lives where: by reconstructing housing inventories and allocating households through choice-based models, we generate dwelling-level synthetic populations from unlinked urban data. Third, we **simulate** what comes next: household-level agent-based microsimulation forecasts how population distribution, vacant houses, and disappearing villages evolve, providing an evidence base for evaluating compact-city policy before it is implemented. Fourth, we **apply** the estimated population data to research across domains — including mobility analysis and urban planning — wherever fine-grained population distribution is the missing input.

{% include figure.html path="assets/img/projects/population-framework.svg" title="Project framework" class="img-fluid rounded z-depth-1 mx-auto d-block" %}

**Selected publications**

- Xu, X., **Ma, J.**, Sho, K., & Seta, F. (2025). [Urban Growth Divides: The inevitable structure of shrinking cities in urbanization evolution](https://doi.org/10.1016/j.cities.2024.105638). *Cities*, 158, 105638.
- Xu, X., **Ma, J.**, Sho, K., & Seta, F. (2024). [Are East Asian "shrinking cities" falling into a loop? Insights from the interplay between population decline and metropolitan concentration in Japan](https://doi.org/10.1016/j.cities.2024.105445). *Cities*, 155, 105445.
- Kajiwara, K., **Ma, J.**, Seto, T., Sekimoto, Y., Ogawa, Y., & Omata, H. (2022). [Development of current estimated household data and agent-based simulation of the future population distribution of households in Japan](https://doi.org/10.1016/j.compenvurbsys.2022.101873). *Computers, Environment and Urban Systems*, 98, 101873.
- Zhang, X., **Ma, J.**, & Sekimoto, Y. (2026). Dwelling-Level Synthetic Populations from Unlinked Urban Data: Housing Inventory Reconstruction and Choice-Based Household Allocation in Tokyo. *IEEE International Conference on Big Data (BigData)*, Special Session on Neo Urban Metabolism.

<p style="color: var(--global-theme-color);"><strong>We welcome research assistants interested in this topic — please feel free to <a href="mailto:majue@csis.u-tokyo.ac.jp" style="color: inherit; text-decoration: underline;">contact me</a>.</strong></p>

</div>
</div>

<div class="card mt-4">
<div class="card-body" markdown="1">

## Smart Mobility Analytics and Digital Twins with People-Flow Data

Cities generate continuous traces of how people move — GPS trajectories, mobile app usage, transit records — but turning these traces into planning evidence requires care: observed data are biased samples, and future policies cannot be observed at all. This project works on both sides of that gap, combining analytics of real mobility data with synthetic people-flow simulation.

First, we **sense** how people move: mining GPS and mobility survey data to classify activities, identify consumer behaviour, link urban morphology to human activity patterns, and forecast tourism demand. Second, we **analyze** who benefits and who is exposed: mobility-based measures of real accessibility, urban segregation, and socioeconomic disparities in heat exposure reveal how transport systems distribute opportunities and risks unevenly. Third, we build mobility **digital twins** for decisions that have not happened yet: using [pseudo people flow data](https://pflow.csis.u-tokyo.ac.jp/home/) — synthetic, privacy-preserving population movement — together with GTFS transit schedules, our [MyCityMobility platform](https://mcm.mycityforecast.net/) evaluates public transport scenarios, supporting planning under depopulation and aging where service cuts and redesigns must be tested before they are implemented.

{% include figure.html path="assets/img/projects/mobility-framework.svg" title="Project framework" class="img-fluid rounded z-depth-1 mx-auto d-block" %}

**Selected publications**

- **Ma, J.**, Sun, C., Garcia Gabilondo, S., Torbjörnsson, C., Guo, Q., Shibuya, Y., & Sekimoto, Y. (2026). [Socioeconomic Disparities in Heat Exposure in India: A Mobility-Based Analysis](https://doi.org/10.1016/j.scs.2026.107437). *Sustainable Cities and Society*.
- **Ma, J.**, Pang, Y., Omata, H., & Sekimoto, Y. (2026). MyCityMobility: A Scenario-Based Public Transport Evaluation Platform with GTFS and Synthetic People Flow. *ACM SIGSPATIAL*.
- Fu, J., Zhong, Z., Wang, X., **Ma, J.**, & Sekimoto, Y. (2025). [Linking Urban Morphology and Human Activity Patterns: An Empirical Study Based on Mobility Survey Data from the Paris Region](https://doi.org/10.1109/BigData66926.2025.11402166). *IEEE International Conference on Big Data (BigData)*.
- Fu, J., **Ma, J.**, & Sekimoto, Y. (2025). Urban Real Accessibility Evaluation Based on GPS Data: Integration of Multiple Accessibility Indicators and Deep Learning. *NetMob Data Challenge*.
- Garcia-Gabilondo, S., Chen, K., Chen, Z., **Ma, J.**, & Sekimoto, Y. (2025). Improving Activity Classification Using Highly Detailed Demographic Profiles. *NetMob Data Challenge*.
- Chen, K., **Ma, J.**, Zhao, C., & Sekimoto, Y. (2025). Temporal Convolutional Network Forecasting of Tourism Demand Indicators Based on GPS Data: A Case Study in Japan. *NetMob*.
- **Ma, J.**, Pang, Y., & Sekimoto, Y. (2025). Development of Mobility Digital Twin for Public Transportation Planning: Addressing the Challenges of Depopulation and Aging. *Computational Urban Planning and Urban Management (CUPUM)*.
- Liu, L., **Ma, J.**, & Sekimoto, Y. (2025). Identifying and Analyzing Consumer Behaviors in Shopping Center from GPS Data Based on Machine Learning. *Computational Urban Planning and Urban Management (CUPUM)*.
- Shibuya, Y., Garcia, S., Sun, C., Yu, P., **Ma, J.**, & Sekimoto, Y. (2023). Unmasking Socioeconomic Disparities: A Study of Urban Segregation through the Lens of Mobile App Usage Patterns. *NetMob*.

</div>
</div>
