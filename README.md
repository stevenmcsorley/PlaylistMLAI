# Playlist AI

Generate YouTube playlists from AI-curated recommendations. The project is a full-stack app with a React frontend, a Go API, and a FastAPI embeddings service backed by Postgres + pgvector.

## What it does

- Authenticates users and stores sessions server-side
- Connects to YouTube via OAuth to create playlists and add videos
- Generates recommendations through the curator pipeline, using embeddings for similarity
- Manages recipes and curated playlist runs from the web UI

## AI and recommendation flow

The AI in this app is a text-embedding pipeline that ranks candidate videos for each recipe.

- Candidate fetch: the API pulls YouTube search results per recipe query/channel and stores them as candidates.
- Embeddings: the embeddings service (Sentence Transformers) generates vectors from text metadata like title, description, and channel.
- Vector search: candidates are stored in Postgres with pgvector; the curator scores similarity against a recipe query vector.
- Recipe vectors: each recipe combines queries/channels into a single query string that is embedded and used for ranking.
- Suggestions: the top-ranked, filtered candidates become suggestions; diversity and freshness settings shape the mix.
- Taste profile: accepted suggestions can update a user taste vector that boosts future ranking.

Notes:
- The system uses text metadata only; it does not process audio or video content.
- The embeddings service runs locally (FastAPI sidecar) and is called by the Go API.

## Services

- `web/`: React + Vite SPA
- `api/`: Go API (auth, recipes, YouTube integration, curator)
- `embeddings/`: FastAPI service for text embeddings
- Postgres + pgvector: stores users, sessions, recipes, and vectors

## Quick start (Docker Compose)

This is the easiest way to run the full stack locally.

```bash
cd api
docker compose up -d --build
```

Default endpoints:

- `http://localhost/` - Web UI (Caddy reverse proxy)
- `http://localhost/api/health` - API health check

To stop:

```bash
cd api
docker compose down
```

## Local development

### Web

```bash
cd web
npm install
npm run dev
```

### API

```bash
cd api
cp .env.example .env
# Edit .env with your local config
go run ./cmd/api
```

### Embeddings

```bash
cd embeddings
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python server.py
```

## API endpoints (high level)

- `/api/auth/*` - signup/login/logout
- `/api/me` - current user
- `/api/youtube/*` - OAuth + playlist operations
- `/api/health` - health check

## Notes

- The docker compose stack sets default env vars in `api/docker-compose.yml`.
- The web app talks to the API with relative paths and cookie-based auth.
