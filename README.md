# GK Shoppy

## Local development

```bash
npm install
npm run dev
```

Create a local `.env` file with:

```env
VITE_SUPABASE_URL=your-supabase-url
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

## Containerized run

Build and run with Docker Compose:

```bash
docker compose up --build
```

The container serves the app on port `8080`. Supabase values are injected at container startup through:

```env
VITE_SUPABASE_URL=your-supabase-url
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

## CI/CD

GitHub Actions is configured in `.github/workflows/ci-cd.yml`.

- Pull requests run `typecheck`, `lint`, `build`, and a Docker build smoke test.
- Pushes to `main` or `master` also build and publish a production image to GitHub Container Registry at `ghcr.io/<owner>/<repo>`.

The published image expects these runtime environment variables:

```env
VITE_SUPABASE_URL=your-supabase-url
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```
