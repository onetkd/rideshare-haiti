# Rideshare Haiti — Next.js MVP (Pages Router)

This is a simple Next.js MVP for a rideshare app (moto + car) using WhatsApp for ride notifications.
It uses an in-memory store for requests and includes an optional Twilio WhatsApp integration.

## Quick setup

1. Copy `.env.example` to `.env.local` and fill in your Twilio credentials:
```
TWILIO_ACCOUNT_SID=your_sid
TWILIO_AUTH_TOKEN=your_token
FROM_WHATSAPP_NUMBER=whatsapp:+1415XXXXXXX
ADMIN_WHATSAPP_NUMBER=+50942097722
```

2. Install dependencies:
```bash
npm install
```

3. Run locally:
```bash
npm run dev
```

Open http://localhost:3000

## Deploy to Vercel

1. Push this repo to GitHub.
2. Import into Vercel (New Project → Import Git Repository).
3. Make sure the project's **Root Directory** contains `package.json` and `pages/`.
4. Add environment variables in the Vercel dashboard (same names as `.env.local`).
5. Deploy.

## Notes

- The Twilio integration will attempt to send WhatsApp messages if `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` and `FROM_WHATSAPP_NUMBER` are set.
- This project stores data in-memory (lost on server restart). Use Postgres/Supabase for production.
