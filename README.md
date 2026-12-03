# VoiceBridge AI

**Your voice. Every language.**

VoiceBridge AI helps people translate spoken messages while retaining the original speaker's voice and delivery as closely as supported by the voice provider.

## Features

- Record and translate voice messages.
- Preview translated audio before sharing.
- Prepare audio for sharing through the Android system share menu.
- Send completed translations through the WhatsApp Business Cloud API as native voice notes (OGG/Opus with `audio.voice: true`).
- User accounts and private storage.
- Background processing for translation jobs.
- Usage limits: 100 translations per UTC day and 20 per hour.

## Tech Stack

- React, Vite and Expo
- Node.js, Fastify and TypeScript
- Supabase Auth, Postgres and Storage
- ElevenLabs Dubbing
- FFmpeg

## Development

Use Node.js 20 or later.

```bash
npm install
npm run dev:api
npm run dev:web
```

Configure the required environment variables using the example files and deployment documentation. For branded Supabase Auth emails, set `SUPABASE_ACCESS_TOKEN` and run `npm run auth:email:apply`.

## Deployment

The project includes a Dockerfile and Render configuration. Set the required service secrets before deployment. Paystack subscriptions require real plan codes created in Paystack and supplied through `PAYSTACK_SUBSCRIPTION_PLANS_JSON` in Render.

## Notes

Voice translation quality depends on the source recording and provider support. WhatsApp Business delivery is user-confirmed and requires `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, and `WHATSAPP_GRAPH_API_VERSION` on the API service. The authenticated endpoint `POST /v1/voice/translations/:id/whatsapp` accepts `{ "recipient": "<international-number>" }` after a translation completes. Meta generates the native waveform in WhatsApp; VoiceBridge does not fabricate waveform bars. Personal WhatsApp sharing remains a separate Android share-sheet flow.

Never commit API keys, access tokens, or private recordings.
