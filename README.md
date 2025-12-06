# Feature Extraction Project

## Overview
This project demonstrates **feature extraction techniques** using a real-world anime dataset. It extracts and engineers new features from raw, unstructured data to create meaningful attributes for analysis and insights.

## Project Description
The goal is to parse complex text data and transform it into structured, analyzable features. The project focuses on:
- **Text parsing and pattern extraction** from anime titles and metadata
- **Feature engineering** to create new columns with valuable information
- **Data type conversion** and validation
- **Date/time manipulation** for temporal analysis

## Dataset
**File:** `anime.csv`

Contains information about top-rated anime including:
- Anime titles and ranks
- IMDb scores
- Episode counts and broadcast dates
- Member statistics and rankings

## Features Extracted

### 1. **EPISODES** Column
- **Extraction Method:** Parse episode count from anime title using regex-like string extraction
- **Example:** `"Gintama°TV (51 eps)..."` → `51`
- **Data Type:** Integer
- **Purpose:** Quantify anime length for analysis

### 2. **TOTAL_TIME** Column
- **Extraction Method:** Extract broadcast period from title metadata
- **Example:** `"(64 eps)Apr 2009 - Jul 2010..."` → `"Apr 2009 - Jul 2010"`
- **Format:** Month Year - Month Year
- **Purpose:** Identify broadcast timeframe

### 3. **Start & End Date** Columns
- **Conversion Method:** Parse month-year strings to datetime format using `pd.to_datetime()`
- **Example:** `"Apr 2009"` → `2009-04-01`, `"Jul 2010"` → `2010-07-01`
- **Purpose:** Enable time-based calculations

### 4. **TOTAL_MONTHS** Column
- **Calculation:** Duration between start and end dates
- **Formula:** `(end_year - start_year) * 12 + (end_month - start_month)`
- **Example:** Apr 2009 → Jul 2010 = 15 months
- **Purpose:** Quantify anime broadcast duration

## Key Techniques Used

### String Manipulation
```python
# Extract episode count
def extract_episodes(txt):
    check = False
    data = ""
    for i in txt:
        if i == "(":
            check = True
            continue
        if i == ")":
            break
        if check:
            data += i
    return data
```

### DateTime Conversion
```python
# Parse and calculate duration
df['start'] = pd.to_datetime(df['TOTAL_TIME'].str.split(' - ').str[0], format='%b %Y')
df['end'] = pd.to_datetime(df['TOTAL_TIME'].str.split(' - ').str[1], format='%b %Y')
df['TOTAL_MONTHS'] = (df['end'].dt.year - df['start'].dt.year) * 12 + \
                     (df['end'].dt.month - df['start'].dt.month)
```

## Key Insights

### Data Discoveries
- **Highest Rated Anime:** Fullmetal Alchemist: Brotherhood (Score: 9.10)
- **Longest Running:** Ginga Eiyuu Densetsu (110 months, spanning Jan 1988 - Mar 1997)
- **Episode Range:** 1 to 201 episodes
- **Duration Range:** 0 to 110 months

## File Structure
```
FEATURE-EXTRACTION-PROJECT/
├── README.md                      # Project documentation
├── FeatureExtraction.ipynb        # Main analysis notebook
├── anime.csv                      # Raw dataset
└── anaconda_projects/
    └── db/                        # Anaconda project files
```

## Technologies & Libraries
- **Python 3.x**
- **Pandas:** Data manipulation and feature engineering
- **NumPy:** Numerical computations
- **Jupyter Notebook:** Interactive analysis and documentation

## How to Use

### Prerequisites
```bash
pip install pandas numpy jupyter
```

### Running the Notebook
1. Clone or download this repository
2. Navigate to the project directory
3. Open the Jupyter notebook:
   ```bash
   jupyter notebook FeatureExtraction.ipynb
   ```
4. Run all cells to execute the analysis

### Expected Output
The notebook will generate:
- Extracted features in new columns (EPISODES, TOTAL_TIME, start, end, TOTAL_MONTHS)
- Summary statistics about anime broadcast patterns
- Top-ranked anime and longest-running series

## Learning Objectives

This project demonstrates:
✓ String parsing and pattern extraction techniques
✓ Pandas data manipulation and feature engineering
✓ DateTime operations and temporal calculations
✓ Data cleaning and type conversion
✓ Working with unstructured text data
✓ Exploratory data analysis workflows

## Results Summary

The project successfully transformed raw anime metadata into 5 new structured features:
| Feature | Type | Min | Max | Use Case |
|---------|------|-----|-----|----------|
| EPISODES | int | 1 | 201 | Anime length analysis |
| TOTAL_TIME | string | - | - | Broadcast period identification |
| start | datetime | 1988 | 2023 | Time-based filtering |
| end | datetime | 1988 | 2023 | Time-based filtering |
| TOTAL_MONTHS | int | 0 | 110 | Duration analysis |

## Future Enhancements
- Extract anime genre and type information
- Advanced sentiment analysis from reviews
- Predictive modeling for anime ratings
- Visualization dashboards using Plotly/Matplotlib
- Multi-language support for international titles

## Author
**Surag Devadiga**

## License
This project is open-source and available under the MIT License.

---

**Last Updated:** December 2025

*A hands-on exploration of feature engineering techniques in data science.*
