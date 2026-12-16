# GDPR Art 9 — Special-category data in AI; biometric verification

**Tracked because:** governs whether sensitive data incidentally caught in AI training is lawful, and
creates a biometric-authentication route.

## Where it stands
- **Commission:** new Art 9(2)(k) for incidental and residual processing of special-category data in AI development and operation, under Art 9(5) safeguards; new Art 9(2)(l) for biometric verification under the data subject's sole control — [text](../../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-3--article-9-special-categories).
- **Council — mandate ST 14756/26 (21 Oct 2026):** both kept; (k) covers *"incidental processing of residual data, where not intended by the controller"*, with avoid–erase–protect safeguards in Art 9(5); (l) where *"necessary"*, with safeguards in Union or Member State law — [text](../../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories).
- **Parliament:** no position; the joint ITRE/LIBE draft report amends only the biometric limb, Art 9(2)(l) ([Am 46](../../extracts/parliament/CJ72-PR-786818_joint-itre-libe-draft-report.md#amendment-46)); the adopted JURI and IMCO opinions do not amend Art 9.

## Current law
Art 9(1) prohibits processing special categories; Art 9(2)(a)–(j) exhaustive derogations.

## Commission proposal
- New **Art 9(2)(k)**: incidental and residual processing of special-category data in the development/
  operation of an AI system/model, subject to new **Art 9(5)** safeguards.
- New **Art 9(2)(l)**: biometric **verification** (one-to-one) where the data/means are under the data
  subject's sole control.

## Council — negotiating mandate ST 14756/26 (22 October 2026)

Coreper agreed the mandate on 21 October 2026 (ST 14756/26, public); it is the Council position for the trilogue.

- **Art 9(2)(k)** ([text](../../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories)): *"incidental processing of residual
  data, where not intended by the controller, in the context of the development and technical operation of an
  AI system … or an AI model"*, subject to Art 9(5).
- **Art 9(5) — avoid, erase, protect:** measures to avoid collecting special-category data; where such data are
  found *"incidentally and residually"* in datasets, erase them without undue delay; if erasure is technically
  impossible or requires *"manifestly disproportionate effort"*, protect the data from further processing, from
  use to produce outputs and from disclosure.
- **Art 9(2)(l) — biometric verification:** allowed where *"necessary"* to confirm identity and the biometric
  data or the means for one-to-one verification are under the data subject's sole control, with safeguards in
  Union or Member State law.
- [Recital 33](../../extracts/council/ST-14756-2026_recitals.md#recital-33--ai-special-categories) and [recital 34](../../extracts/council/ST-14756-2026_recitals.md#recital-34--biometric-verification)
  are aligned.

<a id="parliament-imco-draft-opinion"></a>
## Parliament

No position adopted; the lead joint ITRE/LIBE committee vote has not been held.

- **Joint ITRE/LIBE draft report** (PE786.818, 22 Jun 2026): amends the biometric limb only — Art 9(2)(l) gains
  "one-to-one" verification and Union-law safeguards ([Am 46](../../extracts/parliament/CJ72-PR-786818_joint-itre-libe-draft-report.md#amendment-46);
  recital 34, [Am 4](../../extracts/parliament/CJ72-PR-786818_joint-itre-libe-draft-report.md#amendment-4)). No amendment to Art 9(2)(k) or Art 9(5).
- **Adopted opinions** — [JURI](../../extracts/parliament/JURI-AD-789142_committee-opinion.md) (4 Nov 2026) and
  [IMCO](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md) (10 Nov 2026): no amendment to GDPR Art 9 or recital 33. On the Data Act side IMCO
  names "training of AI systems" among the purposes for which a data-intermediation provider offering
  value-added services may not use the data (Art 32c(1)(d)(ii), [Am 70](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-70)).

## EDPB–EDPS
**Welcome** the incidental/residual carve-out (Joint Opinion 2/2026, ¶46) — training certain AI cannot
always avoid it — but recommend: put "**incidental and residual**" in the **enacting terms** of 9(2)(k);
**exclude** special-category data collected via **prompts at deployment**; make 9(5) require deletion is
**impossible/disproportionate** on a **documented, state-of-the-art** assessment; add **lifecycle
safeguards** and bar **re-use**; and clarify the interplay with the **AI-Act Art 4a** bias-detection regime
(¶48–52). On **biometric verification (9(2)(l))** they welcome the sole-control limit but want necessity
preserved and the Recital 34 "not likely to create significant risks" line removed (¶36–38).
→ [JO 2/2026 digest: AI special categories](../advisory/edpb-edps-jo-2-2026.md#ai-special-categories),
[biometric](../advisory/edpb-edps-jo-2-2026.md#biometric)

## Relevant CJEU case-law
- **C-474/24** ([judgment, 14 Jul 2026](https://curia.europa.eu/juris/liste.jsf?num=C-474/24)) — the
  Court held that the mere fact a person breached an anti-doping rule and was suspended does **not, in and
  of itself, constitute "health data" under Art 9 GDPR**; that changes only where the publication names the
  **prohibited substance or method**, which (with other information) can directly or indirectly reveal state
  of health. *Not a development on 2025/0360* — the file does not amend the Art 4(15) health-data definition
  or Art 9(1). It is noted here because it narrows the "health data" boundary that the **9(2)(k)/9(5)**
  incidental-and-residual **special-category (health) data** carve-out sits atop (cf. FR's "residual/
  incidental (health) data" framing below): the narrower the concept, the less the AI carve-out must reach.
  → [triage #110](../triage/2026-07-15-issue-110.md).

## Status
Retained in the Council mandate (21 October 2026), with the avoid–erase–protect sequence and a "manifestly
disproportionate effort" fallback. Deleting the rule did not find enough support in the Council. The joint
ITRE/LIBE draft report amends the biometric limb (Art 9(2)(l)); the lead committees have not voted.

## Member-State signals (WK 3736/26)
- **FR** — wants **9(2)(k) clarified to cover only residual/incidental** (health) data — not the sole
  basis for health-data AI; and the **9(5) threshold aligned** with existing GDPR wording
  ("disproportionate effort *or* technical impossibility"). On **9(2)(l) biometric verification**, allow
  it **only where Union/Member-State law provides for it** — not on a controller's discretion alone.
- **PL** — clarify "residual presence" / "disproportionate effort" and the **incidental-vs-intentional**
  line; read the biometric derogation **restrictively** and technologically-neutrally.
- **RO** — erasure requirements may be **excessive for SMEs**; add a size/resources/capability qualifier
  and SME examples for "disproportionate effort".
- → [`../member-state-positions.md`](../member-state-positions.md)

## Open questions
- What counts as "manifestly disproportionate effort" to erase from a trained model?
- Interaction with AI Act Art 10(5) bias-detection processing of special categories.

## History

Superseded texts, kept for reference. Which Council text moved what, and when:
[what-changed](../what-changed.md#st-14756-delta).

- <a id="council--st-954726"></a>**Council ST 9547/26 (May 2026):** (k) and Art 9(5) retained and tightened — avoid, erase, protect, plus
  regular verification and documentation across the AI life cycle; (l) retained with one-to-one, sole-control
  and legal-basis (Art 9(4)) safeguards — [text](../../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories).
- **Council ST 10729/26 (22 Jun 2026):** the verification/documentation sentence dropped; (k) read "development and **technical** operation"; (l) required processing to be "**strictly necessary**" —
  [text](../../extracts/council/ST-10729-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories).
- <a id="parliament--imco-draft-opinion-pe789877-agius-saliba-8-jun-2026"></a>**IMCO draft opinion (PE789.877, 8 Jun 2026) — not carried into the adopted opinion:** deleted Art 9(2)(k)
  ([Am 100](../../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-100)), Art 9(5) ([Am 101](../../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-101)) and recital 33
  ([Am 20](../../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-20)) as an "AI privilege"; silent on Art 9(2)(l) —
  [draft → adopted](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion) ·
  [short justification](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#short-justification) · [triage #61](../triage/2026-06-18-issue-61.md).
