# FDS2-F26-Final-Group1

# Behind the Scenes of Movie Success: Profit Drivers, Award Diversity, and Cross-Platform Ratings 

## Members
Ryan Sundheim (Github: @rsundheim) · owns 00_load_data.ipynb
Brindha Bagati (GitHub: @brindhabagati) · assembles cells
Lola Ogunsanya (Github: @lolerOG) · collaborator

## Data
tmdb -- Kaggle: https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies
div -- Kaggle: https://www.kaggle.com/datasets/dharmikdonga/academy-awards-dataset-oscars?select=oscars.xlsx
streaming -- Github repository relayed from Crawlora article: https://github.com/Crawlora-org/streaming-fragmentation-data/blob/main/data/broad-titles.csv
imdb -- IMDbData: https://datasets.imdbws.com/ (title.ratings.tsv.gz)
rt -- Mendeley Data: https://data.mendeley.com/datasets/kbpvrwfp5z/1

## Notebook Order
The notebooks can be run in any order to understand the key takeaways, however running the notebooks from Q1 to Q3 to Q2 brings the best flow of reasoning between each analysis.

## Contribution Statement
Ryan: I helped to gather the datasets, organize README.md, write 00_load_data, write all of q1_ryan its associated slides in the presentation.
Brindha:Helped gather datasets, assembled proposal.ipynb, write all of q3_brindha.ipynb and its associated slides in the presentation.
Lola:

## Key Takeaways
Features on Success (Q1): Release timing and studio backing drive movie returns more than movie metrics or genres alone. Smaller budgets can still yield outsized ROI when paired with well-timed windows, while established studios/production companies give platforms a clear edge in catalog strength and subscriber pull.

Platform Ratings (Q2):  IMDb and TMDb ratings were moderately correlated, with some variation across streaming platforms. However, platform differences were not consistent across both rating systems and were limited by filtering choices and sample sizes. Overall, no clear strong association was found between streaming platform and movie ratings in the filtered sample.

Oscar Winning Predictors (Q3): Gender and Racial diversity were not strong predictors of winning rates amongst oscar nominees, with an auc of ~0.53 across all features.
