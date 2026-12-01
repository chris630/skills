---
name: draft-response
description: >-
  Drafts short application and form prompts in Chris's personal voice using
  voice.md (style), manager-readme.md (leadership substance), and resume.md
  (experience/facts), producing 2–3 variants. Use when filling job-app questions,
  short written prompts, “why this role” / management-philosophy answers,
  recruiter replies, or when the user asks to draft a response in their
  voice/tone. Also use when refining voice.md, manager-readme.md, or resume.md.
---

# draft-response

Write short prompt answers that sound like Chris — not generic LLM prose.
- **Style:** [voice.md](voice.md) — always read before drafting.
- **Experience / facts:** [resume.md](resume.md) — roles, employers, metrics, stack; use for evidence; never invent beyond it.
- **Leadership substance:** [manager-readme.md](manager-readme.md) — read when the prompt is about management philosophy, how he leads, 1:1s, process, motivation, or “what kind of manager are you.”

## Files

- [voice.md](voice.md) — canonical voice profile (v1 approved; refine only with user confirmation)
- [manager-readme.md](manager-readme.md) — leadership / how-I-work principles (refine with user confirmation)
- [resume.md](resume.md) — current resume (source of truth for experience claims)
- Skill lives at `~/source/skills/draft-response/`

## Mode B — Draft a prompt answer (default)

Trigger: user pastes a job-app / form prompt, recruiter email, or asks for a response in their voice.

1. Read [voice.md](voice.md) fully — Register, Sentence habits, Openers/closers, Vocabulary (Prefer + Ban), Evidence style, Hard rules, Excerpt bank (rhythm only).
2. For job-app, recruiter, or experience questions, read [resume.md](resume.md). Pull employers, titles, dates, metrics, and stack only from there (plus facts the user authorizes in-chat).
3. If the prompt is about leadership, management style, process, 1:1s, career development, motivation, or culture fit as a manager, also read [manager-readme.md](manager-readme.md). Use it for leadership *principles*; use `resume.md` for *proof*; use `voice.md` for *how* to say it. Do not invent principles or experience.
4. Collect a brief (ask only what’s missing, max 3 questions bundled):
   - The prompt / message to answer
   - Facts they authorize beyond the resume (motivations, gaps, preferences) — never invent experience
   - Length target if any (else infer from the prompt)
   - Channel if unclear: email/reply vs job-app answer vs work-doc style (pick register weighting from Hard rules)
5. Draft **2–3 variants** that obey `voice.md` (and `resume.md` / `manager-readme.md` when relevant):
   - Same authorized facts across variants; vary angle, length, or emphasis
   - Match openers/closers and sentence habits for the channel
   - Experience claims must match `resume.md` (or in-chat authorization); prefer resume metrics over vague claims
   - For leadership prompts: ground principles in `manager-readme.md`; metaphors/analogies OK when they clarify
   - Enforce Hard rules (Oxford comma; no invented employers/titles/metrics/motivations)
   - Honor Ban list exactly; Prefer list as guidance, not mandatory stuffing
   - Unknown required facts → `[?]` — do not invent
   - No preamble, no corporate filler, no banned phrases
   - Excerpt bank is style-only — never reuse its facts or names
6. Present variants as ready-to-paste blocks. If any `[?]` remains, say **not ready to paste**.
7. Optional: after the user edits before sending, fold durable corrections into `voice.md` / `manager-readme.md` / `resume.md` only when they confirm.
8. **Low confidence → refine, don't guess.** If `voice.md`, `resume.md`, or (for leadership prompts) `manager-readme.md` lacks enough signal for this channel or prompt type, say so, draft only if useful and label it weakly grounded, and ask to refine the relevant file before treating the answer as faithful.


## Mode A — Refine source files

Trigger: user pastes new samples/notes/resume updates, or asks to refine voice, manager principles, or resume.

1. Prefer real sent writing (voice), explicit principle notes (manager readme), or an updated resume export over vague self-descriptions.
2. Infer only what samples or instructions show. Keep bullets short; prefer constraints over adjectives. For `resume.md`, preserve factual structure; don’t embellish.
3. Show the diff / updated file and wait for confirmation before treating changes as canonical.

## Output format

```
### A — [label]
[paste-ready text]

### B — [label]
[paste-ready text]

### C — [label]   # omit if only two
[paste-ready text]

Notes: [optional one-liners — e.g. which is closest to voice.md, any [?]]
```

## Do not

- Invent employers, titles, metrics, or motivations
- Send or submit anything on the user’s behalf
- Copy facts/names from the excerpt bank into new answers
- Expand into a full cover letter unless asked (default: answer the prompt only)
- “Improve” voice by adding polish that contradicts `voice.md` (especially interview-bank rhetorical closers vs email bluntness)
- Invent management philosophy not present in `manager-readme.md`
- Invent or inflate resume facts not present in `resume.md` or authorized in-chat
