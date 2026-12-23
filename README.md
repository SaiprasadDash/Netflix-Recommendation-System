# 🎬 Movie Recommendation System

A movie recommendation web application that helps users discover movies through intelligent content-based recommendations, genre-based suggestions, and real-time movie search.

The application combines **TF-IDF and cosine similarity** for finding similar movies with **TMDB API** integration for movie information, posters, trending movies, and genre-based recommendations.

## 🚀 Features

- **Movie Search:** Search movies by title with keyword-based suggestions.
- **Trending Movies:** Explore trending movies and discover popular titles.
- **Movie Details:** View movie descriptions, release dates, genres, posters, and backdrops.
- **Content-Based Recommendations:** Find similar movies using TF-IDF vectorization and cosine similarity.
- **Genre-Based Recommendations:** Discover movies belonging to similar genres.
- **Interactive Interface:** Browse movies through a Streamlit-powered interface.
- **REST API:** FastAPI backend provides endpoints for search, movie details, and recommendations.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | Backend REST API |
| Streamlit | Interactive frontend |
| Pandas | Dataset processing |
| NumPy | Numerical operations |
| Scikit-learn | TF-IDF and cosine similarity |
| SciPy | Sparse matrix operations |
| TMDB API | Movie information and posters |
| HTTPX | Asynchronous API requests |

## 🏗️ Project Architecture

The application consists of two main components:

**1. Frontend – Streamlit (`app.py`)**
- Provides the interactive movie browsing interface.
- Handles movie search and suggestions.
- Displays movie details and recommendation results.
- Communicates with the FastAPI backend.

**2. Backend – FastAPI (`main.py`)**
- Exposes REST API endpoints.
- Loads the precomputed movie dataset and TF-IDF resources.
- Calculates content-based recommendations.
- Fetches movie information from TMDB.

## 📂 Project Structure

```text
Netflix-Recommendation-System/
│
├── app.py                  # Streamlit frontend
├── main.py                 # FastAPI backend
│
├── movies.ipynb            # Movie data exploration and processing
├── movies_metadata.csv     # Movie metadata dataset
│
├── df.pkl                  # Processed movie DataFrame
├── indices.pkl             # Movie title-to-index mapping
├── tfidf.pkl               # Trained TF-IDF vectorizer
├── tfidf_matrix.pkl        # Precomputed TF-IDF matrix
│
├── requirements.txt        # Python dependencies
├── runtime.txt             # Python runtime version
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/SaiprasadDash/Netflix-Recommendation-System.git

cd Netflix-Recommendation-System
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure TMDB API Key

Create a `.env` file in the project root directory:

```env
TMDB_API_KEY=your_tmdb_api_key
```

Get your API key from [The Movie Database (TMDB)](https://www.themoviedb.org/).

### 5. Start the FastAPI Backend

```bash
uvicorn main:app --reload --port 8000
```

Backend will run at:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

### 6. Start the Streamlit Frontend

Open another terminal, activate the virtual environment, and run:

```bash
streamlit run app.py
```

The frontend will be available at:

```text
http://localhost:8501
```

**Note:** For local development, update `API_BASE` in `app.py` to:

```python
API_BASE = "http://127.0.0.1:8000"
```

## 🧠 Recommendation Approach

### 1. TF-IDF Vectorization

TF-IDF (Term Frequency-Inverse Document Frequency) converts movie-related text features into numerical vectors.

It helps identify important terms and represent movie content mathematically.

### 2. Cosine Similarity

The system uses cosine similarity to measure the similarity between movie vectors.

\[
\text{Cosine Similarity}(A,B)=
\frac{A\cdot B}{\|A\|\|B\|}
\]

Movies with higher similarity scores are considered more relevant recommendations.

### 3. Genre-Based Recommendations

The application uses TMDB movie metadata to identify a selected movie's genre and discover other movies belonging to the same genre.

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check API health |
| GET | `/home` | Get trending or popular movies |
| GET | `/tmdb/search` | Search movies using TMDB |
| GET | `/movie/id/{tmdb_id}` | Get movie details |
| GET | `/recommend/genre` | Get genre-based recommendations |
| GET | `/recommend/tfidf` | Get TF-IDF recommendations |
| GET | `/movie/search` | Get movie details and combined recommendations |

## 🌐 External Services

- [TMDB API](https://developer.themoviedb.org/docs) – Movie metadata, posters, search, and discovery.
- [Streamlit](https://streamlit.io/) – Frontend application framework.
- [FastAPI](https://fastapi.tiangolo.com/) – Backend API framework.

## 👨‍💻 Author

**Saiprasad Dash**

- GitHub: [@SaiprasadDash](https://github.com/SaiprasadDash)

---

⭐ If you find this project useful, consider giving it a star!