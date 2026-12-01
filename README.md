# SAGE Seva

**Say it in your language. See exactly what gets submitted.**

An **Indic voice-to-portal agent** built for India's 5.67 lakh+ citizen service counters and 15,004 Andhra Pradesh secretariats. Citizens speak naturally in Telugu, Tamil, Hindi, English, or code-mixed speech and upload ID photos—while an autonomous browser agent navigates legacy portals and proves what is being submitted before hitting send.

> **55-Second Demo Video:** **[Watch the Product Demo](https://github.com/user-is-surya/sage-seva/releases/latest)** *(Upload `SageSevaPitch_v6.mp4` to your GitHub Release or YouTube/Drive and point this link to it)*

### Core Architecture & Trust Stack
1. **Indic Voice-to-Portal Agent:** Extracts fields from document photos (masking IDs to their last 4 digits), understands Telugu/Tamil/Hindi/code-mixed speech, and drives live Chromium form execution across legacy portals with zero backend APIs required.
2. **Name-Consistency Guard:** Deterministically reconciles variant spellings across Indian IDs (*Venkata* / *Vemkata*, *Subba Rao* / *Subbarao*, initials vs surnames) and spells the canonical English letters aloud back in the citizen's native script (`30/30` same-person variants reconciled, `0/20` false merges).
3. **Hash-Bound Consent:** Issues a 4-digit confirmation code derived from the SHA-256 hash of exact on-page values. Any silent edit after consent changes the hash and instantly blocks submission.
4. **Tamper-Evident Audit Chain:** Writes every action to an append-only SHA-256 hash-chained ledger with one-click verification.

---

## Quick start (Windows / macOS / Linux)

Requirements: Python 3.11+, Node 18+, a free **Gemini API key** (https://aistudio.google.com/apikey).
A free **Groq key** (https://console.groq.com) is optional and used as a fallback.

```bash
git clone https://github.com/user-is-surya/sage-seva.git
cd sage-seva

# 1. backend
python -m venv .venv
# Windows: .venv\Scripts\activate     macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m playwright install chromium

# 2. keys
cp .env.example .env        # then paste GEMINI_API_KEY (and optionally GROQ_API_KEY)

# 3. frontend (built once, served by the backend)
cd frontend && npm install && npm run build && cd ..

# 4. run
python backend/app.py
```

Open **http://127.0.0.1:8000**. Click **Use sample documents**, then speak or type.
A Chromium window opens showing the agent filling the portal and verifying every field. Set `SEVA_HEADED=0` in `.env` to run headless.

Dev mode with hot reload: run `python backend/app.py` and `cd frontend && npm run dev`, then open `http://localhost:5173`.

### Verify the Core Flows
- **Name Guard:** Sample cards test 3 distinct transliterations of the same applicant across documents.
- **Read-Back Verification:** Live intended-vs-actual table pulled directly from the browser page.
- **Change-After-Consent Refusal:** Editing any field on the portal after receiving the 4-digit code blocks submission (`action_changed`).
- **Tamper-Evident Chain:** Run `python scripts/tamper_demo.py` and click **Verify chain** to pinpoint the broken row; restore with `python scripts/tamper_demo.py --undo`.
- **Name Guard Benchmark:** `python eval/name_guard_eval.py`.

---

## How it works

```
 Browser UI (React)                       Backend (FastAPI, Python)                         Target Portal
 ───────────────────                      ──────────────────────────                        ─────────────
 mic ─► /api/stt ───────────────────────► Gemini audio transcription  (fallback: Groq Whisper)
 text ─► /api/agent ────────────────────► intent + slot extraction in te/ta/hi/en (Gemini → Groq)
 photos ─► /api/extract ────────────────► Gemini vision → fields (ID numbers masked)
 /api/reconcile ────────────────────────► name_guard.py  (deterministic, no model call)
 /api/ask ──────────────────────────────► retrieval over the skill's knowledge pack → grounded answer
 /api/fill ─────────────────────────────► Playwright fills form ─────────────────────────► reads back
 /api/consent/challenge ────────────────► hash(action) → 4-digit code, explained in user's language
 /api/consent/verify ───────────────────► re-hash on-page values, check code ─► submit ─► app. no.
 receipts panel ◄── /api/audit ◄────────── audit.py  (SHA-256 hash chain, verify())
 speaker ◄── /api/tts ◄─────────────────── Gemini TTS  (fallback: edge-tts, then browser voice)
```

| Piece | File | Notes |
|---|---|---|
| Name-consistency guard | `backend/name_guard.py` | Phonetic folding for Indic transliteration (anusvara m/n, aspirates, long vowels, w/v, doubled letters, trailing schwa, x/ks), word-order and initials handling, hard-negative check, and letter-name spell-back in te/ta/hi |
| Action-bound consent | `backend/consent.py` | Risk tiers, code derived from SHA-256 of on-page values, native-numeral and spoken-digit parsing in 4 languages, refusal on tamper |
| Tamper-evident receipts | `backend/audit.py` | Append-only JSONL, each row hashes the previous, automatic ID masking |
| Browser tool | `backend/browser.py` | Playwright on a dedicated thread; fill → read back → submit |
| Model failover | `backend/ai.py` | Gemini first, Groq / edge-tts fallbacks, provider cooldown on quota errors |
| Skill packs | `skills/<service>/` | `skill.json` (portal URL, field map, voice slots) + `knowledge.md` (grounding for Q&A). **Adding a new service is adding a folder.** |
| UI | `frontend/src/App.tsx` | Voice assistant, step workflow, read-back & consent panel, trust-receipt timeline, 4-language UI |

### Extending to New Services & Languages
- **New service:** Copy `skills/income_certificate/`, update the field map and `knowledge.md`, and point `portal_url` to any target portal.
- **New language:** Add one entry to `LANGS` in `backend/config.py`, a letter-name table in `name_guard.py`, and UI strings in `frontend/src/i18n.ts`.

---

## Evaluation

`python eval/name_guard_eval.py` evaluates 50 labelled name pairs: 30 same-person spelling variants and 20 different-person hard negatives (shared surname or first name, one letter apart).

| Metric | Exact string match (baseline) | SAGE Seva Name Guard |
|---|---|---|
| Same-person variants recognised | 0 / 30 (0%) | **30 / 30 (100%)** auto-reconciled |
| Different people wrongly merged | 0 / 20 | **0 / 20 (0%)** (13 flagged for review, 7 kept apart) |

## License
MIT
