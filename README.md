# Watchlist Movie App

A movie discovery app built with React. Browse popular movies, search the TMDB catalog, and see the most searched movies ranked with Appwrite.

**Live app:** [watchlist-movie-app-alpha.vercel.app](https://watchlist-movie-app-alpha.vercel.app)

## Features

- Browse popular movies from TMDB.
- Search for movies by title.
- Track search counts in an Appwrite database.
- Show the five most searched movies.

## Built with

- React
- Vite
- Tailwind CSS
- Appwrite
- The Movie Database (TMDB) API

## Run locally

1. Clone the repository and install its dependencies:

   ```sh
   git clone https://github.com/literally-kafui/watchlist-movie-app.git
   cd watchlist-movie-app
   npm install
   ```

2. Create a `.env.local` file in the project root with your own credentials:

   ```env
   VITE_TMDB_API_KEY=your_tmdb_api_key
   VITE_APPWRITE_ENDPOINT=https://YOUR_REGION.cloud.appwrite.io/v1
   VITE_APPWRITE_PROJECT_ID=your_appwrite_project_id
   VITE_APPWRITE_DATABASE_ID=your_appwrite_database_id
   VITE_APPWRITE_COLLECTION_ID=your_appwrite_collection_id
   ```

3. Start the development server:

   ```sh
   npm run dev
   ```

## Appwrite collection fields

The Appwrite collection should include these attributes:

| Attribute | Type | Purpose |
| --- | --- | --- |
| `searchTerm` | String | Search phrase used to find the movie |
| `count` | Integer | Number of times the search was recorded |
| `movie_id` | Integer | TMDB movie ID saved for the search |
| `poster_url` | String | URL for the movie poster |

The app's Appwrite project needs permissions that allow the client to read and write these documents.

## Deploy to Vercel

The app is deployed on Vercel. From the project root, deploy future changes with:

```sh
vercel deploy --prod
```

Vercel builds the app with `npm run build` and serves the `dist` directory. Keep the five environment variables above set in the Vercel project's Production environment before deploying.

The `.env.local` file is ignored by Git. Keep credentials out of committed files. Variables prefixed with `VITE_` are included in client-side code, so use only credentials intended for browser use and configure provider-side restrictions where available.
