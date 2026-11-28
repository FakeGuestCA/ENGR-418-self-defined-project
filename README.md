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
1. `notebooks/`: Contains the Jupyter notebook used for data inspection, preprocessing, dimensionality reduction, and visualization.
2. `plots/`: Contains the PNG file of the PCA, UMAP, and t-SNE plots.
3. `spotify dataset/`: Contains the Spotify dataset used by the Jupyter notebook.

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
The notebook generates interactive three-dimensional visualizations for each dimensionality reduction technique. Tracks are colour-coded according to their selected genre, and additional track information can be viewed by hovering over individual points.

The PCA and UMAP visualizations also include an animation that gradually reveals the third dimension.

# 7. Results
## 7.1 PCA Results
The three principal components retain 67.2% of the total variance in the original eight audio features. This indicates that a substantial portion of the information in the original dataset is preserved in the three-dimensional representation, while approximately 32.8% is lost during dimensionality reduction.

The resulting visualization provides a linear representation of the dataset, allowing the distribution and overlap of tracks across the six selected genres to be explored.

Picture of the PCA plot can be seen below:
![PCA plot](https://github.com/FakeGuestCA/ENGR-418-self-defined-project/blob/main/plots/pca_plot.png?raw=true)

## 7.2 UMAP Results
The UMAP visualization provides a nonlinear representation of the Spotify tracks based on their audio features. This three-dimensional embedding allows potential groupings and similarities between tracks to be explored.

One observation is the proximity between certain genres, such as industrial (light blue) and synth-pop (red), suggesting similarities in their audio feature representations. On the other hand, genres such as tango (orange) and indie (purple) show some degree of overlap, indicating that tracks from different genres can share similar audio characteristics.

These patterns demonstrate how UMAP can reveal potential relationships between musical genres that may not be as apparent when examining the original eight-dimensional feature space.

Picture of the UMAP plot can be seen below:
![UMAP plot](https://github.com/FakeGuestCA/ENGR-418-self-defined-project/blob/main/plots/umap_plot.png?raw=true)

## 7.3 t-SNE Results
The t-SNE visualization provides another nonlinear representation of the dataset, with an emphasis on preserving local similarities between tracks.

One noticeable observation is that new-age (blue) appears relatively separated from the other genres. This suggests that the selected new-age tracks may have audio feature characteristics that differ from those of the other genres. In contrast, genres such as salsa (green), synth-pop (red), and indie (purple) appear more closely grouped together, indicating potential similarities in their audio feature representations.

Comparing this visualization with UMAP also demonstrates how different nonlinear dimensionality reduction techniques can produce different representations of the same dataset.

Picture of the t-SNE plot can be seen below:
![t-SNE plot](https://github.com/FakeGuestCA/ENGR-418-self-defined-project/blob/main/plots/t-sne_plot.png?raw=true)

# 8. Comparison and Discussion
The three dimensionality reduction techniques provide different representations of the same standardized Spotify audio features.

PCA offers a linear representation that retains 67.2% of the original dataset's variance across three components. UMAP and t-SNE use nonlinear approaches to represent relationships between tracks, with UMAP considering neighbourhood structure and t-SNE emphasizing local similarities.

The resulting visualizations demonstrate that different dimensionality reduction techniques can reveal different patterns within the same dataset. For example, the t-SNE visualization shows a relatively distinct grouping of new-age tracks, while UMAP reveals potential similarities and overlap between other genres, such as industrial and synth-pop.

However, these visualizations should be interpreted carefully. The apparent separation or clustering of genres does not necessarily establish how accurately the genres can be distinguished. Additionally, the embeddings do not preserve every relationship present in the original feature space.

In short, this project demonstrates how dimensionality reduction can be used to explore high-dimensional music data, potential relationships between tracks, and visualize similarities between tracks using different approaches.
