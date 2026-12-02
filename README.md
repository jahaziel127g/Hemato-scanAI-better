# HEMATO-X AI

**Educational blood cell image classifier** — upload a blood-smear image and a neural
network trained with [Google Teachable Machine](https://teachablemachine.withgoogle.com/)
scans it for visual patterns associated with **Acute Lymphoblastic Leukemia (ALL)**.

> **This is an educational prototype.** It cannot diagnose cancer or any disease and
> never replaces professional medical testing. All processing happens locally in your
> browser — images are never uploaded to a server.

---

## Features

- **Drag & drop, click-to-browse, or paste (Ctrl+V)** image upload with live preview
- **Animated scan overlay** while the model analyses the image
- **Per-class confidence bars** — see exactly how confident the model is for each of its two classes
- **Color-coded verdicts** — red for an ALL-like pattern, green for non-ALL, amber for uncertain results
- **Uncertain-result handling** — below the 65% confidence threshold you get the closest
  match plus practical tips for a clearer scan, instead of a dead end
- **Educational context** with every prediction: what the pattern means, typical clinical
  follow-up, and treatment information
- **Accessible UI** — `aria-live` result region, keyboard-operable drop zone, focus rings,
  `prefers-reduced-motion` support, responsive down to mobile
- **100% client-side** — the model runs in your browser via TensorFlow.js

## The model

| | |
|---|---|
| Name | CellScanAI (`MODEL/metadata.json`) |
| Classes | `non-ALL samples`, `ALL samples` |
| Input | 224 × 224 RGB images (resized automatically) |
| Architecture | Standard Teachable Machine image model (MobileNet-style CNN feature extractor + dense head) |
| Runtime | TensorFlow.js 1.3.1 + `@teachablemachine/image` 0.8.5 |
| Confidence threshold | 65% — below this the app reports "Uncertain" |

## Run it

The site is fully static — no build step.

**Option A — GitHub Pages**

If the repository has Pages enabled, the site is live at:
`https://jahaziel127g.github.io/Hemato-scanAI-better/`

**Option B — any static server locally**

Opening `index.html` directly via `file://` will **not** work (the browser blocks the
model download). Serve the folder instead:

```bash
git clone https://github.com/jahaziel127g/Hemato-scanAI-better
cd Hemato-scanAI-better

python3 -m http.server 8000
# then open http://localhost:8000
```

Any static server works the same way (VS Code Live Server, `npx serve`, nginx, ...).

## Project structure

```
Hemato-scanAI-better/
├── index.html          # The entire app (HTML + CSS + JS, no build step)
├── favicon.png
└── MODEL/              # Teachable Machine export
    ├── model.json      # Model architecture (TensorFlow.js format)
    ├── weights.bin     # Trained weights
    └── metadata.json   # Class labels + input size
```

## How to use

1. Open the site and wait for the **"Model ready"** badge.
2. Drop / paste / browse for a blood-smear image (JPG or PNG).
3. Press **Analyse Image**.
4. Read the verdict, the per-class confidence bars and the educational notes.

## Retraining / swapping the model

1. Train (or retrain) an image project on [Teachable Machine](https://teachablemachine.withgoogle.com/train/image).
2. Export it as **TensorFlow.js → Upload (Download)**.
3. Replace `MODEL/model.json`, `MODEL/weights.bin` and `MODEL/metadata.json`.
4. If you change the class labels, update the `CLASS_INFO` map in `index.html` so each
   class keeps its educational description (keys are the lower-cased class names).

## Team

| | Role |
|---|---|
| **Muhammed Zayan** | The Leader — mastermind behind the website and the idea |
| **Ceaser Dilip** | Coding Helper |
| **Farhan Ajmal** | Error Fixer |

## License

Released under the [MIT License](LICENSE).
