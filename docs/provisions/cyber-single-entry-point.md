# Cyber — Single-entry point for incident reporting

**Tracked because:** the biggest *operational* change for regulated (esp. financial) entities — one portal
for incident reports across GDPR, NIS2, DORA, CER and eIDAS.

## Current law
Separate incident-reporting channels and deadlines under NIS2 (Art 23), DORA (Art 19), CER (Art 15),
eIDAS (Arts 19a/24/45a) and GDPR (Art 33).

## Commission proposal
New NIS2 **Arts 23a–23d**: an ENISA-operated **incident-reporting information point** plus Member State
**national entry points**, enabling "report once, share many"; consequential routing amendments to GDPR,
DORA, CER and eIDAS. Application 18 months (extendable to 24).

## Council — ST 9547/26
- **Retained.** ENISA builds an **incident-reporting information point** (Art 23a) that *identifies*
  applicable obligations and redirects — it does **not** store notifications; **Member States** build
  interoperable **national entry points** (Art 23b) that actually receive reports; harmonisation framework
  (Art 23c) and cross-border notification (Art 23d).
- Reporting switch-over to the entry point: **30 months** from entry into force (was 24).
- → [Operative text](../../extracts/council/ST-9547-2026_cyber-art6-9.md)

<a id="parliament-imco-draft-opinion"></a>
## Parliament — IMCO draft opinion (PE789.877, Agius Saliba, 8 Jun 2026)
> **Update — adopted opinion (10 Nov 2026).** IMCO's adopted opinion (PE789.877v02-00, cover dated 20 Nov 2026;
> 113 amendments; 28 for / 11 against / 7 abstentions —
> [extract](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md)) **does not carry over the GDPR Art
> 33(7a) non-regression safeguard** described below (draft Am 110): it contains no GDPR amendment at all, its
> [short justification](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#short-justification)
> stating that the GDPR, EUDPR and ePrivacy provisions "are left untouched by the Opinion, without this implying
> any endorsement of, or position on, their substance". New against the draft, it amends the **NIS2** side of
> the single-entry point (Article 6 of the proposal): Commission guidance on harmonised application of NIS2 (new
> Art 14a, [Am 106](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-106)); "entities
> using the single-entry point receive an electronic confirmation of submission" (Art 23a(3)(ea),
> [Am 107](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-107)); a single notification
> "shall be used" — Commission: "can be used" — to fulfil the other Union reporting obligations (Art 23a(3)(f),
> [Am 108](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-108)); and a common
> notification template adopted by implementing act (Art 23a(3a),
> [Am 109](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-109)). Recitals 50–51 are
> amended ([Am 21](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-21),
> [Am 22](../../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-22)). JURI's adopted opinion
> (PE789.142v02-00, 4 Nov 2026 — [extract](../../extracts/parliament/JURI-AD-789142_committee-opinion.md)) has
> no amendment on Articles 6–9. The text below is kept as the record of the 8 Jun 2026 **draft**. Neither
> opinion is Parliament's position; the lead joint ITRE/LIBE committee vote has not happened.

The joint ITRE/LIBE draft report is still **pending**. The **IMCO draft opinion** is broadly supportive of the
single reporting point but adds a non-regression safeguard — the same new GDPR Art 33(7a) — that the single
entry point **"shall not result in lowering the level of security, privacy, consumer and data protection nor
limit the power of supervisory authorities"**
([Am 110](../../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-110)). Net: IMCO supports the
SEP with an explicit floor on protection and supervisory powers. **JURI** is silent here — its draft opinion
is data-acquis-only. A committee-for-opinion text, not the draft report; amendment deadline 8 Jul 2026. Via
triage [#61](../triage/2026-06-18-issue-61.md).

## EDPB–EDPS
**Strongly support** the single-entry point (Joint Opinion 2/2026, ¶85): an EEA-wide SEP eases reporting
without lowering protection, in line with the EDPB Helsinki Statement. They stress the **security** of
notifications routed through the SEP (they often contain sensitive data) (¶86), recommend mirroring the
changes in **EUDPR Art 34(1)** so EU institutions can notify via the SEP (¶87), and urge **more
harmonisation** with the shorter NIS2/DORA/eIDAS/CER deadlines (¶79).
→ [JO 2/2026 digest: breach notification & SEP](../advisory/edpb-edps-jo-2-2026.md#breach-notification)

## ECB & EESC
- **ECB (CON/2026/9)** — supports the SEP and "report once, share many", but warns it does **not**
  actually cut the burden while each framework keeps its own taxonomy/template, and asks to **exclude
  DORA** for now (time-critical reports should go **direct to the competent authority**); also
  recommends adding the **EUDPR** to the acts covered by the SEP.
  → [digest](../advisory/ecb-con-2026-9.md)
- **EESC (INT/1108)** — strong support for a *genuinely interoperable* SEP covering NIS2, GDPR, DORA,
  eIDAS and CER, with **English-language** submissions, **reuse** of previously submitted information,
  strict **need-to-know** access controls, and pilots co-designed with industry and the social partners.
  → [digest](../advisory/eesc-int1108.md)

## Member-State signals (WK 3735/26, cyber/data consultation)
- **DK** — Member States should have more say over whether the SEP is **secure and functional** (wary of
  the Commission's assessment role; asked for Council Legal Service input); content for **ENISA** to run
  it, **building on the Cyber Resilience Act (Reg 2024/2847)** single-reporting.
- **ES** — **CER, DORA and eIDAS** notifications must remain a **direct channel to national competent
  authorities**, not be mandatorily routed via the SEP. *(Aligns with the ECB's DORA carve-out ask, [`../advisory/ecb-con-2026-9.md`](../advisory/ecb-con-2026-9.md).)*
- **FI** — SEP reporting should be **voluntary** ("entities should be able to choose how to report").
- **EE** — the **18/24-month switch-over timeline should be reviewed later**, once the SEP scope and the
  Member-State build obligations are clear (the text mainly addresses ENISA's role, not MS duties).
- **AT** — flags **ambiguity in Art 38's multiple "competent authorities"** for complaints.
- → [`../member-state-positions.md`](../member-state-positions.md)

## Status
**Likely consensus.** Priority workstream for financial institutions: map current GDPR/NIS2/DORA reporting
channels to the future national entry point; note the 30-month horizon and the fallback (alternative means
where the entry point is technically unavailable).

## Open questions
- ENISA's "8 FTE" resourcing estimate vs 24/7 multilingual scope.
- How DORA's stricter financial-sector templates feed the common format.
