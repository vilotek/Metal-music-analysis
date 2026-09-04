# Exploratory Data Analysis of Heavy Metal Music on Spotify

This project explores a dataset of 922 heavy metal tracks from Spotify, examining their audio features, release trends, and historical evolution. Beyond descriptive statistics, this analysis investigates how Spotify's machine learning algorithms interpret heavy metal and where naive feature extraction fails to capture genre-specific nuances.

## Overview

**The Central Question: Does Spotify's Algorithm "Understand" Metal?**

Spotify quantifies music using features like Valence, Speechiness, and Energy. While effective for pop or hip-hop, applying these standard algorithms to extreme genres reveals systematic misclassifications and fascinating industry anomalies:

- The Screaming Artifact (Speechiness vs. Energy): Extreme vocal techniques (growling, screaming) lack traditional harmonic pitch contours. Spotify’s speech-detection model frequently mistakes these harsh vocal frequencies and blast beats for spoken word, artificially inflating Speechiness in high-intensity tracks.

- The Valence Paradox: Heavy metal tracks score exceptionally low on Valence (musical positivity) regardless of whether they are in a Major or Minor key. However, for metal listeners, high energy combined with low valence induces catharsis rather than sadness—a nuance algorithm-driven recommendation systems often miss.

- The "Loudness War" Footprint: Dynamic range analysis across decades clearly maps the shift from 1980s analog mastering to the extreme digital compression peak of the late 1990s and 2000s, reflecting historical production engineering trends.

- Long-Tail Fan Retention: Unlike pop hits that decay rapidly over time, 1980s metal classics maintain streaming popularity equal to or higher than contemporary releases, proving the long-term catalog valuation of heavy metal.

**Custom Feature Engineering**: The Aggressiveness Index To compensate for Spotify's limitations, a custom Aggressiveness Index was engineered to capture acoustic brutality by combining physical audio energy, dynamic loudness, and musical valence:

$$\text{Aggressiveness Index} = \frac{\text{Energy} \times \text{Normalized Loudness}}{\text{Valence} + 0.05}$$

This composite metric successfully isolates high-velocity thrash/death metal compositions from atmospheric or melodic metal tracks.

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
