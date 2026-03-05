# 🧾 GST Master Quiz

An interactive, self-contained web quiz covering all major GST topics — built with pure HTML, CSS, and JavaScript. No dependencies, no build tools, no server required. Just open `index.html` in any browser.

## 📋 Features

- **45 Questions** — 43 MCQs + 2 Descriptive questions
- **Finance-themed animated background** — floating GST terms (₹, GSTIN, ITC, GSTR-1, etc.)
- **Instant feedback** — colour-coded correct/wrong highlighting after every MCQ
- **Full explanations** — detailed explanation shown after every answer
- **Descriptive questions** — textarea input with model answer reveal
- **Score tracker** — 10 points per correct answer (MCQ + descriptive)
- **Progress bar** — visual progress across all 45 questions
- **Results screen** — percentage, conic score ring, confetti for passing scores
- **Retake button** — restarts from Q1 in the same fixed order (no shuffling)

## 📚 Topics Covered

| Topic | Questions |
|-------|-----------|
| GSTR-1 | 4 MCQ |
| GSTR-1A | 2 MCQ |
| GSTR-2A | 2 MCQ |
| GSTR-2B | 3 MCQ |
| GSTR-3A | 1 MCQ |
| GSTR-3B | 4 MCQ |
| GSTR-6 | 2 MCQ |
| GSTR-9 | 5 MCQ |
| GSTR-9A | 2 MCQ |
| GSTR-9C | 3 MCQ |
| IMS (Invoice Management System) | 4 MCQ |
| ITC Reconciliation | **1 Descriptive (Q12)** |
| E-Invoicing | 5 MCQ |
| E-Invoicing Workflow | **1 Descriptive (Q35)** |
| E-Way Bill | 3 MCQ |
| Reports & AATO | 2 MCQ |

## 🚀 Getting Started

### Option 1 — Open Directly
```bash
# Just open the file in your browser
open index.html
# or double-click index.html in your file explorer
```

### Option 2 — Serve Locally
```bash
# Python 3
python -m http.server 8080
# then visit http://localhost:8080

# Node.js (npx)
npx serve .
```

## 🌐 Deploy to GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Set source to **main branch / root**
4. Your quiz will be live at `https://<your-username>.github.io/<repo-name>/`

## 📁 Project Structure

```
gst-master-quiz/
├── index.html      # Complete self-contained quiz (HTML + CSS + JS)
└── README.md       # This file
```

> The entire quiz is a single `index.html` file — no external dependencies beyond a Google Fonts import. It works fully offline once the font is cached.

## 🏆 Scoring

| Action | Points |
|--------|--------|
| Correct MCQ answer | 10 pts |
| Descriptive answered (>10 chars) | 10 pts |
| Wrong / Skipped | 0 pts |
| Maximum score | 450 pts |

## 📄 License

MIT — free to use, modify, and distribute.
