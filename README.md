# Meteorite Analysis

This project analyzes a dataset of meteorite landings around the world, providing insights into their mass distribution, geographical locations, classifications, and historical discovery patterns.

## Overview

The Meteorite Analysis project processes raw meteorite landing data, extracting and normalizing information about meteorite mass, discovery year, and geographic coordinates. It then performs statistical analysis and creates visualizations to reveal patterns in the data.

## Features

- **Data Extraction & Cleaning**: Processes complex string formats to extract numerical data
- **Statistical Analysis**: Calculates key metrics about meteorite discoveries
- **Data Visualization**: Creates insightful charts showing mass distribution, classification patterns, and temporal trends
- **Interactive Mapping**: Displays meteorite landing locations on an interactive world map with clustering

## Implementation Details

- **Data Processing**: Custom regex-based functions extract structured data from formatted strings
- **Visualization**: Uses matplotlib for statistical charts and folium for interactive geographic mapping
- **Analysis**: Includes finding the heaviest meteorites, analyzing classification patterns, and tracking discoveries across decades

## Key Visualizations

- Top 10 heaviest meteorites (horizontal bar chart)
- Geographic distribution of meteorite landings (scatter plot)
- Top 10 classifications by average mass (bar chart)
- Meteorite discoveries by decade (line chart)
- Interactive world map with meteorite locations (using folium)

## Technologies Used

- [Pandas](https://pandas.pydata.org/) - Data manipulation and analysis
- [NumPy](https://numpy.org/) - Numerical operations
- [Matplotlib](https://matplotlib.org/) - Static data visualization
- [Folium](https://python-visualization.github.io/folium/) - Interactive map visualization

## Dataset

The project uses a dataset containing meteorite landing information including names, masses, discovery years, fall types, classifications, and geographic coordinates.

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- folium
- re (built-in)

## Usage

Run the Jupyter notebook to process the dataset, perform analysis, and generate visualizations:

```python
jupyter notebook Meteorite_Analysis.ipynb
```
