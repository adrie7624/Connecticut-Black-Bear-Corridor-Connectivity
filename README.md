## Black Bear Corridor Connectivity Automation

# Overview
This project automates a wildlife corridor connectivity workflow for American Black Bears in Connecticut using ArcPy and ArcGIS Pro. The script converts a habitat suitability raster into a resistance surface, identifies habitat patches, models landscape connectivity, and prioritizes corridors based on movement cost.

The workflow was developed as a portfolio project to demonstrate ArcPy automation, wildlife habitat analysis, resistance modeling, and corridor connectivity analysis using reproducible geospatial methods.

# Objectives
  - Identify core black bear habitat from a habitat suitability model
  - Delineate habitat patches across the landscape
  - Create habitat and road resistance surfaces
  - Generate a final resistance surface using weighted resistance factors
  - Model wildlife movement corridors using Optimal Corridor Connections
  - Rank corridors according to movement cost for conservation prioritization

# Workflow
1. Core Habitat Identification
   - Input habitat suitability raster
   - Reclassify suitability values to identify core habitat
   - Convert core habitat raster to polygons
2. Habitat Patch Analysis
   - Calculate patch area
   - Remove habitat patches below a minimum acreage threshold
3. Resistance Surface Development
   - Convert habitat suitability into habitat resistance
   - Reclassify road distance into road resistance
   - Combine resistance layers using weighted raster calculations
4. Corridor Connectivity Modeling
   - Use Optimal Corridor Connections to identify potential movement corridors
   - Generate corridor polygons and corridor connection features
5. Corridor Prioritization
   - Classify corridors using PATHCOST values
   - Assign High, Medium, and Low conservation priority rankings

# Inputs
  - Habitat Suitability Raster
  - Road Distance Raster

# User Parameters
1. suitability_threshold = 6
2. minimum_patch_size = 250   #acres
3. habitat_weight = 80
4. road_weight = 20

# Outputs
  - Core habitat raster
  - Habitat patch polygons
  - Habitat resistance raster
  - Road resistance raster
  - Final resistance surface
  - Optimal corridor polygons
  - Corridor connection lines
  - Neighbor corridor polygons
  - Neighbor connection lines
  - Corridor priority classifications

# Resulting Map
<img width="3300" height="2550" alt="Black Bear Corridor Connectivity Map" src="https://github.com/user-attachments/assets/549a675e-f3b5-4566-9831-76cb7585f483" />

# Software
  - ArcGIS Pro
  - ArcPy
  - Spatial Analyst Extension
  - Python

# Applications
This workflow can be adapted for:
  - Wildlife corridor planning
  - Habitat connectivity studies
  - Conservation prioritization
  - Landscape ecology analyses
  - Resistance-based movement modeling

# Data Sources
Connecticut State Boundaries: Study Area Extent (Census.gov)

Primary Roads: Road Distance Analysis (Census.gov - 2026 TIGER/Line Shapefiles:Roads)

Surface Water Layers: Water Distance Analysis (USGS Hydrography)

Land Cover Raster: Habitat Suitability Classification (MRLC - Multi Resolution Land Characteristics Consortium)

Connecticut Black Bear GPS Points:

Oliver RY, Yanco SW, Ellis-Soto D, Jesmer BR, Cohen J, Gao S, Patchett R, Avgar T, Bildstein K, Bakner NW, et al. 2026. Interacting effects of human presence and landscape modification on birds and mammals. Science. https://doi.org/10.1126/science.adq3396<img width="3300" height="2550" alt="Black Bear Corridor Connectivity Map" src="https://github.com/user-attachments/assets/171fcbaa-7a0a-4c10-8ac5-66d151dd00b9" />


# Author
Adrie Hippard

M.S. Geography & Environmental Sustainability (Geospatial Technologies)
University of Oklahoma
