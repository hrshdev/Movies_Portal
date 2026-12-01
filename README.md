# Movies Portal

A responsive React + Vite web application for discovering popular movies, searching titles, filtering by multiple genres, and saving favorites using the TMDB API.

🌐 **Live Site:** [https://movies-portal-hrshdev.vercel.app/](https://movies-portal-hrshdev.vercel.app/)

---

## Features

- **Popular Movies:** Browse trending and popular releases fetched from TMDB.
- **Search:** Instant movie search with URL query synchronization (`?q=...`).
- **Multi-Genre Filtering (`/genres`):** Filter movies by one or more genres.
- **Favorites (`/favorites`):** Save and manage favorite movies across sessions.
- **Interactive Movie Cards:** Flip cards to view synopsis, release details, cast, genres, certifications, and watch provider info.

## Tech Stack

- **Frontend:** React 19, Vite, React Router DOM
- **API:** The Movie Database (TMDB) v3 REST API
- **Styling:** Custom CSS (`frontend/src/css/`)

## Local Development

```bash
git clone https://github.com/hrshdev/Movies_Portal.git
cd Movies_Portal/frontend
npm install
npm run dev
```

Available scripts inside `frontend/`:

```bash
npm run dev      # Start Vite dev server
npm run build    # Build for production
npm run lint     # Run ESLint
npm run preview  # Preview production build
```

## Author & Links

- **Portfolio:** [https://hrshdev.vercel.app/](https://hrshdev.vercel.app/)
- **GitHub:** [github.com/hrshdev](https://github.com/hrshdev)
- **LinkedIn:** [linkedin.com/in/harson-vadivel](https://www.linkedin.com/in/harson-vadivel)
- **Email:** [vadivelharson123@gmail.com](mailto:vadivelharson123@gmail.com)
