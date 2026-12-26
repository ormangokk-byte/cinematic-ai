# Run locally first, then launch online

## 1. Develop on your computer

Install Node.js 18.17 or newer, unzip the project, open a terminal in the project folder, then run:

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## 2. Run the web app with Docker

Install Docker Desktop, then run:

```bash
docker compose up --build
```

Open http://localhost:3000. Stop it with `Ctrl+C` (or `docker compose down` in another terminal).

## 3. Connect AI models

The starter contains the creative interface, but does not include bundled AI weights or a working model adapter. Choose an open-weight image/video model whose license and hardware requirements suit your use. Run its inference server, then set `GENERATION_API_URL` to that server and implement the request/response adapter in `app/api/generate/route.ts`.

For local development, put settings in `.env.local`. For Docker, set them in your shell or a private `.env` file. Never commit API keys or expose secrets to browser code.

Video generation can require a powerful GPU and significant memory. Start by getting image generation working, then add video generation once the hardware and model server are ready.

## 4. Publish the website online

A practical route is:
1. Push the project to a private or public Git repository.
2. Deploy the Next.js app to a hosting provider that supports Node.js/Docker.
3. Deploy the inference server separately on a machine with a compatible GPU.
4. Set `GENERATION_API_URL` and any secret keys in the hosting provider's server-side environment settings.
5. Use HTTPS and configure authentication, upload validation, persistent storage, job queues and monitoring before inviting public users.

The website frontend may fit a free hosting tier. A public AI video service generally needs GPU capacity; free hosting for the website does not mean unlimited free GPU inference.

## Product policy

This starter has no subscriptions, checkout, payment integration or user-facing generation-credit system. You can offer the app without charging users. The operator still needs a sustainable source of compute (owned hardware, a sponsored GPU, grants, or a free allocation that permits the workload). Avoid promising unlimited generation until capacity is tested.
