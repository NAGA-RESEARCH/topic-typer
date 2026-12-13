# TopicTyper v6.0 — Learn While You Type

An open-learning typing and reading platform built by **NAGA Research**. Learn Wikipedia topics, practice targeted key drills, and build developer typing speed across real programming languages and algorithms.

[![Live Demo](https://img.shields.io/badge/Live-Render-success?style=for-the-badge)](https://topic-typer.onrender.com)
[![Version v6.0](https://img.shields.io/badge/Version-v6.0-blue?style=for-the-badge)](https://github.com/NAGA-RESEARCH/topic-typer)

---

## Features

1. **Wikipedia & Curated Topic Typing (`/`):**
   - Fetch and cache Wikipedia articles (`CachedTopic` & `CuratedTopic`) or jump into random topics.
   - **Single-Character Space Handling:** Pressing `Space` mid-word evaluates strictly against `targetText[currentIndex]`, marking only the mismatched character as `.incorrect` without skipping the rest of the word.
   - **Zero Line Clipping:** `white-space: pre-wrap` keeps multiline text and code blocks cleanly wrapped.

2. **Code Arena (`/code/`):**
   - Practice typing real programming snippets and algorithms across multiple languages (`CodeSnippet`).

3. **Targeted Practice & Recommendations (`/practice/`):**
   - Personalized drills (`PracticeDrill`) and weak-key analytics (`KeyStat`, `recommendations.py`) to focus on your slowest or most error-prone keys.

4. **Web Audio Sound Design & Ambient Focus:**
   - Multi-profile synthesized mechanical keyboard audio (`Creamy`, `Midnight`, `Tactile Brown`, `Clicky Blue`, `Retro Typewriter`).
   - Built-in **Ambient Focus Pad** low-pass concentration drone using Web Audio API oscillators.

5. **Community, Profiles & Analytics (`/community/`, `/profile/`):**
   - User accounts (`signup`, `login`, `logout`), typing session history (`TypingSession`), WPM/accuracy analytics, and community posts with upvotes and comments.

---

## Local Setup

```bash
git clone https://github.com/NAGA-RESEARCH/topic-typer.git
cd topic-typer
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Run tests:

```bash
python manage.py test
```

---

## Key Routes & API Endpoints

- **Pages:** `/`, `/code/`, `/practice/`, `/community/`, `/profile/`, `/about/`
- **Topics & Code API:** `/api/topic/`, `/api/topic/random/`, `/api/topics/catalog/`, `/api/code/snippets/`
- **Session & Analytics API:** `/api/session/save/`, `/api/analytics/`, `/api/recommendations/`

---

## Tech Stack

- **Backend:** Django 6.1.3, SQLite, Gunicorn, WhiteNoise
- **Frontend:** Vanilla JS, HTML5 Canvas, Web Audio API, CSS3
- **Hosting:** Render (`https://topic-typer.onrender.com`, via `build.sh`)

---

Built by **NAGA Research** (@AK_Bisariya).
