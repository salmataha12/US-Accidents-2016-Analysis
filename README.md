# 🚗 US Accidents (2016): A Countrywide Traffic Accident Analysis


## 📘 Overview

This project analyzes the **2016 US Traffic Fatality Dataset** to uncover patterns and risk factors behind fatal road crashes across all 49 states.  
It combines **web-scraped data**, **feature engineering**, and **statistical testing** to explore how environmental conditions, EMS response times, demographics, and road factors affect accident severity.


---

## 🧠 Objectives

- Identify the **time and weather conditions** when crashes are most severe.  

- Analyze how **junctions, road ownership, and lighting** relate to fatalities.  

- Examine how **EMS response time** impacts survival rates in urban and rural areas.  

- Assess **alcohol involvement, work zones, and holidays** on crash severity.  

- Integrate **web-scraped data** (laws, demographics, holidays, road spending) for deeper insights.  


---

## 🧰 Tools and Libraries

- **Python 3**  
- **pandas**, **numpy** — data manipulation  
- **matplotlib**, **seaborn**, **plotly** — visualization  
- **BeautifulSoup** — web scraping  
- **SciPy** — hypothesis testing  
- **geopandas** — choropleth and geospatial analysis  


---

## 📊 Key Analyses

- **Heatmaps** — fatality rates by time of day, lighting, and weather  

- **Bubble charts** — EMS response vs fatalities, junction types, and land use  

- **Bar charts** — collision type, work zone impact, and gender-age analysis  

- **Sunburst & choropleth maps** — severity by junction and state-level crash data  

- **Statistical tests (t-tests)** — validate effects of lighting, alcohol, holidays, and laws  


---

## 🚀 How to Run

```bash
git clone https://github.com/<your-username>/US-Accidents-Analysis.git
cd US-Accidents-Analysis
jupyter notebook "data science project.ipynb"
```

Data Sources


- **US-Accidents (2016)** dataset  

- **DOT** — Mileage and expenditure data  

- **DMV websites** — Phone-use law information (scraped via BeautifulSoup)  

- **timeanddate.com** — State holiday data  

- **Driver Demographics** — Age and gender statistics  
