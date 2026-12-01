# KitchenProof

**AI-verified kitchen hygiene for Bangladeshi restaurants.**
Mobile courts inspect a kitchen once in years. KitchenProof verifies it every shift.

Team **SlipKnot** · Aethermind 2026 · Track: Industry and Enterprise Automation · SDG Target 2.1 (safe food for all), with 3.9

- Live prototype: `https://<your-username>.github.io/kitchenproof/` *(replace after deploying)*
- Pitch deck: `<Google Drive PDF link>`
- Video pitch: `<YouTube link>`

---

## Problem

Bangladesh has 436,274 food service establishments (BBS 2021). The Bangladesh Food Safety Authority (BFSA) inspects only a few hundred a week. Hygiene is verified only when an inspector walks in. Between raids, owners, chain head offices and diners have no evidence of what happens in the kitchen.

## Solution

1. Each kitchen registers 5–8 critical control points, such as the raw meat fridge, prep counter, handwash station and waste bin.
2. At a **random** time in every 30–60 minute window, staff must photograph a named point within 2 minutes, using the live camera only.
3. AI rejects faked or reused photos, then detects hygiene violations and checks raw meat and fish freshness.
4. A failed check alerts the manager. Scores feed a chain dashboard and a public QR hygiene badge.

**Anti-cheating:** random timing, live capture only, perceptual-hash duplicate detection, GPS fence, and matching against each point's reference photo. A missed check counts as a fail.

## Round 1 prototype (this repository)

This repository holds **only a static frontend mockup and documentation**, as required by Aethermind rules 3.2 and 5.3. All data shown is sample data. There is no backend, database, API or AI code before December 11, 2026, 12:00 PM.

| Screen | User | Shows |
| --- | --- | --- |
| 1. Staff app | Kitchen staff (phone) | Random prompt with countdown, live camera, AI result with violations and a fix |
| 2. Manager | Branch manager | Today's score, checks per control point, AI findings |
| 3. Chain dashboard | Chain head office | Branches ranked by hygiene score, 7-day trend, top violations |
| 4. Public badge | Diners (QR scan) | 7-day verified hygiene score and check history |

Run locally: open `index.html` in a browser. There is no build step.

## Planned architecture (built Dec 11–20)

| Layer | Technology |
| --- | --- |
| Staff and manager app | React progressive web app (camera capture) |
| Backend API | FastAPI (Python) |
| Database | PostgreSQL + object storage for photos |
| Hygiene detector | Fine-tuned YOLO (Ultralytics): gloves, hairnet, pests, uncovered food, open waste |
| Freshness classifier | CNN fine-tuned on public meat/fish freshness image sets + our own photos |
| Authenticity checker | Perceptual hashing, image-embedding similarity to reference photos, GPS/time checks |
| Scoring engine | Weighted rules per control point, based on BFSA grading criteria |

## Business model

| Plan | Price (to validate) | For |
| --- | --- | --- |
| Starter | Free | Small restaurants, 3 control points, private score |
| Pro | Tk 1,500 / branch / month | Independent restaurants, public badge, alerts |
| Chain | Tk 2,500 / branch / month | Chains and cloud kitchens, head-office dashboard |

## AI and third-party tool disclosure (rule 7.2)

- Planning documents, pitch text and this static mockup were drafted with the help of Claude (Anthropic), then reviewed and edited by the team.
- Fonts: Space Grotesk and Inter via Google Fonts.
- Planned for the build phase (to be updated as used): Ultralytics YOLO, PyTorch, FastAPI, PostgreSQL, and the public datasets we train on.

## Team

| Name | Role | University / Department |
| --- | --- | --- |
| [Name] | Team leader, [role] | [University, Dept] |
| [Name] | [role] | [University, Dept] |
| [Name] | [role] | [University, Dept] |

## License

MIT, see [LICENSE](LICENSE).
