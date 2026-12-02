# CatchUp AI · Demo Day script (3 minutes)

UAE Agentic AI Festival Demo Day · Saturday 5 December 2026, 2:00 PM Dubai time · Zoom · Presenter: Krishna Mathur
Live app: https://catchupai-chi.vercel.app

## The script

| Time | Screen and action | What to say |
| --- | --- | --- |
| 0:00–0:20 | Landing page | "Hi, I'm Krishna. When a student misses a lecture, they lose more than an hour: the notes, the thread of the course, and a week of planning. CatchUp AI turns a missed class into a recovery plan you can actually finish, built only from your own lecture notes. And nothing changes without your approval." |
| 0:20–0:35 | Click **Try the demo, no sign-up** → Mission control | "This is a demo student with synthetic coursework: a statistics lecture she missed and a regression worksheet due soon. Mission control already knows how much study time she has before that deadline." |
| 0:35–1:20 | Click **Missed class rescue**. The question is sent for you. | "I'll ask the Coach to help me catch up. Watch the timeline: it chooses its own tools: my deadlines, my free time, my lecture notes. The answer streams in, and every fact is cited to the page it came from. Each fact is checked against that page before it's shown; anything the check can't match is removed." Point at a page chip. |
| 1:20–1:50 | Click **Review in lab** on the copilot's draft → **Approve** | "The plan itself isn't guessed by the AI. A fixed planner fits the work into her real free time and checks itself: no overlaps, nothing after a deadline. If nothing fits, it says by how much and gives one next step. She sees every block before saving, and approval saves exactly once." |
| 1:50–2:20 | Sidebar: **Start my recovery** | "At the last Demo Day you asked where the learner is, and where the agentic part is. So the Coach now leads a team. The Diagnostician finds where she is with a three-minute warm-up from her own lecture pages. The Quizmaster drills her gaps, with hints first. And overnight, the Night Coach leaves a short morning brief. Every agent's work has a trace you can open." |
| 2:20–2:45 | Open **/quality** | "And we measure it. 654 automated tests run on every change: two students who can't see each other's data, prompt-injection attacks, approval that saves exactly once. Our live AI cases ran on a real model, and every failure is listed, not hidden." |
| 2:45–3:00 | Back to the landing page | "CatchUp AI: catch up with evidence, on your terms. It's live now at catchupai-chi.vercel.app. Try the demo, no sign-up. Thank you." |

About 440 spoken words: speak calmly, and cut the Start my recovery segment to one sentence if you're behind at 1:50.

## Plan B: if the AI is off or slow
- **Before going live,** open /status. If **AI copilot** isn't "Operational", use Plan B for the copilot step.
- **Plan B at 0:35:** open **Watch a real run** (/watch) instead of the copilot. Say: "This is a recorded run on a real model. Every step you see really happened: the tools it chose, the pages it cited, the draft it left for approval." Then continue at 1:20 with the Recovery lab: the planner doesn't need the AI.
- **If the answer is slow (over 20 seconds):** keep talking over the tool timeline ("it's reading my notes now…"). If it's still running at 1:20, move on to the Recovery lab and come back to it at the end.

## Before going live (30 minutes before)
1. /status shows **AI copilot: Operational** (otherwise Plan B).
2. Fresh browser window, light theme, zoom 110 %, notifications and other apps closed.
3. Tabs, signed out: landing page, /watch, /quality. Keep the pitch deck PDF (`demo/CatchUp_AI_Pitch_Deck.pdf`) open in another window in case they ask for slides.
4. Zoom: share the browser window only, not the whole screen. Test your microphone.
5. Do one rehearsal against a timer. Keep water nearby.

## Likely questions (answer in one or two sentences)
- **How is this different from ChatGPT?** It only uses your own notes, cites the page for every fact and checks it, computes plans with a fixed planner, and saves nothing without your approval.
- **What stops it making things up?** Each cited fact is checked against its page and removed if it doesn't match. Instructions hidden in a document are flagged and ignored.
- **Privacy?** Each student's data is isolated in the database. You can export or delete everything. Teachers only see class totals, only from students who opt in, and only when at least three share.
- **Business model?** Free for students, always. Schools pay for a Class plan (billing is built and runs in test mode).
- **What changed since the last Demo Day?** Your feedback became the agent team: a diagnosis before teaching (Diagnostician), practice that tests with optional time limits (Quizmaster), a background agent (Night Coach), one practical next step when a plan doesn't fit, and Listen or voice answers.
- **Is it built for students in the UAE?** Yes: optional Friday-prayer and prayer-time breaks, a Ramadan mode with lighter days and time kept free around iftar, and Hijri dates. The AI never sees the reason, only the times kept free.
- **Do you have users?** Not yet. The pilot kit is ready, and testing with students is the next step. Don't claim numbers you don't have.

## Owner steps before Demo Day
1. Vercel: add `OPENAI_API_KEY` and `OPENAI_MODEL`, then redeploy. Without them the live copilot is off (production reports `ai: not_configured`). **Still pending (no key yet): until then, use Plan B for the copilot step.**
2. **Done (2 Dec):** migrations 0022–0026 applied; all 26 are in production (`npx supabase migration list --linked`).
3. **Only once there is a key:** re-embed existing documents for OpenAI search, first as a dry run, then `npx tsx scripts/reembed-documents.ts --allow-remote --apply`.
4. Rehearse the whole script once on the morning of 5 December (with the live copilot if the key is set, otherwise with Plan B), then check /status again just before 2:00 PM.
