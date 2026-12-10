# 🏡 Saudi Real Estate Explorer

An interactive R Shiny web application built to explore residential real estate listings across Saudi Arabia for both sale and rent. 

## 🌟 What It Does

- **Unified Multi-Source Pipeline:** Combines three separate property datasets (`saudi-real-estate-listings.csv`, `saudi-apartments.csv`, and `SA_Aqar.csv`), separates sale and rental listings cleanly, removes duplicates, and filters out unrealistic prices, areas, or room counts.
- **District & City Normalization:** Standardizes Arabic and English city and district names (such as mapping English variants like "Al Nakhil" and "Al Muhammadiyah" to their Arabic forms) so the same district does not split into duplicate entries.
- **Coordinate Validation & Fix:** Detects and swaps inverted latitude/longitude pairs where needed, keeps coordinates within Saudi Arabia's bounds, and plots verified locations on an interactive Leaflet map with popups showing price, area, price per square meter, and coordinates.
- **Interactive Exploration:** Supports three exploration modes (general market exploration, budget and minimum area filtering, and district/city comparison), dynamic filters, KPI summary cards, price distribution histograms with median markers, ranked bar charts with a reference line, and a searchable data table.

## 🛠️ Tech Stack

- **Language & Framework:** R, Shiny, bslib
- **Data Wrangling:** dplyr, readr, stringr
- **Visualization & Tables:** plotly, leaflet, DT

## 📁 Project Structure

- `AQARapp.R` (or `AQARapp-final.txt` renamed to `.R`): Main data cleaning, UI, and server logic.
- `saudi-real-estate-listings.csv`: Sale listings dataset.
- `saudi-apartments.csv`: Apartment sale listings dataset.
- `SA_Aqar.csv`: Rental listings dataset.

## 🚀 Running Locally

1. Clone this repository to your local machine.
2. Open RStudio and make sure you have the required packages installed:
   ```R
   install.packages(c("shiny", "bslib", "dplyr", "readr", "stringr", "plotly", "leaflet", "DT"))
