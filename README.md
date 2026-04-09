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
