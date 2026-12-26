# Cinematic AI — Free starter

A self-hostable Next.js starter for an AI creative studio. No subscription system, checkout, payment integration or user-facing generation-credit meter.

## Included
- Responsive creative-studio dashboard
- AI Video, AI Images, Image-to-Video, Character Studio, Short Drama and Video Editor workspaces
- Prompt workspace and generation API placeholder
- Dockerfile and Docker Compose setup

## Quick start
Requirements: Node.js 18.17+.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

For the local-to-online deployment path, see [DEPLOYMENT.md](./DEPLOYMENT.md).

## Important about free and unlimited
The application code is free and self-hostable. It does not impose user-facing generation credits or subscriptions. Real AI image/video generation still consumes GPU compute, storage and bandwidth. For a no-provider-bill setup, run open-weight models on hardware you already own or use a genuinely free compute allocation that permits your workload. Hosted free tiers can have limits and can change.

The `/api/generate` route deliberately does not pretend to generate media. Connect an inference server and implement its model-specific adapter. This starter does not bundle model weights or provide a live generation backend.

## Production work still required
Authentication, persistent project storage, secure uploads, model adapters, job queues, media rendering, moderation/abuse protection, monitoring and deployment. Infrastructure-side safeguards may be needed to protect a shared GPU, without introducing user-facing credits or subscriptions.
