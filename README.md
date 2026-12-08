# Estimating avian malaria prevalence in *Culex quinquefasciatus* mosquitoes on East Maui
Author: Mei Iwamoto

![honeycreeper](https://github.com/OCN-682-UH/Iwamoto_FinalProject/blob/main/Jon%2BChing%2B-%2BHo'oilina%2B-%2BHawaii%2BStamp%2B2024.webp)

(art by [Jon Ching](https://www.jonching.art/))

### Repository Information

This repository houses R workflows for estimating avian malaria prevalence from mosquito infection data collected on East Maui and processed by United States Geological Survey (USGS) Pacific Island Ecosystems Research Center (PIERC). General linear mixed models (GLMMs) were also run to examine potential effects of factors such as seasonality or trap type on malaria prevalence in mosquitoes.

The Quarto document (linked below) is the only document/script that needs to be run and it will produce the following three outputs: the GLMMs, plots showing changes in malaria prevalence, and a map showing the different sites used for mosquito sampling. You can reproduce everything by following the Quarto document and cloning this repository for your use. 

[Quarto Report](https://01a254fa-c066-fa63-aa94-e96db8ddc0ca.share.connect.posit.cloud)

**USGS Data Release Reference:**

LaPointe, D.A., Smith, L.K., Aruch, S., Atkinson, C.T., Bellinger, M.R., Buechner, S., Judge, S.W., Paxton, E. and McClure, K.M., 2025, Kīpahulu Valley, Haleakalā National Park, Maui bird, mosquito, and avian malaria infection data, 2002 and 2019: U.S. Geological Survey data release, https://doi.org/10.5066/P1BDBYFY.

### Background Information

Hawaiian honeycreepers are a monophyletic clade of small finches with over 56 known species to date. Currently, there are only 17 of them remaining, with the majority of those species listed as endangered or threatened. Introduced mosquito-borne diseases such as avian malaria, caused by the parasite *Plasmodium relictum* have been responsible for their devastating population declines and subsequent extinctions. 

To support ongoing honeycreeper conservation efforts, mosquito monitoring and suppression near high elevation critical forest bird habitat is key to stopping disease spread. Estimating malaria prevalence of targeted mosquito populations can be an effective tool to determine the amount of disease on the landscape, alongside mosquito monitoring data. 

### Research Questions

- How does malaria prevalence change across the landscape?
- How does factors such as seasonality or mosquito trap type affect prevalence?

### Data Dictionary
- 2002and2019MosquitoInfectionData.csv: Kipahulu Valley Mosquito infection data from 2002 and 2019, contains both specimen information as well as malaria infection results based on either dissection or qPCR assays
- 2002and2019SpatialCoordinateData.csv: Spatial coordinates (UTM) for camp sites and traps used in Kipahulu Valley in 2002 and 2019, sites were also reused for 2022-2023 surveying efforts 
- Kipahulu mosquito infection data 2022 and 2023_v19Sept2025.csv: mosquito infection data from Kipahulu Valley for 2022-2023, specimen information and qPCR malaria assay results

cleaned/processed data:
- allkipadata.csv: concatenated cleaned dataset of all years (2002, 2019, 2022-2023) joined together
- clean2002.csv: a cleaned version of the 2002, 2019 Kipahulu data (cleaning workflow contained in Quarto doc for reference)

### Packages Used (also listed in Quarto Doc)
* library(tidyverse)
* library(here)
* library(janitor)
* library(glmmTMB)
* library(lme4)
* library(MASS)
* library(bbmle)
* library(ggplot2)

For modeling:
* library(modelsummary)
* library(tidymodels)
* library(ggthemr)

For mapping:
* library(sf)
* library(rnaturalearth)
* library(rnaturalearthdata)
* library(rnaturalearthhires)
* library(ggrepel)
