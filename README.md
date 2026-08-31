# Movie Recommendation System

A content-based movie recommender built with **Python** and **Streamlit**. Pick a movie you like, and the app suggests five similar titles — complete with posters pulled live from **The Movie Database (TMDB) API**.

## How It Works

The app relies on a precomputed similarity matrix to find movies that are most alike in content (genre, cast, crew, keywords, plot, etc.). When you select a movie:

1. The app looks up that movie's index in the dataset.
2. It grabs that movie's similarity scores against every other movie.
3. It sorts and returns the top 5 most similar titles.
4. For each recommendation, it calls the TMDB API and fetches the poster image.

## Tech Stack

- **Python**
- **Streamlit** – web app UI
- **Pandas / NumPy** – data handling
- **Requests** – TMDB API calls
- **Pickle** – loading the precomputed movie data and similarity matrix

## Project Structure

```
Movie_recommendation_system/
├── app.py            # Streamlit app — UI + recommendation logic
├── movie.pkl          # Movie dataset
├── movie_dict.pkl      # Movie metadata (titles, IDs) used to build the DataFrame
├── requirements.txt    # Python dependencies
├── setup.sh            # Streamlit server config, used for deployment
└── .gitignore
```

> **Note:** `app.py` also expects a `similarity.pkl` file (the precomputed cosine similarity matrix) in the project root. It isn't currently checked into this repo — most likely because of its file size — so you'll need to generate it yourself before the app will run. See [Generating the Similarity Matrix](#generating-the-similarity-matrix) below.

## Getting Started

### Prerequisites

- Python 3.8+
- A free TMDB API key ([request one here](https://www.themoviedb.org/settings/api))

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/Darshh16/Movie_recommendation_system.git
   cd Movie_recommendation_system
   ```

2. (Recommended) Create a virtual environment
   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   ```

3. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```

4. Add your TMDB API key

   Open `app.py` and replace the placeholder key in `fetch_poster()`:
   ```python
   response = requests.get('https://api.themoviedb.org/3/movie/{}?api_key=YOUR_API_KEY'.format(movie_id))
   ```
   For security, it's best to load this from an environment variable rather than hardcoding it.

5. Run the app
   ```bash
   streamlit run app.py
   ```

   The app opens in your browser at `http://localhost:8501`.

## Generating the Similarity Matrix

If `similarity.pkl` is missing, you'll need a script or notebook that:

1. Loads a movie dataset (e.g., the TMDB 5000 Movies dataset).
2. Builds a combined "tags" feature from genres, keywords, cast, crew, and overview.
3. Vectorizes the tags (e.g., with `CountVectorizer` or `TfidfVectorizer`).
4. Computes pairwise cosine similarity across all movies.
5. Saves the result with:
   ```python
   pickle.dump(similarity, open('similarity.pkl', 'wb'))
   ```

## Deployment

`setup.sh` configures Streamlit's server settings (port, headless mode) for platform-as-a-service hosts like Heroku. To deploy there, add a `Procfile` with:
```
web: sh setup.sh && streamlit run app.py
```

## Known Quirks / Possible Cleanup

A few small things worth polishing when you get a chance:
- The selectbox prompt currently reads *"How would you like to be contacted?"* — likely a copy-paste leftover; consider *"Select a movie"* instead.
- `app.py` imports `movies` and `click.option`, neither of which is actually used — safe to remove.
- The TMDB API key is hardcoded as a placeholder — swap in your own (ideally via an environment variable) before running.

## License

This project is licensed under the [MIT License](LICENSE).
