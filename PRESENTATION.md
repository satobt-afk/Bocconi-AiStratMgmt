# 🎤 Presentation script — Personal Financial Agent (7-minute pitch, live demo included, no slides)

Three speakers, about 2 minutes each, plus a 1-minute live demo. **No slides**: everything on screen is either the app itself or a page of this GitHub repository.
Practical setup (server, warm-up, plan B): see [DEMO.md](DEMO.md).

## How we are graded, and where we answer it

| Criterion | Weight | Where we answer it |
|---|---|---|
| Desirability, novelty, use of agents, fit with the use case | Business 60 % (judges, *Shark Tank* style) | Speaker 1: the pitch |
| Feasibility | Business | Speaker 3: it works today, at zero cost, on one laptop |
| Pitch | Business | Everyone: hook in the first 10 seconds, short sentences, look at the judges, end with the next step |
| Efficacy of system prompts | Technical 40 % | Speaker 2: each rule of `SYSTEM_PROMPT` and its measured effect |
| Fit of the agent architecture | Technical | Speaker 2 ("the model talks, Python counts") + speaker 3 (61 % with tools vs 16 % without) |

## Running order

| Time | Speaker | Part | On screen |
|---|---|---|---|
| 0:00 – 2:00 | 1 | The pitch: problem, value proposition, novelty, why an agent | The app (`/demo`), home screen |
| 2:00 – 4:00 | 2 | The agent architecture and the system prompt | README, then [`backend/agent.py`](backend/agent.py) at `SYSTEM_PROMPT` |
| 4:00 – 5:00 | 2 | Live demo: one question to the AI coach | The app, Coach tab |
| 5:00 – 7:00 | 3 | Proof (experiment), feasibility (why the laptop is the server), next step | [`evaluation/results/`](evaluation/results/), then the app |

**Before starting:** run the server in demo mode and `python -m backend.warmup` (see [DEMO.md](DEMO.md)). Open 4 tabs: `http://127.0.0.1:8000/demo`, the README, `backend/agent.py` (scrolled to `SYSTEM_PROMPT`), and `evaluation/results/`. Everything runs offline on the laptop.

---

## 1. The pitch — 2:00 (speaker 1)

> "Picture this: you arrive in Milan for your exchange semester, with a fixed budget. In week three, your new friends propose a weekend in Florence: 150 euros. **Can you afford it?** Today, you guess. That is the problem we solve."

> "**Desirability.** Exchange students live on a fixed budget, in a new country, with new prices and many one-off temptations. Classic budgeting apps look backwards: they tell you where the money went, after it is gone."

> "**Our value proposition:** for exchange students on a fixed budget, we offer real-time spending control and personalised saving advice, using receipt scanning, auto-categorisation, dashboards and an AI budget coach."

> "**Novelty.** ChatGPT is fluent, but it doesn't know your spending, so it invents numbers. A spreadsheet knows your numbers, but it can't answer a question. Our agent does both: it answers in English, French or Italian, with numbers computed on *your* data."

> "**Why an agent?** Students' questions are open: *can I afford this? where am I overspending? will I make it to the end of the month?* A fixed menu can't cover them, and a plain chatbot can't compute. An agent understands the question, **chooses the right tool**, and explains the result."

> "In Theory-Based View terms: if students can check before buying, with a reliable answer, they overspend less. The most uncertain link was *can a small AI be reliable about money?*, so we built an MVP to test exactly that."

## 2. The agent architecture and the system prompt — 2:00 (speaker 2)

> "Everything is public on GitHub: 14 merged pull requests and about 270 automated tests, every feature written tests-first."

> "Our architecture follows one principle: **the model talks, Python counts**. The model is small on purpose: Qwen 2.5 with 3 billion parameters, running locally with Ollama. Small models are bad at arithmetic, so ours never computes. It is a **tool-calling agent** with five tools, like `can_afford` or `forecast_month_end`: the model chooses the tool, Python computes, the model phrases the answer."

> "Here is our **system prompt**: the agent's job description, and every rule has a reason. *Never invent numbers, always call a tool.* A **routing** rule: 'can I afford' questions go to `can_afford`, with hints for each category. A **meaning** rule: *'Possible but tight' is not a no*, because the model kept turning tight into no. And a **scope** rule: no investment advice, and it cannot move money."

> "We didn't just write the prompt, **we measured it**. With the clear-refusal rule, refusals of questions like 'should I buy bitcoin?' went from **0 to 75 %**. What a prompt can't fix reliably, we moved into the harness: Python detects the student's language and tells the model which one to use (right language **90 → 100 %**), and Python writes the exact verdict, shown next to the AI's words. For receipts, a vision model must answer in a fixed JSON format, and nothing is saved until the student confirms."

> "Our rule of thumb: **prompt for what the model does well, code for what it does badly**."

## 3. Live demo — 1:00 (speaker 2)

| Do | Say |
|---|---|
| Home tab: point at the ring and the tip. | "What is left this month, and a tip that explains *why* we overspend on restaurants. The tips are plain Python rules: instant and explainable." |
| Coach tab: type **Can I afford a 150 € weekend in Florence?** | While it thinks (about 10 s): "This runs on this laptop, with no internet. The model is now choosing a tool." |
| Point at the tool chip, then at the card **"From your data"**. | "It called `can_afford` in the travel category. The card is Python's exact verdict; the sentence above is the AI's wording. The AI proposes, our numbers decide." |

If the AI is slow, keep talking or open the Year tab (instant). Demo amounts depend on today's date: read them on screen.

## 4. Proof, feasibility, next step — 2:00 (speaker 3)

> "Unit tests prove the code works. They don't prove the AI works. So we ran an **experiment**, with a **control group**: 30 questions in three languages, each asked three times to the real model. Expected answers come from our Python functions, scoring is automatic, and the control group is the same model with no tools."

> "**Result:** the verdict was clearly right **61 % of the time with our architecture, against 16 % without**. Same model: the difference is the harness. Limits, honestly: in French it still sometimes turns 'tight' into 'no', and the questions were written by us, not by real users."

> "**Feasibility.** It works today, end to end, and it costs **zero**: web app, database and Qwen model all run on our laptop. That is why the laptop must stay on: **it is the server**. Free hosting can't run the model, Qwen online is paid, and the free online models are not Qwen. So local is the only option that keeps the full product at no cost, and it is also a feature: **the student's financial data never leaves the machine**. In real-option terms, we defer the cloud investment until real students validate the theory; moving online later means changing one file ([`backend/model_client.py`](backend/model_client.py))."

> "**Next step:** a one-month pilot with exchange students, to measure whether they really overspend less. To conclude: a coach that knows your numbers, never invents them, and keeps them private. Thank you."

---

## Likely questions (short answers)

| Question | Who | Short answer |
|---|---|---|
| Show us your system prompt. | 2 | `backend/agent.py`, `SYSTEM_PROMPT`: role, "never invent numbers", routing to tools, "tight is not a no", scope (no investing, no money transfers), reply language set by Python, at most 4 sentences. |
| How would you make money? | 1 | A hypothesis, not tested yet: free for students, paid by partners who benefit from students who manage their money well (universities' exchange offices, banks). The pilot tests usage first, then willingness to pay. |
| Revolut or my bank app already does this? | 1 | Bank apps mainly show past spending. We start from a fixed semester budget, answer "can I afford this?" *before* you buy, explain *why* you overspend, and keep the data on the device. |
| 61 % means the AI is wrong 39 % of the time? | 3 | No. 61 % is the verdict *clearly* kept in the wording; only 3 of 18 were reversed (all French "tight" → "no"), the others were vague. Right tool 100 %, numbers faithful 98 %, and the "From your data" card always shows Python's verdict. After our fixes: 66 %. |
| Why not just ChatGPT? | 1 | It doesn't know your spending and invents numbers. Our agent answers from your data, numbers come from tested Python, and no external AI service sees the data. |
| Why such a small model? | 2 | The course asked for a small local model, and speed: Qwen3 4B took about 100 s per answer, Qwen 2.5 3B about 10 s. No fine-tuning: the system prompt and the harness compensate, and we measured it. |
| Why does the laptop have to stay on? | 3 | It is the server (web app, database, model). Free hosting can't run the model or isn't Qwen; paid Qwen costs a few dollars to start. Offline on the laptop is the safest demo. |
| What did the evaluation NOT measure? | 3 | Real user behaviour. Scoring is keyword-based, the questions are ours, and 90 answers is a small sample. |
| How would you put it online later? | 3 | A host for the app and Qwen 3.5 9B through an API (about $0.001 per question); only `backend/model_client.py` changes, then we re-run the same evaluation. |
| Privacy and security? | 2 | Private by default: one-time personal links or the demo sandbox; each user only sees their own data, checked by the server on every request. No tool can move money. |
