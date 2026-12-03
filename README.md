# KitchenProof

**AI-verified kitchen hygiene for Bangladeshi restaurants.**
Mobile courts inspect a kitchen once in years. KitchenProof verifies it every shift.

Team **SlipKnot** · Aethermind 2026 · Track: Industry and Enterprise Automation · SDG Target 2.1 (safe food for all), with 3.9

- Live prototype: https://redwine356.github.io/kitchenproof/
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

This repository holds **only a static frontend mockup and documentation**, as required by Aethermind rules 3.2 and 5.3. All data shown is sample data. Every "AI" result in the mockup is a hard-coded example, and the camera view is an illustration. There is no backend, database, API or AI code before December 11, 2026, 12:00 PM.

The mockup is clickable and walks through the whole loop. Results from the staff app update the manager screen in the same browser tab.

| Screen | User | Shows |
| --- | --- | --- |
| Overview | Judges, visitors | The problem, the four-step loop, anti-cheating measures, a "Start the live demo" button |
| 0. Admin setup | Restaurant admin | Registered critical zones with reference photos, what the AI checks per zone, GPS fence, check schedule, form to add a zone |
| 1. Staff app | Kitchen staff (phone) | Waiting screen, then a random alarm: a single named zone, or a sweep of every critical zone. 2-minute countdown, live camera with reference overlay, authenticity checks, AI result with violation boxes, fix photo. Letting the timer run out shows a missed check. A side panel shows what the server and models do at each step |
| 2. Manager | Branch manager | Live score (critical zones weighted × 2), timeline of today's random checks, control point table, alerts |
| 3. Chain dashboard | Chain head office | Branches ranked by hygiene score, 7-day trend chart, top violations, branch needing attention |
| 4. Public badge | Diners (QR scan) | Counter QR sticker and the public 7-day verified score page |

Demo controls on the staff screen let you trigger either alarm type, pick a zone, force a pass or fail, or speed up the timer.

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
