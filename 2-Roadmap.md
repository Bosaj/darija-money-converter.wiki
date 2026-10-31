# 2. Roadmap

- [x] v0.1 — core converter for the most common conventions (rial, franc, Dirham) — #1
- [x] v0.2 — regional presets (per city/region) + reverse conversion — #2
- [x] v0.3 — Darija voice / spoken-number input — #3
- [x] v0.4 — polished PWA, shareable price cards — #4 (released as v0.4.0)
- [x] v0.5 — euro/dollar and foreign currencies (live rates), coin logo, souk kit (haggle, pay, learn), calculator — #6–#11 (released as v0.5.0)
- [x] v0.6 — live rates API with daily change and 30-day history, Moroccan-star coin, Darija voice in/out, place detection — #13–#16 (released as v0.6.0)
- [x] v0.7 — franc as its own unit with a franc = dirham switch, wrapped example chips, Moroccan-money page background — #18–#20 (released as v0.7.0)
- [x] v0.8 — Rif region (douro 0.5 DH, الميا 50 DH), Oujda douro 0.05 DH — #22 (released as v0.8.0)
- [x] v0.9 — read-aloud in every interface language, AA contrast, zero layout shift (Lighthouse 98–100), `npm run e2e:voice` (25 checks) — #24 (released as v0.9.0–v0.9.2)
- [x] v1.0 — new name **Hsabli · حسبلي** because chhal.ma is an unrelated site; hsabli.ma is free on wadi.ma — #28 (released as v1.0.0)
- [x] v1.1 — money through time: 72 drawn notes and coins from 7 eras (Hassani rial 1882 → 2023–2024 series) drifting in the background, today's money first — #32 (released as v1.1.0)

## Next
- Confirm the doro value city by city (use the "Regional value" issue form).
- Collect other local terms if they exist.
- Offline speech recognition for browsers without the Web Speech API.

## Notes for contributors / LLM agents
- Ratios live only in `src/data/conventions.json`. Unconfirmed values keep `"verified": false`.
- Parser changes need test cases in `src/lib/darija.test.ts`.
- Keep the app client-side.
