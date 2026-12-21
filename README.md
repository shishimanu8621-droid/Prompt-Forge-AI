[promptforge_ai_2_0_github_pages_readme.md](https://github.com/user-attachments/files/36643427/promptforge_ai_2_0_github_pages_readme.md)
# PromptForge AI 2.0

**Smart Hindi, Hinglish & English to AI Agent Prompt Architect**

PromptForge AI 2.0 is a lightweight, 100% browser-based web app that converts rough prompts written in **Hindi (Devanagari)**, **Hinglish (Roman Hindi + English)**, or **English** into structured, production-ready **Master Prompts** for AI agents.

Instead of blindly rewriting a vague sentence, PromptForge acts like a prompt consultant first: it detects your topic, asks smart logical follow-up questions with clickable options, and then generates a complete prompt tailored to the AI tool you plan to use.

---

## Why PromptForge AI?

Beginners often write short prompts like *"mujhe website banani hai"* and get generic, average answers from AI tools because critical details are missing. PromptForge fixes that gap in **3 quick steps** — running **100% client-side** directly on GitHub Pages with **no backend** and **no API key setup** required.

---

## How It Works (3-Step Workflow)

1. **Basic Idea**
   - Type your rough request in Hindi, Hinglish, or English (or click a quick example).
   - Auto-detect identifies your input script/language.
   - Choose the language for follow-up questions (**Hinglish**, **हिंदी**, or **English**).
   - Select your target AI agent.

2. **Smart Questions**
   - Detects your prompt's domain and asks **4 logical clarifying questions** along with *Why this matters* explanations.
   - Pick from clickable option chips (multi-select supported) or type your own custom answer.
   - Click **`+ Ask 2 More Deep Questions`** whenever you want deeper requirements uncovered.

3. **Master Prompt**
   - Combines your original idea and your answers into a structured 6-section Master Prompt:
     1. `ROLE & EXPERTISE`
     2. `OBJECTIVE & CONTEXT`
     3. `SPECIFIC REQUIREMENTS & USER PREFERENCES`
     4. `STEP-BY-STEP EXECUTION WORKFLOW`
     5. `CONSTRAINTS & QUALITY GUARDRAILS`
     6. `EXPECTED OUTPUT FORMAT`
   - Shows a **Before vs. After Agent Readiness** comparison.
   - Switch between **Formatted Preview** and **Raw Copyable Text**, then click **Copy Advanced Prompt** and paste it directly into your target AI tool.

---

## Key Features

- **Multi-language Input:** Supports Devanagari Hindi, Roman Hinglish, and English with live script/language detection.
- **5 Target AI Agent Modes:**
  - **ChatGPT / Gemini / Claude** — All-rounder reasoning and everyday tasks
  - **Website & App Builder** — Bolt, Cursor, Lovable, and coding prompts
  - **Content & YouTube Agent** — Scripts, Reels, blogs, and ad copy
  - **Automation Agent** — n8n, Make, Zapier, and WhatsApp workflows
  - **Study & Research Agent** — Reports, notes, and exam prep
- **7 Built-in Domain Question Packs:**
  - E-Commerce / Business Website
  - Website / Web App Build
  - YouTube / Content Script
  - Automation Workflow
  - Study / Research / Exam Prep
  - Fitness / Workout / Diet
  - Smart Custom Prompt (General)
- **1-Click Smart Upgrades:** Toggle any refinement on or off in Step 3:
  - `+ Add Examples` — Adds concrete few-shot reference examples
  - `Convert to XML Tags` — Restructures into `<role>`, `<objective>`, `<context>`, `<requirements>`, `<workflow>`, `<constraints>`, `<output_format>`
  - `Make Stricter Rules` — Adds anti-hallucination and self-audit verification rules
  - `Output in Hinglish` — Adapts the prompt into structured Roman Hinglish
- **Private Browser History:** Stores up to **20** recent prompts inside the visitor's own browser (`localStorage`) so they can reopen, copy, delete, or clear them anytime.
- **Keyboard Shortcut:** Press `Ctrl + Enter` (or `Cmd + Enter` on macOS) in Step 1 to analyze your prompt immediately.

---

## Example Inputs to Try

| Input Language | Example Prompt | Suggested Agent |
| :--- | :--- | :--- |
| **Hindi** | `मुझे अपने कपड़े के बिज़नेस के लिए एक वेबसाइट बनानी है` | Website & App Builder |
| **Hinglish** | `mujhe youtube channel ke liye viral tech video script likhwani hai` | Content & YouTube Agent |
| **Hinglish** | `mujhe whatsapp aur google sheets ko connect karke leads save karni hain` | Automation Agent |

---

## Project Structure

```text
promptforge-ai/
├── index.html   # Complete self-contained web app (HTML + Tailwind CDN + JS)
└── README.md    # Project documentation
```

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Vanilla HTML5, CSS3, JavaScript (single file, no build step) |
| **Styling & Fonts** | Tailwind CSS (CDN), Google Fonts (`Inter` & `JetBrains Mono`) |
| **Prompt Engine** | Built-in client-side domain detection & rule engine |
| **Client Storage** | Browser `localStorage` (`promptforge_v2_gh_history`) |
| **Hosting** | GitHub Pages |

---

## How to Host on GitHub Pages

1. Upload `index.html` and `README.md` to your GitHub repository.
2. Open **Settings** → **Pages**.
3. Under **Build and deployment**, set:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
4. Click **Save**. Your site will be live within 1–2 minutes.

---

## Privacy

- Runs 100% inside the visitor's browser.
- No external API calls, no server backend, and no API keys required.
- Saved prompt history stays strictly in the user's own browser `localStorage`.

---

## Author

Built by **Bhavya Agarwal** — focused on practical, accessible AI tools for everyday creators, students, and builders.
