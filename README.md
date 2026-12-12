# Weather App

A Vue 3 weather app built with Vite. Search for a location and save favorite locations to view current weather and precipitation information. Weather and geocoding data are provided by Open-Meteo.

## Run locally

```sh
npm ci
npm run dev
```

Create a production build with `npm run build`.

## Deploy to GitHub Pages

The GitHub Actions workflow in `.github/workflows/deploy.yml` builds and deploys the app to GitHub Pages whenever changes are pushed to `main`.

After the first push, open the repository's **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The deployed site will be available at:

<https://nachoboy46.github.io/final-project-deployed/>
