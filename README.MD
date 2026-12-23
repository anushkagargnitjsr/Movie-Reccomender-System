Movie Recommender System

A content-based movie recommender that suggests films similar to one you choose, built in Python with the TMDB 5000 dataset.

How it works
Load and merge the movie and credits data.
Clean the data and combine each movie's descriptive details into text features.
Convert the text into vectors and measure the similarity between movies.
Return the movies most similar to the selected title.

Project files

File	                Description
Notebook.ipynb          Data processing and recommendation logic
tmdb_5000_movies.csv	Movie details
tmdb_5000_credits.csv	Cast and crew details
movie_list.pkl          Saved movie data
movie_dict.pkl	        Saved movie data

similarity.pkl is not included in the repository. Run the notebook to generate it.

Dataset

TMDB 5000 Movie Dataset from Kaggle.

Author

Anushka Garg (@anushkagargnitjsr)