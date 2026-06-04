# Dataset Characteristics

**[Notebook](exploratory_data_analysis.ipynb)**

## Dataset Information

### Dataset Source
- **Dataset Link:** https://huggingface.co/datasets/polinato/songs_mood
- **Dataset Owner/Contact:** Public Kaggle dataset by user `yamaerenay` with added mood labels
- **Project Dataset Scope:** This project analyzes a combined mood dataset (`more_mood_dataset.csv`) derived from the source tracks, resulting in 375 matched tracks with multilabel mood flags.

### Dataset Characteristics
- **Number of Observations:** 375 tracks
- **Number of Features:** 28 features

### Target Variables/Labels
- **Label Type:** Multilabel classification using binary mood flags
- **Mood Columns:** `happy`, `energetic`, `sad`, `inspirational`, `angry`, `cozy`, `romantic`
- **Mood Counts:** `happy`: 97, `energetic`: 69, `sad`: 69, `inspirational`: 71, `angry`: 29, `cozy`: 21, `romantic`: 42

### Feature Description
- **Track metadata:** `id`, `name`, `artists`, `id_artists`, `release_date` identify tracks and artists and provide release year context.
- **Popularity and duration:** `popularity` (Spotify popularity score) and `duration_ms` (track length in milliseconds).
- **Content flags:** `explicit` indicates whether a track is marked explicit.
- **Core audio features:** `danceability`, `energy`, `valence`, `acousticness`, `speechiness`, `instrumentalness`, `liveness`, `tempo`, `loudness` capture musical characteristics from Spotify.
- **Music theory fields:** `key`, `mode`, `time_signature` describe tonal and rhythmic structure.
- **Mood flag columns:** the dataset includes one-hot style binary columns for mood membership.

## Exploratory Data Analysis

The exploratory data analysis is conducted in the [exploratory_data_analysis.ipynb](exploratory_data_analysis.ipynb) notebook, which includes:

- Data loading and initial inspection
- Statistical summaries and distributions
- Missing value analysis
- Feature correlation analysis
- Data visualization and insights
- Data quality assessment

### Key Findings
- No missing values were found in any of the 28 columns.
- The combined mood dataset contains 375 matched tracks with multilabel binary flags for mood membership.
- Mood counts are: `happy` 97, `energetic` 69, `sad` 69, `inspirational` 71, `angry` 29, `cozy` 21, `romantic` 42.
- Some songs appear in more than one mood category, so labels are not mutually exclusive.
- Repeated artists may still introduce artist-representation bias.
- Correlation analysis was performed across key audio features (`danceability`, `energy`, `valence`, `acousticness`, `tempo`, `loudness`, `speechiness`, `instrumentalness`, `liveness`) to support feature selection and modeling.
