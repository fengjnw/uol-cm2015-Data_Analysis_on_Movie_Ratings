# Exploratory Data Analysis on Movie Ratings

A comprehensive data analysis project examining movie rating patterns across multiple platforms, implemented in Python as part of the UoL CM2015 Programming with Data coursework.

## Description

This project conducts an exploratory data analysis on movie ratings from IMDb and Rotten Tomatoes platforms. The analysis investigates rating distribution patterns, genre preferences, the relationship between comment counts and ratings, and temporal trends in movie evaluations using statistical analysis and data visualization techniques.

## Technologies Used

- **Python** - Primary programming language for data analysis
- **Jupyter Notebook** - Interactive development environment
- **Pandas & NumPy** - Data manipulation and numerical computing
- **Matplotlib & Seaborn** - Data visualization and statistical plotting
- **BeautifulSoup & Selenium** - Web scraping for data collection

## How to Run

### Prerequisites
- Python 3.12 or higher
- Jupyter Notebook or JupyterLab

### Installation and Usage
```bash
# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook

# Open and run report.ipynb
```

## Project Structure

```
├── report.ipynb                    # Main analysis notebook with complete EDA
├── requirements.txt                # Python dependencies
├── 250_movies_data.csv            # IMDb Top 250 movies dataset (scraped)
├── rotten_tomatoes_data.csv       # Rotten Tomatoes dataset (16,638 movies)
└── README.md                      # Project documentation
```

## Research Questions

1. **Rating Distribution Patterns** - What are the distributive features of movie ratings?
2. **Genre-Rating Relationships** - How do different genres affect movie ratings?
3. **Comment Counts vs. Ratings** - Is there a correlation between engagement and ratings?
4. **Temporal Rating Trends** - How have movie ratings changed over time?

## Data Sources

- **IMDb Top 250**: Web scraped data (250 movies) using custom Selenium + BeautifulSoup pipeline
- **Rotten Tomatoes**: Kaggle dataset (16,638 movies) with critic and audience ratings

## Key Findings

- Most movies receive ratings around 80/100, with critics giving more extreme ratings than audiences
- Critics prefer documentaries and classics; audiences favor anime & manga and sports content
- Strong positive correlation between vote counts and ratings across platforms
- Historical bias toward older films, with critics especially favoring pre-1990s releases

## Course Information

- **Course**: CM2015 Programming with Data
- **Institution**: University of London
- **Academic Year**: 2024-2025

---
*This project was created as coursework for the University of London Computer Science degree program.*
