# Exploratory Data Analysis of Heavy Metal Music on Spotify

This project explores a dataset of 922 heavy metal tracks from Spotify, examining their audio features, release trends, and the relationships between various sonic characteristics. The analysis was conducted in R and presented as a reproducible R Markdown report.

## Overview

The dataset includes tracks from prominent metal artists spanning several decades. Each track is described by Spotify's audio features—metrics such as energy, valence, danceability, tempo, and key—which are derived algorithmically from the audio signal.

The goal was to understand what makes metal sound like metal in the context of Spotify's numerical feature space, and to see whether any of these features correlate with popularity or reveal patterns in the genre's evolution.

## Key Observations

- Metal tracks have consistently high energy and loudness, with a median energy around 0.88 relative to Spotify's entire catalog.
- Valence—a measure of musical positivity—is low across the board, even for tracks in a major key. This reinforces the inherently dark or aggressive character of the genre.
- The year of release does not predict popularity. Classics from the 1980s are streamed just as much as newer recordings in this dataset.
- A weak but noticeable correlation between speechiness and energy led to an interesting hypothesis: Spotify's algorithm may classify extreme vocals such as growling as "speech", slightly inflating the speechiness score in the most intense tracks.
- No single audio feature strongly predicts popularity. Success in metal appears to be driven by factors outside these quantitative descriptors.

## Repository Structure

```
├── .gitignore
├── LICENSE
├── README.md
│
└── metal-music-analysis/               
    ├── .gitattributes                  
    ├── data/
    │   └── ClassicMetal.csv
    ├── scripts/
    │   └── EDA_Metal_Music.Rmd
    ├── output/
    │   └── EDA_Metal_Music.html
    └── images/
        ├── preview1.png
        ├── preview2.png
        └── preview3.png
```

## Viewing the Report

The full analysis is available as an HTML report in the `output/` folder.  
To view it, download the file `output/EDA_Metal_Music.html` and open it in any web browser.

## How to Run

1. Clone the repository.
2. Open `scripts/EDA_Metal_Music.Rmd` in RStudio.
3. Install the required packages if you don't have them:

```r
install.packages(c("dplyr", "ggplot2", "corrplot", "kableExtra", "scales", "tidyr", "forcats", "mice"))
```
Click Knit to generate the HTML report.

The rendered report will appear in the output/ directory.

## Preview

**Release Trends**  
<img src="metal-spotify-analysis/images/preview1.png" alt="Release trends" width="800">

**Artist Popularity**  
<img src="metal-spotify-analysis/images/preview2.png" alt="Artist popularity" width="800">

**Distribution of Keys by Artist**  
<img src="metal-spotify-analysis/images/preview3.png" alt="Keys by artist" width="800">

## Data Source
The dataset is publicly available on Kaggle:
Classic Metal Dataset (https://www.kaggle.com/datasets/thebumpkin/900-classic-heavy-metal-tracks-with-spotify-data)

It contains 922 tracks with their respective Spotify audio features.

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

Author
Kornel Kopek
