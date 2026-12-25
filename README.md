# Quiz Application

A browser quiz game with three categories — HTML, CSS, and JavaScript — where each run draws 10 random questions from a JSON question bank, shuffles the answers, and scores you against a per-question countdown.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**Live demo:** https://alkeenani.github.io/Quiz-Application/

![Quiz Application welcome screen](docs/screenshot.svg)

## Features

- **Three categories** — HTML, CSS, and JavaScript, each with its own JSON question bank of 15 questions in `src/`
- **10 random questions per run** — questions are shuffled and sliced, so no two runs are identical
- **Shuffled answer order** — the four options are reordered for every question
- **95-second countdown per question** — when time runs out, the current answer is submitted automatically and the quiz moves on
- **Progress bullets** — one bullet per question, highlighted as you advance, plus a live category/question-count header
- **Graded result** — final score with a level label: Perfect (100%), Very Good (80%+), Good (50%+), or Fail

## Tech stack

- **HTML5** — semantic quiz markup (`index.html`)
- **CSS3** — custom stylesheet (`main.css`)
- **Vanilla JavaScript** — quiz state, timer, and scoring (`main.js`); questions loaded with `XMLHttpRequest`
- **JSON** — question banks (`src/Html.json`, `src/Css.json`, `src/JavaScript.json`)

## Getting started

No dependencies or build step. Because questions are fetched from JSON files, serve the folder over HTTP rather than opening it with `file://`:

```bash
git clone https://github.com/alkeenani/Quiz-Application.git
cd Quiz-Application
python -m http.server 8000
# then open http://localhost:8000
```

Pick a category from the dropdown and the quiz starts immediately.

## Project structure

```text
Quiz-Application/
├── index.html          # Welcome screen, category picker, quiz UI
├── main.css            # Styles
├── main.js             # Quiz logic: fetch, shuffle, timer, scoring
├── plan.md             # Original build plan / feature checklist
├── img/
│   └── avatar-05.webp
└── src/
    ├── Html.json         # 15 HTML questions
    ├── Css.json          # 15 CSS questions
    └── JavaScript.json   # 15 JavaScript questions
```

Each question in the JSON banks has a `question`, four `options` (`answers-1` … `answers-4`), and a `correctAnswer`.

## What I learned

- Driving a complete game loop (load → ask → time → score → grade) with plain JavaScript state
- Loading and shuffling external JSON data, and randomizing answer order without losing the correct answer
- Building a countdown that auto-submits on timeout and resets cleanly between questions

## Author

**Mohamed Ebrahim** — MERN Stack / Front-End Developer

- Portfolio: https://my-portfolio-alkenani.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mohamed-alkenani/
- GitHub: [@alkeenani](https://github.com/alkeenani)
