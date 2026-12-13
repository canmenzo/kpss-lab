# KPSS Lab

A practice app for the KPSS General Ability and General Culture exam (Turkish civil service exam). The interface and all questions are in Turkish.

KPSS Genel Yetenek ve Genel Kültür için soru çözme uygulaması. Kurulum, sunucu ve hesap gerektirmez.

Live version: https://menzo.dev/kpss-lab/

## What it does

- 275 multiple choice questions across Turkish (70), Math (70), History (60), Geography (50) and Citizenship (25), in four difficulty levels, each with a worked solution and a tip.
- 109 flashcards (idioms, proverbs, spelling rules, history dates, geography facts, constitution numbers, math formulas).
- Modes: timed mock exam, KPSS-format mixed exam, untimed topic study, spaced repetition, wrong-answers review.
- Results by subject and topic, time per question, progress chart, daily goal and streak.
- Rough KPSS P3 score estimate from your net scores (linear approximation, about plus or minus 3 to 4 points).
- Works offline as a PWA once opened from a URL.
- Optional AI features (see below).

All progress is stored in the browser's `localStorage`. You can export and import it as a JSON backup from Settings.

## Run locally

There is no build step and no dependencies. Open `index.html` in a browser, or serve the folder so the service worker and API calls work:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## AI features and API keys

The AI features (question generation, past-question analysis, explain this question, study coach) are optional. The app works fully without them.

There are no environment variables and no server. To use AI, open Settings in the app, choose Google Gemini or Anthropic, and paste your own API key. The key is saved only in your browser's `localStorage` and is sent directly from your browser to the provider you chose (Google or Anthropic). Nothing is sent anywhere else. Do not use this on a shared computer with a key you care about.

## About the questions

- The 275 bundled questions and the flashcards are original practice material in the KPSS style, drafted with an AI model. They are not official ÖSYM questions and may contain mistakes. A question you find wrong can be hidden from the bank in the app.
- Questions generated in the app are written by the model you choose at the moment you ask. They are checked only for format (five options, one answer index), not for correctness. Treat them as practice material, not as a source of truth.

## Adding questions

Add an object in the same format to the matching file in `data/`:

```js
{id:"T36", ders:"Türkçe", konu:"Noktalama", zorluk:3,
 soru:"...",
 secenekler:["A","B","C","D","E"],
 dogru:2,
 cozum:"...",
 ipucu:"..."}
```

`dogru` is the index of the correct option (0 = A), `zorluk` is 1 to 4, and `id` must be unique. Flashcards go in `data/kartlar.js`.

## Files

| File | Purpose |
|---|---|
| `index.html` | Screens |
| `style.css` | Dark and light theme |
| `app.js` | Exam flow, stats, spaced repetition, score estimate, storage |
| `ai.js` | Gemini and Anthropic calls and prompts |
| `efekt.js` | Sounds, confetti, counters |
| `data/*.js` | Question bank and flashcards |
| `manifest.json`, `sw.js` | PWA install and offline cache |

## License

MIT, see [LICENSE](LICENSE).
