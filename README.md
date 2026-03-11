# 🏰 Disneyland Ride Tracker

A mobile-friendly web app to track every ride at the Disneyland Resort, with **live wait times** from Queue-Times.com.

## Features
- Track rides across Disneyland Park & Disney California Adventure (51 rides)
- **Live wait times** updated every 5 minutes via Queue-Times.com API
- Day timer to track your park visit duration
- Lightning Lane tracking for eligible rides
- Mark rides as closed
- Personal best times for each ride
- Save day history with full ride log
- Persistent data via localStorage

## Deploy to Vercel (Recommended — 2 minutes)

1. **Push to GitHub:**
   ```bash
   cd disneyland-tracker
   git init
   git add .
   git commit -m "Initial commit"
   gh repo create disneyland-ride-tracker --public --push
   ```

2. **Deploy on Vercel:**
   - Go to [vercel.com](https://vercel.com) and sign in with GitHub
   - Click "New Project"
   - Import your `disneyland-ride-tracker` repo
   - Click "Deploy" — no configuration needed!
   - Your app will be live at `https://your-project.vercel.app`

The serverless API route at `/api/wait-times` proxies Queue-Times.com to avoid CORS issues in the browser.

## Deploy to Netlify (Alternative)

For Netlify, you'll need to use Netlify Functions instead of the Vercel API route. Create `netlify/functions/wait-times.mjs`:

```javascript
export default async (req) => {
  const url = new URL(req.url);
  const parkId = url.searchParams.get("park");
  if (!parkId || !["16", "17"].includes(parkId)) {
    return new Response(JSON.stringify({ error: "Invalid park" }), { status: 400 });
  }
  const res = await fetch(`https://queue-times.com/parks/${parkId}/queue_times.json`);
  const data = await res.json();
  return new Response(JSON.stringify(data), {
    headers: { "Content-Type": "application/json", "Access-Control-Allow-Origin": "*" }
  });
};

export const config = { path: "/api/wait-times" };
```

## Run Locally

```bash
npm install
npm run dev
```

Note: Wait times won't load in local dev without the serverless function. You can test the UI without them.

## Wait Times Attribution

Live wait times powered by [Queue-Times.com](https://queue-times.com/en-US). Data updated every 5 minutes.

## Tech Stack
- React 18 + Vite
- Vercel Serverless Functions (API proxy)
- Queue-Times.com API (wait times)
- localStorage (data persistence)
