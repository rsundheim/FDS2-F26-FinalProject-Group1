# FDS2-F26-Final-Group1

# Behind the Scenes of Movie Success: Profit Drivers, Award Diversity, and Cross-Platform Ratings 

## Summary
This project investigates what drives film outcomes across performance, streaming platform ratings, and Academy Award diversity. Across our notebooks, we examine how a film's features and production influence success, how ratings compare across streaming platforms and rating systems, and whether demographic representation (race and gender) with category visibility and release era predicts Oscar-winning rates. By combining entertainment data with Oscar award records and modeling outcomes, our analysis demonstrates both  representation gaps in nominations/entries and the limits of metadata features in predicting award wins.

## Members
Ryan Sundheim (GitHub: @rsundheim) · owns 00_load_data.ipynb
Brindha Bagati (GitHub: @brindhabagati) · assembles cells
Lola Ogunsanya (GitHub: @lolerOG) · collaborator

## Data and How to Download
Our project combines five primary data sources:
1. TMDB (`tmdb`): Kaggle dataset — (https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies)
2. Oscar Diversity (`div`): Kaggle dataset — (https://www.kaggle.com/datasets/dharmikdonga/academy-awards-dataset-oscars?select=oscars.xlsx)
3. Streaming (`streaming`): GitHub repository relayed from Crawlora — (https://github.com/Crawlora-org/streaming-fragmentation-data/blob/main/data/broad-titles.csv)
4. IMDb (`imdb`): Official IMDb non-commercial datasets — (https://datasets.imdbws.com/)
5. Rotten Tomatoes (`rt`): Mendeley Data — (https://data.mendeley.com/datasets/kbpvrwfp5z/1)

**How to download & place the files:**
1. Download the dataset files from the links above
2. Place the downloaded data files inside the repository's `data/` directory

## How to Run the Notebooks
1. Ensure Python 3 and required packages are installed in your environment.
2. Open the repository in JupyterLab or VS Code with the kernel set to your Python environment.
3. Run `00_load_data.ipynb` first to load/prepare the datasets, run `Proposal.ipynb`, then run the analysis notebooks in order from Q1 → Q2 → Q3
    * `q1_ryan.ipynb` (Profit/success drivers)
    * `q2_brindha.ipynb` (Cross-platform ratings across streaming platforms)
    * `q3_Lola_Ogunsanya.ipynb` (Race and gender as predictors of Oscar-winning rates)


## Key Takeaways
Features on Success (Q1): Release timing and studio backing drive movie returns more than movie metrics or genres alone. Smaller budgets can still yield outsized ROI when paired with well-timed windows, while established studios/production companies give platforms a clear edge in catalog strength and subscriber pull.

Platform Ratings (Q2):  IMDb and TMDb ratings were moderately correlated, with some variation across streaming platforms. However, platform differences were inconsistent across the two rating systems and were limited by filtering choices and sample sizes. Overall, the filtered sample showed no clear, strong association between streaming platform and movie ratings.

Oscar-Winning Predictors (Q3): Gender and Racial diversity were not strong predictors of winning rates amongst Oscar nominees, with an AUC of ~0.53 across all features and without them.

## Limitations
* Missing Values & Record Filtering: Merging datasets (`tmdb` and `div` on title/film and release/film year) and dropping rows with missing values reduced the sample size. Filtering data from 1933 onward also added to this.
  
* Small Subgroups: Oscar wins are rare compared to nominations, and certain demographic subgroups (such as Hispanic entries with 22 records in the summary) or category-visibility combinations have small counts, making subgroup win rates more sensitive to sample size.

* Poor Predictive Power: Logistic regression models with race, gender, category visibility (`front_facing` vs. `back_facing`), and decade achieve weak ROC-AUC scores (~0.53), showing that these features alone have weak discriminative power between winners and non-winners. Other factors, such as studio campaigning and critical reviews, are not captured here.

* Categorization Constraints: Exact title/year merges across datasets can drop unmatched records.

## References
* TMDB Movies Dataset: Asaniczka. Kaggle (https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies)
* Academy Awards Dataset: Dharmik Donga. Kaggle. (https://www.kaggle.com/datasets/dharmikdonga/academy-awards-dataset-oscars?select=oscars.xlsx)
* Streaming Fragmentation Data: Crawlora. GitHub. (https://github.com/Crawlora-org/streaming-fragmentation-data/blob/main/data/broad-titles.csv)
* IMDb Datasets: IMDb. (https://datasets.imdbws.com/)
* Rotten Tomatoes Dataset: Mendeley Data. (https://data.mendeley.com/datasets/kbpvrwfp5z/1)
  
## Contribution Statement
* Ryan: Helped gather the datasets, organized `README.md`, wrote `00_load_data.ipynb`, and wrote all of `q1_ryan.ipynb` and its associated slides in the presentation.
* Brindha: Helped gather datasets, assembled `Proposal.ipynb`, and wrote `q3_brindha.ipynb` and its associated slides in the presentation.
* Lola: Helped gather datasets, wrote `q3_Lola_Ogunsanya.ipynb` / `q2_Lola_Ogunsanya.ipynb` and its presentation slides, and helped assemble `Proposal.ipynb`.

## AI Use
* AI was used to assist with categorizing Oscar award categories into `front_facing` vs. `back_facing` roles in `q3_Lola_Ogunsanya.ipynb` (and for drafting/formatting assistance).