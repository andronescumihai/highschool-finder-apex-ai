<div align="center">

# 🏫 Highschool Finder — Oracle APEX + Generative AI
**Developed by Andronescu Mihai-Alexandru**

[![Oracle APEX](https://img.shields.io/badge/Oracle%20APEX-24.2-F80000?style=for-the-badge&logo=oracle&logoColor=white)](https://apex.oracle.com)
[![PL/SQL](https://img.shields.io/badge/PL%2FSQL-Database-F80000?style=for-the-badge&logo=oracle&logoColor=white)](https://www.oracle.com/database/technologies/appdev/plsql.html)
[![OCI Generative AI](https://img.shields.io/badge/OCI-Generative%20AI-1B3A57?style=for-the-badge&logo=oracle&logoColor=white)](https://www.oracle.com/artificial-intelligence/generative-ai/)
[![Meta Llama](https://img.shields.io/badge/Meta%20Llama%203.3-70B-0467DF?style=for-the-badge&logo=meta&logoColor=white)](https://ai.meta.com/llama/)
[![JavaScript](https://img.shields.io/badge/JavaScript-Dynamic%20Actions-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)

*Two Oracle APEX applications tracking the evolution of a NYC high-school discovery tool — from a classic search/report/CRUD app to an AI-assisted experience with a generative chatbot, geolocation search, and automated application letters.*

[📌 Overview](#-project-overview) • [🧩 Apps](#-the-two-applications) • [🤖 AI Features](#-ai-features-app-1130) • [🛠️ Stack](#️-technical-stack) • [🚀 Setup](#-getting-started) • [📬 Contact](#-contact)

</div>

---

## 📌 Project Overview

This repository documents a **NYC High School Finder**, built during an Oracle APEX bootcamp as two exported applications of the same underlying idea, at two different stages of maturity:

- **App 1125 — `Highschools`**: the core low-code application — search, filter, report, and manage a directory of NYC high schools.
- **App 1130 — `Highschools` (AI edition)**: the same concept extended with **Oracle Cloud Infrastructure Generative AI** (Meta Llama 3.3 70B), a conversational assistant, geolocation-based search, an "apply to school" workflow, and push notifications.

Both apps were exported directly from Oracle APEX as installable SQL scripts (`f1125.sql`, `f1130.sql`), and are kept side by side here to show the progression from a standard low-code CRUD app to an AI-augmented one.

---

## 🧩 The Two Applications

| | **App 1125 — Core** | **App 1130 — AI Edition** |
|:---|:---|:---|
| **Pages** | 7 | 8 |
| **Items** | 37 | 27 |
| **Regions** | 16 | 14 |
| **Dynamic Actions** | 2 | 7 |
| **AI Configs** | — | 2 |
| **Focus** | Search, report, and edit school records | AI chat, geolocation search, AI-generated application letters |

### 🔎 App 1125 — Highschools (Core)
- **Home / Dashboard** with three chart regions (`Series 1`) summarizing the dataset
- **Highschools Search** — filter by keyword, method, borough, interest, attendance rate, and safety
- **Highschools Report** — interactive report with an edit dialog
- **Highschool** — full detail/edit form: school name, neighborhood, DBN, total students, graduation rate, attendance rate, college & career rate, safety, seats, and applicants
- Standard **navigation menu/bar**, **breadcrumb**, and **Administration** authorization group

### 🤖 App 1130 — Highschools (AI Edition)
- **Search and Apply** page with borough/method/interest/attendance/safety filters, plus **order by**, **card/map toggle**, and **distance-based search from the user's current position**
- **OCI Generative AI** credential + remote server configured for `meta.llama-3.3-70b-instruct`
- **AI Chatbot** region with a "Show AI Assistant" dynamic action
- **Learn More AI** — generates contextual info about a school on demand
- **Apply to School** workflow (parent/student details, letter, disposition) with a **"Generate Email Text with AI"** action that drafts the application letter automatically
- **Login page** with persistent authentication and consent
- **Settings** page with **push notification** subscribe/unsubscribe
- **Redwood Light** custom theme

---

## 🤖 AI Features (App 1130)

```
User Search (keyword / borough / interest / distance)
              │
              ▼
     Schools Report + Map (card/map toggle)
              │
     ┌────────┴────────┐
     ▼                 ▼
AI Chat Assistant   "Apply to School" Form
(OCI GenAI /             │
 Llama 3.3 70B)          ▼
                 "Generate Email Text with AI"
                 → auto-drafted application letter
```

The AI layer is wired through an **OCI Generative AI remote server + credential**, calling Oracle's hosted **Meta Llama 3.3 70B** model to power the chatbot, contextual "Learn More" explanations, and application-letter generation — all from within native APEX pages, no external app server required.

---

## 📂 Project Structure

```
highschool-finder-apex-ai/
│
├── 📄 README.md                     # This file
│
├── 📁 app_1125_highschools_core/
│   └── f1125.sql                    # APEX export — core search/report/CRUD app
│
└── 📁 app_1130_highschools_ai/
    └── f1130.sql                    # APEX export — AI-enhanced app (OCI GenAI, chat, geolocation, apply workflow)
```

---

## 🛠️ Technical Stack

| Layer | Tools |
|:---|:---|
| **Low-Code Platform** | Oracle APEX 24.2 |
| **Database** | Oracle Database (PL/SQL) |
| **Generative AI** | OCI Generative AI service, Meta Llama 3.3 70B |
| **Client Interactivity** | APEX Dynamic Actions, JavaScript |
| **Auth** | APEX native authentication, persistent sessions |
| **Notifications** | APEX Push Notifications |
| **Theme** | Redwood Light (custom) |

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/andronescumihai/highschool-finder-apex-ai.git
cd highschool-finder-apex-ai
```

**To install an application:**
1. Open **Oracle APEX** → **SQL Workshop** → **SQL Scripts** (or use SQLcl/SQL*Plus connected as the workspace/parsing schema).
2. Run the script for the app you want to install:
   - `app_1125_highschools_core/f1125.sql` for the core app
   - `app_1130_highschools_ai/f1130.sql` for the AI-enhanced app
3. For App 1130, configure the **OCI Generative AI credential and remote server** with your own OCI compartment ID and API keys before use.

> **Note:** These are Oracle APEX application export files, generated for workspace `ANDRONESCUMIHAIALEX13GMAILCOM`. Re-exporting or installing under a different workspace/schema will prompt APEX to remap IDs automatically.

---

## 📬 Contact

<div align="center">

**Andronescu Mihai-Alexandru**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mihai-alexandru-andronescu-58792b33b/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:andronescumihai.alex13@gmail.com)

*Open to Data/Application Engineering, Low-Code, and AI Integration opportunities.*

</div>

---

<div align="center">
<sub>Built with Oracle APEX. Enhanced with Generative AI.</sub>
</div>
