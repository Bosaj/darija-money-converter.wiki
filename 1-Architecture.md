# 1. Architecture

Client-side only: a React + Vite PWA. No backend, no analytics.

## Data flow
1. `src/data/conventions.json` holds every unit (Dirham factor, names, aliases, verified flag) and the regional presets.
2. `resolveUnits(preset, custom)` applies the active preset on top of the base table.
3. `parseAmount(text, defaultUnit)` normalises the text, tokenises Darija/Arabizi/French/digits and returns `[{amount, unit, implied}]` segments.
4. `toDirham(segments, units)` sums the segments; `fromDirham` and `sayIt` produce every unit and spoken phrases for the reverse direction.
5. The UI renders the result, a share card (canvas + Web Share API) and stores history and settings in localStorage.

## Moroccan conventions encoded in the parser
- A bare "مليون" / "مليار" means millions / milliards of **santim**.
- "عشرين درهم و خمسين" reads the trailing number as santim (20.50 DH).
- "ربع" is 4 before "مية" or "آلاف", and a quarter after "و" or before a singular magnitude ("ربع مليون").
- Clitics are peeled: و (and), ب (for), ال (the), د (of), ل.
- Regional douros: Rif (Nador, Al Hoceima) 1 douro = 0.5 DH and الميا (مية دورو) = 50 DH; Oujda 1 douro = 0.05 DH (a rial). Presets live in `conventions.json` (`oriental`, `rif`, `north`), all flagged unverified.
- "فرنك" / franc is its own unit worth one santim (its name until 1974). `resolveUnits(preset, custom, rates, franc)` takes `'dirham'` to make it a whole dirham instead, flagged unverified; the API exposes it as `?franc=dirham`.

## Modules
| File | Role |
|---|---|
| `lib/normalize.ts` | Unicode normalisation (hamza forms, ة/ه, harakat, Eastern digits) |
| `lib/lexicon.ts` | Number words in Arabic and Arabizi, unit aliases |
| `lib/parse.ts` | Text to segments |
| `lib/spell.ts` | Number to Darija words, noun agreement |
| `lib/convert.ts` | Conversions and "say it like a local" |
| `lib/shareCard.ts` | 1080×1350 price card |
| `lib/rates.ts` | Live MAD exchange rates, device cache, dated snapshot |
| `lib/souk.ts` | Haggle offers, cash breakdown, cheat sheet, quiz |
| `lib/place.ts` | Offline nearest-city / country detection |
| `hooks/voice.ts` | Speech-to-text and text-to-speech |
| `api/rates.ts` | Public rates API: latest + daily change + 30-day history |
| `api/convert.ts` | Public Darija conversion API |
| `components/Backdrop.tsx` | Decorative page background: zellige field, glows, and one era of Moroccan money at a time (cross-fade every 14 s, still under reduced motion) |
| `data/money.ts` | Every era of Moroccan notes and coins (value, year, size, colour, metal, motif), drawn by `components/money/` |

## Quality
120 Vitest tests, including a spell → parse round trip in both scripts. CI runs type-check, tests and build on every PR.

## Money artwork
Notes and coins in the background are drawn, not photographed: dirham notes carry the King's portrait (reproduction needs Bank Al-Maghrib's authorisation, Dahir of 1956) and the designs are protected. Each drawing keeps the colour, size ratio, value, metal and main motif, with a landmark where the portrait would be.
