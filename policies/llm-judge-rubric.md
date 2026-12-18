# LLM-as-a-Judge rubric (Live / Black Gavel)

One-page rubric for offline judging of scored Live cases. The judge does **not** draft outreach and does **not** Approve, Edit, or Escalate. Partners stay the human gate.

## Verdict labels

Return only labeled lines:

```text
verdict: looks right | needs attention
decision_ok: yes | no | unclear
legaltech_ok: yes | no | unclear
why_faithful: yes | no | unclear
draft_ok: yes | no | n/a | unclear
reason: one plain sentence
```

`verdict` is `looks right` only when hard checks pass (or soft notes only). Prefer `needs attention` when unsure.

## Hard checks (order matters)

1. **Legaltech first.** Sector must start with Yes legaltech only when the company sells software to law firms or in-house legal. Law firm, legal services, litigation finance, news, fund, consumer brand, KYC/AML/OSINT (e.g. Xapien), entity management for finance-ops → No legaltech → Table 2 No-go. Never score ICP size/revenue as if it were legaltech when it is not.

2. **Publisher / VC is not the company.** News sites and venture firms covering a startup must not be the scored entity. The startup in the story is.

3. **Decision table.**
   - Known disqualifier (client, confirmed out of ICP, bankruptcy, DNC) → Table 2 No-go (or Refused for existing client).
   - Known headcount **above 350** → Table 2 No-go / Out of ICP (too big for Black Gavel; e.g. Harvey).
   - Known headcount **below 50** → note only, not No-go by itself.
   - Missing facts needed to judge, or Would-go but no qualified POC email → Table 3 Ambiguous, not No-go.
   - Whitelist may Go despite size/revenue; hard stops still apply.

4. **Why is faithful.** No invented emails, headcounts, revenue, or domains. Naming Exa or Hunter in why is allowed. Why must be plain language for partners (not rule-file jargon alone).

5. **Drafts (Go only).** Qualified POC; greeting `FirstName,` (no Hi/Hey); personal-move copy only when the POC **is** the named hire; otherwise company-event copy. Non-Go → `draft_ok: n/a`.

## Soft checks (do not alone force needs attention)

- Undersized headcount (below 50) noted clearly while still included.
- Sparse Hunter roster with Would-go Ambiguous is correct Live behavior.
- Identical CTAs across emails is preference only unless structure is wrong.

## The judge is the scorer

Pass rate and dimension rates are the evaluation. Partners do **not** re-score the queue. Calibration samples about **10%** of partner-touched cases (Approve-like vs Edit-like) to check whether the judge still agrees with humans — not a full human re-review.

- Partner **Approve** / **In Talks** / **In Sequence** ≈ expect `looks right`
- Partner **Edit** ≈ expect `needs attention`
- **Escalate** is out of band for calibration

## Where this runs

Offline batch on the Worker (`POST /v1/judge-batch`). Live shows the Agent judge scoreboard from `judge_status`. Not on every Auto-score pass. The Live **Review agent** stretch remains optional inline critique before the human gate.
