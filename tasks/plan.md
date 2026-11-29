# Implementation Plan: DezignSnap Growth & Intelligence Upgrade

## Overview
Transform DezignSnap into a high-growth, friction-free AI visual assistant by:
1. Revamping Chrome Web Store & Web SEO (ASO keywords, high-converting copy, free daily credits hook).
2. Implementing a Built-in Default AI Engine with a balanced Daily Free Quota (20 free requests/day) and seamless BYOK unlimited bypass.
3. Upgrading the AI System Prompts to elite assistant reasoning (first-principles, visual grounding, multilingual fluency, zero fluff).
4. Applying Ponytail principles throughout (simplest working diff, native Chrome storage, zero bloat).

---

## Architecture Decisions

1. **Daily Free Quota Storage (`chrome.storage.local`)**:
   - Ponytail standard: Track `{ freeQueriesDate: "YYYY-MM-DD", freeQueriesCount: 0 }`.
   - Default daily limit: **20 free queries / day**.
   - Resets automatically at 00:00 (daily).
   - If user adds their own API key (BYOK in Settings): Quota check is bypassed completely (`isCustomKey = true` &rarr; Unlimited).
2. **Default API Keys Architecture & Security**:
   - Built-in `DEFAULT_KEYS` config in `background.js` (Groq / Gemini / OpenAI).
   - Important Security Note: Keys in Chrome extensions are visible in client-side code if inspected. We advise using free/budget-capped keys (e.g. Groq free tier / Gemini AI Studio free tier with zero billing attached).
3. **SEO & ASO Strategy**:
   - Hook: Eliminate the #1 friction point (blank screen requiring API key before use). Highlight "Free Daily AI Queries Out-of-the-Box" + "BYOK for Unlimited".
   - Target High-Volume Search Keywords: AI screenshot assistant, screen snip solver, visual AI, homework & MCQ solver, code debugger, Groq vision, Gemini 2.5 Flash, BYOK.
4. **Elite System Prompt Calibration**:
   - Deep first-principles reasoning, instant bold answers, step-by-step derivations for problems, visual localization, and automatic language matching (Urdu, Roman Urdu, English, Hindi, etc.).

---

## Task List

### Phase 1: Default API Keys & Daily Free Quota Engine
- [ ] Task 1: Add `DEFAULT_CONFIG` with default keys and daily quota helper (`checkAndConsumeDailyQuota`) in `extension/background.js`
- [ ] Task 2: Update quota checks and bypass logic in `background.js` (handleDirectChat, handleSnipAndAsk, handleTextQuery) with friendly quota-reached messages
- [ ] Task 3: Add quota indicator / badge in the HUD & Chat panel in `extension/content.js` and `extension/content.css`

### Phase 2: Elite AI System Prompt Engineering
- [ ] Task 4: Upgrade `SYSTEM_PROMPT_VISUAL` and `SYSTEM_PROMPT_CHAT` in `extension/background.js` to match top-tier assistant reasoning and multilingual fluency

### Phase 3: Chrome Web Store & Web SEO Revamp
- [ ] Task 5: Optimize `extension/manifest.json` metadata (title, keywords, description) for Chrome Web Store search algorithms
- [ ] Task 6: Overhaul `docs/STORE_LISTING.md` with high-converting ASO copy, keyword index, and feature benefits
- [ ] Task 7: Update `web/index.html` meta tags, OpenGraph, JSON-LD schema, and landing page copy to promote free daily tier + BYOK

### Phase 4: Verification & Build
- [ ] Task 8: Verify JavaScript syntax (`node -c`), storage logic, and rebuild extension package via `scripts/build-zip.ps1`
