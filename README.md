# Hi, I'm Tanzim 👋

Full-stack developer in St. John's, NL. I spent four years building client websites at a small agency in Dhaka, and I'm now doing a MASc in Software Engineering at Memorial University.

These days I mostly work in **Python, TypeScript and PostgreSQL**, and I like the messy-data problems most people skip.

📍 St. John's, NL · Canadian PR · Open to Winter 2027 internships and full-time roles in Canada (on-site, remote, or relocating)

[tanzim-rahman.com](https://tanzim-rahman.com) · [LinkedIn](https://www.linkedin.com/in/tanzim-rahman08) · [tanzimr@mun.ca](mailto:tanzimr@mun.ca)

---

### What I'm working on

**[Heritage Archives Catalogue](https://github.com/rahmantanzim/heritage-archives-catalogue)**: a volunteer project for a historical archive in Bangladesh with 30,000+ periodicals, books and posters. Its catalogue lived in 13 old files, each with a different layout, and much of the Bengali text used a pre-Unicode encoding (Bijoy).

- Turned all 13 files into one clean PostgreSQL database with a Python pipeline
- Fixed an open-source Bijoy-to-Unicode converter that crashed and put characters in the wrong place (98% accurate on 200 hand-checked cells)
- Flags problems like duplicate IDs for a person to review instead of silently dropping rows, and keeps every original value
- Search API over Bengali and English text, with tests running against a real PostgreSQL database in GitHub Actions
- Runs locally with one Docker command

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `Docker` `GitHub Actions` `pytest`

---

### Other projects

| Project | What it does | Stack |
|---|---|---|
| **Winter Disruption Assistant** *(MASc capstone, team of 3, private repo)* | Matches winter closure and outage notices in St. John's to a user's tasks and suggests a new plan. It only changes the calendar after the user approves. I built the community incident reports, the admin health panel, and conflict checks so two open tabs can't overwrite each other. | Python, React, TypeScript, PostgreSQL, OpenAI API |
| **[Parser Fuzzing Tools](https://github.com/rahmantanzim/cfg-html-fuzzer)** | A grammar-based HTML fuzzer. It crashed a test parser 525 times in 1,000 runs, while random mutation never crashed it once. | Python, coverage.py |
| **[Swipe-Based 2FA](https://tanzim-rahman.com)** *(team of 3)* | An Android app that checks who is swiping using SVM and KNN models. I built the live React dashboard and its 43 Vitest tests. | React, Vitest, Python, scikit-learn, Firebase |
| **[AI Blog Platform](https://github.com/rahmantanzim/fullstack-ai-blog)** · [Live](https://fullstack-ai-blog-sigma.vercel.app) | A MERN blog where admins get a first draft from Gemini, edit it, and publish. Includes JWT login and comment approval. | React, Node.js, Express, MongoDB |

---

### How I like to build

- **Never lose the original data.** Clean it, but keep what came in so any change can be traced.
- **Test against the real thing.** If the app uses PostgreSQL, the tests use PostgreSQL too.
- **Make it easy to run.** One command, a clear README, and no "works on my machine."

---

### Tools I use

**Languages:** Python, TypeScript, JavaScript, SQL, PHP
**Backend:** FastAPI, SQLAlchemy, Alembic, Node.js, Express, Laravel
**Frontend:** React, Next.js, Tailwind CSS, TanStack Query
**Data:** PostgreSQL, MySQL, MongoDB, Supabase
**Testing & DevOps:** pytest, Vitest, Jest, Docker, GitHub Actions
**Also:** WordPress and WooCommerce (12 client sites shipped at HYPE)

---

### Background

- **MASc, Software Engineering**, Memorial University of Newfoundland (expected Apr 2027)
- **BSc, Computer Science**, BRAC University
- **Web Developer, HYPE (Dhaka), 2018–2022.** One of two developers. I ran client projects from the first call to launch, including an ASUS review campaign site in Laravel and a contest site that handled 3,000 registrations in two weeks.
