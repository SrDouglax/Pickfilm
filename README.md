# Pickfilm

Stop scrolling and let chance pick your next movie.

[![MIT License](https://img.shields.io/badge/license-MIT-2f81f7)](LICENSE) [![Next.js 13](https://img.shields.io/badge/Next.js-13-000000?logo=nextdotjs)](https://nextjs.org) [![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)](tsconfig.json) [![Live demo](https://img.shields.io/badge/live-demo-7c3aed)](https://pickfilm.vercel.app)

<table>
  <tr>
    <td align="center"><img width="220" src="https://github.com/user-attachments/assets/54b72af0-111d-438c-87f6-a707901c1083" alt="Pickfilm landing screen"></td>
    <td align="center"><img width="220" src="https://github.com/user-attachments/assets/d577ad6c-cb01-422f-b0d5-254da75eaf8e" alt="Genre list"></td>
    <td align="center"><img width="220" src="https://github.com/user-attachments/assets/24df6d18-ecac-4e59-a727-778a7283cd2d" alt="Filters with streaming services"></td>
    <td align="center"><img width="220" src="https://github.com/user-attachments/assets/4b2715ab-ea51-47f2-8caa-ed5e57984097" alt="A drawn movie with synopsis and trailer"></td>
  </tr>
  <tr>
    <td align="center">Landing</td>
    <td align="center">Pick a genre</td>
    <td align="center">Filters</td>
    <td align="center">Your movie</td>
  </tr>
</table>

Pickfilm draws a movie for you. Pick a genre or leave it to chance, press the button, and get the synopsis, rating, cast, a trailer and where to stream it in Brazil. If you do not like the result, draw again. You can go back to the movies you already saw and share any of them with a link.

Try it at https://pickfilm.vercel.app. The interface is in Portuguese (pt-BR).

## What it does

- **Random draw by genre.** Choose one of the TMDB genres or the random genre option, and a movie is drawn from that genre.
- **Filters for the draw.** Mix popular, most profitable, most recent and most rated movies, include or hide adult titles, and keep only the streaming services you have.
- **Full movie page.** Poster, release year, synopsis, genres, runtime, rating with vote count, the top 15 cast members, the YouTube trailer and the streaming providers.
- **History.** Go back and forward through the movies drawn in the session.
- **Share link.** Every movie has its own link at `/discover/<id>`, shared with the native share sheet or copied to the clipboard.

## How it works

Every draw is a request to the [TMDB API](https://www.themoviedb.org/documentation/api) made from the browser, in Portuguese and for the Brazilian region.

1. The app builds a `discover/movie` query with the selected genre, the streaming services and the adult filter, and only movies released up to yesterday.
2. It picks one of the enabled sort orders at random, takes a random page between 1 and 21 and then a random movie from that page.
3. It loads the movie details, the videos, the watch providers and the credits, and shows them on one screen.

## Tech stack

- Next.js 13 with the App Router, React 18 and TypeScript
- Tailwind CSS
- react-icons and react-hot-toast
- Google Analytics through `@next/third-parties`
- Deployed on Vercel

## Getting started

You need Node.js 18 or newer and pnpm.

```bash
pnpm install
pnpm dev
```

Then open `http://localhost:3000`. The other scripts are `pnpm build`, `pnpm start` and `pnpm lint`.

The TMDB requests are in `src/app/discover/[[...filmId]]/components/movieDisplay/MovieDisplay.tsx` and `src/app/discover/[[...filmId]]/components/setFilters/SetFilters.tsx`. If you reuse the project, create your own TMDB token and use it there.

## Project structure

```
src/app/
  (home)/page.tsx          landing screen
  discover/[[...filmId]]/  draw screen, also opens a movie by id
    components/
      allGenres/           genre list
      setFilters/          draw filters and streaming services
      movieDisplay/        the drawn movie, history and sharing
  layout.tsx               metadata and analytics
src/assets/branding/       logo
```

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB. Movie data, posters and streaming availability come from [TMDB](https://www.themoviedb.org).

## License

Released under the [MIT License](LICENSE).
