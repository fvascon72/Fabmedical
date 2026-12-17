# Fabmedical

A small three-tier demo app for a fictional medical conference. It lists sessions and speakers and shows runtime stats. It is designed to be containerized and deployed to Azure (Container Registry, Cosmos DB with the MongoDB API).

```
Browser -> content-web (Angular + Express proxy) -> content-api (Express) -> MongoDB
```

## Components

| Folder | Description | Stack | Port |
|---|---|---|---|
| `content-web` | Angular 10 SPA (Home, Sessions, Speakers, Stats). `app.js` serves the built SPA and proxies `/api/*` to content-api. | Angular, Express | 3000 |
| `content-api` | REST API: `GET /sessions`, `GET /speakers`, `GET /stats`. | Node, Express, Mongoose | 3001 |
| `content-init` | One-shot job that clears and seeds the `sessions` and `speakers` collections from `json/*.json`. | Node, Mongoose | - |

## Configuration

| Variable | Used by | Default |
|---|---|---|
| `MONGODB_CONNECTION` | content-api, content-init | `mongodb://localhost:27017/contentdb` |
| `CONTENT_API_URL` | content-web | `http://localhost:3001` (set in Dockerfile) |
| `PORT` | content-web | `3000` |

## Run locally

Requires Node.js and a running MongoDB.

```bash
# 1. Seed the database (this deletes existing sessions and speakers)
cd content-init && npm install && npm start

# 2. Start the API
cd ../content-api && npm install && npm start

# 3. Build and start the web app
cd ../content-web && npm install && npx ng build && node app.js
```

Then open http://localhost:3000.

## Docker

Each folder has its own multi-stage Dockerfile:

```bash
docker build -t content-api ./content-api
docker build -t content-web ./content-web
docker build -t content-init ./content-init

docker run -d -p 3001:3001 -e MONGODB_CONNECTION=<mongo-uri> content-api
docker run -d -p 3000:3000 -e CONTENT_API_URL=http://<api-host>:3001 content-web
docker run --rm -e MONGODB_CONNECTION=<mongo-uri> content-init
```

## CI

GitHub Actions workflows in `.github/workflows/` build and push the `content-api` and `content-web` images to Azure Container Registry on pushes to `master` that touch the matching folder. They require the `ACR_USERNAME` and `ACR_PASSWORD` repository secrets. They can also be run manually.

## Load testing

`perftest.sh` launches 250 parallel `mongo` shell inserts against a Cosmos DB account. Replace the `[SUFFIX]` and `[PASSWORD]` placeholders before use. Do not commit real credentials.
