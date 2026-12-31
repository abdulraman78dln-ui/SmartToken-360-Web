# SmartToken 360 — Web App / PWA

**Book Your Turn. Skip The Line. Save Your Time.**

This folder contains the React + TypeScript + Vite web companion extracted from the supplied SmartToken 360 project.

## Run locally
1. Install Node.js 20 or later.
2. Copy `.env.example` to `.env`.
3. Fill the Firebase Web App settings from Firebase Console → Project settings → Your apps.
4. Run:

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

The production files are generated in `dist/`.

## Deploy on Netlify
- Build command: `npm run build`
- Publish directory: `dist`
- Add the same `VITE_FIREBASE_*` variables from `.env.example` in Site configuration → Environment variables.
- Deploy the site. Netlify will provide a public `https://...netlify.app` URL.

## Firebase setup required
- Add a Firebase Web App to the Firebase project.
- Enable the sign-in provider(s) used by this source.
- Configure Firestore and publish the provided `firestore.rules`.
- Add the deployed domain to Firebase Authentication → Authorized domains.
- Do not put service-account private keys in frontend environment variables.

## Important
The source uses Firebase Authentication and Cloud Firestore. It will not provide real customer accounts or shared live data until valid Firebase Web App configuration and Firestore rules are deployed. The project README describes the implemented demo and platform behaviour. This package does not contain Firebase secrets or a pre-authorized deployment.
