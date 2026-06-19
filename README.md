# 🚴 Rob's Peloton Dashboard

An interactive, single-file HTML dashboard visualizing my personal Peloton
workout data for the year. Built with Chart.js and pure HTML/CSS/JS — no
frameworks, no backend, no dependencies to install.

## 🔴 Live Demo
**[View Dashboard →](https://yourusername.github.io/peloton-dashboard/)**

---

## 📊 What's Inside

### 6 Interactive Tabs

| Tab | What You'll Find |
|-----|-----------------|
| **Overview** | Key stats, workout mix donut chart, busiest days of the week, peak hour heatmap |
| **Monthly Trends** | Toggle between calories / distance / workouts by month; weekly distance line chart |
| **Instructors** | Top coaches ranked by sessions, calories burned, and time spent |
| **The Journey 🗺️** | Animated map tracing virtual miles from Bangor, PA southward — how far has the riding taken me? |
| **Top Rides 🔥** | Personal best rides ranked by power output (kJ) |
| **Workout Types 💪** | Per-discipline breakdown — cycling subtypes, strength focus, meditation styles |

---

## ✨ Features

- **Light / Dark mode toggle** — full theme switch including charts and map
- **Animated route map** — SVG North America map with a draw-on route animation
  and scrollable milestone stop cards showing cumulative mileage city by city
- **Interactive charts** — all built with Chart.js 4; monthly bar toggles between
  3 metrics; stacked discipline chart; output comparison bars
- **Discipline deep-dives** — SVG progress bars for every workout subtype
  (Power Zone vs Warm Up vs Cool Down; Core vs Upper Body; and more)
- **100% static** — a single `index.html` file; works offline after first load

---

## 🛠️ How to Update

When a new Peloton export is available:
1. Export your workout history from **[one.peloton.com](https://members.onepeloton.com/)**
   → Account → Workouts → Download Workout History
2. Verify totals against the Peloton site
3. Update the data constants at the top of the `<script>` block in `index.html`
4. Commit and push — GitHub Pages auto-deploys in ~60 seconds

---

## 📦 Tech Stack

| Tool | Purpose |
|------|---------|
| [Chart.js 4](https://www.chartjs.org/) | All charts and visualizations |
| [Tailwind CSS](https://tailwindcss.com/) | Utility styling via CDN |
| [Inter font](https://fonts.google.com/specimen/Inter) | Typography |
| Plain SVG | North America route map |
| CSS custom properties | Light/dark theming |

No npm. No build step. Just open `index.html`.

---

## 🗺️ The Journey

Every mile ridden on the Peloton bike is tracked as a virtual road trip heading
south from **Bangor, PA**. The map traces the route city by city down the
Eastern Seaboard, through Florida, across the Caribbean, and into Mexico —
with each stop labeled with its cumulative distance from home.

---

## 📄 License

Personal project — data is my own Peloton workout history.
Feel free to fork and adapt for your own fitness data!

---

*Generated with Microsoft Copilot · Data source: Peloton workout export*
