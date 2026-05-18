# 🎬 Movie Recommender System

## 📌 Overview

This project implements a **movie recommendation system** designed to help users discover films based on popularity, genre preferences, and recommendation logic.

The goal is to simulate how streaming platforms improve **content discovery**, reduce **choice overload**, and increase **user engagement** through personalized recommendations.

---

## 🎯 Business Problem

Streaming platforms contain thousands of movies, making content discovery difficult for users.

This project aims to:

- Help users find movies they are likely to enjoy
- Improve content discoverability
- Reduce decision fatigue
- Increase user engagement through recommendations

---

## 📊 Dataset

- **Source:** MovieLens Latest Small Dataset
- **Users:** 610
- **Movies:** 9,742
- **Ratings:** 100,836
- **Rating Scale:** 0.5 – 5.0
- **Time Period:** 1995 – 2018

### Main Features

| Feature | Description |
|----------|-------------|
| `userId` | Unique user identifier |
| `movieId` | Unique movie identifier |
| `rating` | User rating score |
| `title` | Movie title |
| `genres` | Movie genres |

---

## 🛠️ Technologies Used

- **Python 3.9+**
- **Pandas** & **NumPy**
- **Scikit-learn**
  - Cosine Similarity
- **Joblib** for model persistence
- **Jupyter Notebook**

---

## 🎯 Recommendation Approaches

### 1. Popularity-Based Recommendation

Recommends highly rated and frequently watched movies.

Useful for:
- New users (**cold start problem**)
- Trending movie suggestions

### 2. Genre-Based Recommendation

Suggests movies based on preferred genres.

Useful for:
- Personalized content exploration
- Preference-based filtering

### 3. Content-Based Filtering *(Future Improvement)*

Recommends similar movies using metadata such as:

- Genres
- Cast
- Director
- Keywords
- Plot similarity

---

## 🔍 Exploratory Insights

### Dataset Statistics

| Metric | Value |
|--------|-------|
| Total Users | 610 |
| Total Movies | 9,742 |
| Total Ratings | 100,836 |
| Rating Range | 0.5 – 5.0 |

### Most Common Genres

| Genre | Number of Movies |
|--------|------------------|
| Drama | 4,361 |
| Comedy | 3,756 |
| Thriller | 1,894 |
| Action | 1,828 |
| Romance | 1,596 |

### Top 10 Most Rated Movies

| Movie | Ratings |
|--------|----------|
| Forrest Gump (1994) | 329 |
| The Shawshank Redemption (1994) | 317 |
| Pulp Fiction (1994) | 307 |
| The Silence of the Lambs (1991) | 279 |
| The Matrix (1999) | 278 |
| Star Wars: Episode IV – A New Hope (1977) | 251 |
| Jurassic Park (1993) | 238 |
| Braveheart (1995) | 237 |
| Terminator 2: Judgment Day (1991) | 224 |
| Schindler’s List (1993) | 220 |

### Rating Distribution

| Rating | Count |
|--------|-------|
| 0.5 | 1,370 |
| 1.0 | 2,811 |
| 1.5 | 1,791 |
| 2.0 | 7,551 |
| 2.5 | 5,550 |
| 3.0 | 20,047 |
| 3.5 | 13,136 |
| 4.0 | 26,818 |
| 4.5 | 8,551 |
| 5.0 | 13,211 |

---

## 📂 Project Structure

```text
movie-recommender-system/
│
├── data/
│   ├── raw/
│   │   ├── ratings.csv
│   │   └── movies.csv
│   │
│   └── processed/
│       ├── ratings_clean.csv
│       ├── movies_clean.csv
│       └── popular_movies.csv
│
├── notebooks/
│   └── movie_recommender.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── recommender.py
│   ├── evaluate.py
│   └── utils.py
│
├── models/
│   ├── movie_id_to_title.pkl
│   ├── movie_title_to_id.pkl
│   └── similarity_matrix.pkl
│
├── images/
│   ├── genre_distribution.png
│   ├── rating_distribution.png
│   ├── top_movies.png
│   └── recommendations_example.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/tomaswoldryk/movie-recommender-system.git
cd movie-recommender-system
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

```bash
jupyter notebook notebooks/movie_recommender.ipynb
```

---

## 💻 Usage Examples

### Get Popular Movies

```python
popular_movies = get_popular_movies(n=10)

print(popular_movies)
```

### Get Recommendations by Genre

```python
comedy_movies = recommend_by_genre(
    genre="Comedy",
    n=10
)

print(comedy_movies)
```

### Movie ID Lookup

```python
movie_id = movie_title_to_id[
    "Toy Story (1995)"
]

print(movie_id)

title = movie_id_to_title[1]

print(title)
```

---

## 🎬 Sample Recommendations

### Popular Movies

- Forrest Gump (1994)
- The Shawshank Redemption (1994)
- Pulp Fiction (1994)
- The Silence of the Lambs (1991)
- The Matrix (1999)

### Comedy Recommendations

- Toy Story (1995)
- Grumpier Old Men (1995)
- Father of the Bride Part II (1995)
- Jumanji (1995)
- Ace Ventura: When Nature Calls (1995)

---

## 📈 Recommendation Performance

### Current System

- **Popularity-Based Filtering**  
  Effective for new users and trending recommendations.

- **Genre-Based Filtering**  
  Personalized recommendations based on genre preferences.

### Future Evaluation Metrics

The next version will include:

- **RMSE / MAE** for rating prediction
- **Precision@K**
- **Recall@K**
- **Recommendation diversity metrics**

---

## 📊 Visualizations Included

- Genre distribution analysis
- Rating distribution
- Most rated movies
- Recommendation examples

---

## 📌 Business Impact

A recommendation system can help platforms:

1. Increase **watch time and engagement**
2. Improve **user satisfaction**
3. Reduce **choice paralysis**
4. Personalize the user experience
5. Improve content discoverability

---

## 🔮 Future Improvements

- Implement **Collaborative Filtering**
  - User-based filtering
  - Item-based filtering
- Build a **Hybrid Recommendation System**
- Add **rating prediction**
- Implement **Matrix Factorization (SVD)**
- Create a **Streamlit web app**
- Build a **real-time recommendation API**
- Include more metadata:
  - Cast
  - Directors
  - Keywords
  - Release year

---

## 👤 Author

**Tomás Gómez**

GitHub: [@tomaswoldryk](https://github.com/tomaswoldryk)