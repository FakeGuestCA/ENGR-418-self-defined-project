# ENGR 418 Self-defined Project
# Spotify Music Dataset: Dimensionality Reduction
## Group 27: Trevor Wu, Fortune Olawale, Nate Katzer
# 1. Project Overview
This project explores dimensionality reduction techniques using Spotify track data. The objective is to reduce a collection of audio features into three dimensions and visualize relationships and similarities between tracks using interactive 3D scatter plots.

Three dimensionality reduction techniques are implemented and compared:
1. Principal Component Analysis (PCA): A linear technique that identifies directions of maximum variance in the data.
2. Uniform Manifold Approximation and Projection (UMAP): A nonlinear technique that attempts to preserve local and broader data structure.
3. t-Distributed Stochastic Neighbour Embedding (t-SNE): A nonlinear technique primarily focused on preserving local similarities between data points.

The resulting visualization allows tracks from different musical genres to be explored and compared based on their audio characteristics.

# 2. Directory Description
1. `notebooks/`: Contains the Jupyter notebook for the Spotify dataset dimensionality reduction.
2. `spotify dataset/`: Contains the Spotify dataset used in the Jupyter notebook.

# 3. Dataset
The project uses the [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset), originally obtained from Kaggle.

The dataset contains Spotify track information, including audio features such as danceability, energy, loudness, speechiness, acousticness, instrumentalness, liveness, and tempo.

A copy of `dataset.csv` is provided in the `spotify dataset/` directory of this repository.

**Note** that an account may be required to access the original Kaggle dataset. Refer to its original source for dataset licensing and usage terms.

# 4. Methodology
The notebook follows these main steps:
1. Data Inspection: Examine the dataset structure, identify duplicate tracks, and investigate the selected audio features.
2. Data Preparation: Consolidate duplicate track entries, select six musical genres, and create a balanced sample of 100 tracks per genre.
3. Feature Standardization: Standardize eight selected audio features using `StandardScaler`.
4. Dimensionality Reduction: Apply PCA, UMAP, and t-SNE to reduce the standardized feature matrix into three dimensions.
5. Visualization: Generate interactive 3D scatter plots using Plotly to explore track distributions and potential genre groupings.

**Note** that a fixed random seed of 42 is used where applicable to improve reproducibility.

# 5. Running the Notebook
The notebook is designed to run using Google Colab.
1. Clone or download this repository.
2. Open `notebooks/SpotifyData.ipynb` in Google Colab.
3. Download the Spotify dataset `dataset.csv` from the repository's `spotify dataset/` directory or the Kaggle link provided above.
4. Upload `dataset.csv` to the Colab runtime when prompted by the notebook's setup instructions.
5. Run the notebook cells from beginning to end.

The notebook installs the UMAP dependency and imports the remaining required libraries (NumPy, Pandas, Plotly, Scikit-learn).

**Note** that the dataset must be uploaded to the Colab runtime using the exact filename `dataset.csv` so that it can be loaded from `/content/dataset.csv`

# 6. Visualization
The notebook generates interactive three-dimensional visualizations for each dimensionality reduction technique. Tracks are colour-coded according to their selected genre, and additional track information can be viewed by hovering over each individual point.

The PCA and UMAP visualizations also include an animation that gradually reveals the third dimension.

# 7. Results
## 7.1 PCA Results
The three principal components retain 67.2% of the total variance in the original eight audio features. This indicates that a substantial portion of the information in the original dataset is preserved in the three-dimensional representation. However, some information is lost during dimensionality reduction.

The resulting visualization provides a linear representation of the dataset, allowing the distribution and overlap of tracks across the six selected genres to be explored.

## 7.2 UMAP Results
The UMAP visualization provides a nonlinear representation of the Spotify tracks based on their audio features. This three-dimensional embedding allows potential groupings and similarities between tracks to be explored.

Of particular interest is the extent to which tracks belonging to the same genre appear near one another (such as "industrial" in light blue and "synth-pop" in red), and the degree of overlap between different genres (such as "tango" in orange and "indie" in purple). These patterns provide insight into how musical genres relate to one another based on their numerical audio characteristics.

## 7.3 t-SNE Results
The t-SNE visualization provides another nonlinear representation of the dataset, with an emphasis on preserving local similarities between tracks.

The resulting distribution can be examined for clusters of nearby tracks and potential separation between genres. For example, new-age (blue) can be seen fairly separated between the other genres, while the other genres such as salsa (green), synth-pop (red), and indie (purple) are clustered together. Comparing this visualization with UMAP also provides an opportunity to observe how different nonlinear dimensionality reduction techniques repesent the same dataset.

# 8. Comparison and Discussion
The three dimensionality reduction techniques provide different representations of the same standardized Spotify audio features.

PCA offers a linear representation that retains 67.2% of the original dataset's variance across three components. UMAP and t-SNE use nonlinear approaches to represent relationships between tracks, with UMAP considering broader neighbourhood structure and t-SNE emphasizing local similarities.

Comparing the resulting visualizations helps illustrate how the choice of dimensionality reduction technique influences the representation of the dataset. However, the apparent separation or clustering of genres should be interpreted cautiously, as the visualizations alone do not establish how accurately the genres can be distinguished.

In short, this project demonstrates how dimensionality reduction can be used to explore high-dimensional music data and visualize potential relationships between tracks using different approaches.