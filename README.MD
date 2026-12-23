<div align="center">

<h1>🎬 Movie Recommender System</h1>

<p><b>Pick a movie you like and discover similar ones.</b><br>
A content-based recommender built with Python and the TMDB 5000 dataset.</p>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
</p>

<p>
  <a href="#-overview">Overview</a> •
  <a href="#-how-it-works">How It Works</a> •
  <a href="#-project-structure">Structure</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

</div>

<br>

## 📌 Overview

This project recommends movies based on **content similarity**. It compares the details of each film and returns those closest to the title you select, so no user ratings or watch history are needed.

<br>

## ⚙️ How It Works

| Step | Stage | What happens |
|:---:|---|---|
| 1 | **Load** | Read and merge the movie and credits data |
| 2 | **Prepare** | Clean the data and build text features for each movie |
| 3 | **Compare** | Convert text to vectors and measure similarity |
| 4 | **Recommend** | Return the most similar movies |

<br>

## 📂 Project Structure

```text
Movie-Reccomender-System/
├── Notebook.ipynb            # Data processing and recommendation logic
├── tmdb_5000_movies.csv      # Movie details
├── tmdb_5000_credits.csv     # Cast and crew details
├── movie_list.pkl            # Saved movie data
├── movie_dict.pkl            # Saved movie data
└── README.MD
```

> **Note:** `similarity.pkl` is not included in the repository. Run the notebook to generate it.

<br>

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/anushkagargnitjsr/Movie-Reccomender-System.git
cd Movie-Reccomender-System
```

**2. Install the dependencies**

```bash
pip install notebook pandas numpy scikit-learn nltk
```

**3. Run the notebook**

```bash
jupyter notebook Notebook.ipynb
```

<br>

## 📊 Dataset

[TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) from Kaggle.

<br>

---

<div align="center">

<p>Made by <a href="https://github.com/anushkagargnitjsr"><b>Anushka Garg</b></a></p>

<p>⭐ If you found this project useful, consider giving it a star.</p>

</div>