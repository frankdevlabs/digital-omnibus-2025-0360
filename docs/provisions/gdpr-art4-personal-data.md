# GDPR Art 4 — Definition of personal data & pseudonymisation

**Tracked because:** the most fundamental change in the package — a relative/controller-centric concept
of "personal data" would remove data from GDPR scope for actors that cannot identify the individual.

## Where it stands
- **Commission:** adds sentences to Art 4(1) making personal data relative to the entity holding it; new Art 41a gives the Commission implementing power on pseudonymisation criteria — [text](../../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-1--article-4-definitions).
- **Council — mandate ST 14756/26 (21 Oct 2026):** redefinition deleted, Art 4(1) unchanged from current law; the third-party identifiability question moves to a new Art 25a on pseudonymised data — [text](../../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-1--article-4-definitions).
- **Parliament:** no position; the joint ITRE/LIBE [draft report](../../extracts/parliament/CJ72-PR-786818_joint-itre-libe-draft-report.md) does not amend the Art 4(1) redefinition; the adopted JURI and IMCO opinions do not amend the GDPR.

## Current law
Art 4(1) GDPR: "personal data" = any information relating to an identified or identifiable natural
person; identifiability assessed by "all the means reasonably likely to be used" (Recital 26).

## Commission proposal (COM(2025) 837)
Adds sentences to Art 4(1): information is **not** personal for an entity that cannot identify the person
by means reasonably likely to be used by **that entity**, and does not become personal merely because a
later recipient could identify. New Art 41a gives the **Commission** implementing power on pseudonymisation
criteria, with an EDPB opinion. Recitals 27a/27b. Cites CJEU *EDPS v SRB* (C-413/23 P).

## Council — negotiating mandate ST 14756/26 (22 October 2026)

Coreper agreed the mandate on 21 October 2026 (ST 14756/26, public); it is the Council position for the trilogue.

- **The redefinition is deleted** ([point 1](../../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-1--article-4-definitions)): the Commission's
  sentences making personal data relative to the entity holding it are struck, so Art 4(1) is unchanged from
  current law. The cookie-related definitions (32)–(37) are struck too; only the scientific-research
  definition (38) is added.
- **The identifiability question moved to a new Art 25a** ([text](../../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-10--article-25a-pseudonymisation)):
  pseudonymised data *"shall not be considered personal data for third party if that third party is unable to
  identify the natural person"*; passing the data on to someone who can identify is processing of personal
  data; for the controller and its processor the data remain personal. Detail on the
  [pseudonymisation page](gdpr-pseudonymisation-by-design.md).
- [Recital 27b](../../extracts/council/ST-14756-2026_recitals.md#recital-27a--27b-pseudonymisation) carries the test: a third party is not considered to
  have the means to identify *"if the likelihood of identification appears in reality to be insignificant"*
  (impossibility, disproportionate effort or a legal prohibition).

<a id="parliament-imco-draft-opinion"></a>
## Parliament

No position adopted; the lead joint ITRE/LIBE committee vote has not been held.

- **Joint ITRE/LIBE draft report** (PE786.818, 22 Jun 2026): does not amend the Art 4(1) redefinition; its only Art 4
  amendments are drafting changes to definitions (32) and (33) ([Am 43](../../extracts/parliament/CJ72-PR-786818_joint-itre-libe-draft-report.md#amendment-43),
  [Am 44](../../extracts/parliament/CJ72-PR-786818_joint-itre-libe-draft-report.md#amendment-44)).
- **Adopted opinions** — [JURI](../../extracts/parliament/JURI-AD-789142_committee-opinion.md) (4 Nov 2026) and
  [IMCO](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md) (10 Nov 2026): no amendment to GDPR Art 4(1) or recital 27; IMCO's
  [short justification](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#short-justification) says the GDPR, EUDPR and ePrivacy provisions "are left untouched
  by the Opinion, without this implying any endorsement of, or position on, their substance".

## EDPB–EDPS
**Strongly urge co-legislators not to adopt** the redefinition (Joint Opinion 2/2026, ¶21): it is a
selective, inaccurate codification of *EDPS v SRB* that would narrow the concept, invite scope-shopping and
overlook "singling out"; a "negative" definition with undefined terms ("entity") *increases* uncertainty,
and the pseudonymisation question is better left to forthcoming EDPB guidance. They also urge **deleting
Art 41a** — defining personal data sets the *material scope* of EU data-protection law and must not be
fixed by a Commission implementing act (¶22–25).
→ [JO 2/2026 digest: personal data](../advisory/edpb-edps-jo-2-2026.md#personal-data),
[implementing act](../advisory/edpb-edps-jo-2-2026.md#implementing-act-pseudonymisation)

## EESC
**EESC (INT/1108)** — the personal-data definition is *decisive* for GDPR scope and must stay
**objective and adequately broad** (the CJEU reads the notion broadly), preventing "subjective or
evasive interpretations". Unlike the Council's deletion of Art 41a, it **supports Commission implementing
acts** clarifying when pseudonymised data may be treated as anonymised for other entities — to aid AI
training while preserving safeguards. → [digest](../advisory/eesc-int1108.md)

## Live litigation — CJEU C-654/25
A German **Bundesgerichtshof** preliminary reference — **Case C-654/25** (*Undelam*; parties *US and DR v
KY*), lodged **6 October 2025**, published **OJ C/2026/444 (2 Feb 2026)** ([Curia case page](https://curia.europa.eu/juris/liste.jsf?num=C-654/25))
— puts the **relative/controller-centric identifiability** question directly to the Court. **Question 1**
asks whether, for the **automated transfer of a dynamic IP address**, that address **already** constitutes
personal data because a *third party* holds the additional knowledge needed to identify the individual —
**or** whether personal-data status is instead conditional on the **controller/recipient** having means
reasonably likely to be used to identify (with a third party's aid). That is exactly the "absolute vs
relative" line the **Commission's Art 4(1) addition sought to codify** and that the **Council deleted** and the
**EDPB–EDPS** — and IMCO in its June 2026 *draft* opinion only (not in the opinion it adopted) — **opposed**.
(Questions 2–3 concern **Art 82(1)** non-material damage for "abusive" documentation
claims — not this file.) A ruling for the **relative** reading would vindicate the deleted clause; a ruling
that a **third party's knowledge** suffices would cut against it — so the Court may settle, after this file
concludes, the very question the co-legislators chose to drop. Builds on **Breyer** (C-582/14, dynamic IP
addresses) and sits alongside **EDPS v SRB** (C-413/23 P), the case law the Art 4(1) addition purported to
codify → [triage #163](../triage/2026-09-30-issue-163.md).

## Status
Art 4(1) itself is safe in the Council mandate, but a relative reading returns in narrower form through Art 25a
for pseudonymised data in the hands of third parties. That article, not Art 4, is where the argument now sits.
The absolute-vs-relative identifiability question also sits before the CJEU in **C-654/25** (above).

**Parallel amendment by another file:** the agreed **Omnibus IV** text (2025/0130,
Coreper 26 Jun 2026, [ST 10978/26](../../sources/README.md#council-documents)) inserts **new Art 4
points (27) and (28)** — SME and small-mid-cap (SMC) definitions — into the GDPR. It does not touch
Art 4(1), but any consolidated Art 4 text drafted in this file's trilogue must build on that amended
base → [instrument page](../instruments/gdpr-2016-679.md#parallel-amendment-by-another-file--omnibus-iv-20250130-agreed-26-jun-2026).

## Member-State signals (WK 3736/26)
- **FR** — welcomes the deletion; wants the EDPB to give a **binding opinion** (not soft guidelines) on
  pseudonymisation/identifiability so controllers get enforceable criteria fast.
- **PL** — welcomes the deletion but "remains open to a solution without changing the definition", and
  **opposes deleting Art 41a**; any guidance must be framed *without affecting Art 4(1)* (no "relative
  personal data", no automatic non-personal qualification).
- **RO** — backs the "means reasonably likely to be used" criterion as **reducing uncertainty for SMEs**.
- **DE** — insists the **SRB judgment / "relative anonymity"** be properly reflected in Art 4; concerned
  the Commission text did **not** track the CJEU case law (WK 3736/26 ADD 2). *(Cuts against PL's wish to
  avoid any "relative personal data" framing — a live tension.)*
- **NL** *(national non-paper, 8 Apr 2026)* — welcomes the Presidency deletion of the Art 4(1)
  redefinition and of Art 4(38); treats both as **fundamental-rights changes that should be taken out of
  the Omnibus** for a separate process with an impact assessment + EDPB/EDPS opinion.
- → [`../member-state-positions.md`](../member-state-positions.md)

## Open questions
- Will the EDPB pseudonymisation opinion (Art 29a) effectively reintroduce a risk-based scoping by guidance?
- How is "singling out" treated in the new Art 29a(1a)?
- Will **C-654/25** (dynamic IP addresses / third-party knowledge) settle the absolute-vs-relative
  identifiability question the co-legislators dropped — and could a *relative*-reading judgment reopen the
  case for an Art 4(1) clarification in this file's trilogue?

## History

Superseded texts, kept for reference. Which Council text moved what, and when:
[what-changed](../what-changed.md#st-14756-delta).

- <a id="council--st-954726-21-may-2026"></a>**Council ST 9547/26 (21 May 2026):** Art 4(1) addition deleted (point 1(a) struck); Art 41a implementing power
  deleted, replaced by an Art 29a EDPB-opinion mechanism and an Art 70 guideline task; a clarifying recital points to
  Recital 26 — [text](../../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-1--article-4-definitions) ·
  [Art 29a](../../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-10--article-29a-pseudonymisation) ·
  [pseudonymisation page](gdpr-pseudonymisation-by-design.md).
- <a id="parliament--imco-draft-opinion-pe789877-agius-saliba-8-jun-2026"></a>**IMCO draft opinion (PE789.877, 8 Jun 2026) — not carried into the adopted opinion:** deleted the Commission's
  added Art 4(1) sentences ([Am 98](../../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-98)); reworded recital 27, dropping the
  implementing-act criterion ([Am 17](../../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-17)) —
  [draft → adopted](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion) · [triage #61](../triage/2026-06-18-issue-61.md).
