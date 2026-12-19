# Claude Certification Prep — CCDV-F, CCAR-F, CCDV-P & CCAR-P

Study pack for Anthropic’s **Claude Certified Developer** and **Claude Certified Architect** exams, at Foundations and Professional.

Wrong answers on these exams are usually real features used in the wrong place. Prep for that: know *what a mechanism is for*, not just that it exists.

---

## What’s inside

```text
books/              Deep study guides
summarised notes/   Condensed revision
sample questions/   Full-length practice sets
```

| Path | CCDV-F | CCAR-F |
|---|---|---|
| Book | `books/Claude-Certified-Developer-Foundations.pdf` | `books/Claude-Certified-Architect-Foundations.pdf` |
| Notes | `summarised notes/Claude-Developer-Revision-Notes.pdf` | `summarised notes/Claude-Architect-Revision-Notes.pdf` |
| Practice | `sample questions/CCDV-F questions.pdf` | `sample questions/CCAR-F sample questions.pdf` |

| Path | CCDV-P | CCAR-P |
|---|---|---|
| Book | `books/Claude-Certified-Developer-Professional.pdf` | `books/Claude-Certified-Architect-Professional.pdf` |
| Notes | `summarised notes/Claude-Developer-Professional-Revision-Notes.pdf` | `summarised notes/Claude-Architect-Professional-Revision-Notes.pdf` |
| Practice | `sample questions/CCDV-P questions.pdf` | `sample questions/CCAR-P sample questions.pdf` |

Independent study aids — not affiliated with Anthropic. Verify exam details against the official guide.

---

## SkillUp Certified

**Primary place for concepts + mock exams:** [skillupcertified.com](https://www.skillupcertified.com/)

Foundations tracks:

- [CCDV-F](https://www.skillupcertified.com/anthropic/ccdv-f)
- [CCAR-F](https://www.skillupcertified.com/anthropic/ccar-f)

Professional tracks:

- [CCDV-P](https://www.skillupcertified.com/anthropic/ccdv-p)
- [CCAR-P](https://www.skillupcertified.com/anthropic/ccar-p)

Use it to learn domain concepts under timed pressure, then come back here for deep notes and full offline practice papers. For CCAR-P, trust the official exam guide for current domain weights.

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

**Taking a track?** Sit Foundations first, then Professional. CCDV-F before CCDV-P (API/integration muscle, then production operations). CCAR-F before CCAR-P (architecture trade-offs, then enterprise design and governance).

---

## Quick mental model

1. Find the failing layer (request, transport, output, context, auth, handoff)
2. Apply hard constraints first
3. Pick the mechanism that acts at the failure point
4. Prefer real enforcement over prompt hope when compliance matters

Go be wrong cheaply in mocks — not in the exam room.
