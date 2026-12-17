# Speakout 3rd Edition B1 — Interactive Vocabulary Companion

An offline-compatible, mobile-first HTML5 vocabulary study and practice web application for **Speakout 3rd Edition (B1)**, built for smartphones, tablets, and classroom browsers.

**Live App:** `https://mohammadjavadhn.github.io/speakout-b1-vocabulary/`

---

## Features

### 📖 Learn Mode
- **Complete 411-Item Curriculum:** Covers **Lead-in** and **Units 1–8** (39 topics), including all **22 Unit 6 (`6B`/`6C`) entries** restored from the publisher workbook.
- **Smart B1 Filters:** Filter by **Main Lesson** (233) vs. **Vocabulary Bank (`VB`)** (178), plus dedicated **Word-Type pills** for **Phrasal Verbs** (22), **Collocations** (30), and **Phrases** (55), along with instant search across English, Persian, definitions, topics, and page numbers.
- **Dual-Accent Audio + Slow Mode:** UK/US accent switch, normal (`🔊`) and **0.75× slow** (`🐢`) playback (automatically reads `sth` as *"something"*), and click-to-listen example sentences.
- **Tap-to-Reveal Persian (`فا`):** English-first cards with tap-to-reveal Persian meanings plus a header toggle to keep Persian always visible.
- **Zero-Login Progress:** Save `⭐ Tricky` items and `✓ Mastered` progress locally on your device (`localStorage`).

### ⚡ Practice Arena
- **🃏 Flashcards:** 3D tap-to-flip cards showing word, IPA, POS badge, and audio on the front, and English definition, Persian meaning, and highlighted example sentence on the back.
- **📝 Context Gap-Fill:** Complete real B1 example sentences with optional English and Persian hints.
- **🔗 Smart B1 Pair Match:** Adapts to each unit with **Verb ↔ Noun Families** (Unit 3), **Suffix Word Families** (Unit 4), **Extreme Adjectives & Creativity Word Families** (Unit 6), **Phrasal Verbs ↔ Meanings** (Unit 8 & Phrasal Verbs set), **Verb + Collocation Builder**, **Word ↔ Definition**, and **English ↔ فارسی**.
- **🎧 Listen & Tap:** Audio recognition drills with replay and 0.75× slow controls.

### 🏆 Unit Check Quiz
- **10- or 15-Question Assessments:** Mixes **English Definition Match**, **Context Gap-Fill**, and **Listen & Choose** across Units 1–8 plus dedicated **Phrasal Verbs** and **Collocations** quizzes.
- **Review & Telegram Score Sharing:** Lists missed items for 1-tap saving to `⭐ Tricky` and creates a formatted score card ready to send on Telegram.

---

## Dataset Summary

| Unit | Total | Main | VB | Phrasal Verbs | Collocations | Phrases | Topics |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Lead-in** | 10 | 10 | 0 | 0 | 0 | 10 | 1 |
| **Unit 1** | 52 | 28 | 24 | 3 | 1 | 10 | 5 |
| **Unit 2** | 46 | 24 | 22 | 0 | 8 | 0 | 5 |
| **Unit 3** | 57 | 28 | 29 | 2 | 0 | 3 | 5 |
| **Unit 4** | 69 | 38 | 31 | 3 | 14 | 1 | 5 |
| **Unit 5** | 38 | 30 | 8 | 1 | 0 | 15 | 4 |
| **Unit 6** | 42 | 32 | 10 | 0 | 0 | 0 | 4 |
| **Unit 7** | 52 | 30 | 22 | 1 | 0 | 5 | 4 |
| **Unit 8** | 45 | 23 | 22 | 12 | 7 | 11 | 6 |
| **TOTAL** | **411** | **233** | **178** | **22** | **30** | **55** | **39** |

---

## Repository Structure

```text
├── index.html                        # Single-file HTML5/CSS3/JS web application (411 entries embedded)
├── SO3_B1_Wordlist_Enriched.xlsx     # Cleaned & enriched dataset with Persian translations, chart & changelog
└── README.md                         # Project documentation
```

---

## Deployment

No build tools or external assets required:

1. Upload `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages**, select `main` branch (`/ (root)`), and click **Save**.
3. Share the live GitHub Pages URL with your B1 students.

---

Made with ♥️ by **Teacher Hassani-Nejad** • [@MohammadJavadH](https://t.me/MohammadJavadH)
