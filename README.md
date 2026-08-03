# TaskAPI

A tiny Flask REST API for managing tasks — built as a CI/CD practice project.
The app itself is intentionally simple; the point is the pipeline around it.

## Endpoints

| Method | Path            | Description        |
|--------|-----------------|---------------------|
| GET    | /health         | Health check        |
| GET    | /tasks          | List all tasks      |
| POST   | /tasks          | Create a task        |
| GET    | /tasks/<id>     | Get one task         |
| PUT    | /tasks/<id>     | Update a task        |
| DELETE | /tasks/<id>     | Delete a task        |

## Run locally

```bash
pip install -r requirements.txt
python src/app.py
# API available at http://localhost:5000
```

## Run tests

```bash
pytest --cov=src tests/
```

## Run with Docker

```bash
docker build -t taskapi .
docker run -p 5000:5000 taskapi
```

## CI/CD Pipeline

Defined in `.github/workflows/ci-cd.yml`. Three stages, each gated on the previous one passing:

1. **test** — installs deps, lints with flake8, runs pytest with coverage. Runs on every push and PR.
2. **build** — builds the Docker image and pushes it to GitHub Container Registry (`ghcr.io`), tagged with both the commit SHA and `latest`. Only runs on pushes (not PRs).
3. **deploy** — runs only on pushes to `main`, after build succeeds. Currently a placeholder step — swap in your real deploy command.

### Setting up the pipeline on your own repo

1. Push this project to a GitHub repo.
2. GitHub Actions runs automatically — check the **Actions** tab.
3. No extra secrets needed for `build`, since it uses the built-in `GITHUB_TOKEN` for GHCR.
4. To make `deploy` do something real, pick one:
   - **Render/Railway/Fly.io**: add a deploy hook and `curl` it in the deploy step.
   - **Your own server**: SSH in via an action like `appleboy/ssh-action` and `docker pull && docker restart`.
   - **Kubernetes**: `kubectl set image ...` using a service account token stored as a secret.
5. (Optional, recommended practice) In your repo's **Settings → Environments**, create a `production` environment and add required reviewers. This adds a manual approval gate before `deploy` runs — a very common real-world CI/CD pattern.

### Ideas to extend this further

- Add a `staging` branch/environment that deploys automatically, while `production` requires manual approval.
- Add a rollback job that redeploys the previous image tag if the health check fails post-deploy.
- Add a Slack/Discord webhook notification on pipeline success/failure.
- Swap in-memory storage for a real database and add a migration step to the pipeline.
