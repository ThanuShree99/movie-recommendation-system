# Movie Recommendation System

A content-based Movie Recommendation System built using Python and Machine Learning, with an interactive web interface developed using Streamlit.

The application recommends five movies similar to a movie selected by the user and fetches their posters dynamically using the TMDB API.

## Live Demo

**Try the application here:**  
[Movie Recommendation System](https://movie-recommend-system-thanu.streamlit.app/)

## Features

- **Movie Selection:** Search for or select a movie from the available dropdown list.
- **Content-Based Recommendations:** Find five movies similar to the selected movie using precomputed similarity scores.
- **Movie Posters:** Fetch movie posters dynamically through the TMDB API.
- **Interactive Interface:** Simple and user-friendly interface built with Streamlit.
- **Cloud Deployment:** Hosted on Streamlit Community Cloud.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Movie dataset handling |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning and similarity computation |
| Streamlit | Web application interface |
| Requests | API communication |
| TMDB API | Movie details and poster retrieval |
| Pickle | Model and dataset serialization |
| Git & GitHub | Version control and source code management |
| Git LFS | Managing large model files |

## How It Works

The application uses a content-based recommendation approach.

1. **Data Preparation:** Movie information is processed to prepare the dataset for recommendation.
2. **Similarity Computation:** Similarity scores between movies are precomputed and stored.
3. **Movie Selection:** The user selects a movie from the application.
4. **Recommendation Generation:** The system identifies the five most similar movies using the stored similarity matrix.
5. **Poster Retrieval:** The TMDB API is used to retrieve posters for the recommended movies.
6. **Display:** The recommended movie titles and posters are displayed through the Streamlit interface.

## Project Structure

```text
movie-recommendation-system/
│
├── app.py
├── requirements.txt
├── .gitignore
├── .gitattributes
│
└── model/
    ├── movie_list.pkl
    └── similarity.pkl
```

| File | Description |
|---|---|
| `app.py` | Main Streamlit application |
| `requirements.txt` | Required Python dependencies |
| `movie_list.pkl` | Processed movie dataset |
| `similarity.pkl` | Precomputed movie similarity matrix |
| `.gitignore` | Excludes unnecessary and sensitive files |
| `.gitattributes` | Git LFS configuration for large files |

## Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/ThanuShree99/movie-recommendation-system.git
```

### 2. Navigate to the Project Directory

```bash
cd movie-recommendation-system
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the TMDB API Key

Create a folder named `.streamlit` in the project directory.

Inside it, create a file named `secrets.toml`:

```toml
TMDB_API_KEY = "your_tmdb_api_key"
```

Replace the placeholder with your own TMDB API key.

**Important:** Never upload your `secrets.toml` file or expose your API key publicly.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

## API Configuration

This project uses the [TMDB API](https://developer.themoviedb.org/docs) to retrieve movie information and posters.

The API key is configured using Streamlit Secrets rather than being hardcoded into the application.

For cloud deployment, add the following to the app's Secrets configuration:

```toml
TMDB_API_KEY = "your_tmdb_api_key"
```

## Deployment

The application is deployed using **Streamlit Community Cloud** and connected to this GitHub repository.

[View Live Application](https://movie-recommend-system-thanu.streamlit.app/)

## Future Enhancements

- Display additional movie information such as genres, ratings, and release dates.
- Improve movie search functionality.
- Add genre-based filtering.
- Enhance the user interface and recommendation experience.

## Acknowledgements

- [The Movie Database (TMDB)](https://www.themoviedb.org/) for movie
