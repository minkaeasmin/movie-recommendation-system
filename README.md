# 🎬 CineAI — Movie Recommendation System

A full-featured movie recommendation system built with Django, featuring a custom **AI recommendation engine** using collaborative filtering and content-based filtering.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤖 **AI Recommendations** | Hybrid engine blending content-based + collaborative filtering |
| 🎬 **Movie Catalog** | Browse, search, and filter 24+ movies with genres |
| ⭐ **User Ratings** | Rate movies 1–5 stars with optional reviews |
| ♥ **Watchlist** | Save movies to watch later |
| 👥 **User Auth** | Register, login, and personalized profiles |
| 📊 **Trending** | Community-driven trending rankings |
| 🔍 **Similar Movies** | Per-movie AI-powered similarity engine |

---

## 🚀 Setup (5 minutes)

### 1. Install dependencies
```bash
pip install django
```

### 2. Run migrations
```bash
cd movieai
python manage.py migrate
```

### 3. Seed sample movies
```bash
python manage.py seed_movies
```

### 4. Create admin user (optional)
```bash
python manage.py createsuperuser
```

### 5. Start the server
```bash
python manage.py runserver
```

Open **http://localhost:8000** in your browser.

---

## 🤖 How the AI Works

### Content-Based Filtering
Builds a **feature vector** for each movie from genres, director, and cast. Computes your **taste profile** as a weighted average of vectors from movies you've rated ≥ 4 stars. Recommends movies with the highest **cosine similarity** to your taste profile.

### Collaborative Filtering (User-Based)
Finds users with similar rating histories using cosine similarity. Predicts your rating for unseen movies via **weighted average** of similar users' scores.

### Hybrid Engine
Blends both:
- **40%** content-based score
- **60%** collaborative score

Movies that appear in both algorithms rank highest (perfect match).

---

## 📁 Project Structure

```
movieai/
├── manage.py
├── requirements.txt
├── movieai/
│   ├── settings.py       # Django settings
│   └── urls.py           # Root URL config
└── movies/
    ├── models.py         # Movie, Rating, Watchlist, Genre
    ├── views.py          # All views
    ├── urls.py           # App URL patterns
    ├── admin.py          # Django admin registration
    ├── ai_engine.py      # 🤖 AI recommendation engine
    ├── management/
    │   └── commands/
    │       └── seed_movies.py  # Sample data
    └── templates/movies/
        ├── base.html
        ├── home.html
        ├── browse.html
        ├── movie_detail.html
        ├── recommendations.html
        ├── profile.html
        └── auth.html
```

---

## 💡 How to Get Recommendations

1. Register an account
2. Go to **Browse** and rate at least **3 movies**
3. Click **For You** in the navbar to see your personalized AI picks
4. The more you rate, the better the recommendations get!

---

## 🔧 Adding More Movies

Use the Django admin at `/admin/` or add more entries to the `MOVIES_DATA` list in `movies/management/commands/seed_movies.py` and re-run `python manage.py seed_movies`.

---

## 🌐 Optional: Integrate with TMDB API

To show real movie posters, get a free API key from [themoviedb.org](https://www.themoviedb.org/) and update the `poster_url` field on each Movie via the admin panel.
