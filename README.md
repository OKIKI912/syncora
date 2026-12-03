# Syncora by GDX — MVP starter

A first working product foundation for an AI-assisted meeting platform.

## Included in this version
- Landing page and meeting dashboard
- Create a meeting with a shareable room link
- Recent meetings saved in the browser on that device
- Live video/audio meeting room powered by LiveKit
- Meeting countdown timer and final-five-minute reminder
- AI meeting-minutes generation from pasted/typewritten transcript
- Responsive layout for mobile and desktop

## Important MVP boundaries
This is a starter MVP, not a production-ready Zoom replacement. The current version does not yet include account registration, cloud-saved meeting history, automatic recording/transcription, payments, or full admin controls. The AI minutes feature currently works from transcript text entered into the meeting notes panel. LiveKit and OpenAI credentials are required for real video and AI functionality.

## Run locally
1. Install Node.js 20 or newer.
2. Extract this folder.
3. Open a terminal in this folder and run:
   ```bash
   npm install
   ```
4. Copy `.env.example` to `.env.local`.
5. Add your LiveKit credentials and OpenAI API key.
6. Start the app:
   ```bash
   npm run dev
   ```
7. Open http://localhost:3000

## Configure video meetings
Create a project at LiveKit Cloud and copy:
- Project WebSocket URL
- API key
- API secret

Add them to `.env.local` as `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET`.

## Configure AI meeting minutes
Add an OpenAI API key to `.env.local` as `OPENAI_API_KEY`. Keep API keys on the server. Never expose them in browser code or commit `.env.local` to Git.

## Deploy
Recommended first deployment: Vercel.
1. Push this project to a private GitHub repository.
2. Import the repository into Vercel.
3. Add the same environment variables in Vercel Project Settings → Environment Variables.
4. Deploy.

Netlify can also host Next.js, but Vercel is the simplest first deployment path for this starter.

## Product direction
Company/working brand: GDX (provisional)
Product/working name: Syncora (provisional)

Check name availability, trademarks, domains and social handles before publicly adopting either name.
