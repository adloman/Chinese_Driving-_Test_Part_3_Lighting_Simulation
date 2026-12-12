# Subject 3 - Night Lights

Two self-contained practice pages for the Chinese driving-test **lighting simulation** (Subject 3 / ke mu san), made for an English speaker learning by ear.

Everything runs in the browser. There is no build step, no dependency and no server: each page carries its own CSS, JavaScript and audio.

## The pages

| Page | What it does |
|---|---|
| `Chinese_Driving_Test_v3.2.html` | The listening test. 27 spoken prompts, groups of 7 (or 10, or all), the response clock starts only after the prompt finishes, and a read-only review of the whole group at the end. |
| `Chinese_Driving_Words_v1.1.html` | The vocabulary drill. 50 words from the test, keyword-weighted, three exercise types, a spoken clip for every word, and a persistent queue for the words you get wrong. |
| `index.html` | A small landing page that links to both. |

## Using it

Open `index.html` and pick a page, or open either HTML file directly. Any modern browser works - Chrome, Edge, Firefox, Safari.

- **No Chinese characters.** Every prompt is shown as pinyin plus an English meaning, because the point is the sound, not the script.
- **Audio is inside the files**, so they work offline and from a USB stick.
- Browsers block autoplay until you interact with the tab. If a prompt does not start, tap the **PLAY PROMPT** button that appears.
- Progress, streaks and the mistake queue are stored in the browser's local storage, per device.

## Hosting it

This repository is designed to be served with GitHub Pages:

1. **Settings -> Pages**
2. Source: **Deploy from a branch**
3. Branch: **main**, folder **/ (root)**
4. Save, wait a minute, then open `https://<your-username>.github.io/<repo-name>/`

The landing page is `index.html`, so the root URL works without any further setup.

## A note on the audio

The 27 test prompts are real recordings of the exam-style announcements. The 50 vocabulary clips were generated with a Mandarin text-to-speech voice and trimmed to remove silence. They are fine for learning the meaning of a word; they are not the same voice as the test.

## Files

```
index.html                        landing page
Chinese_Driving_Test_v3.2.html    the lighting test
Chinese_Driving_Words_v1.1.html   the word drill
README.md                         this file
```
