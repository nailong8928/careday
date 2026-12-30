# 陪伴日历 CareDay

> A calm, local-first daily log and reminder companion for cancer patients and their families — built for **CodeTheCure Winter Hackathon** (Oncology Track, College Division).
>
> 给癌症患者与家人的安静日常记录与提醒工具——把「治疗日程、每日感受、吃药清单、想问医生的话」收在一个清楚温和的页面里，并一键生成给家人看的共享摘要。

---

## ⚠️ Important Safety Boundary & Medical Disclaimer

**CareDay is strictly a daily logging and reminder tool.**
- It does **not** provide medical diagnosis, symptom interpretation, prognosis, or treatment advice.
- It does **not** recommend medications or adjust dosages.
- It **cannot** replace a physician or oncology care team.
- In an emergency or when experiencing warning signs (high fever, difficulty breathing, persistent vomiting, confusion, etc.), **contact your care team or go to a hospital immediately**.

> **免责声明**：本工具仅用于日常记录与提醒，不提供医疗诊断或治疗建议，不能替代医生；紧急情况请联系医疗机构。

---

## Why CareDay?

During active cancer treatment, patients and caregivers face frequent, exhausting everyday logistics: keeping track of chemotherapy/radiation/lab dates, recalling which days side effects peaked before a follow-up visit, remembering questions for the oncologist, and updating concerned family members without repeating everything over the phone.

Instead of attempting unsafe AI diagnosis or clinical predictions, CareDay focuses on what a lightweight personal tool can do safely and reliably: reduce mental clutter, use large high-contrast typography for low-energy days, keep sensitive personal notes 100% on-device, and maintain clear medical safety guardrails.

---

## Implemented Features

1. **Treatment Schedule (`治疗日程`)**
   - Add, edit, delete, and mark complete events across five categories: Chemotherapy, Radiation, Follow-up, Medication Pickup, and Other.
   - Automatically groups events into **Today**, **Tomorrow**, **Rest of This Week**, **Upcoming Later**, and **Completed**, with a gentle, non-alarmist reminder section for past unchecked items.
2. **Daily Check-in & 7-Day Trend (`每日感受`)**
   - One-minute daily log across 6 subjective dimensions (**Nausea, Pain, Fatigue, Appetite, Sleep, Mood**) on a clear `0–3` scale plus a one-sentence note.
   - Hand-drawn inline **SVG 7-day trend chart** (zero external chart libraries) with toggleable metric pills and an objective, non-diagnostic descriptive summary.
3. **Medication Checklist (`吃药清单`)**
   - Add, edit, and delete medication reminders (name, dosage, schedule, notes) with daily taken check-offs and a daily progress bar.
   - Fixed top reminder banner: *"Please follow your doctor's instructions. This tool does not provide medication advice."*
4. **Questions for Doctor & Family Share Summary (`问医生与家人摘要`)**
   - Jot down questions for the next clinic visit and check them off once asked.
   - One-click **Family Share Summary** compiling this week's schedule, 7-day subjective feeling trend, completed items, next follow-up time, and open questions — with **one-click Copy** and **Print** support, containing zero diagnostic conclusions.
5. **Safety Guardrail (`安全护栏`)**
   - Accessible **"I'm Feeling Very Unwell" / 「我现在很不舒服」** button in the header.
   - Allows checking warning signs and responds **only** with a direct prompt to contact the care team or go to a hospital, paired with editable pre-saved hospital/doctor/family phone numbers (`tel:` links). Never guesses causes or suggests home treatments.
6. **Bilingual UI & Demo Data Controls (`中英双语与演示数据`)**
   - Full Chinese / English toggle covering all UI labels, buttons, disclaimers, summaries, and pre-loaded fictional demo data.
   - Pre-loaded with a clearly labeled fictional 1-week dataset (**"Demo Data — Not a Real Patient"**, Day 5 post Cycle 3 Chemotherapy), plus **"Restore Demo Data"** and **"Clear My Data"** buttons.

---

## How to Open & Deploy

### Open Locally (No Build Step Required)
1. Download or clone this repository.
2. Double-click `index.html` to open it directly in any modern desktop or mobile browser (Chrome, Edge, Safari, Firefox).
3. No backend server, no login, no build tools, and no API keys are required.

### Deploy to GitHub Pages
1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
4. The planned (not yet published) live site will be available at `https://nailong8928.github.io/careday/` (repository: `https://github.com/nailong8928/careday`).

---

## Privacy & Tech Stack

- **100% Local Storage**: All user entries are saved exclusively in the browser's `localStorage` (`careday_app_state_v1`). Nothing is uploaded to any server, and there are no analytics or third-party trackers.
- **Zero External Dependencies**: Pure single-file HTML, CSS, and Vanilla JavaScript with an inline hand-drawn SVG chart. Works completely offline.

---

## Known Limitations

- **Single-device local storage**: Because there is no backend or cloud account, data stays in the current browser on the current device. Clearing browser site data will erase saved logs.
- **No OS push notifications**: Advance reminder fields are stored as visual reminder notes on schedule cards rather than system-level background alarms or SMS alerts.
- **Not a medical device**: CareDay is a personal organization aid and must not be used for clinical monitoring, triage, or medical decision-making.
