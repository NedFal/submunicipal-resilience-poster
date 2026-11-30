# Resilience Index: Sub-Municipal Space-Time VDW Model

Research poster for the **Applied Statistics** course project in the **MSc in Mathematical Engineering** at **Politecnico di Milano** (Tutors: **Matteo Greco**, **Francesca Ieva**), presented to the Applied Statistics class on **July 30, 2026**, by **Neda Fallah**, **Polina Glazunova**, **Reinhold Suchowitzky**, and **Koji Yamada**.

## Overview
Downscales municipal GDP to **CAP** (postal code) level via a **Space-Time Van der Waals (VDW)** thermodynamic model and sub-communal IRPEF tax data to compute a sub-municipal **Resilience Index** ($\text{Res}_{\text{mix}}$), validated against ISTAT's **IDISE** deprivation index.

## Method & Data
* **Model:** Treats CAP economies as thermodynamic systems ($PV = nRT$ with a VDW productivity/interaction correction) to estimate economic energy $U_{i,t}$, then balances productive capacity against cumulative entropy/dissipation to get $\text{Res}_{\text{mix}}$
* **Data:** 11 Italian cities (325 CAPs) across six tax years (2011, 2015, 2019–2022) using IRPEF tax data, municipal GDP/population, Catasto/OSM CAP boundaries, ISTAT IDISE (2021), and ISTAT 2021 census sections

## Key Results & Limits
* **Findings:** Captures core–periphery resilience divides, positive spatial clustering (LISA and Moran's $I \approx 0.408$), and negative Spearman correlations with IDISE (pooled $\rho \approx -0.42$)
* **Limits & Next Steps:** Shaped by COVID-era years and low CAP counts in smaller/tourism cities; future work targets richer post-2022 data and all Italian municipalities

## Files
* `resilience-index.pdf` — Research poster presented on July 30, 2026# Resilience Index: Sub-Municipal Space-Time VDW Model

