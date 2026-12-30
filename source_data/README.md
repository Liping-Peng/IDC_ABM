# **Source Data Overview**

This directory contains the source data files used to generate Figures 3–5 (main text) and Supplementary Figures S4–S8 in the associated study. The datasets are extracted from the Infectiousness-Dependence Coefficient (IDC) agent-based model and are systematically organized based on their analytical purpose.

---
## **General notes**

Simulation replicates: Each scenario consists of 50 independent stochastic simulations.

Transmission scope: Scenarios evaluate infectiousness dependence applied either across all contact settings (`Lyall`) or confined exclusively to household networks (`Lyh`).

IDC scenarios: Key evaluations compare independence (`IDC = 0`), the virus-specific reference IDC (`ref.`), and an upper-bound scenario (`IDC = 0.4`), alongside continuous gradients from `0` to `0.7` where indicated.

---

## **Main Figures (Figures 3–5)**

* ​`SourceData_Fig3.xlsx`: Simulated attack rates across IDC values at fixed per-contact transmission probability ($\beta$), and $\beta$ adjustment factors required to match baseline target attack rates across transmission scopes.
* ​`SourceData_Fig4.xlsx`​: Transmission structure metrics at matched baseline attack rates across three IDC scenarios, including top-20% case and top-5% cluster shares (all-settings dependence) and mean onward infections per household-acquired case (household-only dependence).
* ​`SourceData_Fig5.xlsx`: Paired differences in intervention effectiveness (attack-rate and peak-incidence reductions, dependent minus independent) across isolation/quarantine strategies, alongside the relationship between maximum attack-rate differences and $\beta$ adjustment ratios.

---

## **Supplementary Figures (Figures S4–S8)**

* ​`SourceData_app_FigS4.xlsx`: Baseline transmission dynamics without non-pharmaceutical interventions (Strategy `S0`) when the IDC mechanism is restricted to household contacts.
* ​`SourceData_app_FigS5.xlsx`​: Baseline transmission dynamics without non-pharmaceutical interventions (Strategy `S0`) when the IDC mechanism operates across all contact layers.
* ​`SourceData_app_FigS6.xlsx`: Datasets grouping different IDC values that yield comparable overall attack rates (matched attack rate groups), enabling standardized comparisons.
* ​`SourceData_app_FigS7.xlsx`​: A comprehensive grid dataset evaluating overall intervention effectiveness across continuous IDC and transmission probability ($\beta$) gradients for both network settings.
* ​`SourceData_app_FigS8.xlsx`​: Strategy-specific intervention effectiveness (relative reductions in attack rates and peak incidence) within the matched attack rate groups.
