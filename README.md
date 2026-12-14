<div align="center">

# Kejue Study Toolbox (学习工具箱)

**学习工具箱｜内网可用的 AI 阅读器（PDF/EPUB），支持 MDX 查词、划词与闪卡制作**

English | [中文](README.zh.md)

A Local-First AI PDF Reader, Academic Reflow Engine & FSRS Spaced Repetition Workspace for Deep Learning.

*Read Complex Papers. Ask AI Inline with Verifiable Citations. Master Knowledge with Automated Active Recall.*

[![Website](https://img.shields.io/badge/Website-kejueai.cn-blue?style=flat-square)](https://kejueai.cn)
[![Local-First](https://img.shields.io/badge/Privacy-Local--First_%26_Offline-green?style=flat-square)](#4-local-first-privacy--100-offline-capable)
[![Algorithm](https://img.shields.io/badge/Spaced_Repetition-FSRS-orange?style=flat-square)](#3-active-recall--fsrs-spaced-repetition-loop)
[![Self-Hosted](https://img.shields.io/badge/Deployment-Desktop_%7C_Docker_%2F_NAS-purple?style=flat-square)](#5-self-hosted-mobile-sync-via-docker--nas--e2ee)

</div>

---

## Why Kejue Study Toolbox?

In the post-AI era, surface-level information is cheap—but mastering rigorous domains like Finance, Supply Chain, Mathematics, or Operations Research still requires deep, structured study. Relying solely on a generic AI chat window isn't enough.

While tools like Google NotebookLM proved that AI can supercharge textbook learning, true reading shouldn't happen inside a chatbox. Real learning happens between you and the author's original text.

Kejue Study Toolbox is a local-first desktop and self-hosted workspace engineered to turn AI into an unobtrusive, verifiable study companion—connecting High-Precision PDF Reflow, Zero-Guessing AI Q&A, and FSRS Spaced Repetition into one seamless learning loop:

> `Read` → `Understand` → `Question` → `Extract` → `Review` → `Summarize`

---

## Core Features

### 1. High-Precision PDF Reflow & Immersive Bilingual Reading

Reading multi-column academic PDFs with dense mathematical formulas on modern screens is painful. Powered by next-generation layout parsing and OCR models, Kejue Study Toolbox transforms rigid PDFs into clean, responsive reading layouts without losing fidelity.

* Complex Layout & LaTeX Formula Reflow: Effortlessly parses dual-column English papers, multi-line matrices, and complex tables with bidirectional highlighting between the original PDF and the reflowed view.
* Immersive Bilingual Translation: Read side-by-side translations with synchronized paragraph-level highlighting to break through language barriers.
* Picture-in-Picture (PiP) Source Verification: Enjoy a clean single-column e-book reading experience while keeping a floating PiP window of the original PDF page for instant cross-checking.

| Original Dual-Column Math Paper | Bidirectional Highlighting on Complex Formulas |
| :---: | :---: |
| ![Original dual-column English academic math PDF paper zoomed view](https://picgocloud.com/m/d2c3gs71/67deeef1-fb13-4cf5-9406-e3db077e6f68.png) | ![Side-by-side original PDF and reflowed view with bidirectional highlighting on multi-line matrix formulas](https://picgocloud.com/m/d2c3gs71/2f9176f3-7bb2-4e2a-81fa-28a28e181040.png) |

| Synchronized Bilingual Reading View | Single-Column Reflow + Picture-in-Picture Original PDF |
| :---: | :---: |
| ![Side-by-side immersive bilingual PDF translation with synchronized paragraph highlighting](https://picgocloud.com/m/d2c3gs71/d732909e-37a4-467a-a66e-81f3eee4435b.png) | ![Clean single-column reflow reading mode with floating Picture-in-Picture original PDF preview](https://picgocloud.com/m/d2c3gs71/67d6e354-9560-4133-b0cb-f3e660b4da46.png) |

---

### 2. Human-Centric AI Companion (Verifiable Citations)

Don't break your reading flow by switching tabs to copy-paste text into an AI chat window.

* Inline Contextual Q&A: Highlight any sentence, theorem, or paragraph and ask AI directly in place.
* Line-Level Citations to Combat Hallucinations: While AI hallucinations can't be eliminated at the model layer, they can be neutralized at the workflow layer. Every AI response provides clickable paragraph/line-level citations—jump straight back to the source context in one click to verify facts instantly.

| Inline Q&A Without Leaving Your Reading Flow | Clickable Paragraph-Level Citations |
| :---: | :---: |
| ![Highlight text directly inside the PDF reader to ask AI inline without switching screens](https://picgocloud.com/m/d2c3gs71/a76d2940-a922-4a5a-a539-df2558597ac0.png) | ![AI reading companion providing clickable paragraph-level source citations to verify hallucinations](https://picgocloud.com/m/d2c3gs71/944efeca-1d7d-41de-8710-8c7c3d3f4213.png) |

---

### 3. Active Recall & FSRS Spaced Repetition Loop

Understanding a concept while reading is only step one; long-term retention requires active recall. Designed by a 10+ year spaced repetition practitioner, Kejue Study Toolbox replaces tedious manual flashcard creation with an automated testing loop.

* One-Click AI Quiz Generation: Highlight key takeaways while reading and let AI automatically generate tailored exam questions and flashcards—no more spending hours writing cloze deletions manually.
* Source-Linked Flashcards + FSRS: A flashcard without context is useless. Every review card links directly back to the exact page and highlight in your book. Scheduling is powered by the modern FSRS (Free Spaced Repetition Scheduler) algorithm.
* AI Daily Study Digest: Stuck on a question? AI synthesizes your weak spots into a personalized daily review report, pinpointing conceptual gaps and telling you the exact pages you need to revisit.

FSRS Scheduling Details:
* Engine & Version: Powered by FSRS-6 via the official Rust [`fsrs`](https://crates.io/crates/fsrs) crate (`fsrs-rs` `6.6.2`). The review log is the source of truth—intervals are replayed directly from the log rather than stored on the card.
* Parameters: Uses the official 21 default parameters (`FSRS::default()`) with no per-user parameter optimizer.
* Desired Retention: Defaults to `90%` (`0.9`) and can be configured per library (`70%`–`99%`) under *Settings → Review*.
* Review Mechanics: Standard 4 ratings (Again / Hard / Good / Easy) with no interval fuzzing and no Anki-style same-day learning steps. Due dates are scheduled in whole days (minimum `1` day); multiple reviews within the same study day are logged with `delta_t = 0` while still scheduling the next due date in whole days.

| Highlight to Extract Key Concepts | Custom AI-Generated Quizzes |
| :---: | :---: |
| ![Highlight key text in PDF to extract study notes without breaking reading flow](https://picgocloud.com/m/d2c3gs71/c4623393-6e1e-4d5e-95b2-c817df331808.png) | ![AI generating personalized active recall practice quizzes from book excerpts](https://picgocloud.com/m/d2c3gs71/b063e399-4e67-44db-8b64-1756d95aedf4.png) |

| FSRS Scheduling + Direct Source Jump | AI Study Digest & Gap Analysis |
| :---: | :---: |
| ![AI self-testing flashcards with direct source citation jump and FSRS spaced repetition scheduling](https://picgocloud.com/m/d2c3gs71/4329c3f0-4518-4270-94f4-c10f9fb7569a.png) | ![AI-generated daily learning summary diagnosing knowledge gaps and recommending pages to review](https://picgocloud.com/m/d2c3gs71/c4a69e5b-a5ce-4119-b553-0537f7737e89.png) |

---

### 4. Local-First Privacy & 100% Offline Capable

Your library, notes, and learning history belong exclusively on your own hardware.

* Bring Your Own Models (BYOM) & Local Reflow: Configure custom LLM API providers or connect local inference engines alongside local PDF reflow models.
* Complete Air-Gapped Operation: Once local models and local reflow are configured, core features—reading, PDF reflow, AI companion Q&A, and FSRS review—run 100% offline with zero internet connection required.

![Local PDF reflow model configuration settings](https://picgocloud.com/m/d2c3gs71/98f5e32c-9342-466a-89bf-d28228576773.png)

| Custom LLM Model Settings | Flexible API Provider Integration |
| :---: | :---: |
| ![Custom local and cloud LLM model configuration interface](https://picgocloud.com/m/d2c3gs71/ba090223-6ea4-4d2b-95a2-86ab19531911.png) | ![Add custom AI API provider settings interface](https://picgocloud.com/m/d2c3gs71/e22da543-063f-4935-85cd-d9f22d4d0ea9.png) |

---

### 5. Self-Hosted Mobile Sync via Docker / NAS + E2EE

Keep your data local without sacrificing mobility.

* Zero-Config Remote Access (No Public IP Required): Deploy the headless Docker container 24/7 on your NAS (Synology, Unraid, fnOS, etc.) or run the desktop client on your PC. Simply scan a QR code from your phone or tablet browser to pair securely.
* End-to-End Encrypted (E2EE): No port forwarding, reverse proxies, or SSL certificate headaches. Traffic between your mobile device and your home library is routed via an end-to-end encrypted connection.
* Multi-Device Learning Workflow:
  * Phone: Review FSRS flashcards during spare moments.
  * Tablet: Read smoothly and capture highlights.
  * Desktop: Deep research, card curation, and synthesis.
  * *Reading progress, highlights, flashcard logs, and AI chat histories sync seamlessly back to your local storage.*

| Scan QR Code to Connect (E2EE) | Mobile Reading, Review & AI Companion |
| :---: | :---: |
| ![QR code pairing for zero-config end-to-end encrypted access to local book library](https://picgocloud.com/m/d2c3gs71/74c80df6-61a9-4ee7-8237-15b7769d5a7d.png) | ![Mobile interface showing FSRS flashcard review, mobile PDF reading, and AI companion](https://picgocloud.com/m/d2c3gs71/a65af30b-9b1d-48a3-b2e4-544adb6edf37.jpg) |

---

## Pricing & Indie Philosophy

Kejue Study Toolbox is built by an independent solo founder (One-Person Company).

* 100% Free for Local Use: If you have a decent PC and choose to configure your own LLM API (or local models) and local PDF reflow, both the Desktop app and Mobile Remote Flashcard Review are completely free to use—no paywalls on your own compute.
* Optional Paid Cloud Services *(purely to cover server compute and relay bandwidth costs)*:
  1. Cloud High-Precision PDF Reflow: Pay-per-book pricing for offloading heavy math/table layout parsing to cloud GPUs.
  2. Encrypted Remote Reading Relay: Starting at ¥49/month (~$7 USD/mo) for real-time mobile/tablet access to stream large PDF libraries from your home PC/NAS on the go.

---

## Get Started

* Official Website & Desktop Downloads: [https://kejueai.cn](https://kejueai.cn)
* Supported Platforms:
  * Desktop: Windows (64-bit) and macOS (Apple Silicon only; no Intel Mac or Linux GUI builds).
  * Linux / Server: Headless Docker / NAS container image (see the official website for deployment guides).
* Self-Hosting (Docker / NAS): Check the official website for container deployment guides and setup instructions.
* Unraid: This repository also ships the Community Applications template (`templates/study-toolkit.xml`). After the listing is accepted, install from the Apps tab. The container has no local web port; pair with `st-admin pair` and open [https://kejueai.cn/studytoolkit/](https://kejueai.cn/studytoolkit/).

> *Note: Currently, the official website and primary interface screenshots are in Chinese, while the underlying workflow supports English academic literature, bilingual translation, and custom LLM configurations.*

This repository is licensed under the MIT License. That license covers the documentation, Unraid Community Applications templates, and other files in this public repository. The Kejue Study Toolbox desktop application and container image are separate proprietary products.
