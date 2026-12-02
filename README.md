# Waterloo Park Hoops 🏀

Pickup-game signups for the free court at Waterloo Park, Marsfield (daily 4–7 PM).
Single `index.html` — no build step, no framework. Hosted on GitHub Pages.

## Config (top of `index.html`)

```js
const DEMO_MODE = false;               // true = sample players, this device only
const FIREBASE = { apiKey: '...', projectId: '...' };
```

- `DEMO_MODE = true` → local demo data (never touches Firestore).
- `DEMO_MODE = false` + Firebase filled in → live, shared signups via Firestore.
- `DEMO_MODE = false` + Firebase empty → works, but data stays on each phone.

## Firebase setup (once)

1. https://console.firebase.google.com → Add project (Google Analytics not needed).
2. Build → Firestore Database → Create database → location **australia-southeast1 (Sydney)** → production mode.
3. Firestore → Rules → paste `firestore.rules` from this repo → Publish.
4. Build → Authentication → Get started → Sign-in method → enable **Anonymous**.
5. Authentication → Settings → Authorized domains → add `quokkoo.github.io`.
6. Project settings → Your apps → Web (`</>`) → register → copy `apiKey` and `projectId` into `index.html`.

The web apiKey is meant to be public; access is controlled by the rules.
Each phone gets an anonymous identity stored in the browser — clearing site data creates a new player.
