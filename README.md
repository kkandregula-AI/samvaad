# Samvaad

**Talk, chat & share — in one private room.**

A free, single-file PWA: create or join a PIN-protected room, then group-chat,
share photos & documents, and start a voice call for up to 6 people. No
accounts, no API keys, no cost. Works like a lightweight WhatsApp room.

Designed & Architected by Krishnamurthy Kandregula · Made by Claude

---

## What's in here

```
index.html   the whole app (vanilla JS, no build step)
sw.js         service worker (offline shell, network-first HTML)
```

No serverless functions, no backend code — just static files plus Firebase.

## Features

- **Group chat** — realtime text, with sender names and your-side bubbles.
- **Photos** — camera or gallery; compressed on-device (~1280px) so they stay
  small, shown inline, tap to view full-screen and save.
- **Documents** — PDF, Word, Excel, etc. up to ~900 KB each, shown as a file
  card; tap to save or share onward.
- **Voice call (up to 6)** — tap 📞 to start/join; peer-to-peer audio with
  photo tiles, mute toggle, end-call. Others simply tap 📞 to join the same call.
- **Rooms** — a 6-char code + 4-digit PIN; share the invite link (PIN baked in)
  so people just enter their name. Host can remove anyone.
- **Auto-expiry** — photo/document payloads auto-delete after ~24 hours to
  protect privacy and keep the database small. Text stays.
- **Installable PWA** — add to home screen, works offline for the shell.

## Deploy (new Vercel project or GitHub Pages)

1. Put this folder in its own Git repo (or drag it into Vercel).
2. Deploy as a **static site** — no build command, no framework.
3. Firebase: `index.html` ships with a working `firebaseConfig`
   (project `meet-ai-fc4c2`). To give Samvaad its own database, create a new
   Firebase Realtime Database and paste its config over the `FIREBASE` block
   near the top of the script.
4. **Report-misuse contact**: in `index.html`, set `CONFIG.REPORT_CONTACT`
   to your email (near the top). It shows on the Terms/Privacy page. Left blank,
   the page shows a placeholder.

## Honest limits

- **Voice ≤6** is peer-to-peer with only free STUN (no relay server), so it's
  most reliable on the same Wi-Fi and can fail between two different mobile
  networks. True WhatsApp-grade reliability needs a paid TURN relay or a media
  server — a later upgrade.
- **No background push** — messages and call invites arrive while the app is
  open, not as phone notifications (that's a bigger piece to add later).
- **Attachments are kept small** (compressed photos, ≤900 KB docs) because they
  ride in the Realtime Database. For full-size files and documents at scale,
  the next step is Firebase Storage (which needs billing enabled).
