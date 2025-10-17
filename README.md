# FastAPI JSON-only LLM Task Runner

A small API that uses a single `OPENAI_KEY` to ask an LLM to generate front-end projects and then creates/updates a GitHub repo (and `gh-pages`) with the generated files. The API accepts a JSON body (see `POST /upload-task`) and returns a report of the operation.

## What this repo contains
- `app.py` — FastAPI application (main entrypoint)
- `requirements.txt` — Python dependencies
- `Dockerfile` — Docker image spec to run the service

## Environment variables (required / recommended)
- `OPENAI_KEY` — **REQUIRED**. API key used for LLM calls.
- `GITHUB_TOKEN` — **REQUIRED** to create repos / upload files.
- `GITHUB_OWNER` — optional: organization or username used when creating repos.
- `OPENAI_API_BASE` — optional: custom OpenAI API base URL (defaults to `https://api.openai.com/v1`).
- `OPENAI_MODEL` — optional: LLM model id (default: `gpt-4o-mini`).

> **Security:** Never commit these secret values to the repository. Use your hosting provider's secret store (Hugging Face Spaces _Secrets_) when deploying.

## Endpoints
- `GET /` — health / ready  
- `POST /upload-task` — accepts a JSON object describing the task (see examples below)  
- `GET /solve?url=<image_url>` — demo OCR-like solver (posts image bytes to the model; returns text)

### Example `POST /upload-task` body
```json
{
  "email": "me@example.com",
  "task": "landing-page",
  "round": 1,
  "nonce": "my-unique-nonce",
  "brief": "Simple marketing landing page with email capture",
  "evaluation_url": "https://example.com/eval-callback",
  "attachments": [
    {"name": "logo.png", "data": "data:image/png;base64,<BASE64>"}
  ]
}
