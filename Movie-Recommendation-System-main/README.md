
# 🎬 Movie Recommendation System 🎥

A content-based Movie Recommendation System built using **TMDB (The Movie Database) API** and presented through an interactive **Streamlit UI**. This project recommends movies similar to the one selected by the user and displays posters, overviews, and other metadata.

---

## 🚀 Features

- 📡 Fetches real-time data using TMDB API
- 🎯 Recommends movies based on similarity (content-based filtering)
- 🖼️ Displays movie posters, titles, and overviews
- 🧠 Machine learning-powered similarity engine
- ⚡ User-friendly Streamlit interface

---

## 🧰 Tech Stack

- **Frontend/UI:** Streamlit
- **Backend/Data:** TMDB Movie Dataset, TMDB API
- **ML/Recommendation:** Cosine Similarity, TF-IDF/CountVectorizer
- **Language:** Python


---

## 📦 Installation

### 🔧 Prerequisites
- Python 3.7+
- TMDB API Key (get it from [TMDB API](https://www.themoviedb.org/settings/api))

### 🛠️ Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/movie-recommender.git
   cd movie-recommender
   ```

2. **Create and activate a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set your TMDB API key:**
   - Open the Python file where the API key is used (e.g., `app.py` or `recommender.py`)
   - Replace `"YOUR_API_KEY"` with your actual key.

5. **Run the app:**
   ```bash
   streamlit run app.py
   ```

---

## 🧠 How It Works

1. Loads the movie data and similarity matrix (pre-computed using cosine similarity).
2. When a movie is selected, the app finds the top 5 similar movies.
3. Fetches metadata and posters for those movies using the TMDB API.
4. Displays results on the Streamlit UI.

---

## 🗂️ Project Structure

```
movie-recommender/
│
├── app.py                      # Streamlit UI logic
├── recommender.py              # Recommendation engine logic
├── movies.csv / credits.csv    # TMDB movie metadata
├── similarity.pkl              # Precomputed cosine similarity matrix
├── requirements.txt            # Project dependencies
└── README.md                   # Project documentation
```

---

## 📚 Dataset Source

- [TMDB 5000 Movie Dataset on Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)
- Real-time metadata from [TMDB API](https://developer.themoviedb.org/docs)

---



## 🧑‍💻 Author

**Sai Suma Sree Vankayalapati**  
📧 vankayalapatisaisumasree2@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/sai-suma-sree-vankayalapati-aa30782a6) | [GitHub](https://github.com/yourusername)
