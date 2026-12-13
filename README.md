# HireFlow · Application Review

A fictional, interactive employer dashboard built with React, TypeScript, and Vite.

## Run locally

```sh
npm install
npm run dev
```

Create a production build with `npm run build`.

## Prototype flows

- Search fictional candidates and combine position, status, and experience filters.
- Sort by newest or oldest, and move between candidate profiles.
- Preview a generated résumé in the profile viewer or download its fictional text profile.
- Choose shortlist, hold, or decline and add private notes.
- The first decision save intentionally fails; use **Retry save** to save it successfully.
- Use the Settings navigation item to see the permission denied state.
- Refresh shows a loading state; filters can be reset to restore the candidate list.

All records and résumé content are fictional. Changes live in browser memory for this prototype and reset on reload.
