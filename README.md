# AI – Movie Recommendation System

## Overview

CineMatch AI is a content-based movie recommendation system that suggests movies based on user preferences and movie similarity. The system utilizes machine learning techniques and cosine similarity to recommend relevant movies, helping users discover new content tailored to their interests.

## Features

* Personalized movie recommendations
* Content-based filtering approach
* Movie similarity analysis using cosine similarity
* Search and discover movies easily
* User-friendly web interface
* Fast and accurate recommendation generation

## Technologies Used

### Backend

* Python
* Django

### Machine Learning

* Scikit-learn
* Pandas
* NumPy

### Frontend

* HTML
* CSS
* JavaScript

### Database

* SQLite

## How It Works

1. User selects or searches for a movie.
2. Movie metadata is analyzed.
3. Cosine similarity calculates related movies.
4. The system recommends the most similar movies.
5. Recommendations are displayed through the web interface.

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/CineMatch-AI.git
cd CineMatch-AI
```

### Create Virtual Environment

```bash
python -m venv env
```

### Activate Environment

Windows:

```bash
env\Scripts\activate
```

### Install Dependencies

```bash
pip install django pandas numpy scikit-learn
```

### Run Migrations

```bash
python manage.py migrate
```

### Start Server

```bash
python manage.py runserver
```

### Open Application

```text
http://127.0.0.1:8000/
```

``
## Future Enhancements

* User authentication and profiles
* Personalized watchlists
* Hybrid recommendation algorithms
* Movie ratings and reviews
* Integration with TMDB API
* Trending and popular movie recommendations

## Key Learning Outcomes

* Machine Learning Fundamentals
* Recommendation Systems
* Content-Based Filtering
* Cosine Similarity
* Data Processing with Pandas
* Django Web Development


