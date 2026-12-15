# What changed — full provision-by-provision diff

The comprehensive companion to [`STATUS.md`](../STATUS.md)'s "What changed" summary. It is the **authority on
what moved**: for every tracked provision it traces **current law → Commission proposal (COM(2025) 837, 19 Nov
2025) → Council compromise text → Parliament committee opinions**, so it is clear *which institution changed
what*.

> **Council texts held, newest first:** the Council's **negotiating mandate ST 14756/26** (22 October 2026,
> agreed by Coreper on 21 October — public), the Irish Presidency revised compromise **ST 12535/26**
> (3 September 2026) and the Cyprus Presidency draft mandate **[ST 10729/26](../extracts/council/)** (22 June
> 2026, never put to Coreper). The provision tables below establish the baseline **through ST 9547/26
> (21 May)**; the three delta sections immediately after this intro record what each later text carried over
> vs changed — read **[ST 14756/26 Δ](#st-14756-delta)** first (it is the Council's position for the
> trilogue), then **[ST 12535/26 Δ](#st-1253526--the-3-september-irish-presidency-compromise-δ-vs-st-1072926)**
> and **[ST 10729/26 Δ](#st-1072926--the-22-june-negotiating-mandate-δ-vs-st-954726)**.

<a id="st-14756-delta"></a>
## ST 14756/26 — the Council's negotiating mandate, 22 October (Δ vs ST 12535/26)

ST 14756/26 (**public**, 22 October 2026, 179 pp) is the **"Mandate for negotiations with the European
Parliament"** *"as agreed by the Permanent Representatives Committee at its meeting on 21 October 2026"* —
the Council's position for the trilogue. Its redline marks changes vs the **Commission proposal only** (bold /
strikethrough). The comparison below is therefore **this repo's own diff** of the two transcribed texts
(ST 12535/26 → ST 14756/26); every row links to the operative transcription
([`extracts/council/ST-14756-2026_*`](../extracts/council/)). Working transcriptions — verify against the
source PDF before relying on them.

**Three interim texts sit between the two** and are held as register copies without their own extracts
([`sources/`](../sources/README.md)): **ST 13112/26** (21 Sep, for the Antici Group of 25 Sep), **ST 13886/26
+ REV 1** (2 / 5 Oct, the first mandate request — Coreper discussed it on 7 Oct and the Presidency allowed
more time) and **ST 14532/26** (19 Oct, the Coreper note on which the mandate was agreed). Their cover notes
say which Presidency move produced which change; the "when" column below cites them.

**Carried over unchanged from ST 12535/26:** the Art 4(1) personal-data redefinition stays **deleted**; Art 22
stays close to current law; the **96-hour / high-risk-only** breach regime, notified *"with the support of"*
the national entry point; breach and DPIA templates on an EDPB proposal adopted by Commission implementing
act; **Arts 88a and 88b stay deleted** (cookies remain in ePrivacy Art 5(3), with **no automated consent
signal**); no operative Art 49 amendment; the SDG amendment (Omnibus Art 2); the cyber architecture (ENISA
information point + national entry points — Omnibus Arts 6–9 carry **no material change**); the Data Act
B2G rules, the cloud-switching exemptions (Art 31(1a)–(1c)) and the restored Art 37(3); P2B amended rather
than repealed.

**Changed in ST 14756/26:**

| Item | ST 12535/26 (3 September) | **ST 14756/26 (mandate, 22 October)** | When (cover notes) |
|---|---|---|---|
| **AI legitimate interest (Art 88 bis)** | AI processing *"may be carried out for a legitimate interest … in accordance with Article 6(1)(f)"*; safeguards paragraph without any objection right | paragraphs (1)–(2) unchanged; **(3) now ends *"…in accordance with this Regulation, including the right to object under Article 21"*** (the ordinary Art 21 right — the Commission's *unconditional* right to object stays struck). **Recital 33a** adds that AI development and operation *"does not in itself constitute a legitimate interest"* and that Art 6(1)(f) *"is to be assessed on a case-by-case basis"*; recalls Art 6(1)(e) for public authorities; adds data minimisation at source selection — [Art 88 bis](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-15--article-88-bis-ai-processing), [recital 33a](../extracts/council/ST-14756-2026_recitals.md#recital-33a-ai-legitimate-interest) | ST 13886/26 (right to object; recital) |
| **Pseudonymisation (Art 25a)** | *"shall not be considered personal data for a person if that person is unable to identify …"*; a person *"is not identifiable where the likelihood of identification is insignificant in practice"* | still seven paragraphs, reworked: new sentence making pseudonymisation *"subject to appropriate technical and organisational measures, including security measures"*; the rule now runs *"for third party if that third party is unable to identify"*; onward disclosure to another third party who can identify = processing of personal data; the **"insignificant in practice" sentence leaves the article** and reappears, hedged, in recital 27b (*"if the likelihood of identification appears in reality to be insignificant"*, impossibility / disproportionate effort / legal prohibition) — [Art 25a](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-10--article-25a-pseudonymisation), [recitals 27a–27b](../extracts/council/ST-14756-2026_recitals.md#recital-27a--27b-pseudonymisation) | ST 13886/26 (security measures) |
| **AI / special categories (Art 9(2)(k), 9(5))** | "unintentional and residual processing"; "disproportionate effort" | ***"incidental processing of residual data, where not intended by the controller"***; 9(5) *"incidentally and residually involved"*; **"manifestly disproportionate effort"** restored (as in ST 10729/26); recital 33 aligned — [Art 9](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories), [recital 33](../extracts/council/ST-14756-2026_recitals.md#recital-33--ai-special-categories) | — |
| **Scientific research (Art 4(38))** | commercial-interest sentence struck | restored: *"This does not exclude that the research may also aim to further a commercial interest."* — [Art 4](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-1--article-4-definitions) | ST 13886/26 |
| **Abusive requests (Art 12(5))** | "abusive intention" limb applies to data-subject requests generally | the abusive-intention limb is **limited to access requests under Art 15**; recital 35 aligned — [Art 12(5)](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-4--article-12-5-abusive-requests), [recital 35](../extracts/council/ST-14756-2026_recitals.md#recital-35--abusive-requests) | — |
| **Information duties (Art 13(5))** | rebuilt, partly bracketed | streamlined into two cumulative conditions — (a) reasonable grounds to believe the data subject already has the Art 13(1)(a) and (c) information, (b) processing not likely to result in a high risk — with an unbracketed carve-out (complex processing, large amounts of data, Art 9/10 data; recital 36) — [Art 13(5)](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-5--article-13-5-information-obligations), [recital 36](../extracts/council/ST-14756-2026_recitals.md#recital-36--information-duties) | ST 13886/26 |
| **SME / low-risk review (new Art 97(5a))** | — | **new point 16:** by *[six months after entry into force]* the Commission issues *"a dedicated report with recommendations on Chapter IV on controller and processor"*, on the proportionality of obligations for SMEs and non-commercial organisations with low-risk processing — [Art 97(5a)](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-16--article-97-chapter-iv-report). No GDPR Art 30 change in this file (the Art 30(5) threshold runs through Omnibus IV) | ST 14532/26 |
| **Third-country transfers (recital 40b)** | recital says the Art 49(1)(a)–(g) derogations need not be non-repetitive | narrowed to *"Article 49(1), points (d) and (f) to (g)"*; tax-administration exchanges *"even where those transfers are repetitive"* ("or systematic" dropped). Still no operative Art 49 amendment — [recital 40b](../extracts/council/ST-14756-2026_recitals.md#recital-40b--third-country-tax-transfers) | ST 13886/26 |
| **ePrivacy Art 5(3) consent-free purposes** | six purposes (a)–(f); refusal → no new request for "at least six months" | still (a)–(f), redrafted: (c) own audience measurement — data not *"shared with third parties or combined with data from third parties"*; (d) media audience measurement — *"pseudonymised after collection"* ("immediately" dropped), no tracking outside the measured service; (e) security for *"a service requested by the subscriber or user"*; (f) **contextual-advertising measurement** rewritten (content shown *"during an individual visit or on the basis of a single search query"*, no profiling). Refusal by ***"single-click button or equivalent means"***; **no new request for "at least four months"** (was six); recital 45 lists when a new request is allowed sooner — [Art 5(3)](../extracts/council/ST-14756-2026_eprivacy-art5.md#article-5-3-terminal-equipment-consent), [recital 44g](../extracts/council/ST-14756-2026_recitals.md#recital-44g--contextual-advertising-measurement), [recital 45](../extracts/council/ST-14756-2026_recitals.md#recital-45--repeated-consent-requests) | ST 13886/26 (whitelist, four months); ST 14532/26: unchanged |
| **ePrivacy review (new Art 18 amendment)** | — | **new point 2c:** a Commission report on **privacy-enhancing technologies** *"no later than [12 months after the adoption of this Regulation]"* — [Art 18](../extracts/council/ST-14756-2026_eprivacy-art5.md#point-2c--article-18-review-report), [recital 44](../extracts/council/ST-14756-2026_recitals.md#recital-44--single-framework-pets) | ST 13886/26 |
| **EUDPR mirror** | Art 37(2)–(6) (terminal equipment) restored for EU institutions; Art 39 point struck | **Art 37 amendment struck in full again** (Art 37 EUDPR stays as in current law); the **Art 39 DPIA-lists amendment is live again**; Art 30a mirrors the Art 25a redraft; Arts 10, 14(5) and the research definition follow the GDPR changes — [Art 37](../extracts/council/ST-14756-2026_eudpr-art4.md#point-8--article-37-terminal-equipment-consent), [Art 39](../extracts/council/ST-14756-2026_eudpr-art4.md#point-9--article-39-dpia-lists), [Art 30a](../extracts/council/ST-14756-2026_eudpr-art4.md#point-6b--article-30a-pseudonymisation) | — |
| **Data Act — trade secrets ("handbrake", Arts 4–5)** | Art 4(8) / 5(11): refusal where a "high risk" of unlawful acquisition persists despite the user's measures | **new points amending Art 4(6) and 5(9):** trade secrets *"shall be preserved and do not have to be disclosed, unless the data holder and the user have taken all necessary measures prior to the disclosure to preserve their confidentiality"*. **Art 4(8) / 5(11):** threshold lowered to a ***"significant risk"***, with the illustration *"trade secrets representing industrial manufacturing know-how"* for entities in the NIS2 Annex I and Annex II (points 3, 5a, 5d, 5e) sectors; refusals notified to the competent authority *"every 3 months"*; Commission guidelines extended to critical economic sectors, third-country disclosure and third-country control; recitals 12 and 14 shortened, **new recital 14a** — [Art 4(6)](../extracts/council/ST-14756-2026_dataact-art1.md#point-3--article-4-6), [Art 4(8)](../extracts/council/ST-14756-2026_dataact-art1.md#point-3a--article-4-8), [Art 5(9)](../extracts/council/ST-14756-2026_dataact-art1.md#point-4--article-5-9), [Art 5(11)](../extracts/council/ST-14756-2026_dataact-art1.md#point-4a--article-5-11), [recitals](../extracts/council/ST-14756-2026_recitals.md#recital-11-14--trade-secrets) | ST 13886/26 (Arts 4(6)/5(9), threshold, guidelines, recital 14a); ST 14532/26 ("industrial manufacturing know-how") |
| **Data Act — public-sector data re-use (Chapter VIIc)** | Art 32la two request tracks with EU-level deadlines | Art 32la(2) deadlines apply *"Unless shorter time limits have been established in accordance with national law"*; the open-ended extension sentence in (2)(b) is gone; INSPIRE (Directive 2007/2/EC) added to Art 32v(2); Art 1(2)(f) (scope of Chapter VII) replaced — [Art 32la](../extracts/council/ST-14756-2026_dataact-art1.md#article-32la), [Art 32v](../extracts/council/ST-14756-2026_dataact-art1.md#article-32v), [Art 1](../extracts/council/ST-14756-2026_dataact-art1.md#point-1--article-1) | ST 13886/26 (Art 32la) |
| **Data Act — switching and supervision (recitals)** | recital 17 "adapted" services; recital 26a lists Art 37(3) for deletion | recital 17 back to **"custom-made"** (operative Art 31 exemptions unchanged); recital 26a now matches the operative text (GDPR supervisory authorities monitor the Data Act as regards personal data; only Art 40(4)–(5) deleted) — [recital 17](../extracts/council/ST-14756-2026_recitals.md#recital-17--switching-adapted-services), [recital 26a](../extracts/council/ST-14756-2026_recitals.md#recital-26a--data-protection-supervisory-authorities) | — |
| **Final provisions (Omnibus Arts 10–11)** | DGA Chapters I–II / Open Data Directive repealed after "[18 months]"; Art 11 gives ePrivacy Art 5(2) a 6-month application date | repeal deferred to ***"[24 months after the publication in the Official Journal]"***; the **Art 11 sentence on Art 5(2) is struck** — the ePrivacy changes are dated only by the Directive's own Art 17(3) (*"[24 months after the adoption of this Regulation]"*) — [Arts 10–11](../extracts/council/ST-14756-2026_final-art10-11.md#article-10-amendments-repeals-transitory), [ePrivacy Art 17](../extracts/council/ST-14756-2026_eprivacy-art5.md#point-2b--article-17-transposition) | — |
| **Cyber reporting (recitals only)** | — | operative Arts 6–9 unchanged; recitals 49, 54 and 55 reworded ("national entry point"; sector-specific adaptation of templates; data flows between authorities) — [text](../extracts/council/ST-14756-2026_cyber-art6-9.md#article-23b-national-entry-point), [recital 54](../extracts/council/ST-14756-2026_recitals.md#recital-54--reporting-templates) | — |

**Open brackets left in the mandate** (undecided in the source): Data Act Art 32i(10) (`[24 months …]`) and
Art 49(2a) (`[date = entry into force plus 5 years]`); the repeal date in Omnibus Art 10(3); the Art 97(5a)
report deadline; the ePrivacy dates in Arts 17(3) and 18; several cyber deadlines (Arts 23b–23c).

**What the Council did *not* take up**, per the ST 14532/26 cover note and the Dutch government's 2 November
letter: a sector-wide *presumption* of leak risk for trade secrets ("did not find broad support"); an
**automated, centralised cookie-consent signal** (insufficient support — the one-click refusal plus the
four-month rule is the substitute); deleting Art 88 bis or the Art 9 residual-data rule (insufficient support
— both tightened instead). The Netherlands voted for the mandate with a declaration — see
[`member-state-positions.md`](member-state-positions.md).

**Source slips in the mandate** (transcribed as printed, flagged in the extracts): Art 25a(7) still refers to
"paragraph 4" for the Board opinion that sits in (6); Art 5(11) reads "poses a significant of unlawful
acquisition"; three consecutive Data Act points are numbered "4a"; recital label (44g) is printed twice;
Annex II's heading cites a non-existent "Article 32ab(1)".

**How earlier reports of the mandate held up:** EDRi's reading that an AI legitimate-interest article
survives in the Council position **matches** (Art 88 bis); the Commission report on GDPR
obligations for small businesses, reported secondhand before the vote (triage
[#179](triage/2026-10-21-issue-179.md)), is **Art 97(5a)**; the 12-month review of privacy-enhancing
technologies EDRi described is the **ePrivacy Art 18** report; the contextual-advertising measurement
exemption is **Art 5(3)(f)**; the four-month re-prompt and the absence of a machine-readable consent signal
are as reported.

## ST 12535/26 — the 3 September Irish Presidency compromise (Δ vs ST 10729/26)

ST 12535/26 (LIMITE, 3 September 2026, 158 pp) is the **Irish Presidency's first revised compromise**, sent to
delegations for the **Antici Group (Simplification) meeting of 11 September 2026**. Its own redline marks
changes vs the Commission proposal (bold / strikethrough) and vs **ST 10677/26** (18 June; bold underline) —
*not* vs ST 10729/26. The comparison below is therefore **this repo's own diff** of the two held texts
(ST 10729/26 → ST 12535/26), strand by strand; every row links to the operative transcription
([`extracts/council/ST-12535-2026_*`](../extracts/council/)). Working transcriptions — verify against the
source PDF before relying on them.

**Carried over unchanged:** the Art 4(1) personal-data redefinition stays **deleted**; Art 22 largely restored;
the **96-hour / high-risk-only** breach regime; **Arts 88a and 88b stay deleted** (cookies remain in ePrivacy
Art 5(3)); the DPO-contact amendment (Art 37) stays struck; the SDG amendment (Omnibus Art 2); the repeals and
application dates (Omnibus Arts 10–11); the cyber architecture of an ENISA information point plus
Member-State national entry points.

**Changed in ST 12535/26:**

| Item | ST 10729/26 (22 June) | **ST 12535/26 (3 September)** |
|---|---|---|
| **AI legitimate interest** | whole Art 88a–88c block struck; survives only as recital 33a | **an operative article is back — "Article 88 bis"** (ex Commission 88c): AI development/operation processing *"may be carried out for a legitimate interest … in accordance with Article 6(1)(f)"*; controller must still choose a lawful ground; "appropriate technical and organisational measures and safeguards". The Commission's necessity limb, consent carve-out, child clause, enumerated safeguards and **unconditional right to object stay struck** — [text](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-15--article-88-bis-ai-processing); recital [33a](../extracts/council/ST-12535-2026_recitals.md#recital-33a-ai-legitimate-interest) aligned |
| **Pseudonymisation** | Art 29a with para 2a ("may … effectively prevent persons other than the controller from identifying") | **renumbered Art 25a and rewritten (7 paras):** *"Pseudonymised data shall not be considered personal data for a person if that person is unable to identify the natural person …"*; a person *"is not identifiable where the likelihood of identification is insignificant in practice"*; processors stay bound; onward transfer to a recipient who can identify = processing of personal data; EDPB opinion to be requested within 6 months of entry into force — [text](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-10--article-25a-pseudonymisation); recitals [27a–27c](../extracts/council/ST-12535-2026_recitals.md#recital-27a--27b-pseudonymisation) |
| **Third-country tax transfers (Art 49)** | Art 49(1)(d) replaced and Art 49(4) deleted + recital 40b (periodic automated tax exchanges) | **operative Art 49 amendment gone**; recital 40b kept but replaced by a general statement that the Art 49(1)(a)–(g) derogations need not be non-repetitive — [point 10a](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-10a--article-49-tax-transfers), [recital 40b](../extracts/council/ST-12535-2026_recitals.md#recital-40b--third-country-tax-transfers) |
| **Breach / DPIA templates (Arts 33, 35)** | EDPB establishes and publishes templates and lists; Commission *may* adopt the template by implementing act | lists stay with the EDPB; for the templates (and DPIA methodology) the **EDPB prepares a proposal, the Commission adopts by implementing act** (new Art 33(8)–(9), Art 35(6a)); notification *"with the support of"* the national entry point (was "via"); 96 h unchanged — [Art 33](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-8--article-33-breach-notification), [Art 35](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-9--article-35-dpia-lists) |
| **AI / special categories (Art 9)** | "incidentally and residually"; "strictly necessary" in (2)(l); "manifestly" disproportionate effort | "**unintentionally** and residually"; "strictly" struck in (2)(l); "manifestly" struck in 9(5); recital 34 biometric safeguards reworded — [Art 9](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories) |
| **Information duties / abusive requests (Arts 13(5), 12(5))** | ST 10729/26 wording | Art 13(5) rebuilt; Art 12(5) burden-of-proof sentence reworded; recital 35 adds requests generated *"by utilising AI agents for malicious automated requests"* — [Art 13(5)](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-5--article-13-5-information-obligations), [Art 12(5)](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-4--article-12-5-abusive-requests) |
| **ePrivacy Art 5(3) consent-free purposes** | four exceptions (a)–(d) | six, (a)–(f): (c) own-audience measurement recast (no sharing/combining with third-party data); **media audience measurement split out as (d)** (Reg. (EU) 2024/1083 Art 24; immediate pseudonymisation); **new (f) contextual-advertising measurement** (single page visit or search query, no profiling, no retention); the supervisory-authority designation moves to a new Art 15a(5) — [text](../extracts/council/ST-12535-2026_eprivacy-art5.md#article-5-3-terminal-equipment-consent); recitals [44d](../extracts/council/ST-12535-2026_recitals.md#recital-44d--audience-measurement), [44f](../extracts/council/ST-12535-2026_recitals.md#recital-44f--contextual-advertising-measurement) |
| **EUDPR mirror** | Art 37 (terminal equipment) deleted | **Art 37(2)–(6) restored** for EU institutions ((7)–(10) stay struck); Art 30a rewritten to mirror GDPR Art 25a — [Art 37](../extracts/council/ST-12535-2026_eudpr-art4.md#point-8--article-37-terminal-equipment-consent), [Art 30a](../extracts/council/ST-12535-2026_eudpr-art4.md#point-6b--article-30a-pseudonymisation) |
| **Cyber reporting channel** | notifications "via" / "made" through the national entry point | eIDAS, DORA and CER now *"with the support of"* / *"supported through"* the entry point (NIS2 Art 23/30 still "via"); the Art 23c report looks at *"further harmonisation efforts on incident reporting"* (was "introducing the unified approach") — [text](../extracts/council/ST-12535-2026_cyber-art6-9.md#article-23b-national-entry-point) |
| **Data Act — B2G (Art 15a, Art 20)** | emergency-only access | Art 15a(3) gets a **subsidiarity condition** (data not obtainable *"by other means in a timely and effective manner under equivalent conditions"*); Art 20(4) (no compensation for official statistics) extended to Art 15a(2) requests — [Art 15a](../extracts/council/ST-12535-2026_dataact-art1.md#point-7--article-15a), [Art 20](../extracts/council/ST-12535-2026_dataact-art1.md#point-12--article-20) |
| **Data Act — public-sector data re-use (Chapter VIIc)** | single request track | **Art 32la split into an open-data track and a protected-data track** with separate deadlines; "or documents" struck throughout Art 32 and the re-use provisions; "mandatory" struck in Art 32(1); new re-identification prohibition for re-users (Art 32w); criteria for delegated-act "special conditions" (Art 32x(7)) — [Art 32la](../extracts/council/ST-12535-2026_dataact-art1.md#article-32la), [Art 32](../extracts/council/ST-12535-2026_dataact-art1.md#point-16--article-32), [Art 32w](../extracts/council/ST-12535-2026_dataact-art1.md#article-32w) |
| **Data Act — enforcement and evaluation** | Art 37(3) struck | **Art 37(3) restored** (GDPR supervisory authorities / EDPS competent for personal-data aspects); Art 49(1)(a) evaluation reworded from "exceptional need" to "public emergency" — [Art 37](../extracts/council/ST-12535-2026_dataact-art1.md#point-18a--article-37), [Art 49](../extracts/council/ST-12535-2026_dataact-art1.md#point-26--article-49) |
| **Final provisions / annexes** | — | Arts 10–11 unchanged; two corrections in the Annex I correlation table — [text](../extracts/council/ST-12535-2026_final-art10-11.md#annex-i-correlation-table) |

**Open brackets left by the Presidency** (undecided in the source): the SME/small-mid-cap deferral in
Data Act Art 32i(10) (`[24 months …]`, was `[18`) and the evaluation date in Data Act Art 49(2a).

**How earlier reports of this text held up** (it circulated as a leak from 21 Sep before the register copy
was available): the noyb / EDRi readings — Art 88 bis restored without the objection right, an "insignificant
likelihood" identifiability test in Art 25a, Arts 88a/88b deleted, a contextual-advertising measurement
exemption — **match the text**. The 25 Sep Tweede Kamer rapporteurs' summary that the standalone AI article
"stays deleted" **does not** (see [`member-state-positions.md`](member-state-positions.md)).

## ST 10729/26 — the 22 June negotiating mandate (Δ vs ST 9547/26)

ST 10729/26 is the Cyprus Presidency's **fifth compromise**, put to Coreper as the **mandate for trilogue
negotiations**. Per the Presidency NOTE it amends **fourteen GDPR articles** and carries two redlines: **vs the
Commission proposal** (bold/strikethrough) and **vs the previous compromise ST 10677/26, 18 June** (underline).

**Carried over from ST 9547/26 (the bulk of the package is stable):** the Art 4(1) personal-data redefinition
stays **deleted**; the scientific-research definition (Art 4(38)); the AI/biometric special-category grounds
(Art 9(2)(k)/(l)); Art 12(5)/57 abusive-requests reformulation (controller bears the burden); Art 22 largely
restored; Art 25 by-design; the **96h / high-risk-only / national-entry-point** breach regime (Art 33); the
EDPB-led DPIA lists (Art 35); **Art 88a deleted** (cookies kept in ePrivacy Art 5(3)); **Art 88c deleted**
(AI legitimate interest survives only in recital 33a); the cyber single-entry-point architecture; the partial
P2B amendment; and the Data Act / DGA strand.

**Changed in ST 10729/26:**

| Item | ST 9547/26 (21 May) | **ST 10729/26 (22 June)** |
|---|---|---|
| **GDPR Art 49 + recital 40b — third-country tax transfers** | *(absent — Chapter V untouched)* | **NEW.** Art 49(1)(d)/(4) amended + interpretive recital 40b bring **periodic/automated tax-data transfers to third countries (FATCA-style)** under the public-interest derogation. No impact assessment. → [provision](provisions/gdpr-art49-third-country-tax-transfers.md) · [pt 10a](../extracts/council/ST-10729-2026_gdpr-art3-amendments.md#point-10a--article-49-tax-transfers) |
| **GDPR Art 88b — machine-readable consent signal** | **Retained** (browser/OS duty, staged) | **DELETED.** The standalone automated/centralised consent-signal duty is dropped (Coreper 8 Jun flagged it + its absence of impact assessment). → [pt 15](../extracts/council/ST-10729-2026_gdpr-art3-amendments.md#point-15--articles-88-cookies-ai-li) |
| **GDPR Art 4 definitions (32)–(37)** | Retained (terminal equipment, web browser, media service, online interface…) | **All deleted** — no longer needed once cookies (88a/88b) leave the GDPR. Only (38) scientific research remains. → [pt 1](../extracts/council/ST-10729-2026_gdpr-art3-amendments.md#point-1--article-4-definitions) |
| **GDPR Art 29a — pseudonymisation** | EDPB opinion in **12 months**; no onward-disclosure rule | **New para (2a)** — pseudonymised data passed by a non-controller to a re-identifying third party is personal data for both; opinion deadline **12 → 6 months**; supporting recital 27a reworked. → [pt 10](../extracts/council/ST-10729-2026_gdpr-art3-amendments.md#point-10--article-29a-pseudonymisation) |
| **GDPR Art 37 — DPO contact details** | Amendment simplified (drop DPA-notification duty) | **Amendment deleted** → Art 37 maintained as in the current GDPR (NOTE ¶11(i)). |
| **GDPR Art 12(5) abusive requests** | Abusive-intention limited to **Art 15** requests | Limitation dropped → applies **generally**. |
| **GDPR Art 9(5) (incidental special-category data)** | Closing **regular-verification + life-cycle-documentation** duty | That sentence **dropped**; "(k)" reads "development and **technical** operation". |
| **GDPR Art 13 information exemptions** | 13(4) prose exemption | Recast as **Art 13(5)**, four cumulative conditions (a)–(d). |
| **GDPR recital 34 (biometric)** | — | Clarification **added** (verification vs identification; "sole control"). |
| **Cyber — NIS2 Art 23b(1) + recital 49** | National entry point established | **Flexibility** added for establishing the national entry point; recital 49 updated; ENISA reduced to a non-receiving information point (NOTE ¶11(iii)). → [cyber](../extracts/council/ST-10729-2026_cyber-art6-9.md) |
| **EUDPR (Omnibus Art 4)** | Operative article **dropped** (recital-only) | **Operative Article 4 restored**, mirroring the GDPR changes — **except the EUDPR Art 37 amendment, deleted** (mirroring GDPR Art 88a's deletion). → [EUDPR](../extracts/council/ST-10729-2026_eudpr-art4.md) |
| **Data Act (Art 1) + SDG (Art 2)** | Absent in the May text (stubs) | **Present again** — full consolidated Data Act Article 1 + SDG Annex II rows. → [Data Act](../extracts/council/ST-10729-2026_dataact-art1.md) · [SDG](../extracts/council/ST-10729-2026_sdg-art2.md) |

Full operative text for all of the above: the **[ST 10729/26 extract set](../extracts/council/)**. The baseline
tables below remain pinned to ST 9547/26.

Several widely-reported "features of the proposal" were in fact deleted, moved or already in the base text —
this page is the myth-buster. The most common confusion is **Art 33**: the **96-hour deadline and high-risk-only
threshold were already in the Commission proposal**, not Council changes (the Council changed only the *routing*
and *timeline*).

**The Parliament column is provisional.** JURI (PE789.142, Benifei) and IMCO (PE789.877, Agius Saliba) are
committees *for opinion*; both **adopted** their opinions in November 2026 (JURI 4 Nov, 17/7/0 —
[extract](../extracts/parliament/JURI-AD-789142_committee-opinion.md); IMCO 10 Nov, 28/11/7 —
[extract](../extracts/parliament/IMCO-AD-789877_committee-opinion.md)). Both adopted opinions are
**data-acquis-only** on the substance: JURI was from the start; IMCO's *draft* opined across the GDPR strand,
but its adopted opinion contains **no GDPR, EUDPR or ePrivacy amendment**, leaving those provisions "untouched
by the Opinion, without this implying any endorsement of, or position on, their substance" (outside IMCO's
remit). On the GDPR/ePrivacy rows below the cells therefore read "no committee-opinion amendment" and record
IMCO's draft position as history only; on the cyber row IMCO's adopted opinion amends the NIS2 side. The cells
cover the **committee opinions only** — they do **not** integrate the lead joint ITRE/LIBE draft report (see
[institutional positions](institutional-positions.md)), and an adopted committee opinion is not Parliament's
position.

**How to read each row.** The **provision** cell links to its analysis page in [`provisions/`](provisions/);
each substantive cell ends with a deep link into the operative text — the **Commission** column into
[`extracts/commission/`](../extracts/commission/), the **Council** column into
[`extracts/council/`](../extracts/council/), the **Parliament** column into
[`extracts/parliament/`](../extracts/parliament/). Provision-by-provision institutional positions are in
[`data/positions.csv`](../data/positions.csv); working transcriptions — **verify against the authoritative
source before relying on them**.

## GDPR (Regulation (EU) 2016/679)

| Provision | Current law → Commission proposal (COM(2025) 837, Nov 2025) | Council text — ST 9547/26 baseline (May 2026; see ST 10729/26 delta above) | Parliament — committee opinions (provisional) |
|---|---|---|---|
| [**Personal data (Art 4(1))**](provisions/gdpr-art4-personal-data.md) | *Current:* "personal data" = information on an identified/identifiable person, identifiability judged by "all the means reasonably likely to be used" (Recital 26). **Commission** adds a relative/controller-centric clause — data is **not** personal for an entity that cannot itself identify the person, and does not become personal merely because a later recipient could. [Commission pt 1](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-1--article-4-definitions) | **Addition deleted** (point 1(a) struck) — Art 4(1) reverts to current law; the Commission's Art 41a implementing power is also dropped, replaced by a new Art 29a EDPB-opinion route. Likely cross-institutional consensus *not* to redefine. [ST 9547/26 pt 1](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-1--article-4-definitions) | No committee-opinion amendment. IMCO's **draft** deleted the relative/controller-centric clause ([draft Am 98](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-98)) — same direction as Council/EDPB — but that is not in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion), which leaves the GDPR untouched as outside IMCO's remit (no endorsement implied). JURI silent. |
| [**Scientific research (Art 4(38))**](provisions/gdpr-research-secondary-use.md) | *Current:* no statutory definition (only Recital 159). **Commission** adds Art 4(38) defining "scientific research", expressly stating it "does not exclude that the research may also aim to further a commercial interest." [Commission pt 1](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-1--article-4-definitions) | **Deleted in Feb (ST 6406), re-included & tightened in May** — research must be conducted "in an autonomous and independent manner", methodically and systematically, producing verifiable/transparent results; the explicit commercial-interest sentence is dropped. [ST 9547/26 pt 1](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-1--article-4-definitions) | No committee amendment on the GDPR definition; open. |
| [**Special categories in AI (Art 9(2)(k)/9(5))**](provisions/gdpr-art9-special-categories-ai.md) | *Current:* Art 9(1) bars special-category processing save the exhaustive Art 9(2)(a)–(j) derogations. **Commission** adds Art 9(2)(k) for incidental/residual special-category data in AI development/operation, under new Art 9(5) safeguards. [Commission pt 3](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-3--article-9-special-categories) | **Retained, tightened** — a sequenced duty (avoid collection → erase if detected → only if erasure is impossible/disproportionate apply technical/organisational protection: no further processing, outputs or disclosure), plus regular verification + documentation across the AI life cycle. [ST 9547/26 pt 3](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories) | No committee-opinion amendment. IMCO's **draft** deleted Art 9(2)(k) + 9(5) and recital 33 ([draft Am 100–101](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-100)) — stronger than Council ("AI privilege"); not in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion). |
| [**Biometric verification (Art 9(2)(l))**](provisions/gdpr-art9-special-categories-ai.md) | *Current:* no dedicated derogation for one-to-one biometric verification. **Commission** adds Art 9(2)(l) for biometric verification where the data and means are under the data subject's **sole control**. [Commission pt 3](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-3--article-9-special-categories) | **Retained with safeguards** — "one-to-one verification", means under sole control, plus a Union/Member-State legal-basis hook (Art 9(4)). [ST 9547/26 pt 3](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories) | No committee amendment; open. |
| [**Abusive requests (Art 12(5) & 57)**](provisions/gdpr-art12-57-abusive-requests.md) | *Current:* controllers/DPAs may charge or refuse "manifestly unfounded or excessive" requests, burden on the controller. **Commission** adds refusal where there are "reasonable grounds to believe" a request is made for a purpose **other than** data protection. [Commission pt 4](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-4--article-12-5-abusive-requests) | **Retained but narrowed** — refusal of Art 15 requests only where an "abusive intention" can be **demonstrated** by the controller "in the light of all the relevant circumstances"; Art 57 aligned for DPAs. [ST 9547/26 pt 4](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-4--article-12-5-abusive-requests) | No committee-opinion amendment. IMCO's **draft** removed the abuse-of-rights restriction and added an anti-circumvention / anti-dark-pattern duty (DMA Art 13-inspired) ([draft Am 103–107](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-103)) — opposite direction; not in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion). |
| [**Transparency exemptions (Art 13(4)/(5))**](provisions/gdpr-research-secondary-use.md) | *Current:* Art 13(4) drops the duty to inform only where the subject already has the info; no research-specific derogation for directly-collected data. **Commission** exempts a "clear and circumscribed", "not data-intensive" relationship and adds a new research derogation (Art 13(5)). [Commission pt 5](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-5--article-13-4-information-obligations) | **Retained, reworked** — exemption keyed to a "direct and clearly circumscribed relationship" and an activity "not likely to result in a high risk" (replacing "not data-intensive"), with explicit carve-outs; the Art 13(5) research derogation kept for same-controller processing. [ST 9547/26 pt 5](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-5--article-13-4-information-obligations) | No operative amendment; the IMCO **draft**'s recital 44 tightening ("strictly necessary & proportionate" / "explicitly requested" — [draft Am 21](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-21)) is not in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion). |
| [**Automated decisions (Art 22)**](provisions/gdpr-art22-automated-decisions.md) | *Current:* a right not to be subject to solely-automated decisions, save (a) contract, (b) law, (c) explicit consent. **Commission** rewrites Art 22 to a more permissive form and adds that (a) applies "regardless of whether the decision could be taken otherwise than by solely automated means" (Recital 38). [Commission pt 7](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-7--article-22-automated-decisions) | **Largely restored to current GDPR** — the right-based framing kept; the "regardless of whether…" clause and supporting Recital 38 deleted. De-escalated. [ST 9547/26 pt 7](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-7--article-22-automated-decisions) | No committee amendment; likely to back the Council de-escalation. |
| [**Pseudonymisation & by-design (Art 29a, Art 25)**](provisions/gdpr-pseudonymisation-by-design.md) | *Current:* no Art 29a; identifiability judged by "all means reasonably likely to be used"; Art 25 by-design binds the controller. **Commission** adds Art 41a giving the **Commission** implementing power to set when pseudonymised data is no longer personal for certain entities (8-week EDPB opinion). [Commission pt 10](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-10--article-29a-pseudonymisation) | **Art 41a deleted, replaced by new Art 29a** — an **EDPB opinion** (Art 64(2)) sets the pseudonymisation/anonymisation criteria; Art 25 by-design extended to bind "the controller **and the processor**". [ST 9547/26 pt 10](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-10--article-29a-pseudonymisation) | No committee-opinion amendment. IMCO's **draft** deleted the Commission's Art 41a power ([draft Am 111](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-111)) — DPA/EDPB competence, aligning with Council; not in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion). |
| [**Breach notification (Art 33)**](provisions/gdpr-art33-breach-notification.md) | *Current GDPR:* notify the DPA within **72h** unless the breach is "unlikely to result in a risk". **The Commission already moves to 96h + a high-risk-only threshold**, routed through the EU single-entry point (Art 23a NIS2). [Commission pt 8](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-8--article-33-breach-notification) | **96h / high-risk-only kept** (a Commission change, **not** the Council's). Council switches routing to the **national entry point** (Art 23b), adds an interim direct-notification fallback (new Art 33(1a)), and extends the switch-over **24 → 30 months**; the EDPB establishes the template + high-risk lists. [ST 9547/26 pt 8](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-8--article-33-breach-notification) | No committee-opinion amendment. IMCO's **draft** had the EDPB publish the template and added a non-regression safeguard on the single entry point ([draft Am 108–110](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-108)); not in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion). |
| [**DPIA lists (Art 35)**](provisions/gdpr-art35-dpia.md) | *Current:* each DPA sets and publishes its **own national** DPIA "blacklist/whitelist". **Commission** moves these to one EU-level set, with the **EDPB** proposing and the **Commission adopting** them by implementing act. [Commission pt 9](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-9--article-35-dpia-lists) | **Power moved to the EDPB** — the Board "establishes and makes public" the DPIA lists + a common template/methodology (a single EU set); the Commission may still adopt the *template* by implementing act. [ST 9547/26 pt 9](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-9--article-35-dpia-lists) | No committee amendment; likely support for the EDPB-led list. |
| [**EDPB tasks, consistency & DPO contact (Arts 64, 70, 37(7))**](provisions/gdpr-edpb-governance.md) | *Current:* Art 64 consistency mechanism; Art 70 EDPB tasks; Art 37(7) requires publishing the DPO's contact details **and** communicating them to the DPA. **Commission** has the EDPB "prepare and transmit a proposal" for the DPIA/breach instruments (for Commission adoption). [Commission pts 12–14](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#points-1214--articles-64--70-edpb-tasks-and-consistency) | **EDPB-empowering** — wording shifts to the EDPB "**establishes**" the lists/templates; new tasks (Art 32 security guidance; the Art 29a pseudonymisation opinion); and Art 37(7) is simplified (the duty to notify the DPA of the DPO is dropped). [ST 9547/26 pts 12–14](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#points-1214--articles-64--70-edpb-tasks-and-consistency) | No committee-opinion amendment. IMCO's **draft** had the EDPB publish templates/lists and extended DPA powers + fines to browser/software providers re Art 88b ([draft Am 108–109](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-108), [draft Am 112–114](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-112)); not in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion). |
| [**Machine-readable consent signals (Art 88b)**](provisions/gdpr-art88a-88b-cookies.md) | *Current:* no such duty. **Commission** adds Art 88b: controllers must honour automated, machine-readable consent/refusal/withdrawal signals, and browser/OS providers must offer the technical means (media-service exemption). [Commission pt 15](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-15--articles-88-machine-readable-consent) | **Retained** (renumbered after Art 88a's deletion; final number unsettled) — browser/OS technical-means duty kept, staged (signals after 24 months; browser/OS duty after 48 months). Live battleground. [ST 9547/26 pt 15](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md#point-15--articles-88-machine-readable-consent) | No committee-opinion amendment. IMCO's **draft** strengthened it — tech-neutral "software to access online interfaces", no SME carve-out, 48 → 18 months, anti-dark-pattern + third-party-software duties ([draft Am 117–120](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-117)), opposite to FR/industry deletion; not in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion). |
| [**AI legitimate interest (Art 88c)**](provisions/gdpr-art88c-ai-legitimate-interest.md) | *Current:* no AI-specific basis (ordinary Art 6(1)(f) balancing + EDPB Opinion 28/2024). **Commission** adds a standalone Art 88c making AI development/operation a legitimate interest, plus recitals 30 & 31. [Commission pt 15](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-15--articles-88-machine-readable-consent) | **Deleted** — recitals 30 & 31 also deleted; the reading survives only in **interpretive recital 33a**. Net effect today: rely on ordinary Art 6(1)(f) + Opinion 28/2024, not on Art 88c. [ST 9547/26 recital 33a](../extracts/council/ST-9547-2026_recitals.md#recital-33a-ai-legitimate-interest) | No committee-opinion amendment. IMCO's **draft** deleted Art 88c + recitals 30/31 ([draft Am 121](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-121)) — same as Council; not in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion). |

## ePrivacy (Directive 2002/58/EC)

| Provision | Current law → Commission proposal (COM(2025) 837, Nov 2025) | Council text — ST 9547/26 baseline (May 2026; see ST 10729/26 delta above) | Parliament — committee opinions (provisional) |
|---|---|---|---|
| [**Cookies / terminal-equipment consent (Art 88a / ePrivacy Art 5(3))**](provisions/gdpr-art88a-88b-cookies.md) | *Current:* consent for storing/accessing terminal-equipment data lives in **ePrivacy Art 5(3)**. **Commission** moves the cookie-consent rule **into the GDPR** (new Art 88a) — consent-exempt purposes (transmission, requested service, first-party audience measurement, security), one-click refusal, **6-month no-repeat**. [Commission pt 15](../extracts/commission/COM-2025-837_gdpr-art3-amendments.md#point-15--articles-88-machine-readable-consent) | **Art 88a deleted** — consent **kept in ePrivacy Art 5(3)** (amended by Omnibus Art 5), carrying the exempt-purpose list, single-click refusal and the 6-month no-repeat, with the GDPR supervisory authority as enforcer. [ST 9547/26 ePrivacy Art 5(3)](../extracts/council/ST-9547-2026_eprivacy-art5.md#article-5-3-terminal-equipment-consent) | No committee-opinion amendment. IMCO's **draft** capped gatekeeper re-prompts to once/yr, voided consent re-requested in the no-repeat window ([draft Am 115–116](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-115)) and opposed deleting ePrivacy Art 4 ([draft Am 122](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-122)); none is in the [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion). |

## Cyber incident-reporting (NIS2 et al.)

| Provision | Current law → Commission proposal (COM(2025) 837, Nov 2025) | Council text — ST 9547/26 baseline (May 2026; see ST 10729/26 delta above) | Parliament — committee opinions (provisional) |
|---|---|---|---|
| [**Single-entry point for incident reporting**](provisions/cyber-single-entry-point.md) | *Current:* separate incident-reporting channels and deadlines under NIS2 (Art 23), DORA (Art 19), CER (Art 15), eIDAS and GDPR (Art 33). **Commission** adds NIS2 Arts 23a–23d: an ENISA information point + Member-State national entry points ("report once, share many"); application 18 months (extendable to 24). [Commission Art 6](../extracts/commission/COM-2025-837_cyber-art6-9.md#article-6--amendments-to-the-nis2-directive-eu-20222555) | **Retained** — ENISA's information point (Art 23a) *identifies* applicable obligations and redirects (it stores nothing); **Member States** build interoperable national entry points (Art 23b) that actually receive reports; reporting switch-over **24 → 30 months**. [ST 9547/26 Art 6](../extracts/council/ST-9547-2026_cyber-art6-9.md#article-6--amendments-to-the-nis2-directive-eu-20222555) | Broadly supported. **IMCO's adopted opinion** amends the NIS2 side: Art 14a guidance ([Am 106](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-106)), electronic confirmation of submission ([Am 107](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-107)), a single notification that "shall be used" (Commission: "can be used") for the other reporting obligations ([Am 108](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-108)), common notification template by implementing act ([Am 109](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-109)). Its draft's GDPR-side non-regression safeguard ([draft Am 110](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-110)) was not carried over. JURI: no amendment on Articles 6–9. |

## Repeals & final provisions (Omnibus Arts 10–11)

| Provision | Current law → Commission proposal (COM(2025) 837, Nov 2025) | Council text — ST 9547/26 baseline (May 2026; see ST 10729/26 delta above) | Parliament — committee opinions (provisional) |
|---|---|---|---|
| [**Repeals — P2B + DGA/FFNPD/Open Data**](provisions/final-repeals-p2b.md) | *Current:* P2B (2019/1150), DGA (2022/868), FFNPD (2018/1807) and the Open Data Directive (2019/1024) are in force as standalone instruments. **Commission** **repeals P2B outright** (with a derogation keeping some articles to **31 Dec 2032**) and folds DGA/FFNPD/Open Data into the **Data Act**. [Commission Art 10](../extracts/commission/COM-2025-837_final-art10-11.md#article-10-amendments-repeals-transitory) | **P2B not repealed — partially amended**: only Arts 2(11)/2(12), 6, 8–10, 12–14 and 16–18 deleted; the 2032 derogation is **struck out**. DGA/FFNPD/Open-Data repeals proceed (correlation via Annex I). Application dates still bracketed. [ST 9547/26 Art 10](../extracts/council/ST-9547-2026_final-art10-11.md#article-10-amendments-repeals-transitory) | **The adopted JURI *and* IMCO opinions strike the P2B repeal** ([JURI Am 11](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-11) / [68–69](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-68) · [IMCO Am 23](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-23) / [112–113](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-112)); IMCO adds a new Art 9a rewriting the P2B review clause ([Am 110](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-110)). Both amend the data-intermediation rules moved into the Data Act. See the data-acquis section below. |

## Data acquis (Data Act 2023/2854 / DGA) — Parliament committee focus

The Commission→Council **Data Act / DGA** diff (smart contracts, cloud-switching, B2G access, trade secrets,
data intermediation, data altruism) is detailed on the
[Data Act instrument page](instruments/data-act-2023-2854.md) and the
[repealed-instruments page](instruments/repealed.md). It is broken out here because **this is where the two
Parliament committee opinions concentrate their amendments** — the adopted JURI opinion (69 amdts) is
*entirely* on this strand plus the P2B repeal, and the adopted IMCO opinion (113 amdts) has 81 of them on the Data Act.
Both push back on much of the deregulation, **less sweepingly than their June drafts** (numbers below are the
adopted ones):

- **Smart contracts (Data Act Art 36)** — both **keep** Art 36, but no longer by simply rejecting its
  deletion: JURI limits it to smart contracts for the automated execution of data-sharing agreements with an
  identifiable responsible person
  ([JURI Am 35](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-35); recital 16 struck,
  [Am 6](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-6)); IMCO amends its essential
  requirements ([IMCO Am 61](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-61); recital
  16, [Am 15](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-15)).
- **Cloud switching** — JURI strikes the new Art 31(1a) only
  ([JURI Am 34](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-34); its draft struck
  (1a) and (1b)); IMCO **amends** (1a)/(1b) instead of striking the whole point as its draft did
  ([IMCO Am 56–60](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-56)).
- **Data-intermediation neutrality + registration (DGA)** — JURI keeps registration **mandatory**, with a
  notification duty ([JURI Am 47–51](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-47);
  the 'voluntary registration' subject-matter point is struck,
  [Am 12](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-12)) and tightens the
  neutrality/safeguard requirements
  ([Am 36–46](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-36)); IMCO rewrites the
  definition, excluding very large online platforms and gatekeepers
  ([IMCO Am 30](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-30)), takes "voluntary"
  out of the registration subject-matter points
  ([Am 25–26](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-25)) and adds 'data expert
  representatives' ([Am 33](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-33),
  [Am 77](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-77)).
- **B2G public-interest access** — JURI keeps Data Act Arts 14–15
  ([JURI Am 28](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-28)) and amends Art 15a
  ([Am 29–31](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-29)), but its draft's new
  Art 15b on requests outside emergencies **was dropped**; IMCO amends Art 15a
  ([IMCO Am 45–47](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-45)).
- **Trade secrets** — JURI rewrites Data Act Arts 4(8)/5(11): good-faith negotiation on confidentiality
  measures and a reasoned, case-by-case refusal open to review
  ([JURI Am 26–27](../extracts/parliament/JURI-AD-789142_committee-opinion.md#amendment-26)); IMCO now
  **keeps** the Commission's refusal ground with added conditions
  ([IMCO Am 38–41](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-38),
  [43–44](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-43)), where its draft struck
  it.
- **Open-data re-use charges** — IMCO amends the Commission's recitals 25–26 on special re-use conditions and
  higher charges for very large enterprises: very large online platforms are named too, and charges must be
  "proportionate, predictable" and based on "objective and transparent criteria"
  ([IMCO Am 18–19](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-18)). (The
  higher-charges idea is the Commission's own text, not an IMCO addition.)
- **P2B repeal** — both adopted opinions **strike** it (see the repeals row above); IMCO adds a new Art 9a
  rewriting the P2B review clause
  ([IMCO Am 110](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-110)).

These are adopted committee-**for-opinion** texts — input for the lead committees, not Parliament's position
(draft → adopted comparisons:
[JURI](../extracts/parliament/JURI-AD-789142_committee-opinion.md#what-changed-against-the-draft-opinion),
[IMCO](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#what-changed-against-the-draft-opinion)).
The lead joint ITRE/LIBE draft report (PE786.818) is not integrated on this page; the lead committee vote has
not happened.

## EUDPR mirror (Regulation (EU) 2018/1725)

| Provision | Current law → Commission proposal (COM(2025) 837, Nov 2025) | Council text — ST 9547/26 baseline (May 2026; see ST 10729/26 delta above) | Parliament — committee opinions (provisional) |
|---|---|---|---|
| [**EUDPR mirror (Omnibus Art 4)**](provisions/eudpr-mirror.md) | *Current:* Reg 2018/1725 mirrors the GDPR for the EU institutions (the **EDPS** supervises). **Commission** proposes a point-for-point EUDPR mirror of all the GDPR (Art 3) changes — definitions, Art 9(2)(k)/(l), Art 24 ADM, Art 34(1) breach (96h, to the EDPS), terminal-equipment processing, DPIA and pseudonymisation alignment. [Commission EUDPR Art 4](../extracts/commission/COM-2025-837_eudpr-art4.md#point-1--article-3-definitions) | **Operative article dropped** — ST 9547/26 references the EUDPR only in the **recitals**, deferring alignment to a later exercise (recital 43). This opens a temporary GDPR/EUDPR coherence gap that the ECB and EDPB–EDPS want closed; the mirror would later inherit the Council's GDPR outcomes. [Council GDPR track](../extracts/council/ST-9547-2026_gdpr-art3-amendments.md) | No committee-opinion amendment (Omnibus Art 4 not addressed by the adopted JURI/IMCO opinions; IMCO leaves the EUDPR untouched as outside its remit, no endorsement implied); open. |

---

*This is the full table. The headline subset lives in [`STATUS.md`](../STATUS.md#what-changed-in-the-latest-text-vs-earlier-reporting).
For the same GDPR material re-cut **per article, from a controller's desk** — today's obligation, the practical
effect and whether it is settled — see [`docs/gdpr-delta.md`](gdpr-delta.md).
Format spec: [`docs/reporting-standard.md`](reporting-standard.md). Extracts are working transcriptions — verify
against the authoritative source ([`sources/`](../sources/)) before relying on them.*
