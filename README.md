<div align="center">

<img src="assets/banner.svg" alt="TypeBloom — type a word, watch a garden grow" width="100%">

<br>

**A typographic garden you can write in.**
Type, and stems and flowers grow out of the letters. Turn it into a looping poster, or write a letter that feels alive.

<br>

[**Live demo**](https://typebloom-psi.vercel.app/) · [Watch the demo](#-demo) · [Run it locally](#-run-it) · [Deploy](#-deploy-to-vercel)

<br>

![single file](https://img.shields.io/badge/single%20HTML%20file-no%20build-000?style=flat-square)
![canvas](https://img.shields.io/badge/canvas-vanilla%20JS-000?style=flat-square)
![dependencies](https://img.shields.io/badge/dependencies-0-000?style=flat-square)
![vercel](https://img.shields.io/badge/deploys%20on-Vercel-000?style=flat-square&logo=vercel)
![license](https://img.shields.io/badge/license-MIT-000?style=flat-square)

</div>

---

## 🎬 Demo

<!--
  HOW TO ADD YOUR VIDEO (pick one):

  1) EASIEST — on GitHub, click the pencil to edit this README, then DRAG your .mp4 into the editor.
     GitHub uploads it and pastes a link like:
         https://github.com/user-attachments/assets/xxxxxxxx
     Put that link on its own line below. It will render as an inline player.

  2) GIF — save a short loop as assets/demo.gif and use:
         <img src="assets/demo.gif" width="100%" alt="TypeBloom demo">

  3) YouTube/Vimeo — use a thumbnail that links out:
         [![Watch the demo](assets/demo-thumb.png)](https://youtu.be/YOUR-ID)

  Then delete this comment and the placeholder box below.
-->

> 🎥 **Your demo video goes here.** Record a 20–40 second screen capture: type a word, switch flowers, open Poster, then write a short Letter and seal it.

---

## ✨ What it is

TypeBloom is three tools in one page:

| Mode | What you do | What you get |
|---|---|---|
| **Type** | Type on your keyboard. Space cuts the stems so the next word grows its own garden. Backspace withers. Enter clears. | A live, full-screen typographic garden. Export a PNG. |
| **Poster** | Pick words, a motion, a palette, a flower and a size. | A looping 1080-wide poster. Export MP4/WebM, a PNG frame sequence or a still. |
| **Letter** | Write a real letter in a calm notepad. | A page that responds to what you write, with a wax seal to finish. |

There is no build step, no framework and no backend. The whole app is one HTML file.

---

## 🌸 Features

### Flowers
Rose, Peony, Lotus, Daisy, Cherry blossom, Dahlia, or **Mixed bloom**. Each opens layer by layer, takes its colours from the current palette and turns gently toward your pointer.

### Palettes
Ten hand-tuned palettes (Rose noir, Paper, Midnight, Citrus, Orchid, Moss, Tomato, Butter, Blush, Mono) plus a **Custom** palette with five colour pickers: background, flower, stem, detail and type.

### Poster mode
- **7 motions:** Breathe, Grow & wither, Typed, Gust, Reach, Scatter, Visitor
- **3 sizes:** 1:1, 4:5 (Feed), 9:16 (Story)
- **Garden sliders:** Density (sparse → overgrown) and Sway
- **Exports:** MP4 or WebM loop, PNG frames (.zip, 30 fps), PNG still
- **Share:** copy a link that reproduces your exact poster, or use the phone share sheet to send the image straight to Instagram Stories

### Letter mode
A paper-like notepad in Playfair Display, with the garden growing in the margins so it never covers your words.

- **Mood-aware:** the page reads the feeling of your last ~70 words and responds with light, falling petals and a shift in the ambient music (see below)
- **Candlelight** on the line you are writing, soft vignette, today's date handwritten at the top
- **Gentle prompts** each time you open a new page
- **Wax seal** that stamps down when you finish (typing breaks it)
- **Autosave** in your browser, plus Copy, Save as text and Export as image (with the garden and seal)

### Sound
Optional and off by default. A soft ambient pad, pentatonic key notes that are always in tune, bell tones timed to each bloom opening, and small sounds for space, backspace and clear. In Letter mode the chords change with the mood: minor for wistful writing, brighter for joyful.

### Music player
A small record button in the corner opens a frosted-glass player. Add your own MP3s (button or drag and drop), then play, skip, seek and set the volume. Your music stays on your device.

---

## 💗 How Letter mode reads feeling

A small word list scans recent words. Matching words build up a mood that fades in and out smoothly.

| Mood | Example words | The page |
|---|---|---|
| tender | love, heart, forever, darling, cherish | rose-gold light, drifting petals |
| wistful | miss, sorry, alone, goodbye, regret | cooler light, slow blue rain, minor key |
| bright | happy, smile, hope, wonderful, dance | warm light, glowing dots |
| grateful | thank, grateful, appreciate, proud | amber light, rising petals |
| quiet | everything else | soft candlelight |

It is a simple lexicon, not an AI model, and nothing you write leaves your device.

---

## ⌨️ Controls

| Where | Key / action | Result |
|---|---|---|
| Type | any character | grows a letter and its flowers |
| Type | `Space` | cuts the stems, next word starts fresh |
| Type | `Backspace` | the last letter withers |
| Type | `Enter` | clears the garden |
| Type | `Ctrl/Cmd + S` | save PNG |
| Everywhere | ♪ button | sound on/off |
| Everywhere | record button | open the music player |
| Letter | `A−` / `A+` | text size |
| Letter | `Seal` | stamp the wax seal |

---

## 🔗 Share links

Your poster lives in the URL, so a link recreates it exactly. No backend needed.

```
https://YOUR-SITE.vercel.app/?t=sainu&p=2&m=wind&z=1&f=peony&v=p
```

| Param | Meaning | Values |
|---|---|---|
| `t` | words | any text (max 40 chars) |
| `p` | palette | `0`–`9`, `10` = custom |
| `c` | custom colours | five hex codes joined by `-` (used when `p=10`) |
| `m` | motion | `breathe` `grow` `typed` `wind` `reach` `scatter` `visit` |
| `z` | size | `0` = 1:1, `1` = 4:5, `2` = 9:16 |
| `f` | flower | `mixed` `rose` `peony` `lotus` `daisy` `cherry` `dahlia` |
| `d` | density | `0.5` – `1.6` |
| `w` | sway | `0` – `2` |
| `s` | garden seed | any number |
| `v` | start view | `p` poster, `t` type |

---

## 🚀 Run it

Everything is in `index.html`.

```bash
# any of these work
open index.html                  # just double-click it
npx serve .                      # or serve it locally
python3 -m http.server 8000      # then visit http://localhost:8000
```

You need an internet connection the first time so the Google Fonts (Playfair Display and DM Mono) can load.

## ▲ Deploy to Vercel

1. Put `index.html` (and `assets/`) in a GitHub repo.
2. On [vercel.com](https://vercel.com), choose **Add New → Project** and import the repo.
3. Leave the framework as **Other**, with no build command and no output directory.
4. Deploy. Phone sharing and clipboard need HTTPS, which Vercel provides.

Or from the terminal:

```bash
npm i -g vercel
vercel --prod
```

---

## 🧠 How it works

```mermaid
flowchart LR
  K[Keys / textarea] --> G[Growth engine<br/>seeded RNG]
  G --> E[Elements<br/>stems · leaves · blooms]
  E --> R[Canvas renderer]
  P[Palette + flower + sliders] --> R
  M[Mood scanner] --> R
  M --> A[Web Audio<br/>pad + notes]
  R --> X[Exports<br/>PNG · MP4 · ZIP]
```

- **Deterministic growth:** every letter generates its stems, leaves and blooms from a seeded random generator, which is why a share link can recreate a poster exactly.
- **Layered drawing:** stems weave in front of and behind the type, so the letters stay readable.
- **One renderer:** the live page, the poster, the video export and the Letter margins all use the same drawing code.
- **Letter mode** is a real `<textarea>` (selection, paste, mobile keyboards and spellcheck work) over a canvas. A hidden mirror element measures where each sentence ends, so the garden lines up with your text.
- **Audio** is synthesised with the Web Audio API: sine partials, a convolution reverb, and a slow evolving pad. No audio files ship with the project.

## 🛠 Make it yours

Everything is plain JavaScript inside `index.html`. Search for these:

| To change | Look for |
|---|---|
| Colours | `PAL` |
| Flower shapes | `FL` (petal rings per flower) |
| Poster motions | `PRE` and `posterDraw` |
| Poster sizes | `SIZES` |
| Letter moods and words | `LEX`, `GLOW`, `MOODCH` |
| Prompts | `PROMPTS` |
| Music scale | `SC` / `SCm` |

## 🌍 Browser support

Latest Chrome, Edge, Safari and Firefox. MP4 export depends on `MediaRecorder` support (Chrome and Edge are best; the app falls back to WebM or PNG frames). Sharing the image from a phone needs the Web Share API with files (most modern iOS and Android browsers).

## 🔒 Privacy

No accounts, no analytics, no server. Letters are saved only in your browser's local storage. Songs you add are played from your device and never uploaded.

## 🗺 Roadmap

- [ ] SVG export with outlined type
- [ ] Letter themes (stationery, ink colours)
- [ ] More moods and languages
- [ ] Installable PWA

## 🙏 Acknowledgements

TypeBloom grew out of the idea behind **Type Garden** by Akshat Agarwal, a typographic garden generator. Fonts: [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) and [DM Mono](https://fonts.google.com/specimen/DM+Mono) (SIL Open Font License).

## 📄 License

MIT. Add a `LICENSE` file to your repo before publishing.

---

<div align="center">

Made with care by **Priyanshu Sahu**

</div>
