# Claude Certification Prep — CCDV-F & CCAR-F

Study pack for Anthropic’s **Claude Certified Developer – Foundations** and **Claude Certified Architect – Foundations**.

Wrong answers on these exams are usually real features used in the wrong place. Prep for that: know *what a mechanism is for*, not just that it exists.

---

## What’s inside

```text
books/              Deep study guides (327–347 pages)
summarised notes/   Condensed revision (~15 pages each)
sample questions/   Full-length practice sets (53 + 60 items)
```

| Path | CCDV-F | CCAR-F |
|---|---|---|
| Book | `books/Claude-Certified-Developer-Foundations.pdf` | `books/Claude-Certified-Architect-Foundations.pdf` |
| Notes | `summarised notes/Claude-Developer-Revision-Notes.pdf` | `summarised notes/Claude-Architect-Revision-Notes.pdf` |
| Practice | `sample questions/CCDV-F questions.pdf` | `sample questions/CCAR-F sample questions.pdf` |

Independent study aids — not affiliated with Anthropic. Verify exam details against the official guide.

---

## SkillUp Certified

**Primary place for concepts + mock exams:** [skillupcertified.com](https://www.skillupcertified.com/)

Use it to learn domain concepts under timed pressure, then come back here for deep notes and full offline practice papers.

---

## Books vs notes

| Time | Do this |
|---|---|
| **Have time** | Read the books. Chapters map to exam domains; closing takeaways are built for revision. |
| **Short on time** | Live in the summarised notes. Tables, traps, checklists — then jump into the book only for lines you can’t explain. |
| **Last hour** | Notes page 1 + final self-test. Don’t open new chapters. |

---

## How to study

1. Cold mock on [SkillUp](https://www.skillupcertified.com/)
2. Repair weak domains with **notes** (or **books** if you have depth time)
3. Timed PDF practice set from `sample questions/` (120 minutes)
4. One more SkillUp mock → sit the exam

**Taking both?** CCDV-F first (API/integration muscle), then CCAR-F (architecture trade-offs).

---

## Quick mental model

1. Find the failing layer (request, transport, output, context, auth, handoff)
2. Apply hard constraints first
3. Pick the mechanism that acts at the failure point
4. Prefer real enforcement over prompt hope when compliance matters

Go be wrong cheaply in mocks — not in the exam room.
