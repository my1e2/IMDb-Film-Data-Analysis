# INST447 Final Project — IMDb Film Analysis (2000–2022)

> Course: INST447 — Data Sources and Manipulation  
> Section: 0101  
> Instructor: Wei Ai  
> Author: Myles J. Sartor  
> Date: December 16, 2025  

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Research Questions](#research-questions)
3. [Data Sources](#data-sources)
   - [IMDb JSON Dataset](#imdb-json-dataset)
   - [OMDb REST API](#omdb-rest-api)
4. [Requirements](#requirements)
5. [Installation and Setup](#installation-and-setup)
6. [How to Run](#how-to-run)
7. [Data Pipeline](#data-pipeline)
   - [JSON Parsing and IMDb DataFrame Construction](#json-parsing-and-imdb-dataframe-construction)
   - [Rating Dictionary Flattening](#rating-dictionary-flattening)
   - [OMDb API Requests](#omdb-api-requests)
   - [Dataset Merging](#dataset-merging)
   - [Data Cleaning](#data-cleaning)
8. [Analysis and Visualizations](#analysis-and-visualizations)
   - [Visualization 1: Average IMDb Rating by Genre](#visualization-1-average-imdb-rating-by-genre)
   - [Visualization 2: Runtime vs IMDb Rating](#visualization-2-runtime-vs-imdb-rating)
   - [Visualization 3: IMDb Votes vs Box Office Revenue](#visualization-3-imdb-votes-vs-box-office-revenue)
   - [Visualization 4: Average IMDb Rating Over Time](#visualization-4-average-imdb-rating-over-time)
9. [Key Findings](#key-findings)
10. [Limitations](#limitations)
11. [Future Work](#future-work)
12. [Reflections on AI Tool Usage](#reflections-on-ai-tool-usage)

---

## Project Overview

This project combines a large IMDb JSON dataset with supplemental metadata retrieved from the Open Movie Database REST API (OMDb) to perform exploratory data analysis on films released between 2000 and 2022. Using pandas for data wrangling and matplotlib for visualization, the analysis investigates the relationships between a film's genre, runtime, box office revenue, release year, and its IMDb audience rating and vote count.

The results are intended to provide evidence-based insights relevant to film critics, studio executives, and anyone seeking to understand how and why audiences evaluate films the way they do across a 22-year period of significant industry change, including the rise of streaming platforms and the disruption caused by the COVID-19 pandemic.

---

## Research Questions

The analysis is structured around the following empirical questions:

- Do certain film genres consistently receive higher IMDb ratings than others, and how do those patterns change over time?
- Is movie runtime associated with higher or lower audience ratings?
- How does audience popularity (measured by IMDb vote count) relate to box office revenue?
- How have average IMDb ratings shifted by release year from 2000 to 2022, and what real-world events might explain those shifts?

---

## Data Sources

### IMDb JSON Dataset

**File:** `imdb_movies_2000to2022.prolific.json`  
**Format:** Newline-delimited JSON (one JSON object per line)  
**Coverage:** Films released between 2000 and 2022

Each line in the file is a JSON object representing a single film. Key fields include:

| Field       | Type             | Description                                              |
|-------------|------------------|----------------------------------------------------------|
| `imdb_id`   | string           | Unique IMDb identifier (e.g., `tt0120737`)               |
| `title`     | string           | Film title                                               |
| `year`      | int              | Release year                                             |
| `genres`    | list of strings  | One or more genre labels per film                        |
| `rating`    | dict             | Nested dictionary containing `avg` (mean rating) and `votes` (vote count) |

The `rating` field is nested — it must be flattened before any aggregation or visualization can be performed on rating values.

---

### OMDb REST API

**Base URL:** `https://www.omdbapi.com/`  
**Format:** JSON response  
**Type:** REST API (GET requests, authenticated via API key)  
**Records fetched:** First 200 IMDb IDs from the dataset (API rate limit constraint)

OMDb provides supplemental metadata not present in the IMDb JSON file, including:

| Field        | Type   | Description                                     |
|--------------|--------|-------------------------------------------------|
| `imdbID`     | string | IMDb identifier (used as the join key)          |
| `Runtime`    | string | Film runtime as a string (e.g., `"120 min"`)    |
| `BoxOffice`  | string | Box office revenue as a string (e.g., `"$58,000,000"`) |
| `Plot`       | string | Short plot summary                              |

Both the `Runtime` and `BoxOffice` fields require string cleaning before they can be used numerically.

---

## Requirements

- Python 3.x (3.7+ recommended)
- Active internet connection (required for OMDb API requests)
- A valid OMDb API key (free tier available at [https://www.omdbapi.com/](https://www.omdbapi.com/))

Python packages (all standard or widely available):

```bash
pip install pandas matplotlib requests numpy
```

| Package      | Purpose                                              |
|--------------|------------------------------------------------------|
| `json`       | Parsing the newline-delimited JSON file              |
| `pandas`     | DataFrame construction, cleaning, merging, grouping  |
| `requests`   | HTTP GET requests to the OMDb API                    |
| `time`       | Rate-limit delay between API calls                   |
| `matplotlib` | All four visualizations                              |
| `numpy`      | Color gradient generation for bar chart              |

---

## Installation and Setup

1. Clone or download the project repository.
2. Place `imdb_movies_2000to2022.prolific.json` in the same directory as the notebook.
3. Open `FinalProj.ipynb` in Jupyter Notebook or JupyterLab.
4. Replace the `API_KEY` variable in the notebook with your own OMDb API key if needed:
   ```python
   API_KEY = "your_omdb_api_key_here"
   ```

---

## How to Run

Open the notebook and run all cells in order from top to bottom. The notebook is structured sequentially and each section depends on DataFrames constructed in prior cells. The OMDb API call loop will take approximately 50–60 seconds to complete due to the 0.25-second delay introduced between requests to respect rate limits.

The four visualizations will render inline within the notebook upon execution of the final code cell.

---

## Data Pipeline

### JSON Parsing and IMDb DataFrame Construction

The IMDb JSON file is opened line by line. Each line is parsed with `json.loads()` into a Python dictionary and appended to a list. The list is converted into a pandas DataFrame, where each row represents one film and each key becomes a column:

```python
records = []
with open("imdb_movies_2000to2022.prolific.json", "r") as file_connection:
    for line in file_connection:
        records.append(json.loads(line))

imdb_df = pd.DataFrame(records)
```

This line-by-line approach handles the newline-delimited format without requiring the entire file to be loaded as a single JSON array.

---

### Rating Dictionary Flattening

The `rating` column contains a nested dictionary per row. Two new columns — `imdb_rating` and `imdb_votes` — are extracted using `apply()` with a lambda that calls `.get()` on the dictionary:

```python
imdb_df["imdb_rating"] = imdb_df["rating"].apply(
    lambda x: x.get("avg") if isinstance(x, dict) else None
)
imdb_df["imdb_votes"] = imdb_df["rating"].apply(
    lambda x: x.get("votes") if isinstance(x, dict) else None
)
```

The `isinstance(x, dict)` guard handles rows where the rating field may be `None` or malformed.

---

### OMDb API Requests

A function `fetch_omdb_data(imdb_id)` sends a GET request to the OMDb API with the IMDb ID and a `plot=short` parameter. The loop iterates over the first 200 IMDb IDs from the dataset:

```python
for imdb_id in imdb_df["imdb_id"].head(200):
    result = fetch_omdb_data(imdb_id)
    if result.get("Response") == "True":
        omdb_records.append(result)
    time.sleep(0.25)
```

Only responses with `"Response": "True"` are accepted, filtering out invalid API responses before they contaminate the data. The 0.25-second sleep prevents hitting OMDb's rate limit.

---

### Dataset Merging

The IMDb DataFrame and the OMDb DataFrame are merged using a left join on their respective ID columns:

```python
merged_df = imdb_df.merge(
    omdb_df,
    left_on="imdb_id",
    right_on="imdbID",
    how="left"
)
```

A left join ensures every film from the IMDb dataset is retained in the final DataFrame, even if OMDb returned no matching record for it. Fields unique to OMDb (Runtime, BoxOffice, etc.) will be `NaN` for those unmatched rows.

---

### Data Cleaning

Three separate cleaning steps are applied to the merged DataFrame:

**Runtime:** The string " min" is stripped from each value, then the column is converted to numeric. Invalid values (non-numeric strings, `NaN`) become `NaN` via `errors="coerce"`:

```python
merged_df["Runtime"] = merged_df["Runtime"].str.replace(" min", "", regex=False)
merged_df["Runtime"] = pd.to_numeric(merged_df["Runtime"], errors="coerce")
```

**Genre exploding:** Each film may belong to multiple genres stored as a list. The `genres` column is exploded so that each genre appears in its own row, enabling per-genre aggregation. Empty and `NaN` entries are filtered out:

```python
genres_df = merged_df.explode("genres")
genres_df = genres_df[
    genres_df["genres"].notna() &
    (genres_df["genres"].str.strip() != "")
]
```

**Box office:** Dollar signs and commas are stripped from the `BoxOffice` column, then it is converted to numeric:

```python
merged_df["BoxOffice_clean"] = (
    merged_df["BoxOffice"]
    .str.replace("$", "", regex=False)
    .str.replace(",", "", regex=False)
)
merged_df["BoxOffice_clean"] = pd.to_numeric(merged_df["BoxOffice_clean"], errors="coerce")
```

---

## Analysis and Visualizations

### Visualization 1: Average IMDb Rating by Genre

**Type:** Vertical bar chart  
**X-axis:** Genre label  
**Y-axis:** Average IMDb rating  
**Color:** Viridis gradient mapped by genre index position  
**Filter:** Only genres with more than 10 films included (removes low-sample noise)

The genre-level DataFrame is created by grouping the exploded `genres_df` and computing the mean rating, mean vote count, and total count per genre. The top-rated genres are sorted descending.

**Finding:** Documentary, news, biography, history, and sport cluster at the high end of the rating scale. Action, western, thriller, sci-fi, and horror cluster at the low end. This suggests audiences apply different evaluative standards depending on genre: informational and narrative genres are judged on authenticity and depth, while entertainment-focused genres are held to higher expectations around pacing, spectacle, and cast performance.

---

### Visualization 2: Runtime vs IMDb Rating

**Type:** Scatter plot  
**X-axis:** Runtime in minutes  
**Y-axis:** IMDb rating (out of 10)  
**Color:** IMDb vote count mapped to the Plasma colormap  
**Transparency:** `alpha=0.6` to reduce overplotting

Each point represents one film. The color bar alongside the plot encodes vote count so that patterns in both rating and popularity can be read simultaneously.

**Finding:** There is no strong positive or negative relationship between runtime and rating. Most films congregate between 4 and 7 on the rating scale across a wide range of runtimes. A few outliers exist at extreme runtimes. Popular films (high vote count, shown in yellow) are distributed across many different runtime lengths, reinforcing that runtime does not drive audience engagement or approval.

---

### Visualization 3: IMDb Votes vs Box Office Revenue

**Type:** Scatter plot  
**X-axis:** Box office revenue (USD, raw scale — label 1 = 100 million)  
**Y-axis:** IMDb vote count (raw scale — label 1.00 = 1 million)  
**Color:** Dark red, `alpha=0.5`

The goal of this plot is to determine whether commercial success (box office performance) predicts audience participation (vote count) on IMDb.

**Finding:** A moderate positive correlation exists — films with higher box office returns tend to accumulate more IMDb votes. The relationship is expected: wider theatrical distribution and marketing budgets increase a film's visibility, reaching more potential raters. However, the relationship is not strong enough to suggest that revenue alone drives vote count. Several notable outliers exist where films with lower revenue have unusually high vote counts (and vice versa), highlighting the distinction between popularity and commercial success.

---

### Visualization 4: Average IMDb Rating Over Time

**Type:** Line plot  
**X-axis:** Release year (2000–2022)  
**Y-axis:** Average IMDb rating for that year  
**Color:** Sea green

Average ratings per year are computed by grouping the merged DataFrame on the `year` column and calling `.mean()` on `imdb_rating`.

**Finding:** Ratings oscillated between 2000 and 2007, reflecting an unstable film climate. A sharp decline followed from 2007 through the mid-2010s, with a brief plateau before another steep drop from 2016 to 2020. The period leading up to the pandemic, during which theatrical output was limited and audience expectations were disrupted, coincides with the lowest average ratings in the dataset. Post-2020, ratings recovered to levels consistent with the early 2000s, suggesting the industry adapted and audience rating behavior stabilized.

---

## Key Findings

- Genre is one of the strongest predictors of average IMDb rating. Informational and narrative genres (documentary, biography, history) benefit from lower audience expectations and more forgiving evaluative criteria. Entertainment-focused genres (action, horror, sci-fi) face higher bars and score lower on average.
- Runtime has no clear relationship with IMDb rating. Audiences evaluate films on content quality and genre expectations rather than on length alone.
- Box office revenue has a moderate positive relationship with IMDb vote count. Increased market visibility drives more audience participation in rating a film, but does not guarantee higher ratings — commercial success and critical quality are distinct dimensions of film performance.
- Average IMDb ratings fluctuated meaningfully across the 22-year period, with observable dips coinciding with industry disruptions and the COVID-19 pandemic, and a subsequent recovery in post-pandemic years.

---

## Limitations

- The OMDb API was capped at 200 films due to rate limits. The full IMDb dataset contains several thousand entries, meaning that analyses involving OMDb-derived fields (runtime, box office) represent only a small, potentially non-representative sample.
- Missing box office and runtime values in the OMDb data introduce gaps in visualizations 2 and 3. Films without OMDb matches appear as `NaN` and are silently excluded from those plots.
- IMDb ratings reflect the preferences of IMDb's user base, which skews toward certain demographics and may not represent the general global audience.
- Genres are not mutually exclusive — a single film may appear under multiple genre labels. The exploded dataset counts that film once per genre, which inflates counts for films with many genres and may affect average rating calculations.
- Box office figures reflect domestic US gross in the OMDb data, not worldwide revenue, which limits the global applicability of the revenue-votes relationship finding.

---

## Future Work

- Expand the OMDb API coverage beyond 200 films by using a paid tier or batching requests across sessions to approach the full dataset size.
- Incorporate streaming platform data (Netflix, Hulu, Prime) to capture the shift in film consumption away from theatrical releases, especially during and after the pandemic.
- Apply supervised machine learning (e.g., regression or gradient boosting) to predict IMDb ratings from features such as genre, runtime, release year, box office revenue, and critic scores.
- Include critic review scores (e.g., Rotten Tomatoes, Metacritic) sourced via the OMDb API to compare critical consensus versus audience sentiment.
- Expand temporal analysis to look within individual genres — some genres may have declined while others rose in critical esteem over the same period.

---

## Reflections on AI Tool Usage

AI tools were used selectively and strategically at several stages of the project. During initial scoping, AI assistance helped narrow the research focus to specific questions that were both feasible with the available data and meaningful for the domain. During implementation, AI was most useful for debugging code related to JSON manipulation — specifically flattening nested dictionaries and exploding genre lists — topics that had only been lightly covered in coursework. AI also assisted in clarifying API response handling and interpreting pandas error messages during the merge and type conversion steps.

AI was less effective for interpreting the visualizations themselves. Domain knowledge and critical reasoning were necessary to connect the observed patterns (such as the post-2016 rating decline) to real-world events in the film industry. AI suggestions at the interpretation stage tended toward generic or unsupported claims that required significant revision. The primary lesson from this project is that thorough data preparation — cleaning, merging, and transforming — constitutes the bulk of real data science work, and that AI tools are most valuable as debuggers and syntax aids rather than as interpreters of domain-specific findings.
