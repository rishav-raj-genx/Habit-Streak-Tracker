# Habit Streak Tracker

A lightweight browser-based habit tracker featuring a 30-day rolling calendar grid, consecutive daily streak tracking, completion percentages, and `localStorage` persistence.

**Live Demo:** [https://rishav-raj-genx.github.io/Habit-Streak-Tracker/](https://rishav-raj-genx.github.io/Habit-Streak-Tracker/)

## Features

- **Habit Management:** Create and delete daily habits dynamically.
- **Rolling 30-Day Calendar:** Toggle completion for any of the last 30 calendar days per habit.
- **Streak & Progress Calculation:** Automatically calculates consecutive completed days ending today alongside a 30-day completion rate.
- **Persistent State:** Saves all habit records in browser `localStorage` under `habit-streak-tracker-data`.

## Tech Stack

- HTML5 & CSS3 (CSS Grid responsive 6-column / 5-column calendar)
- Vanilla JavaScript (`ES6+`, `localStorage`, HTML-escaped template rendering)

## Project Structure

```text
Habit-Streak-Tracker/
├── index.html   # Page structure and habit creation form
├── styles.css   # Light UI styling and responsive grid rules
├── script.js    # State management, 30-day calendar generation, and streak logic
└── LICENSE      # MIT License
```

## Running Locally

No build step is required. Serve the static files using any HTTP server:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080` in your browser.

## Limitations

- Streaks are evaluated backwards starting from today's local date, so skipping today shows a streak of `0` even if yesterday was completed.
- Habit history is stored locally in `localStorage` with no cloud backup or cross-device sync.
- No automated test suite is configured.

## License

Licensed under the [MIT License](LICENSE).
