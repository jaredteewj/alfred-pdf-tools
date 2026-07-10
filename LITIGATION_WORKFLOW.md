# Litigation Workflow with Claude — Quick Guide

**For:** Civil/commercial & financial crimes litigation · Associate · Claude.ai

---

## The Golden Rule (memorize this one thing)

Every prompt = **R.C.T.F.** — **Role, Context, Task, Format.**

> *"You are assisting a litigation associate [ROLE]. This is a fraud claim where X transferred $2M through Y [CONTEXT]. Draft a chronology of the transfers [TASK] as a table with date, amount, source, destination, supporting doc [FORMAT]."*

And one hard limit: **Claude drafts, you verify. Never file anything — especially citations — without checking the source yourself.**

---

## One-Time Setup (30 minutes)

1. **Check your firm's AI policy first.** Know what client data you may upload. When in doubt, anonymize names (Client A, Bank B).
2. **Create one Claude Project per matter.** In the Project instructions, paste: parties, claim type, key dates, your side, court/jurisdiction, and writing style preferences. Every chat in that Project then starts pre-briefed.
3. **Upload core documents to the Project** (pleadings, key contracts) so Claude can reference them in every chat.
4. **Save your 4 playbook prompts below** somewhere handy (a note, or as the Project instructions).

---

## The 4 Playbooks

### 1. Discovery / Evidence Review — "**Dump → Chronology → Gaps**"
1. Upload documents (or batches) and ask: *"Summarize each document: date, author, recipient, key facts, relevance to [issue]."*
2. Build the spine: *"Merge into a master chronology table. Flag every entry involving [entity/account]."*
3. Hunt gaps: *"What's missing, inconsistent, or contradicted across these documents? What should I request in discovery?"*
4. **Financial crimes bonus:** *"Trace the flow of funds. Output: entity map + transaction table (date, amount, from, to, document reference)."*

### 2. Pleadings & Drafting — "**Skeleton → Flesh → Attack**"
1. *"Outline a [statement of claim/defence/affidavit] for these facts under [jurisdiction] law. Elements of each cause of action first."*
2. Draft section by section, not all at once — you keep control and quality stays high.
3. Attack your own draft: *"Act as opposing counsel. What are the three weakest points and how would you strike them?"* Then fix them.
4. Final pass: *"Check for internal inconsistencies, undefined terms, and unsupported factual assertions."*

### 3. Legal Research — "**Frame → Both Sides → Verify**"
1. Frame the issue precisely: *"Issue: whether [X]. Jurisdiction: [Y]. What are the governing principles and leading authorities?"*
2. Always ask for both sides: *"Strongest arguments for us, strongest against us, and how to rebut each."*
3. **Verify every case on Westlaw/Lexis before relying on it.** Use Claude to find the map and frame arguments — the authorities themselves must come from a real database.
4. Use Claude to digest what you find: paste judgments and ask for the ratio, distinguishing facts, and useful quotes.

### 4. Hearing & Trial Prep — "**Themes → Cross → Rehearse**"
1. *"From this chronology and these pleadings, what are our 3 strongest case themes in one sentence each?"*
2. Cross outlines: *"Draft a cross-examination outline for [witness]. Goal: [admission]. Chapter format, closed leading questions only, cite the document for each point."*
3. Rehearse: *"Play [witness/judge]. Answer as they would, evasively. I'll practice."*
4. Submissions: *"Draft opening/closing skeleton: theme, roadmap, evidence per element, anticipated defence points and answers."*

---

## Pocket Card

| When you're... | Say to yourself |
|---|---|
| Writing any prompt | **R.C.T.F.** — Role, Context, Task, Format |
| Reviewing documents | **Dump → Chronology → Gaps** |
| Drafting | **Skeleton → Flesh → Attack** |
| Researching | **Frame → Both Sides → Verify** |
| Prepping for hearing | **Themes → Cross → Rehearse** |
| About to file | **Claude drafts, I verify.** |

---

## Three Habits That Compound

1. **Iterate, don't restart.** If output misses, say what's wrong ("too formal", "wrong test, use X") — the second draft is usually the good one.
2. **End each session with a handover note.** *"Summarize what we did and what's open"* — paste it into the Project so the next chat resumes instantly.
3. **Build your prompt library.** Every time a prompt works well, save it. In three months you'll have a firm-grade toolkit.
