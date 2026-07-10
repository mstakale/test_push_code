# Step-by-Step: How to Approach Any Problem in the Test

A loop you run the same way every time. The order matters: **understand → plan → get something live → make it good.** The whole thing in one line: *understand it, slice it thin, get it live early, then make it better in small steps you keep testing.*

---

## Step 1 — Read & restate (first 5 min)
- Read the prompt **twice**.
- Write one sentence in your own words: *"They want an app that takes ___ and produces ___."*
- If you can't write that sentence, you don't understand it yet — reread.
- Write the **definition of done**: what must be true for this to count as working?

## Step 2 — Decide scope before you code (next 5 min)
Split into two lists:
- **MVP** = the single thing that *must* work end-to-end (e.g. "type a question → get an LLM answer in the browser").
- **Stretch** = everything else (nicer UI, retrieval, evaluation, tests).

Then write down your **assumptions**. Nobody will answer questions during the test — so decide, note it, and move on. Making assumptions explicit is part of the score.

## Step 3 — Sketch the flow (2 min)
Draw the pipeline as a single line:
```
user input → [backend] → LLM call → response → shown in UI
```
Every app in this test is a variation of that line. Name your components and pick your stack fast (default: Streamlit, or FastAPI + Streamlit, Azure OpenAI, App Service/Docker). Don't agonize over the choice.

## Step 4 — Build the walking skeleton (15 min)
Build the **thinnest possible** version of that whole line — even if parts are fake. Hardcode the answer if you must. Goal: input goes in one end, *something* comes out the other, running locally. This proves the plumbing before you add cleverness.

## Step 5 — Ship it live immediately
Deploy that ugly skeleton to Azure **now**, while it's simple (see the Azure runbook). This is the counterintuitive move that wins the test — most people leave deploying to the end and run out of time. If it's live at minute 40, everything after is a bonus.

## Step 6 — Build the real logic in small slices (bulk of your time)
Replace the fake bits with the actual use-case logic, **one small vertical slice at a time**. After each slice ask: does it still run? Yes → redeploy. Never write 40 minutes of code before testing anything.

## Step 7 — Harden (last 15 min)
Add, in this priority order:
1. Input validation (reject empty/bad input)
2. A `try/except` around the LLM call so it never hard-crashes
3. Basic logging (latency + token counts)
4. Config via **environment variables** (no hard-coded keys)
5. One or two tests
6. A short **README**: what it does, your assumptions, what you'd do next

## Step 8 — Narrate & demo
Be ready to:
- Show the **live URL**
- Explain your architecture in **3 sentences**
- Name **2 things you deliberately cut** and why

That last point shows judgement — which is what they're really hiring for.

---

## The "I'm stuck" sub-loop (use whenever something breaks)
1. Read the **actual error message** (don't guess).
2. Google / ask AI the **exact** error text.
3. **Simplify** the broken piece until it works, then add back.
4. Still stuck after ~10 min? Stub it with a `# TODO`, route around it, keep the app alive. **Never rabbit-hole.**

---

## Decision questions to ask yourself at each step
- **Framing:** What is the ONE thing that must work? What am I assuming?
- **Design:** What's the simplest stack that satisfies this? Am I over-engineering?
- **Building:** Is the app still runnable right now? When did I last test?
- **Time:** Am I over my timebox for this phase? If yes → cut scope, don't extend time.
- **Value:** Is what I'm doing right now protecting the live demo, or risking it?

---

## The whole loop as a checklist
- [ ] Restated the task in one sentence
- [ ] MVP scope + stretch scope written down
- [ ] Assumptions written down
- [ ] Flow sketched, stack chosen
- [ ] Walking skeleton runs locally
- [ ] Skeleton deployed live to Azure
- [ ] Core logic built in tested slices, redeployed
- [ ] Hardened: validation, error handling, logging, config, README
- [ ] Can demo the URL + explain trade-offs in 2 minutes
