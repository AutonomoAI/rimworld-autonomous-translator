# RimWorld Autonomous Translator

**RimWorld Autonomous Translator** is an autonomous, self-correcting localization pipeline that translates *source code strings* (XML / keyed text and C#) into high-quality target languages while enforcing:

- **Placeholder integrity** (no broken `{0}`, `[PAWN_nameDef]`, etc.)
- **Glossary consistency** (custom RimWorld vernacular)
- **UI-safe length limits** (labels vs titles vs descriptions)
- **Language/script enforcement** (e.g., Arabic Unicode)
- **Zero-trust validation** (reject, retry, or safely fallback)

It treats the LLM as a **draft generator**, then runs deterministic QA and automated copyediting before accepting output.

- built and powered by the Autonomo AI Platform
---

## Proof: Real Arabic case study (100% playable)

**Scope:** 124,996 English words → 138,846 Arabic words  
**Result:** Fully functional / playable Arabic localization

```
Volume: 124,996 English words -> 138,846 Arabic words

--- Locally-run LLM (only electricity costs) ---
LLM total cost            : $8.86
  ├─ Input cost           : $5.36
  └─ Output cost          : $3.50

Total runtime             : 9.37 hours

--- Human Translation Team (Dubai) ---
Project Lead Time         : 84.2 calendar days
Average Rate              : $35.00/hr

Role            | #  | Total Hrs  | Hrs/Person   | Cost                     
---------------------------------------------------------------------------
Translators     | 3  | 1,041.3    | 347.1        | 133,760.77 AED ($36,447.07)
Editors         | 1  | 256.9      | 256.9        | 32,994.32 AED ($8,990.28)
Proofreaders    | 1  | 90.2       | 90.2         | 11,592.60 AED ($3,158.75)
---------------------------------------------------------------------------
TOTAL BILLABLE HOURS: 1,388.5  | 178,347.69 AED ($48,596.10)

--- Human Translation Team (USA) ---
Project Lead Time         : 101.1 calendar days
Average Rate              : $75.00/hr

Role            | #  | Total Hrs  | Hrs/Person   | Cost                     
---------------------------------------------------------------------------
Translators     | 3  | 1,249.6    | 416.5        | $93,721.05               
Editors         | 1  | 308.2      | 308.2        | $23,117.86               
Proofreaders    | 1  | 108.3      | 108.3        | $8,122.49                
---------------------------------------------------------------------------
TOTAL BILLABLE HOURS: 1,666.2  | $124,961.40

[ VS SINGLE HUMAN ]
    Human Calendar Time   : 466.5 Days (333.2 work + 133.3 wknd)
    Autonomo Speedup      : 1,194.9x FASTER

```

* ~242× faster to deliver than team of 5 (10 hours vs 101 days).
* ~1,200× faster per worker (1 machine vs 1 human equivalent).
---

## How it works (Automated QA Inspection & Copyediting)

**Draft → Inspect → Edit → Approve**

```

Source Code
↓
Structural & Terminology Masking
↓
AI Draft Translation
↓
Automated QA Inspection
↓
Automated Copyediting
↓
Production-Safe Output

```

### 1) Structural & Terminology Masking
Before the LLM sees any text, sensitive tokens and key terms are masked into immutable placeholders.
This prevents corruption and terminology drift.

### 2) AI Draft Translation
The model generates a first pass (a draft), guided by language + UI context.

### 3) Automated QA Inspection (Zero-Trust Gate)
Deterministic checks reject:
- missing/altered placeholders
- wrong script (e.g., non-Arabic output for Arabic target)
- “LLM chatter” and preambles
- multiple-option answers
- UI overflow risk (role-based word limits)

### 4) Automated Copyediting
After passing QA, the system:
- restores placeholders deterministically
- reinjects official glossary terms
- normalizes formatting/newlines
- applies policy rules (e.g., gender strategy where applicable)

### 5) Retry or Safe Fallback
Failed checks trigger automatic retries; persistent failures safely fall back to English.

---

## Supported languages (target set)

1. Arabic
2. Bengali
3. Chinese (Simplified)
4. Chinese (Traditional)
5. Danish
6. Dutch
7. Finnish
8. French
9. German
10. Greek
11. Hindi
12. Hungarian
13. Italian
14. Japanese
15. Korean
16. Norwegian
17. Polish
18. Portuguese (Brazil)
19. Portuguese (Portugal)
20. Romanian
21. Russian
22. Slovak
23. Spanish (Latin America)
24. Spanish (Spain)
25. Swedish
26. Turkish
27. Ukrainian
28. Vietnamese

---

## Not affiliated with RimWorld

RimWorld is the property of its respective owner(s).  
This project is an independent toolchain and is not affiliated with or endorsed by Ludeon Studios.

---

## Contact

If you’re an investor, publisher, or localization partner and want a demo or a cost model for your catalog:

- Open an issue in this repo, or
- Contact Autonomo AI via the org profile.


