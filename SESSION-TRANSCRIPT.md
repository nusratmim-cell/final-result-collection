# SC-3941 — Session transcript & decision log
_Year-End / Final Result Collection, Celebration & Next-Course · Android SuperApp_
_Compiled 2026-12-09. Artifact: https://claude.ai/artifact/1UT5KzJVZxkPzCNnSvwmgG_

This is a faithful record of the working session: what you asked (quoted / paraphrased) and what was produced or decided.

---

## 1. Kickoff
**You:** "see, what we did for a while regarding this"
**Me:** No prior history in this session; asked what "this" referred to.

**You:** "we did this: ClickUp SC-3941, but we have to modify it, write the requirement based on current tech spec, codemap & previous figma designs. then create a clickable prd. before that drill me down. prd should be like this: https://cp-access-for-missed-students.vercel.app/. i am getting so many complains about my work."
**Me:** Flagged blockers (ClickUp + Figma are authenticated; the reference is client-side so a plain fetch returned a blank shell). Pulled the Shikho spec repo for codemap/tech-spec grounding.

## 2. Drill-down (round 1)
**You (answers):**
- What it is: **Collects student's class rank** — "final exam of students are completing, so in their class, in their school, we collect their rank for our use."
- Purpose: **Personalization, Sales/marketing segmentation, Counselling, Motivation/leaderboard.**
- Placement: **Home-screen prompt / bottom sheet.**
- Complaints about current PRDs: **Too vague / not build-ready, No clear scope/goals, Hard to follow/navigate.**

## 3. Drill-down (round 2)
**You (answers):**
- Fields: **Rank position, Exam name + year.**
- Trigger: **Seasonal window after finals.**
- Audience: **All classes.**
- Behavior: **Skippable, re-prompt later.**

## 4. Scope expands — Figma + next course + mapping
**You:** "also, we have to introduce another page now. [Figma: Final (Year End) Exam Result Collection & Celebration] — we will modify this. also in the last page there will be a page showing their next course, we have target audience. clicking the course they will do the payment. if someone has already bought the course he will see a page for next year we will read together this type. this is course mapping page [screenshot]. see the prd I attached how nicely that is with 100% right information."
**Me:** Read the course-mapping screenshot (Targeted Audience → Current/Archived → Proposed course). Opened the Figma file; mapped the sections and pulled screenshots of the flow (home card, fill-up, topper, certificate, "পরে করবো" date flow, corner cases).

## 5. Open-question answers
**You:**
- Photo **optional**; if none → generic male/female avatar.
- Exam name: **"Final Result"** (fixed).
- Total class size: **No.**
- Re-prompt: **everyday one time**; also the Figma "পরে করবো" date — on the designated date it reappears.
- Payment entry: **course details.**
- Multi-course / recommended: **not available (single course).**

**You:** "[Figma node] you see the screens for corner cases & flow" — confirmed the corner-case screens.

## 6. Side quest — content counts (CMS)
**You:** "from the tech spec find out how many animated videos we have" → spec documents the feature, not a count.
**You:** "public animated lessons we have, for what classes, pull out. cms bearer: [token], url: cms.shikho.com/users/"
**You:** "yes, for free." (public = free / demo videos)
**Me:** Found the real API (`https://api.shikho.com/graphql`), crawled subjects → chapters → topics → videos, counted **free (demo) animated lessons by class** (BD curriculum):

| Class | Free | Total |
|---|--:|--:|
| 1 | 128 | 128 |
| 2 | 122 | 122 |
| 3 | 221 | 221 |
| 4 | 217 | 217 |
| 5 | 513 | 513 |
| 6 | 575 | 765 |
| 7 | 705 | 882 |
| 8 | 1,097 | 1,498 |
| 9 | 1,152 | 1,559 |
| 10 (SSC) | 1,768 | 4,390 |
| 11–12 (HSC) | 6,387 | 8,794 |
| **Total** | **12,885** | **19,089** |

(WB / Admission / Skills / Job not included.)

## 7. Back to the PRD + format correction
**You:** "what prototype you made? where are the screens? … i feel like you are not exploring figma, why is that?"
**Me:** Admitted the first prototype used redrawn HTML, not real frames. Pulled the **actual Figma screens** and rebuilt the prototype around them.

**You:** "i asked you to create like this: [reference], what have you developed?? is it worthy?"
**Me:** Admitted I'd never actually seen the reference (blank shell + no browser). Pulled the reference app's source, decoded its real format — a **plain-language, pan/zoom wireframe board** with screens in **lanes** + short **notes** — and rebuilt the PRD in that genre.

## 8. Product changes
**You:** "we need to take class, name, school, gender fields if someone does not have these informations, if someone has - then not needed. delivery address not needed. for 1-3 we are not keeping gifts section. there will confetti or celebration type. please do your work properly. productize that wise."
**Me:** Form collects **name/class/school/gender only if missing** + rank. Removed delivery address. Rank 1–3 → **confetti celebration**, no prize/address/upload. Swapped in the clean celebration frame.

**You:** "course e jao kemon page?? … name, class, school, gender nitey. tmi ki korteso? read all my text."
**Me:** Consolidated every requirement. Fixed: the form tile now **shows** name/class/school/gender/rank (badged UPDATE); redesigned the already-enrolled page.

**You (answers):**
- Already-enrolled page: "think as a silicon valley product manager."
- Form layout: "think as a silicon valley product manager."
- Missing fields required to continue: **Yes.**

**Me (product calls):**
- **Form = one screen** (rank + missing fields, required). Fewer screens → higher completion; certificate is the carrot.
- **Already-enrolled = retention + advocacy, not a re-sell:** affirm "আগামী বছর একসাথেই পড়বো", show the owned course, CTAs = **কোর্সে যাও** (start the course) + **সার্টিফিকেট শেয়ার করো**.

## 9. Open at end of session
**You:** "what is porer dhaap er course? what type of UX is this?" — the next-course screen title is a weak placeholder; needs a proper motivating redesign (celebrate → specific course + benefits + price/discount + one CTA).

---

## Locked decisions (summary)
- Collect **rank** always; **name/class/school/gender only if missing**, required, on one screen.
- Photo optional → **avatar by gender**.
- Exam = **"Final Result" + year**; **no** class size.
- Rank 1–3 → **confetti celebration**; **no prize / address / result-card upload**.
- Certificate: name, rank, class, school, year, photo/avatar; share + download.
- Entry: home card, seasonal, **once/day**; **পরে করবো** → pick date → reappears.
- Next course: **one** mapped course → **existing course-details** page → payment.
- Already-enrolled: affirm + start course + share certificate (no re-sell).
- Format: plain-language **wireframe board** like the reference.

## Still open
- Next-course screen UX / framing (the "পরের ধাপের কোর্স" placeholder).
- Seasonal window exact dates (per vendor/class).
- West Bengal mapping & eligibility in v1?
- Celebration detail (confetti only vs trophy + confetti + sound).
- Metric targets.

## Files
- `index.html` — the clickable PRD (open in a browser).
- `screens/` — the real Figma frames used on the board.
- Live: https://claude.ai/artifact/1UT5KzJVZxkPzCNnSvwmgG

---

## 10. Rebuilt in the next-course-offer format (10 Dec 2026)
**You:** "pull all the conversation we had. please make the prd like this: https://next-course-offer.vercel.app/ ... i am getting so many feedbacks about my task."
**Me:** Decoded the reference — a single self-contained HTML **pan/zoom wireframe board** engine (two tabs: **App wireframe** + **OpsPatch wireframe**; phone screenshots with blue number markers, yellow notes, arrows from tapped buttons, a Contents sidebar, a "source of truth" header and a decision log). The reference already covers SC-3941's **next-course offer + course-mapping** half.

Rebuilt `index.html` on that exact engine (confirmed shape with you: **one combined site, full journey**):
- **App wireframe** now opens with the result-collection half, authored in the engine's own `note()/fblock()/flane()/appScr()` helpers using the real Figma frames:
  - **G · The result prompt** (home bottom sheet) → **H · The form** (rank always; name/class/school/gender only if missing; photo optional → avatar by gender) → **J · Celebrate the top 3** (trophy + confetti; prize/address/upload removed) → **K · The certificate** (build → share/download) → **L · Do it later** (pick result date → reminder → re-prompt).
  - Then the carried-over **A–F** next-course lanes (card, group, bKash/Nagad payment, 360 px).
- **OpsPatch wireframe**: the course-mapping panel, carried over.
- Reframed the title, header, overview ("About this feature") and decision log to the whole SC-3941 feature; open questions merged (collecting classes, show-period dates, West Bengal, celebration detail, metric, CleverTap).
- Old Tailwind PRD saved as `index-prev-tailwind.html`. New file is self-contained (screens embedded).
- Published to the same artifact: https://claude.ai/artifact/1UT5KzJVZxkPzCNnSvwmgG

**Still to confirm from you:** marker/arrow positions on the 7 new result screens are my best estimates — easy to nudge; and the open questions above.
