# Data Analysis of Road Accidents in Victoria, Australia for Policy Insights


## 1. 🚀 Project Overview
Road safety remains a critical challenge for transport/mobility authorities. Traffic accidents generate significant human, social, and economic losses, yet resources for prevention, enforcement, and infrastructure improvements are limited. Because of this constraint, interventions must be strategic and evidence-based.

This project analyzes historical crash data from Victoria, Australia to:

- Identify risk patterns associated with accident severity
- Understand spatial and temporal trends
- Detect vulnerable population groups
- Extract actionable insights to inform road safety policies

The goal is not only predictive modeling, but interpretable insights that can support data-driven policy decision-making.

## 2. 📊 Dataset
The dataset was obtained from the Victoria Government Data Portal. Its access is open and can be accessible at the following link: [Victoria Road Crash Data](https://discover.data.vic.gov.au/dataset/victoria-road-crash-data).

The data consolidates both Victoria Police crash reports and hospital injury records. It includes fatal and injury crashes across the state, with detailed information on: 

- Time and location
- Environmental conditions
- Road characteristics
- Vehicle information
- Demographics of involved persons
- Injury outcomes

### 2.1. Main Tables
The original dataset is relation and split across multiple CVS files:

- **accident** - basic accident details, including time, severity, and location.  
- **person**: person-specific details such as age, gender, and other demographics.  
- **vehicle**: vehicle-related information, including type, make, and other characteristics.  
- **accident_event**: sequence of events during the crash (e.g., left road, rollover, caught fire).  
- **road_surface_cond**: conditions of the road surface (e.g., wet, dry, icy).  
- **atmospheric_cond**: weather conditions (e.g., rain, wind).  
- **sub_dca**: detailed codes describing the accident.  
- **accident_node**: master location table (a subset of the accident table).  
- **node**: table with latitude/longitude references.

A secondary flat dataset **Victoria Road Crash CSV** was used for simplified exploratory analysis. 



## 3. 💥 Project Objectives
This project addresses two core questions: 
1. Which external conditions are most strongly associated with severe accidents?
2. Can individuals be grouped based on demographic and contextual attributes in a way that reveals distinct injury risk profiles?


## 4. 📃 Methodology 
The analysis is divided in two main components

## Part I - Accident Severity Analysis

### 4.1. Exploratory and Spatial Analysis
First, environmental and contextual factors relationship with accident severity was examined using:

- Descriptive statistics
- Correlation analysis
- Time-series analysis
- Spatial visualization (heat, cluster, and choropleth maps)

This stage identified relationships between severity and:

- Lighting conditions
- Seasonal and weather-related conditions
- Road surface conditions
- Intersection types
- Crash types

#### Main Insights
- Poor lighting conditions significantly increase severity risk.
- Less frequent crash types, such as pedestrian impacts and vehicle overturns, carry disproportionately high fatality rates.

These findings suggest that targeted speed management and improved lighting in high-risk areas could substantially reduce severe outcomes.

### 4.2 Interpretable Machine Learning

A CatBoost Classifier was trained to distinguish between:
- Severe crashes
- Minor crashes

The objective was not maximizing predictive accuracy, but understanding feature influence. We used:

- Feature importance analysis
- SHAP values for model interpretability

#### Main Insights
- The most influential variables included:
- Speed zone
- Location characteristics
- Lighting conditions
- Intersection type

The results reinforced the findings from the exploratory analysis, providing model-based confirmation of severity drivers.

## PAR II - Injury Risk Profiles via Clustering 

### 4.3. Unsupervised Clustering

K-means clustering was applied, intentionally excluding injury severity from the clustering process.

- Research question: Can individuals be grouped based solely on their demographic and contextual attributes, and do these clusters reveal distinct injury risk patterns?

After clustering, injury severity was reintroduced for evaluation.

### Cluster Profiles (Main Insights)

1. **Cluster 0**: Balanced population with low prevalence of severe injuries.
2. **Cluster 1**: Predominantly female occupants, associated with lighter vehicles and higher frequency of serious and non-fatal injuries.
3. **Cluster 2**: Exclusively motorcyclists and bicyclists, with elevated rates of severe and fatal injuries. Frequently associated with non-collision events and ejections.
4. **Cluster 3**: Mostly male heavy vehicle occupants, exhibiting comparatively lower severe injury rates.

## 5. 📈 Results and discussion
The analysis indicates that road safety interventions should prioritize the following areas:

**1. Vulnerable Road Users**

Motorcyclists, cyclists, and pedestrians exhibit the highest injury and fatality risk profiles.

These users typically: 
- Lack physical protection compared to car occupants
- Are more exposed to environmental and traffic conditions
- Show disproportionately high severity outcomes per crash

Policy focus should include:

- Stronger enforcement of protective equipment use (e.g., helmets)
- Targeted safety education programs
- Promotion of non-risk driving behavior

**2. High-Speed Environments**

Accidents occurring in high-speed zones (80 km/h and above) are significantly more likely to result in severe or fatal outcomes.

Interventions may include:
- Speed limit reductions in high-risk corridors
- Increased enforcement in rural and peri-urban areas
- Traffic calming strategies where feasible

**3. Poor Lighting Conditions**

Poorly lit environments are consistently associated with increased accident severity.

Potential actions:
- Upgrading street lighting infrastructure
- Improving visibility at intersections and curves
- Prioritizing rural road segments with limited illumination

**4. Seasonal and Holiday Periods**

Crash patterns suggest increased risk during:
- Holiday travel periods
- Seasonal transitions with unstable weather conditions

Preventive measures could include:
- Temporary enforcement campaigns
- Weather-adaptive warnings
- Public awareness campaigns during peak travel periods

## 6. 🚗 Full Analysis
The complete analysis is available in the [Jupyter Notebook](https://github.com/daavila1/victoria-road-accidents-data-analysis-ml-and-clustering/blob/main/notebooks/vitoria-road-crash-analysis.ipynb) included in this repository.

The notebook is fully structured, modularized by sections, and extensively commented to ensure clarity, transparency, and reproducibility. Each stage of the pipeline, from data cleaning and exploratory analysis to modeling and interpretation, is documented. 

## 7. 🍻 Authors
This project was developed collaboratively by: 

**Daniel Avila Garcia** 
- Github: [@daavila1](https://github.com/daavila1)
- LinkedIn: [@daniel-avila-g](https://www.linkedin.com/in/daniel-avila-g/)

**Patricio Leon Rossell**
- Github: [@patricio-leon-rossell](https://github.com/patricio-leon-rossell)
- LinkedIn: [@patricio-leon-rossell](https://www.linkedin.com/in/patricio-leon-rossell/)

All strategic decisions, modeling approaches, and final conclusions were discussed jointly.

## 8. 📜 License 
This project is licensed under [MIT](https://opensource.org/license/MIT) license.






