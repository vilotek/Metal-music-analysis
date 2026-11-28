# Exploratory Data Analysis of Heavy Metal Music on Spotify

What does Spotify's data say about metal? This project explores 919 classic heavy metal tracks (100 artists, 1968–2022) and their Spotify audio features. I look at how the sound of metal changed over five decades, whether older tracks still hold their own, and what, if anything, explains why some tracks are far more popular than others. Along the way I check where Spotify's audio features seem to struggle with extreme music.

## Overview

**The Central Question: Does Spotify's Algorithm "Understand" Metal?**

Spotify describes every track with numbers such as Energy, Valence, Speechiness and Loudness. They work well for pop or hip-hop, but how do they behave on a genre as extreme as metal? I can't check the algorithm against a correct answer, so I look at what the numbers say and whether they make sense.

**Short answer: partly.** The features pick up real things (the loudness of each era, the energy of the music, the electric sound). They say almost nothing about popularity, and a few of them (Speechiness and Valence) look like they struggle with metal. The details:

- **The Loudness War is easy to see.** Median loudness climbs from about -8.9 dB in the 1970s to about -4.6 dB in the 2000s, and almost all of the jump happens between the 1990s and the 2000s. After that it levels off. Loudness also tells you the era of a track better than most other features: the first PCA component of the audio features, a kind of "intensity" axis, is related to release year too.

- **Old classics are not more popular than newer tracks.** I expected the 1980s legends to dominate, but their median popularity (44) is actually the *lowest* of all decades, while the 2000s and 2010s+ sit at 51–52. The differences are small, but they point the opposite way to the usual "the classics live forever" story.

- **Who plays matters far more than how it sounds.** All ten audio features together explain only about 12% of the variation in popularity. The artist alone explains roughly 45%. In other words, popularity is a story about the band, not about tempo, energy or mood.

- **The Valence Paradox.** Metal scores low on Valence (the average is about 0.38) whether a track is in a major or a minor key. Major tracks are not any "happier" according to Spotify. Many fans experience high energy with low valence as cathartic rather than sad, which a simple valence score cannot capture. This is my interpretation, not something the data tests.

- **The Screaming Artifact (maybe).** Speechiness is strongly linked to Energy (Spearman 0.70). One possible reason is that growls, screams and blast beats look like speech to Spotify's model. The dataset cannot prove this, and speechiness stays low for every track (the maximum is 0.49), but it is a good example of why audio features should be read with care.

- **Keys and modes.** Major is more common than minor (about 59%), and key and mode are clearly related (Cramér's V = 0.36). E, A# and B are mostly minor, while C, D, G and G# are mostly major. The most common keys (D, G, E, A, C) fit open guitar strings and popular down-tunings, but this is only a hypothesis.

- **No two tempo bands.** I started with the idea that metal splits into a slow, heavy group and a fast thrash group. The histogram does not show that: there is a main peak around 100–110 BPM, a smaller one near 125–130 BPM, and a gradual tail of faster tracks.

**Custom Feature: The Aggressiveness Index**

To rank tracks by how aggressive they sound, I built a simple score that rewards loud, high-energy tracks with very low valence:

$$\text{Aggressiveness Index} = \frac{\text{Energy} \times \text{Normalized Loudness}}{\text{Valence} + 0.05}$$

The top of the list is full of tracks by Amon Amarth, Lamb of God, Motörhead and Sepultura. It is a fun descriptive score, not a validated measure: because valence sits in the denominator, tracks with valence close to zero dominate, and the list also includes live versions and bands outside thrash and death metal.

## Methods

Data cleaning (duplicates, missing values), descriptive statistics, comparison of decades (Kruskal-Wallis with effect size), Spearman correlations, chi-squared test with Cramér's V, linear regression of popularity on audio features, PCA, and variance explained by artist and decade (omega-squared).

## Limitations

- The dataset is small and hand-picked ("classic" metal, at most 13 tracks per artist), so it says nothing about how many metal tracks were released in a given year or about metal as a whole.
- There is no subgenre column, so any thrash vs. classic comparison relies on my own knowledge of the bands.
- Spotify's features are model estimates, measured against all music on Spotify and not only metal. Popularity is a snapshot of current streaming.
- Some tracks appear as live or remastered versions, and tracks by the same artist are not independent of each other.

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

The full analysis is an HTML report in the `output/` folder. GitHub shows HTML files as plain code, so download `metal-music-analysis/output/EDA_Metal_Music.html` and open it in any web browser.

## How to Run

1. Clone the repository.
2. Open `metal-music-analysis/scripts/EDA_Metal_Music.Rmd` in RStudio.
3. Install the required packages if you don't have them:

```r
install.packages(c("dplyr", "ggplot2", "corrplot", "knitr", "kableExtra",
                   "scales", "tidyr", "forcats", "mice", "rmarkdown"))
```

4. Click **Knit**. The rendered report appears in `metal-music-analysis/output/`.

## Preview

**Popularity vs Audio Features**  
<img src="metal-spotify-analysis/images/preview1.png" alt="Popularity vs audio" width="800">

**Audio Evolution**  
<img src="metal-spotify-analysis/images/preview2.png" alt="Audio evolution" width="800">

**Distribution of Audio Features**  
<img src="metal-spotify-analysis/images/preview3.png" alt="Audio Features" width="800">

## Data Source

The dataset is publicly available on Kaggle: [Classic Metal Dataset](https://www.kaggle.com/datasets/thebumpkin/900-classic-heavy-metal-tracks-with-spotify-data). The raw file has 922 tracks with their Spotify audio features; 3 duplicates were removed.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

Kornel Kopek
