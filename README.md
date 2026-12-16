# LiveMinutes

A meeting bot for Google Meet and Teams that writes the minutes while the call is running: a live summary, action items with owners, and a Q&A bot that answers from past approved minutes.

![The deployed app during the final demo on Dec 8, 2026: transcript, live summary, an action item with owner and due date, and the Ask panel](docs/storyboards/built/storyboard_A_item_2m13s.png)

<sub>The deployed app during the final demo (Dec 8, 2026): the live transcript, the summary, an action item ("Deliver the landing page", owner, due date, and the 01:39 transcript line it came from) and the Ask panel.</sub>

**Course project:** CS6170 AI Capstone, Northeastern University, Fall 2026. This repository is a copy of the [team repository](https://github.com/Jithin-Veeragandham/liveminutes) with its full history. The course README is kept word for word in [docs/COURSE_README.md](docs/COURSE_README.md).

## Contents

1. [What it does](#what-it-does)
2. [Screenshots](#screenshots)
3. [How it works](#how-it-works)
4. [Results](#results)
5. [Reproduce it](#reproduce-it)
6. [Key decisions and what changed](#key-decisions-and-what-changed)
7. [Limitations, ethics and known risks](#limitations-ethics-and-known-risks)
8. [Project documents](#project-documents)
9. [Team and course](#team-and-course)

## What it does

- **Asks for consent in the chat first.** The bot joins the call and asks in the meeting chat. Nothing is kept until everyone says yes. If anyone says no, the bot leaves and the meeting's folder is deleted.
- **Writes a live summary.** Every 30 or 120 seconds (picked per meeting), one Gemini call updates the summary from the new transcript lines plus the notes so far. Each summary point links to the transcript lines it came from.
- **Finds action items, each with an owner and a link to the transcript.** Each item has a task, an owner, a due date and a link to the line it came from. Anyone in the meeting can edit, add or delete items. Every change goes into an append-only edit log that records who made it and when.
- **Every attendee approves the minutes.** After the meeting, each attendee presses **Approve minutes**. Approval closes when everyone has approved, when the 7-day edit window ends, or when the organizer uses **Force approve** with whoever has approved so far. Then the minutes lock.
- **The Ask panel (the Q&A bot) answers from approved minutes only.** It answers questions about past meetings with citations and a confidence score. It searches only approved minutes, plus 20 demo meetings that are labelled as invented. People rate each answer with a thumbs up or down. With the release prompt it answered none of 20 off-topic test questions.

Sources: [docs/UI.md](docs/UI.md), [docs/INTEGRATION.md](docs/INTEGRATION.md), [docs/COURSE_README.md](docs/COURSE_README.md) section 1, [THREAT_MODEL.md](THREAT_MODEL.md) section 4.

## Screenshots

The repo has built screenshots of the two action-item storyboards:

- **Storyboard A:** a clearly stated task becomes an action item with an owner, a due date and its source line (the image at the top of this page).
- **Storyboard B:** a joke is taken as a real task, and a person fixes it in one step.

The drawn storyboards for all three features (summary, action items and Ask) are in [docs/course/LiveMinutes_Storyboards.pdf](docs/course/LiveMinutes_Storyboards.pdf). Captions come from [docs/storyboards/built/README.md](docs/storyboards/built/README.md) and [docs/UI.md](docs/UI.md).

<table>
  <tr>
    <td width="50%"><img src="docs/storyboards/built/storyboard_B_item_2m40s.png" alt="Storyboard B: the joke as an action item"><br><sub><b>Storyboard B, final demo (2:40).</b> The joke "make ChatGPT from scratch by this Friday" / "sounds good, why not" shows up as an action item and as a Decision in the summary. The organizer had paused recording (yellow banner).</sub></td>
    <td width="50%"><img src="docs/storyboards/built/storyboard_B_edit_form_2m46s.png" alt="The edit form on the Storyboard B item"><br><sub><b>Storyboard B, final demo (2:46).</b> The edit form open on that item: text, owner, due date and status.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/storyboards/built/replay_B_before_delete.png" alt="Replay: both exchanges became action items"><br><sub><b>Replay with real Gemini calls (Dec 12, 2026).</b> Gemini again turned both exchanges into action items: the real task and the joke.</sub></td>
    <td width="50%"><img src="docs/storyboards/built/replay_B_after_delete.png" alt="Replay: after deleting the joke item"><br><sub><b>After the delete.</b> Only the real task is left, and the toast offers Undo.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/storyboards/built/replay_B_edit_log.png" alt="The edit log entry for the delete"><br><sub><b>The edit log.</b> "Organizer deleted an action item · just now · v2".</sub></td>
    <td width="50%"><img src="docs/ui/approval.png" alt="The minutes bar in its three states"><br><sub><b>Approval.</b> The minutes bar: open, approved by everyone, and closed by the organizer.</sub></td>
  </tr>
</table>

<details>
<summary>More of the meeting app (from docs/UI.md)</summary>

<table>
  <tr>
    <td width="50%"><img src="docs/ui/participant-light.png" alt="Participant view, light"><br><sub>Participant view, light (a Demo mode meeting: scripted, no bot)</sub></td>
    <td width="50%"><img src="docs/ui/participant-dark.png" alt="Participant view, dark"><br><sub>Participant view, dark</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/ui/join.png" alt="Joining: code, then name"><br><sub>Joining: the access code, then the name</sub></td>
    <td width="50%"><img src="docs/ui/organizer-editlog.png" alt="Organizer view with the edit log"><br><sub>Organizer view with the edit log</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/ui/history.png" alt="History drawer with a diff"><br><sub>History drawer with a diff</sub></td>
    <td width="50%"><img src="docs/ui/phone.png" alt="Phone, light and dark"><br><sub>Phone, light and dark</sub></td>
  </tr>
</table>

</details>

## How it works

A meeting flows top to bottom. Each step reads what the step above it writes ([docs/PROJECT.md](docs/PROJECT.md)):

```
        Meet / Teams meeting
                │
                ▼
   ┌─────────────────────────┐
   │ 1  Ingestion            │  bot joins, asks consent, transcribes live
   └─────────────────────────┘
                │  transcript.txt   "[mm:ss] Name: text"
                ▼
   ┌─────────────────────────┐
   │ 2  Summarization        │  live summary while the meeting runs
   └─────────────────────────┘
                │
                ▼
   ┌─────────────────────────┐
   │ 3  Action items         │  task · owner · due date
   └─────────────────────────┘
                │  transcripts + summaries, indexed per meeting
                ▼
   ┌─────────────────────────┐
   │ 4  Q&A                  │  ask questions about past meetings
   └─────────────────────────┘

   Supporting:   5 Data (test meetings) · 6 Evaluation (scores 2–4) · Infra (Google Cloud, deploy/)
```

**Step by step**

1. **Join and consent.** The open-source [Attendee](https://github.com/attendee-labs/attendee) bot joins the call and streams audio to `bridge.py`. The bridge keeps nothing until everyone has said yes in the chat.
2. **Transcribe.** The audio is cut at pauses into pieces of 2 to 10 seconds. Groq `whisper-large-v3-turbo` transcribes each piece. Speaker names come live from the meeting platform: Meet sends one audio stream per speaker, and Teams sends speaker labels.
3. **Write the notes.** One Gemini call (`gemini-3.5-flash-lite`, with the `band` prompt) writes the summary and the action items together, every 30 or 120 seconds. Each call gets the newest transcript lines, 6 lines of earlier context and the minutes so far, and it returns forced JSON. A fallback engine (tuned TextRank plus phrase rules, with no API calls) can be switched on while a meeting is running.
4. **Share and edit.** Everyone in the call opens one live page using a link and a 6-character code, then picks their name. Edits are replayed on top of the model's notes from the append-only edit log.
5. **Approve.** Each attendee approves the minutes. Once approval closes, the minutes lock and the approved record is stored.
6. **Index and answer.** Approved transcripts are cut into chunks of about 60 seconds and stored in Postgres + pgvector. Ask uses a two-stage retriever: it reads dates, people and "last time" from the question, then runs BM25 plus vector search merged by reciprocal rank fusion. An LLM then answers in 1 to 3 sentences from the top 5 moments, citing them.
7. **Monitor.** On the server, a daily CUSUM check watches the share of summary points that people edit or delete. If it raises an alarm, the live notes fall back to the baseline engine.

Sources: [docs/INGESTION.md](docs/INGESTION.md), [MODEL_CARD.md](MODEL_CARD.md) sections 1 and 10, [docs/UI.md](docs/UI.md), [MONITORING.md](MONITORING.md).

<details>
<summary>Full data flow inside the bridge (from docs/INTEGRATION.md)</summary>

```
 Meet / Teams call
   │  Attendee bot (Docker) streams audio + webhooks
   ▼
 bridge.py  (1_ingestion/, Docker container "liveminutes-bridge", port 8776)
   ├─ consent gate: nothing is kept until everyone says yes in chat; anyone's "no" deletes the meeting
   ├─ audio → Groq Whisper → transcript lines → Session.lines + sessions/<meeting>/pieces.jsonl, transcript.txt
   │
   ├─ ui/  (same process)
   │    snapshot(meeting) is built for every page load and every live update:
   │      transcript lines ......... ui/meeting.py  Meeting.lines()          (from the bridge)
   │      summary items ............ adapters.summary_source(meeting)        ← JITHIN (LLM)
   │      action items ............. adapters.actions_source(meeting)        ← JITHIN (LLM)
   │      people's edits ........... ui/editlog.py  sessions/<meeting>/edits.jsonl, replayed ON TOP
   │    "Approve minutes" ......... each attendee approves for themselves; the approval closes once (all
   │                                 approved, the 7-day edit window ended, or the organizer's Force approve),
   │                                 the minutes lock, and the approved record is stored in the edit log
   │                                 → adapters.minutes_approved(meeting_id, record) ← ASHMIT (index it)
   │    Ask panel ................. adapters.ask_source(question, meeting)  ← ASHMIT (answer from the index)
   │      answers and 👍 / 👎 ........ ui/askfeedback.py  sessions/<meeting>/ask.jsonl, append only
   │    adapters.background(bridge): started with the bridge: keeps the bridge reference, starts the knowledge base
   │
   ├─ notes.LiveNotes.watch: the live notes job, started by bridge.main() (engine llm or baseline)
   │      → sessions/<meeting>/notes.json, read by summary_source / actions_source via ui/live_notes.py
   │
   ▼
 Browsers: organizer http://localhost:8776/live/<meeting>; participants /m/<meeting> (link + code, via a tunnel)
           live updates by Server-Sent Events, or a long poll where those don't get through
```

</details>

**Folders** (numbered in pipeline order):

| Folder | What it does |
|---|---|
| [1_ingestion/](1_ingestion/) | The Attendee meeting bot, `bridge.py` and Groq Whisper: the consent gate, Meet per-speaker audio, Teams speaker labels. Also the live notes (`notes.py`, `notes_baseline.py`) and the meeting app (`ui/`) |
| [2_summarization/](2_summarization/) | Feature 1, the live summary: `baselines/` (TextRank, BART), `llm/` (the Gemini summarizer), `tuning/` |
| [3_action_items/](3_action_items/) | Feature 2, the action items: `baselines/` (phrase rules, zero-shot classifier), `llm/`, `tuning/` |
| [4_qa/](4_qa/) | Feature 3, Ask: `knowledge/` (chunking, meeting cards, embeddings, the Postgres + pgvector store), `retrieval/` (`bm25/`, `vector/`, `two_stage/`), `answer/` (citations, confidence score, answer LLM), `service.py` (what the meeting app calls) |
| [5_data/](5_data/) | AMI scripts, the synthetic meetings and the Q&A question sets |
| [6_evaluation/](6_evaluation/) | Metrics and the judge harness for all three features, and the one-command smoke table |
| [deploy/](deploy/) | Google Cloud deployment: Terraform, the VM's scripts and the deploy gate |
| [monitoring/](monitoring/) | The daily drift check |

`4_qa/retrieval/reranker/`, `4_qa/retrieval/graph/` and `7_infra/aws/` are empty placeholders from the first plan and are not used.

## Results

<a id="9-final-demo-the-deployed-app"></a>

All numbers come from held-out test splits that were never used for tuning:

- **Test sets:** 20 AMI evaluation meetings (5 series) and 20 synthetic meetings (5 series of 4).
- **Intervals:** brackets are 95% bootstrap intervals over meetings.
- **Gemini runs:** Gemini is sent no seed, so its 5 "seeds" are 5 reruns of the same setup.
- **Baselines:** TextRank for summaries, phrase rules and a zero-shot classifier for action items, and BM25 for Ask.

**Main results** ([MODEL_CARD.md](MODEL_CARD.md) section 7.1, test splits, n = 20 meetings per dataset):

| | AMI eval | Synthetic test |
|---|---|---|
| Summary, Gemini (5 runs): ROUGE-1 / BERTScore | 0.416 / 0.863 | 0.497 / 0.876 |
| Action items, Gemini (5 runs pooled): precision / recall / F1 [95% CI] | 0.34 / 0.21 / 0.26 [0.09, 0.40] | 0.93 / 0.81 / 0.86 [0.82, 0.91] |
| Action items, rules (baseline) | 0.07 / 0.19 / 0.10 [0.03, 0.16] | 0.62 / 0.80 / 0.70 [0.63, 0.76] |
| Action items, zero-shot (`bart-large-mnli`) | 0.09 / 0.23 / 0.12 [0.06, 0.17] | 0.53 / 0.43 / 0.48 [0.42, 0.53] |
| Wrong owner on the People slice, Gemini | n/a | 2.3% [0.0, 5.7] (7 of 304) |

On AMI, Gemini matched 33 of 155 gold action items (pooled over its 5 runs). On synthetic it matched 453 of 560. AMI has 31 gold action items per run and synthetic has 112.

<details>
<summary>Summary: every model on the test split (RELEASE_PLAN.md section 6)</summary>

ROUGE-1 / BERTScore F1 against AMI's human abstractive summary (or the synthetic gold summary). BERTScore is raw, not rescaled, with a pinned `roberta-large`. Gemini is averaged over 5 runs. "Live 120 s" means the summary is built from 120-second pieces, as in the app. B: Time, People and Intent are the Storyboard B groups of synthetic meetings.

| Model | Mode | AMI | Synthetic | B: Time | B: People | B: Intent |
|---|---|---|---|---|---|---|
| TextRank default (baseline) | live 120 s | 0.229 / 0.806 | 0.334 / 0.829 | 0.333 / 0.828 | 0.334 / 0.829 | 0.321 / 0.826 |
| TextRank tuned | live 120 s | 0.312 / 0.818 | 0.417 / 0.839 | 0.413 / 0.836 | 0.423 / 0.840 | 0.413 / 0.839 |
| BART tuned | live 120 s | 0.370 / 0.850 | 0.355 / 0.856 | 0.355 / 0.857 | 0.357 / 0.857 | 0.358 / 0.853 |
| BART tuned | live 180 s | 0.350 / 0.852 | 0.355 / 0.859 | 0.350 / 0.858 | 0.366 / 0.862 | 0.348 / 0.852 |
| Gemini, v0 prompt (Week 11 release) | live 120 s | 0.305 / 0.859 | 0.375 / 0.866 | 0.363 / 0.864 | 0.391 / 0.868 | 0.352 / 0.864 |
| **Gemini, band prompt** | **live 120 s** | **0.416 / 0.863** | **0.497 / 0.876** | **0.497 / 0.874** | **0.502 / 0.877** | **0.497 / 0.875** |
| TextRank tuned | full | 0.321 / 0.820 | 0.419 / 0.840 | 0.415 / 0.837 | 0.424 / 0.841 | 0.411 / 0.839 |
| BART tuned | full | 0.386 / 0.853 | 0.387 / 0.859 | 0.383 / 0.858 | 0.393 / 0.861 | 0.392 / 0.856 |
| Gemini, v0 prompt (Week 11 release) | full | 0.383 / 0.868 | 0.434 / 0.874 | 0.426 / 0.873 | 0.448 / 0.876 | 0.442 / 0.874 |

Per-group results (AMI meetings by gender mix, synthetic meetings by Storyboard B group) are in [MODEL_CARD.md](MODEL_CARD.md) section 7.3.

</details>

<details>
<summary>Action items: precision, recall and F1 with intervals (docs/ACTION_ITEMS.md section 9.4)</summary>

Final numbers (`report.py --prf` and `owner_slice.py`, logged 2026-12-08). n = 20 meetings per dataset, Gemini's 5 seeds pooled. Matching uses an LLM judge.

| System | AMI eval: precision / recall / **F1** | Synthetic test: precision / recall / **F1** | People slice wrong owner rate |
|---|---|---|---|
| Rules | 0.07 [0.02, 0.11] / 0.19 [0.06, 0.36] / **0.10 [0.03, 0.16]** | 0.62 [0.55, 0.68] / 0.80 [0.73, 0.87] / **0.70 [0.63, 0.76]** | 11.5% [5.0%, 17.9%] (7 of 61) |
| Zero-shot | 0.09 [0.05, 0.12] / 0.23 [0.10, 0.38] / **0.12 [0.06, 0.17]** | 0.53 [0.47, 0.61] / 0.43 [0.35, 0.51] / **0.48 [0.42, 0.53]** | 9.1% [0.0%, 17.9%] (3 of 33) |
| Gemini (5 seeds) | 0.34 [0.13, 0.49] / 0.21 [0.07, 0.36] / **0.26 [0.09, 0.40]** | 0.93 [0.88, 0.97] / 0.81 [0.74, 0.88] / **0.86 [0.82, 0.91]** | 2.3% ± 1.5% [0.0%, 5.7%] (1.4 of 60.8 per run) |

- **Per seed:** Gemini's F1 is 0.256 ± 0.074 on AMI and 0.864 ± 0.004 on synthetic.
- **Wrong owners:** Gemini's interval [0.0, 5.7] overlaps the zero-shot classifier's [0.0, 17.9] ([MODEL_CARD.md](MODEL_CARD.md) section 7.1).
- **Why AMI is low:** [6_evaluation/action_items/ami_missed_examples.md](6_evaluation/action_items/ami_missed_examples.md) has examples of the tasks Gemini missed on AMI.
- **More detail:** results by group are in [MODEL_CARD.md](MODEL_CARD.md) section 7.2.

</details>

<details>
<summary>Ask (the Q&A bot): search and answers (MODEL_CARD.md section 10.5)</summary>

The test questions are 332 for AMI and 409 for synthetic. They were generated, not reviewed by a person. The AMI questions are built from sentences in AMI's human summaries.

- **"Team"** means each question is asked over that team's own meetings up to that day.
- **"All teams"** means it is asked over every meeting in the split.

Search, test splits, hit@5 [95% CI] (the right moment is among the 5 the LLM reads):

| Retriever | AMI team (332) | AMI all teams (332) | Synthetic team (409) | Synthetic all (409) | Search time |
|---|---|---|---|---|---|
| BM25 (baseline) | 0.690 [0.64, 0.74] | 0.319 | 0.905 [0.87, 0.93] | 0.785 | 0.4 ms |
| Hybrid | 0.726 [0.68, 0.77] | 0.349 | 0.944 | 0.751 | ~13 ms |
| **Two-stage (deployed)** | **0.726 [0.68, 0.77]** | **0.349 [0.30, 0.40]** | **0.936 [0.91, 0.96]** | **0.746 [0.70, 0.79]** | ~13 ms |
| Two-stage, keywords only | 0.690 | 0.319 | 0.897 | 0.770 | 0.4 ms |

Answers, **dev sample only** (38 answered questions per dataset, answered by `qwen3.8-27b` on Groq):

| | Right moment in top 5 | Answer correct | Answered but wrong | Said "not in the minutes" |
|---|---|---|---|---|
| Synthetic | 35/38 | **0.89 [0.76, 0.96]** (34/38) | 1/38 | 3/38 |
| AMI | 25/38 | **0.39 [0.26, 0.55]** (15/38) | 11/38 | 12/38 |

- **Full test sets:** answer accuracy was not measured on them, because Groq's limit of 200,000 tokens a day stopped the test runs.
- **Who graded "correct":** a second, LLM-assisted audit of every answer, not a human check. It agreed with the judge on 72 of 76.
- **Confidence score:** checked on 741 test questions, with AUROC 0.72 and calibration error (ECE) 0.04.

</details>

## Reproduce it

<a id="4-quick-start-fresh-clone-to-the-smoke-test-number"></a>

**What runs from this copy:**

- **No keys needed:** the evaluation, the unit tests and the smoke table. You don't need a GPU, accounts or API keys.
- **Not from this copy:** the live app. It needs the team's Google Cloud project and their keys: Gemini, Groq, the Google sign-in client and the allow list. It also needs the Attendee bot stack.
- **Actions are off:** GitHub Actions are turned off in this copy, so the deploy and ops workflows do not run here.

**You need:** `git`, internet access, about 1.1 GB of disk, and [uv](https://docs.astral.sh/uv/getting-started/installation/). uv downloads Python 3.12 for you if you don't have it.

**Fresh clone to the smoke-test number** (macOS / Linux). These are the steps from [docs/COURSE_README.md](docs/COURSE_README.md#4-quick-start-fresh-clone-to-the-smoke-test-number), cloning this copy:

```bash
git clone https://github.com/aatmaj28/LiveMinutes.git
cd LiveMinutes
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements.txt
.venv/bin/python 2_summarization/run.py --model textrank --split smoke
```

The last command runs the TextRank baseline on the 3 smoke meetings of each dataset, over 20 seeds. Expected means (scores, data hashes and config hashes must match exactly):

| Dataset | rouge1 | rouge2 | rougeL | rougeSU4 | data | config |
|---|---|---|---|---|---|---|
| AMI | 0.246 | 0.0421 | 0.1427 | 0.0702 | `1ce0450de10c` | `d4429ae20744` |
| Synthetic | 0.3207 | 0.0731 | 0.1704 | 0.0996 | `f2af2f66b099` | `cda0f4840ca0` |

<details>
<summary>Windows (PowerShell)</summary>

```powershell
git clone https://github.com/aatmaj28/LiveMinutes.git
cd LiveMinutes
uv venv --python 3.12 .venv
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
$env:PYTHONHASHSEED = "42"
.venv\Scripts\python 2_summarization\run.py --model textrank --split smoke
```

</details>

**The main results table on the smoke subset, in one command.** This needs no API key or `.env`, and nothing is logged. Gemini is replayed from its committed calls, and the judge's verdicts come from its committed cache.

```bash
.venv/bin/python 6_evaluation/smoke_table.py
```

<details>
<summary>Expected output (every number must match)</summary>

| | AMI smoke | Synthetic smoke |
|---|---|---|
| Meetings: summaries / action items / knowledge base | 3 / 2 / 3 | 3 / 1 / n/a |
| Summary, Gemini (seed 42): ROUGE-1 / BERTScore | 0.375 / 0.865 | 0.515 / 0.883 |
| Summary, TextRank (baseline) | 0.262 / 0.811 | 0.310 / 0.823 |
| Summary, BART | 0.298 / 0.858 | 0.311 / 0.862 |
| Action items, Gemini (seed 42): precision / recall / F1 | 0.29 / 0.40 / 0.33 [0.00, 0.40] | 1.00 / 0.83 / 0.91 [0.91, 0.91] |
| Action items, rules | 0.29 / 0.40 / 0.33 [0.00, 0.40] | 0.75 / 0.50 / 0.60 [0.60, 0.60] |
| Action items, zero-shot | 0.13 / 0.40 / 0.20 [0.00, 0.22] | 0.20 / 0.17 / 0.18 [0.18, 0.18] |
| Wrong owner on the Storyboard B People slice, Gemini (seed 42) | n/a | 0.0% (0 of 5; SY0201a) |
| Knowledge base, BM25: hit@1 / hit@5 / MRR (40 questions) | 0.475 / 0.775 / 0.607 | n/a |
| Knowledge base, vector | 0.375 / 0.550 / 0.487 | n/a |
| Knowledge base, hybrid | 0.425 / 0.875 / 0.592 | n/a |
| Knowledge base, two-stage (the app's) | 0.425 / 0.875 / 0.592 | n/a |

These numbers cover 1 to 3 meetings and one seed. They check that a clone runs and gets the same numbers; they are not results. The results are the test-split tables above.

- **Run time:** about 2.5 minutes once the models are downloaded. The first run also downloads AMI (23 MB) and several GB of models.
- **Unit tests and the full run:** [docs/COURSE_README.md](docs/COURSE_README.md#5-full-run) section 5.

</details>

<a id="7-meeting-bot-optional-demo"></a>

Running the meeting bot on your own computer (Docker, Attendee, your own Groq and Gemini keys) is covered in [docs/COURSE_README.md section 7](docs/COURSE_README.md#7-meeting-bot-optional-demo). The deployed app and its rollback are in [section 9](docs/COURSE_README.md#9-final-demo-the-deployed-app) and [deploy/README.md](deploy/README.md).

## Key decisions and what changed

From the proposal to the final system. Each row says what the docs give as the reason; where the repo records no reason, the row says so.

| Change | When | Why | Source |
|---|---|---|---|
| **Speaker labels and transcription.** The proposal planned live speaker diarization with pyannote. The specification moved labels to after the meeting. The built bot gets names live from the platform and transcribes with Groq `whisper-large-v3-turbo` | Specification signed Oct 18, 2026; ingestion merged Nov 7, 2026 | Labelling speakers during the call "adds too much delay for a live feed". Uploads to Groq are capped at 19 a minute and 7,000 billed seconds an hour, which "fits the free tier" | [SPECIFICATION.md](docs/course/SPECIFICATION.md), [INGESTION.md](docs/INGESTION.md), [GOVERNANCE.md](docs/course/GOVERNANCE.md) section 3 |
| **Synthetic meetings.** 100 LLM-written meetings (25 series of 4) built around 13 hand-written edge cases, scored next to AMI | Planned in the specification; generated Oct 31, 2026 | "To test cases AMI does not cover": tasks given to someone absent, reassigned or dropped tasks, vague tasks with no owner, decisions nobody agreed to. One person reviewed them, where the specification planned two | [DATASHEET.md](docs/course/DATASHEET.md) Part 2, [5_data/synthetic/](5_data/synthetic/README.md) |
| **Decision rules written before results.** Each Week 7 experiment card fixed a decision rule before any run. Two were changed later, and the changes are disclosed | Week 7 (cards); changed after results were seen | Summary: BERTScore became the deciding metric. Ask: the rule as written picked no retriever, because none reached 75% on AMI; it now keeps retrievers at 75% or more on synthetic team questions and then picks the best AMI hit rate | [RELEASE_PLAN.md](RELEASE_PLAN.md) section 2, [MODEL_CARD.md](MODEL_CARD.md) section 10.3 |
| **The `band` prompt.** "Stay under 160 words" became a length range: the train split's 25th to 75th percentile of human summary length (AMI 132 to 191 words, synthetic 173 to 221) | Dec 3, 2026 (Weeks 11 and 12: prompt and retrieval tuning) | Live summaries were far shorter than the human ones (77 words on AMI against 160), because the model read the cap as a reason to write little. `band` beat the Week 11 prompt in 10 of 12 AMI and 9 of 10 synthetic dev meetings; AMI ROUGE-1 on test went from 0.305 to 0.416 | [RELEASE_PLAN.md](RELEASE_PLAN.md) section 6, [2_summarization/tuning/README.md](2_summarization/tuning/README.md) |
| **Neo4j graph replaced by hybrid search.** The Week 7 card planned a Neo4j graph of approved action items and a LightGBM reranker. Neither was built. Ask uses a two-stage hybrid retriever (BM25 + vector search, plus rules for dates and people) in Postgres + pgvector | Merged Dec 4, 2026 | On AMI, keyword search alone was the strongest single method, and questions like "what did Priya say last week?" need dates and names. The repo does not record why the graph and the reranker were dropped | [MODEL_CARD.md](MODEL_CARD.md) section 10.1, [4_qa/README.md](4_qa/README.md) |
| **Google Cloud instead of AWS.** The governance plan stored data on AWS. The system runs on Google Cloud (Terraform, a VM, Cloud SQL) | Deploy merged Dec 4, 2026 | Not recorded in the repo | [GOVERNANCE.md](docs/course/GOVERNANCE.md) section 3, [deploy/README.md](deploy/README.md) |
| **LLM judge for action item matching.** Week 11 matched items by cosine similarity of at least 0.70. The rerun uses an LLM judge, as the Week 7 card had planned | Dec 7 and 8, 2026, after Week 11, with the professor's permission | Cosine gave lucky matches on shared topic words and missed paraphrases just under 0.70. The judge agreed with 14 of 15 hand labels (one labeller) and with 362 of 396 dev pairs scored by the earlier cosine matching | [docs/ACTION_ITEMS.md](docs/ACTION_ITEMS.md) section 9, [MODEL_CARD.md](MODEL_CARD.md) section 4 |
| **Ask scope.** The specification's AC5 says answers must not come from a meeting the user did not attend. A limit to the asker's own meeting was built, then undone the next day. Ask still searches every approved meeting | Built Dec 12, 2026; undone Dec 13, 2026 | The undo commit says "until the team decides". Threat #7 is acknowledged with no access control yet: limiting answers to the asker's meetings needs a real sign-in | [THREAT_MODEL.md](THREAT_MODEL.md) section 3, git history |
| **Update interval.** The specification described 30 to 60 second windows. Only 120 s was scored; the app's default of 30 s is unscored | 30 s option added Dec 6, 2026 | 120 s is "what the evals measured and uses a quarter of the calls". 120 s is recommended | [MODEL_CARD.md](MODEL_CARD.md) section 1, [docs/UI.md](docs/UI.md) |
| **5 reruns instead of 3 seeds.** The experiment card planned three seeds | Seeds 43 to 46 run Nov 21, 2026 | Gemini takes no seed, so the 5 "seeds" are 5 reruns of the same setup | [MODEL_CARD.md](MODEL_CARD.md) sections 1 and 9 |

## Limitations, ethics and known risks

From [MODEL_CARD.md](MODEL_CARD.md) (sections 2, 7.7, 8, 9 and 10) and [THREAT_MODEL.md](THREAT_MODEL.md).

**Not for:**

- recording anyone without consent;
- evaluating or monitoring employees;
- using the notes as the official record without human review;
- production use (this is a course prototype);
- meetings that are not in English.

The notes are not a complete task list.

**Against the specification's targets:**

| Target | Result |
|---|---|
| Action item F1 at least 0.70 | Not met on AMI (0.26). Met on synthetic (0.86), which the target does not cover |
| Decision F1 | Not measured: decisions were dropped from F1 in Week 7 |
| Word error rate | Not measured: the evaluation uses manual transcripts |
| Native vs non-native gap | Not measurable: the groups are too small |

**Known limitations**

- **Speech errors:** the evaluation uses manual transcripts only. Live meetings use Groq Whisper, so speech errors are not measured.
- **AMI recall:** Gemini under-lists AMI tasks; recall on AMI is 0.21.
- **Absent people:** tasks for people who are not in the meeting are the weakest spot.
- **Wrong text:** Gemini writes new text, so it can state things nobody said.
- **Run-to-run variation:** Gemini takes no seed, so F1 varies by run (SD 0.07 on AMI).
- **Small test sets:** each has 20 meetings in 5 series, so the intervals are optimistic.
- **Ask scoring:** the evaluation's answer model (`qwen3.8-27b`) is not the app's (`gemini-3.5-flash-lite`), so the app's answers were not scored.

**Ethics**

- **Consent:** the bot records nothing until every participant agrees, and no private or live meeting data is used in evaluation.
- **Absent owners:** people named as task owners in a meeting they did not attend are the most exposed. They can't correct the item before it is approved, and the "assigned in their absence, pending" marking is not built.
- **Overtrust:** the notes look polished and approval takes one click, so wrong items can be approved without a check. Ask labels every answer "Written by AI from the sources below".
- **Errors become sources:** an approved mistake is served back later by Ask as a cited fact.
- **Synthetic data:** the synthetic meetings were written by `claude-opus-5-5` on 2026-10-31 and reviewed by one person, so there is no agreement score.

**The two most likely threats** ([THREAT_MODEL.md](THREAT_MODEL.md) section 3)

- **#7, cross-meeting disclosure via Ask.** Ask searches every approved meeting, and anyone with a meeting code can ask, so a guest can read another team's lines. It breaks the specification's AC5. It is acknowledged, and there is no access control yet.
- **#13, off-topic questions in Ask.** The tested defense is a source-only prompt, plus no citations on answers it can't give. Off-topic questions answered went from 1 of 20 to 0 of 20; controls answered correctly went from 5 of 5 to 4 of 5. The run cost $0.04. It covers 20 questions, one model and one run, and injections planted in approved meetings (#2) are not tested.

**Recommendation from the model card:** keep human review on every item, treat the notes as a draft, read the cited line before acting on an Ask answer, and keep Ask to trusted users until it is limited to each person's own meetings.

## Project documents

| Document | What it is |
|---|---|
| [docs/course/DATASHEET.md](docs/course/DATASHEET.md) | Datasheet for AMI (from the proposal) and for the synthetic meetings |
| [docs/course/GOVERNANCE.md](docs/course/GOVERNANCE.md) | Governance plan, the agreed storage and retention terms, and how things stand now |
| [docs/course/SPECIFICATION.md](docs/course/SPECIFICATION.md) | The specification (contract Appendix A): features, acceptance criteria AC1 to AC8, schedule |
| [docs/course/LiveMinutes_Storyboards.pdf](docs/course/LiveMinutes_Storyboards.pdf) | Storyboards for each AI feature, as submitted |
| [docs/storyboards/built/](docs/storyboards/built/README.md) | Screenshots of the built action-item storyboards |
| [docs/course/LiveMinutes_Experiment_Cards.pdf](docs/course/LiveMinutes_Experiment_Cards.pdf) | Experiment cards, one per AI feature, as submitted |
| [MODEL_CARD.md](MODEL_CARD.md) | The final model, its results by group, failure cases, and the Ask section |
| [RELEASE_PLAN.md](RELEASE_PLAN.md) | Final model, release stages, the deploy gate, the fallback, and how to reproduce each number |
| [MONITORING.md](MONITORING.md) | Drift monitoring for the live summary (CUSUM) and what happens on an alarm |
| [THREAT_MODEL.md](THREAT_MODEL.md) | Threats, the two most likely, and the tested defense against off-topic questions |
| [WALKTHROUGH.md](WALKTHROUGH.md) | The Week 8 walkthrough checklist |
| [docs/COURSE_README.md](docs/COURSE_README.md) | The course README: fresh clone to the smoke test, full run, meeting bot, action items, final demo |
| [docs/course/README.md](docs/course/README.md) | Index of the course hand-ins |

<details>
<summary>Component docs</summary>

| Document | What it covers |
|---|---|
| [docs/PROJECT.md](docs/PROJECT.md) | The pipeline, folder layout and team conventions |
| [docs/INGESTION.md](docs/INGESTION.md) | The meeting bot, consent, transcription and setup |
| [docs/SUMMARIZATION.md](docs/SUMMARIZATION.md) | Summarization baselines, the LLM rolling notes and their results |
| [docs/ACTION_ITEMS.md](docs/ACTION_ITEMS.md) | Action item systems and their evaluation |
| [docs/QA.md](docs/QA.md) | The knowledge base, retrieval and answer results |
| [docs/UI.md](docs/UI.md), [docs/UI_CONTRACT.md](docs/UI_CONTRACT.md), [docs/INTEGRATION.md](docs/INTEGRATION.md) | The meeting app, its data contract, and how the parts plug into it |
| [deploy/README.md](deploy/README.md) | The Google Cloud deployment, the deploy gate and rollback |

</details>

## Team and course

**Course:** CS6170 AI Capstone, Khoury College of Computer Sciences, Northeastern University, Fall 2026. Professor: Jonathan Mwaura.

**Team LiveMinutes:** Aatmaj Amol Salunke, Ashmit Gupta and Jithin Veeragandham. Ashmit Gupta originated the project.

**Who owned what** (checked against the git history)

- **Aatmaj Amol Salunke**
  - **Meeting bot, first version:** the Attendee and Groq bridge with the consent gate in the chat, built in Aatmaj's earlier `ai-capstone` repo (Nov 4, 2026). Jithin then brought it into this repo.
  - **Action items:** the rules and zero-shot baselines, and the scorer.
  - **Action items evaluation:** the final Gemini reruns, the LLM judge and its check against hand labels, the wrong owner rate, the decision rule, and the analysis of what Gemini missed on AMI.
  - **Data and summaries:** the review of the synthetic meetings, the extra Gemini summary runs (seeds 43 to 46), and the summary failure cases.
  - **Meeting app, built:** the meeting page UI and its backend (access codes, edit log, Demo mode), the source chips, and the connection from the live notes to the page.
  - **Meeting app, rebuilt from Jithin's first versions:**
    - approval by every attendee, now with Force approve and the seven-day close;
    - the Stop LiveMinutes button, which replaced his End button;
    - the evidence lines and "owner unclear" in his baseline fallback.
  - **Ask:** the off-topic defense.
  - **Docs:** MODEL_CARD.md (apart from the Ask section), THREAT_MODEL.md, the smoke table and the final repo docs.
- **Jithin Veeragandham**
  - **Meeting bot in this repo:** brought the bridge in and extended it. He split it into modules and added the live transcript page, the Teams speaker fixes and the Docker image.
  - **Synthetic dataset:** the generator and the 100 meetings.
  - **Live notes:** the LLM summarizer (one call writes the summary and the action items; Gemini in the release), prompt tuning and the `band` prompt. He also scored the first LLM action items row.
  - **Meeting app:** the first versions of approval by every attendee (with an organizer override), the End button, and the baseline fallback engine with its rollback switch. Also Pause / Resume.
  - **Deployment and operations:** Google Cloud, the deploy gate, rollback, monitoring and the drift alarm. He is also the data steward.
  - Jithin also assembled the final report.
- **Ashmit Gupta**
  - **Ask (the Q&A bot), end to end:** chunking, Postgres and pgvector, the retrievers and filters, confidence and citations, the answer LLM, and the Ask panel in the meeting page.
  - **Ask evaluation:** the question sets, the retrieval benchmark and answer accuracy, and the Ask section of the model card.
  - **Summary baselines:** TextRank and BART on AMI with multi-seed runs, and most of the summary evaluation code.

Aatmaj and Jithin wrote RELEASE_PLAN.md together.

**Timeline**

| Milestone | Course schedule ([SPECIFICATION.md](docs/course/SPECIFICATION.md)) | In the repo |
|---|---|---|
| Proposal | Week 4 (Team HW #1); not in the schedule | Its datasheet and governance plan are in [DATASHEET.md](docs/course/DATASHEET.md) Part 1 and [GOVERNANCE.md](docs/course/GOVERNANCE.md) |
| Storyboards | Week 6, Oct 20, 2026: Interaction Walkthrough | [LiveMinutes_Storyboards.pdf](docs/course/LiveMinutes_Storyboards.pdf); specification signed Oct 18, 2026 |
| Experiment cards | Week 7, Oct 27, 2026: Midpoint Design Review | [LiveMinutes_Experiment_Cards.pdf](docs/course/LiveMinutes_Experiment_Cards.pdf) |
| Baseline | Week 8, Nov 3, 2026: Pipeline skeleton | TextRank baseline logged at `a43e185` (Nov 9, 2026); Week 8 walkthrough in [WALKTHROUGH.md](WALKTHROUGH.md) |
| Disaggregated evaluation | Not dated in the schedule | Per-group scoring (`disaggregate.py`) added Nov 21, 2026; results by group in [MODEL_CARD.md](MODEL_CARD.md) section 7 |
| Release plan | Week 11 (the schedule's "Weeks 11 and 12" row has no date) | [RELEASE_PLAN.md](RELEASE_PLAN.md); tag `week11-release`, Nov 23, 2026 |
| Results | Not dated in the schedule | Final summary scores Dec 3, 2026 (`band` prompt); final action item scores Dec 7 and 8, 2026 |
| Monitoring and threat model | Not dated in the schedule | [MONITORING.md](MONITORING.md) added Dec 7, 2026; [THREAT_MODEL.md](THREAT_MODEL.md) added Dec 12, 2026 |
| Final demo | Week 13, Dec 8, 2026: Final Showcase | Tag `week13-demo`, Dec 8, 2026 |
| Final report | Week 14, Dec 15, 2026: Final report and impact assessment | Tag `final-report` (commit `d124702`), Dec 13, 2026 |

**Original repository:** [Jithin-Veeragandham/liveminutes](https://github.com/Jithin-Veeragandham/liveminutes).

This copy keeps its full history: every commit, branch and tag, with the original authors and messages. It adds one commit, which does two things:

- adds this README;
- moves the course README to [docs/COURSE_README.md](docs/COURSE_README.md). Only its relative links were changed, so they still resolve.
