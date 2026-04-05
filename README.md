# YOUTUBE_SPOTIFY-CASE-STUDY-
Excited to share my latest project on YouTube &amp; Spotify Data Cleaning and Preparation using Power BI



YouTube & Spotify Data Cleaning and Preparation using Power BI
[A] Project Overview
This project focuses on cleaning and preparing real-world music streaming data collected from Spotify and YouTube platforms. The dataset includes track details, artist information, audio features, and engagement metrics such as views, likes, comments, and streams.

The primary goal was to transform raw and inconsistent data into a structured, reliable dataset suitable for Business Intelligence reporting using Power BI.

[B] Objectives
Clean raw dataset using Power Query

Ensure consistency in formats and naming conventions

Handle missing and invalid values

Prepare structured data for dashboard creation

Enable comparison of Spotify and YouTube performance

Identify factors influencing song popularity

[C] Dataset Information
Track Details
Track Name

Artist Name

Album Information

Platform Identifiers

Engagement Metrics
Views

Likes

Comments

Stream Counts

Audio Features
Danceability

Energy

Tempo

Loudness

Valence

Liveness

Acousticness

Instrumentalness

Speechiness

Platform Information
Spotify Track ID

Spotify Album Link

YouTube Video Link

Licensed Content Flag

Official Video Indicator

[D] Tools and Technologies
Power BI Desktop – Data visualization and reporting

Power Query Editor – Data cleaning and transformation

Data Validation Techniques

Column Splitting and Transformation

Data Type Correction

[E] Data Cleaning Steps
1. Handling Missing Values
Removed records with null values in key columns

Replaced missing engagement metrics using artist-level averages

Filtered records with missing licensing information

Applied downfill techniques where applicable

2. Fixing Merged Columns
Split combined columns into separate fields:

Spotify Info → Album Link, Track ID

YouTube Info → Video Link, Track Title

3. Standardizing Naming Conventions
Converted column names to consistent Title Case

Standardized text formatting

Removed extra spaces

Ensured consistent boolean values

4. Removing Irrelevant Columns
Removed unnecessary columns:

Random Column 1

Random Column 2

Unnamed: 0

5. Correcting Data Types
Converted text values to numeric format

Cleaned invalid characters

Ensured correct decimal formats

6. Fixing Invalid Data Entries
Identified "invalid_data" values

Replaced invalid values with NULL

Applied statistical imputation techniques

7. Removing Duplicate Records
Checked duplicates using:

Track Name

Artist Name

Album Title

Platform identifiers

Verified dataset integrity

8. Reordering Columns
Organized columns logically for dashboard development:
Track → Artist → Album → Platform → Audio Features → Performance Metrics

[F] Key Insights
Engagement metrics vary across platforms

Audio features like danceability and energy influence popularity

Data quality significantly impacts analysis accuracy

Clean data improves reliability of insights

[G] Project Outcome
Cleaned and structured dataset ready for analysis

Improved data consistency and accuracy

Enabled cross-platform performance comparison

Prepared foundation for Power BI dashboard creation

[H] Limitations
No listener demographic data available

Some missing values estimated statistically

Dataset limited to available platform information

[I] Future Improvements
Add genre-level analysis

Apply machine learning for popularity prediction

Perform time-series trend analysis

Include revenue insights
Link of project data 
https://drive.google.com/drive/folders/1RF-Qp_GNTQ6VUQuZFV8YiuixQxwju-IR
