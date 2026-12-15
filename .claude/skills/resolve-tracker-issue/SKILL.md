---
name: resolve-tracker-issue
description: >-
  Triage and integrate ONE flagged tracker finding for file 2025/0360 (COD).
  Use when asked to resolve / triage / action a "[tracker] ..." GitHub issue,
  integrate a flagged source change into the repo, draft a plan for what the
  daily tracker found, or work through the open tracker issues. Produces one
  focused plan per issue under docs/triage/ (optionally a draft PR, optionally
  applying the downstream edits) — never bundles issues together.
---

# resolve-tracker-issue

The daily tracker cron (`~/law-tracker/run.sh`, weekdays ~12:00 UTC) detects what
is new across the watched sources and opens **one GitHub issue per hit**, labelled
`tracker` + a tier (`tier-1/2/3`) + a topic. Those issues are the flagged
information someone must integrate into the repo's analysis layers. This skill
turns one such issue into a focused, executable plan — and, on request, applies it.

## The one rule

**Operate on exactly ONE issue per run and per plan file.** Never combine issues.
Each flag gets its own `docs/triage/<date>-issue-<n>.md` and its own branch/PR.
If asked to "do them all", loop the resolver once per issue — separate plan, separate PR each.

## Inputs and modes

The entry point is the `/tracker-issue` command (or invoke this skill directly).
`$ARGUMENTS` is an issue number plus an optional flag:

- **(no number)** → list open, untriaged tracker issues and stop:
  `python3 .claude/skills/resolve-tracker-issue/tracker_issues.py --list`
- **`<n>`** → produce the plan for issue `<n>` in the working tree; do not branch. (on-the-fly review)
- **`<n> --pr`** → also branch, commit the plan, push, open a **draft** PR, and mark the
  issue triaged. This is what the cron uses. Plan only — no downstream content edits.
- **`<n> --fix`** → implies `--pr`, and additionally applies the downstream edits per the
  playbook on the same branch, running the link check before committing.

## Workflow

1. **Resolve the issue.** Run the helper to get the parsed, watchlist-joined record:
   ```bash
   python3 .claude/skills/resolve-tracker-issue/tracker_issues.py --issue <n>
   ```
   This returns `type`, `playbook`, `codes`, `source_url`, `detected_at`, `why`,
   `excerpt`, `affects[]`, `document_id`, `watchlist_label`. The `affects` list is the
   set of downstream files to consider — it comes from `data/watchlist.yaml`.

2. **Gather evidence.** Fetch `source_url` (WebFetch) and compare against what the repo
   already records. The issue `excerpt` is a lead, not ground truth — confirm against the
   live source and, for Dutch-language sources (T1-10/T1-11/T1-14/T1-16/T2-07), apply the
   scope rule: in-scope only if it concerns the data/cyber Omnibus **2025/0360**, not the
   AI-Act file 2025/0359. If it is the AI-Act file or otherwise off-topic, the plan's
   recommendation is to **close the issue as not-relevant** — do not edit the repo.
   - **Scope tie-breaker for EP committee docs.** A committee may opine on *both* omnibus
     files; a PE-number can be mis-attributed by a listing-page summary. Confirm the
     **interinstitutional reference on the document itself** (`2025/0360(COD)`, data/cyber —
     which **includes the Data Act strand** of COM(2025) 837 — vs `2025/0359(COD)`, AI) and
     the **rapporteur** (e.g. JURI on 0360 = Benifei; JURI on 0359 = Lagodinsky). Cross-check
     OEIL for *both* files before deciding scope.
   - **Tier-3 can carry Tier-1 substance — upgrade the playbook.** The flagged source's tier
     sets priority, not the *type* of integration. If a Tier-2/Tier-3 item (NGO/media/Bluesky)
     surfaces a **primary institutional document** (a Council text, an EP committee opinion/
     report/amendments, an advisory opinion), do **not** stay on `stakeholder-social` — run the
     matching `institutional` / `council-text` / `parliament-text` playbook on the underlying
     document. (This is the #47 pattern: a `T3-01` Bluesky post surfaced a JURI draft opinion.)
   - **doceo HTTP-202 / WAF workaround.** `www.europarl.europa.eu/doceo/...` (EP committee PDFs
     and DOCX) returns HTTP 202 with an AWS-WAF JS challenge to all non-browser clients —
     `curl`/WebFetch get 0 bytes. You can confirm a document's **existence + metadata** via the
     committee *documents* listing pages and OEIL, but a plain `curl`/WebFetch **cannot fetch its operative text** server-side. **First run the shared fetcher** (it drives a headless browser and solves the WAF): `python3 $HOME/law-tracker/lib/fetch_blocked_doc.py "<doceo-url>" "sources/parliament/<DOC-ID>_<slug>_<date>.pdf"` — exit 0 → the operative text is in hand, hand off to `transcribe-parliament-extract`; exit 2/4 → genuinely unretrievable or the fetcher is not set up (`~/law-tracker/lib/SETUP.md`), then fall back to a manual browser download or a non-WAF mirror. If only metadata/a cover
     page is confirmed, register **metadata only** and set `pending_operative_text` (below) — do
     not assert per-provision content from a screenshot or a journalist's summary.

3. **Run the matching playbook** (below) to determine the concrete edits.

4. **Write the plan** to `docs/triage/<date>-issue-<n>.md` using the template below.
   `<date>` is the issue's `detected_at` date (fallback: today, UTC).

5. **Per the mode:** stop (default), open a draft PR (`--pr`), or apply + PR (`--fix`).
   See "Opening the PR".

## Playbooks (by `playbook` field)

### `institutional` — Tier-1 procedural / advisory hit
Decide whether the change is **substantive** (a real procedural step or position) or
**noise** (rotating widget, transparency-meeting log, unchanged re-publish — common for
T1-05/06/07). If substantive:
- New procedural fact (committee referral, rapporteur, vote, meeting date) → update the
  relevant institution field (and **Next milestones**) in `STATUS.md` and add a sourced
  row to `TIMELINE.md`.
- New advisory output (EDPB/EDPS, ECB, EESC) → update the matching `docs/advisory/*.md`
  and `docs/institutional-positions.md`; register the document in `data/documents.yaml`
  (then regenerate the `sources/README.md` table) if it is a new committed document.
- Always check `STATUS.md`'s "What changed" table (full version: `docs/what-changed.md`) before asserting a
  feature of the proposal — several widely-reported features were deleted/moved.

### `council-text` — Tier-1 Council source (T1-08/T1-09), highest priority
A new ST LIMITE compromise text is the heaviest case:
- Register the document in `data/documents.yaml`; update `sources/README.md`.
- **Hand off transcription to the `transcribe-council-extract` skill** — do not transcribe
  by hand. Produce the five-file extract set under `extracts/council/ST-<nnnn>-<yyyy>...`.
- Cascade: update the affected `docs/provisions/*.md`, `docs/institutional-positions.md`,
  `data/positions.csv`, `STATUS.md` + the full `docs/what-changed.md` diff table, `TIMELINE.md`.
- Because this spans many files, a `--fix` run here is large; prefer producing the plan and
  letting a human drive the transcription, unless explicitly told to apply.

### `parliament-text` — an EP committee operative text (draft opinion / report / amendments)
A committee text (JURI/LIBE/ITRE/IMCO draft opinion, joint ITRE/LIBE draft report, or tabled
amendments) is the Parliament analogue of `council-text`. Often it arrives indirectly (via a Tier-2/3
source — see the upgrade rule above) because the watchlist's EP coverage is thin.
- **Confirm scope first** (the tie-breaker above): file `2025/0360`, correct rapporteur.
- Register the document in `data/documents.yaml` (`body: Parliament`) → update `sources/README.md`;
  add a `TIMELINE.md` row and the EP fields in `STATUS.md`.
- **If the operative text is in hand** (browser download / mirror committed under
  `sources/parliament/`): **hand transcription to the `transcribe-parliament-extract` skill** — do not
  transcribe by hand. It produces one `extracts/parliament/<DOC-ID>_<desc>.md` (per-amendment, two-
  column format — **not** the council five-file consolidated split). Then cascade like `council-text`:
  the affected `docs/provisions/*.md` Parliament sections **or** `docs/instruments/*.md` (e.g. the Data
  Act strand → [`docs/instruments/data-act-2023-2854.md`](../../../docs/instruments/data-act-2023-2854.md)),
  the `parliament` cells in `data/positions.csv`, `docs/institutional-positions.md`, and
  `STATUS.md`/`docs/what-changed.md` if a tracked outcome moved.
- **If the operative text is NOT retrievable** (doceo WAF, no mirror): register **metadata only**,
  make **no per-provision claims**, capture any unconfirmed specifics as a hedged *Next milestones to
  watch* line, and set the **follow-up trigger** so it re-surfaces (below). This is the correct,
  faithful stopping point — not a failure.

### `stakeholder-social` — Tier-2 NGO/media/law-firm or Tier-3 Bluesky
Judge whether the item is a substantive position/analysis or just commentary:
- Substantive → add/extend an entry in `docs/stakeholders.md` (and `docs/fault-lines.md`
  for noyb/EDRi positions; `docs/member-state-positions.md` for national-DPA / NL items),
  cross-linking the relevant `docs/provisions/*`.
- Pure commentary / off-topic → recommend closing the issue; no repo edit.

**Primary government position document → register + commit it (do NOT stop at cite-by-URL).** A
national-government **position letter** (e.g. a Dutch *Kamerbrief*), a **BNC-fiche**, or a **non-paper**
that states a Member State's *own* stance / negotiating line on the file is a **primary source**, not
reportage — register it in `data/documents.yaml` and commit it under `sources/member-states/` (like
`NL-NONPAPER-2026-04-08`), then route the substance to `docs/member-state-positions.md`. These are
almost always fetchable (officielebekendmakingen.nl / tweedekamer.nl downloads, no WAF). Distinguish
from **procedural reportage** — parliamentary *debate reports*, another institution's *reaction/cover
letter*, meeting minutes — which stays analysis-layer (TIMELINE + positions, cited by URL). Worked
example of the trap: triage #57 first declined to commit the 18 Jun NL Kamerbrief *"Naderende
Raadspositie"* by over-analogising it to the #51 Commission reaction letter; it should have been — and
now is — a committed `sources/member-states/` source.

### `source-health` — the weekly `[tracker] Source health` issue (or a state-blocked issue)
Not a content change — a fetch problem. For each listed code:
- Check its `url` in `data/watchlist.yaml` (and `data/documents.yaml`). Is it stale,
  moved, or just temporarily blocked (Cloudflare/AWS-WAF 403/202/503)?
- Propose: a corrected URL, a fallback endpoint, or marking the source unreachable.
  Defunct feed (e.g. T2-10) → propose removal/replacement in `watchlist.yaml` and the cron
  prompt. This mirrors the earlier source-health PR pattern. The plan lists the per-source
  verdict; `--fix` edits `watchlist.yaml`/`documents.yaml` accordingly.

### `run-summary` / `skip`
Suppressed-hits summary issues need no integration — the helper already filters them out.

## Follow-up trigger: `pending_operative_text`

When a document is registered **metadata-only** because its operative text could not be retrieved
(the doceo/WAF case), leave a machine-detectable marker so the work re-surfaces instead of being
silently lost:
- In the `data/documents.yaml` entry, set `pending_operative_text: true` and `access: screenshot-only`
  (or `cite-only`), with a `notes` line stating what is confirmed (cover-page metadata) vs pending
  (per-provision content).
- Add one **Next milestones to watch** line in `STATUS.md` naming the document and the retrieval
  condition (e.g. "JURI PE789.142 operative text — pending doceo/mirror").
- The daily tracker / `--list` treats any `pending_operative_text: true` entry as actionable: when a
  mirror appears or the file is supplied, run the `parliament-text` (or `council-text`) playbook to
  build the extract, fill the per-provision cells, and clear the flag.

## Plan file template

```markdown
# Triage: issue #<n> — <short title>

- **Issue:** <issue_url>
- **Source:** <watchlist_label> (`<code>`) — <source_url>
- **Detected:** <detected_at>
- **Type / playbook:** <type> / <playbook>

## What was flagged
<the `why`, plus the confirmed observation from fetching the source>

## Assessment
<substantive vs noise / in-scope vs AI-Act-only; the judgement and why>

## Plan
<numbered, concrete steps — exact files from `affects` and the edit each needs.
 If the recommendation is "close as not-relevant", say so and why.>

## Verification
<how to confirm: link check, the specific doc/section to read, gh issue close>
```

## Opening the PR (`--pr` / `--fix`)

```bash
date_tag="<detected_at date or today>"
git checkout -b "triage/${date_tag}-issue-<n>"
# (--fix only) apply the playbook edits here, then:
python3 .claude/skills/transcribe-council-extract/linkcheck.py .   # must end "0 broken"
git add docs/triage/${date_tag}-issue-<n>.md <any --fix edits>
git commit -m "triage: plan for #<n> (<code>)"
git push -u origin "triage/${date_tag}-issue-<n>"
gh label create plan-drafted --description "Tracker issue has a triage plan PR" --color ededed --force
gh pr create --draft --title "triage: #<n> <short title>" \
  --body "Resolves the integration plan for #<n>. See docs/triage/${date_tag}-issue-<n>.md.\n\nCloses #<n> once merged." 
gh issue edit <n> --add-label plan-drafted
gh issue comment <n> --body "Triage plan drafted: <PR link>."
```

All plan PRs share the single `docs/triage/` folder. The `plan-drafted` label is what makes
the cron loop and `--list` skip already-handled issues, so always apply it on `--pr`/`--fix`.

## After the PR — auto-merge, and merging by hand

Right after each `--fix` run the cron calls `~/law-tracker/lib/automerge_triage.py <repo> <n>`. It
squash-merges the PR (title `<PR title> (#<pr>)`), closes the issue and deletes the branch **only if** every
changed file is in the low-risk allowlist — `docs/triage/*`, `docs/stakeholders.md`, `docs/fault-lines.md` —
and GitHub reports the PR mergeable with no failed check. Anything touching `extracts/`, `sources/`, `data/`,
`STATUS.md`, `TIMELINE.md` or `docs/provisions/` stays a draft for a human. So: when a flag is noise or only
adds a stakeholder / fault-line note, keep the `--fix` edits inside the allowlist and the PR lands by itself;
do not pad such a PR with a `STATUS.md` or `TIMELINE.md` line it does not need.

Merging a held PR by hand: `gh pr edit` and `gh pr view` fail on this repo (Projects-classic GraphQL
deprecation), so use REST — `gh api -X PUT repos/<owner>/<repo>/pulls/<pr>/merge -f merge_method=squash
-f commit_title="triage: … (#<pr>)"`, then `gh api -X PATCH repos/<owner>/<repo>/issues/<n> -f state=closed`
and `gh api -X DELETE repos/<owner>/<repo>/git/refs/heads/<branch>`. A draft is marked ready with the GraphQL
`markPullRequestReadyForReview` mutation. If the branch is behind `main`, merge `origin/main` into it and
push normally (the branch ruleset rejects force-pushes); on a `TIMELINE.md` conflict keep both rows in date
order.

## Conventions (inherited from the repo)
- Relative links only inside the repo; deep-link to `extracts/*.md#anchor`, not PDF pages.
- The link check must pass ("0 broken") before any `--fix` commit.
- Personal tracker, not legal advice; extracts are working transcriptions — verify against source.
