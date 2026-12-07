# Operon — prototype website

Static site (one `index.html`, no build step).

## Deploy on Vercel
**Option A — no terminal:** go to vercel.com → Add New → Project → drag this folder in (or push it to a GitHub repo and import it). Framework preset: **Other**. No build command, no output directory. Click Deploy.

**Option B — CLI:**
```
npm i -g vercel
cd operon-app
vercel --prod
```

## Demo flow (for the presentation)
1. Click **Lathe 2** → **Simulate bearing fault**. Vibration rises; in ~8 s a WhatsApp alert arrives (tap ▶ for the Hindi voice note).
2. Tap **Book mechanic** → mechanic card with fault code and part → **Mark repaired**.
3. Click **Power Press** → **Simulate idle running** → Bijli-Bachat alert in rupees.
4. Toggle **हिं** for Hindi. Show **Bijli-Bachat** and **Savings calculator** tabs.

All data is simulated.
