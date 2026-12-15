# Fault lines — what will dominate the trilogue

Five issues concentrate the disagreement. On the first four, the Council (now **ST 10729/26**, the 22 June
negotiating mandate) has already moved away from the Commission; the Parliament looks set to push further —
and the first **committee-for-opinion texts now bear this out** (the **IMCO draft opinion**, PE789.877, opines
across the GDPR strand; **JURI**, PE789.142, is data-acquis-only). The **fifth** is new: a late, untested
**third-country tax-data-transfer (FATCA) derogation** the Council mandate itself adds. These positions are
**provisional**: the lead **joint ITRE/LIBE draft report is still pending**. Civil-society tracking
corroborates the direction of travel: noyb's **[gdpr-omnibus.eu](https://gdpr-omnibus.eu/)** ranking
(12 Oct 2026) of the 1,000+ tabled EP amendments scores **S&D / Greens / The Left / Renew** net-positive on
privacy and the **EPP** (esp. Axel Voss) by far the most negative — an advocacy scoring, not primary text
(see [`stakeholders.md`](stakeholders.md)). Detailed per-provision pages are
in [`provisions/`](provisions/).

## 1. The concept of personal data and pseudonymisation
- **Commission:** relative/controller-centric clause in Art 4(1); Commission implementing power on
  pseudonymisation (proposed Art 41a).
- **Council:** **both deleted.** Art 4(1) untouched; pseudonymisation handled by an **EDPB opinion**
  mandate (new Art 29a) and EDPB guidelines under Art 70.
  - ▸ **Reported new angle — leaked ST 12535/26 (3 Sep 2026, Irish Presidency; not on the public register).**
    Per the leak (noyb, 21 Sep; EDRi open letter, 24 Sep), the Irish Presidency adds a **new Article 25a** on
    pseudonymisation reportedly shifting to an **"insignificant likelihood" of identification** standard tracking a
    2025 CJEU ruling. EDRi warns it **blurs the anonymous/pseudonymised line** — the same dataset could have a
    variable legal status depending on who holds it (see [`stakeholders.md`](stakeholders.md)). **Now verified
    against the text (ST 12535/26 transcribed 14 Dec 2026):** Art 29a is renumbered **Art 25a** and rewritten —
    pseudonymised data *"shall not be considered personal data for a person if that person is unable to identify
    the natural person"*, and a person *"is not identifiable where the likelihood of identification is
    insignificant in practice"* — [operative text](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-10--article-25a-pseudonymisation).
- **Council — negotiating mandate (ST 14756/26, 22 Oct 2026):** Art 4(1) stays untouched and Art 41a stays deleted. The
  pseudonymisation article is now **Art 25a** and is a rule, not only a request for an opinion: pseudonymised
  data *"shall not be considered personal data for third party if that third party is unable to identify"* the
  person; passing the data on to someone who can identify is processing; for the controller and its processor
  the data always stay personal. The "insignificant in practice" wording of ST 12535/26 has moved out of the
  article into recital 27b. The EDPB opinion (Art 64(2)) is kept —
  [Art 25a](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-10--article-25a-pseudonymisation) · [recitals 27a–27b](../extracts/council/ST-14756-2026_recitals.md#recital-27a--27b-pseudonymisation).
- **EDPB–EDPS:** strongly oppose any redefinition as inconsistent with CJEU case law, and would delete
  the Art 41a implementing-act power
  ([digest](advisory/edpb-edps-jo-2-2026.md#personal-data)).
- **Parliament (committee opinions, provisional):** **Update — adopted opinion (10 Nov 2026):** none of this survived. IMCO's
  [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#short-justification) has **no GDPR or
  ePrivacy amendment** — outside its remit, expressly without endorsing the Commission text. What follows is
  the rapporteur's **draft** line (8 Jun), kept for the record. **IMCO** lined up with the Council/EDPB — it deleted
  the Art 4(1) redefinition ([Am 98](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-98))
  and the Commission's Art 41a pseudonymisation power
  ([Am 111](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-111)). JURI silent
  (data-acquis only); joint ITRE/LIBE report pending.
- **Civil society (EDRi, 10 Dec 2026):** warns the pro-pseudonymisation drift feeds a wider push to
  treat **privacy-enhancing technologies (PETs) as a legal shortcut** — *"a technical safeguard for a
  legal advantage"* — and insists PETs cannot establish necessity, lawful basis or fairness:
  *"A company cannot – and should not – encrypt its way out of the GDPR"*. It reads the **21 Oct 2026
  Council position** as encouraging PETs and adding an ePrivacy clause for a 12-month Commission review
  of PET efficacy — **confirmed in the mandate ST 14756/26**: a Commission report on privacy-enhancing
  technologies *"no later than [12 months after the adoption of this Regulation]"*
  ([ePrivacy Art 18](../extracts/council/ST-14756-2026_eprivacy-art5.md#point-2c--article-18-review-report)). See
  [`stakeholders.md`](stakeholders.md).
- **Why it matters:** the redefinition would have taken whole categories of data outside the GDPR for
  some actors. Its deletion is the single biggest substantive retreat in the Council text.
- **Member States (WK 3736/26):** FR and PL both welcome the deletion; FR wants a *binding* EDPB opinion
  on pseudonymisation, while PL **opposes deleting Art 41a** and wants any guidance to leave Art 4(1)
  untouched. See [`member-state-positions.md`](member-state-positions.md).
- **Civil society (EDRi, 4 Nov 2026):** reacting to the Council's **21 Oct agreed position**, EDRi
  **welcomes** the Art 4(1)/Art 41a deletions but **opposes a new Art 25a** that (on EDRi's reading of the
  not-yet-transcribed text) would treat **pseudonymised data as non-personal for third parties** unable to
  re-identify, against the CJEU's contextual, case-by-case test; it asks MEPs to **reject Art 25a**. See
  [`stakeholders.md`](stakeholders.md) (hedged pending the primary text).
- → [`provisions/gdpr-art4-personal-data.md`](provisions/gdpr-art4-personal-data.md),
  [`provisions/gdpr-pseudonymisation-by-design.md`](provisions/gdpr-pseudonymisation-by-design.md)

## 2. Legitimate interest for AI development and the sensitive-data carve-out
- **Commission:** standalone Art 88c making AI development/operation a legitimate interest under
  Art 6(1)(f); recitals 30/31 on the balancing test; Art 9(2)(k)+9(5) derogation for incidental
  special-category data.
- **Council:** **Art 88c deleted; recitals 30 & 31 deleted.** The AI Art 6(1)(f) reading survives
  only in **recital 33a**. Art 9(2)(k)/9(5) **retained but tightened** (avoid → erase → safeguard,
  with documentation across the AI life cycle).
  - ▸ **Reported reversal — leaked ST 12535/26 (3 Sep 2026, Irish Presidency; not on the public register).**
    Per the text noyb published on 21 Sep 2026, the Irish Presidency **re-adds a standalone AI legitimate-interest
    ground, renumbered Article 88 bis**, backed by a recital ("processing … for the development and operation of
    AI *may be regarded as* … a legitimate interest") — reportedly **stripped** of the Commission's unconditional
    objection/opt-out right, data-minimisation safeguards, enhanced transparency and child-specific protections.
    That would **reverse the June deletion** and is what noyb calls *"digital expropriation"* (see
    [`stakeholders.md`](stakeholders.md)). **Now verified against the text (ST 12535/26 transcribed 14 Dec
    2026):** a three-paragraph **Article 88 bis** is in the operative part — processing for AI development and
    operation *"may be carried out for a legitimate interest … in accordance with Article 6(1)(f)"*, the
    controller must still choose a lawful ground, and "appropriate technical and organisational measures and
    safeguards" apply; the Commission's enumerated safeguards and unconditional right to object stay struck —
    [operative text](../extracts/council/ST-12535-2026_gdpr-art3-amendments.md#point-15--article-88-bis-ai-processing).
- **Council — negotiating mandate (ST 14756/26, 22 Oct 2026):** an operative **Art 88 bis** — processing for AI development and
  operation *"may be carried out for a legitimate interest … in accordance with Article 6(1)(f)"*; the controller
  must choose an appropriate ground; safeguards include the ordinary Art 21 right to object. Recital 33a: AI
  *"does not in itself constitute a legitimate interest"*. Art 9(2)(k) is kept, limited to *"incidental processing
  of residual data, where not intended by the controller"* —
  [Art 88 bis](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-15--article-88-bis-ai-processing) · [Art 9](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories) · [recital 33a](../extracts/council/ST-14756-2026_recitals.md#recital-33a-ai-legitimate-interest).
- **EDPB–EDPS:** the standalone article is unnecessary (Opinion 28/2024 already covers AI LI); they would
  bound the Art 9(2)(k) carve-out to *incidental and residual* processing
  ([digest](advisory/edpb-edps-jo-2-2026.md#ai-legitimate-interest)).
- **Parliament (committee opinions, provisional):** **Update — adopted opinion (10 Nov 2026):** none of this survived. IMCO's
  [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#short-justification) has **no GDPR or
  ePrivacy amendment** — outside its remit, expressly without endorsing the Commission text. What follows is
  the rapporteur's **draft** line (8 Jun), kept for the record. **IMCO went further than the Council** — it deleted
  the standalone Art 88c and recitals 30/31
  ([Am 121](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-121)) *and* deletes the
  Art 9(2)(k)/9(5) special-category carve-out and recital 33
  ([Am 100–101](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-100)) as an "AI
  privilege". JURI silent; joint ITRE/LIBE report pending.
- **Civil society (EDRi, 4 Nov 2026):** EDRi reads the Council's **21 Oct agreed position** as **retaining a
  standalone Art 88bis** AI legitimate-interest provision (the Commission's Art 88c) and the **Art 9(2)(k)**
  sensitive-data carve-out, and asks MEPs to **delete both**. *Confirmed against the primary text:
  the mandate **ST 14756/26** has an operative **Art 88 bis** ([text](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-15--article-88-bis-ai-processing))
  and keeps Art 9(2)(k) ([text](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-3--article-9-special-categories)). The 22 Jun
  ST 10729/26 had deleted the article; it came back in ST 12535/26 (3 Sep)* (see [`stakeholders.md`](stakeholders.md)).
- **Civil society:** a joint **People vs Big Tech / noyb / EDRi / ekō** campaign (petition + 6-country
  YouGov poll, **2 Dec 2026**) urges MEPs to **reject Art 88c** outright — polling **73–87%** of Europeans
  opposed to AI training on their personal data without prior consent (even with a later opt-out), and
  **52–72%** distrustful of Big Tech to protect that data. This aligns civil society with the deletions tabled in Parliament
  (IMCO draft opinion; Greens/Left/Renew amendments) and sits **against** the industry lobby push to keep the AI legitimate-interest ground
  (see [`stakeholders.md`](stakeholders.md)).
- → [`provisions/gdpr-art88c-ai-legitimate-interest.md`](provisions/gdpr-art88c-ai-legitimate-interest.md),
  [`provisions/gdpr-art9-special-categories-ai.md`](provisions/gdpr-art9-special-categories-ai.md)

## 3. Cookies / terminal-equipment consent
- **Commission:** move the consent rule out of ePrivacy and into the GDPR (Art 88a), with a list of
  consent-exempt purposes, a 6-month no-repeat rule, and machine-readable consent signals (Art 88b).
- **Council:** **GDPR Art 88a deleted** — the consent rule is **kept in the ePrivacy Directive**
  (amended Art 5(3)), carrying the exempt-purpose list and the 6-month rule; the machine-readable
  signal article (Art 88b) was **retained** in the GDPR (renumbered). This aligns with Poland's
  position (WK 3736/26) that terminal-equipment rules belong in ePrivacy. **France** went further,
  arguing cookie consent is a *technical operation, not data processing*, and demanding the relaxations
  be made in ePrivacy Art 5(3) and that **Art 88b be deleted** (see [`member-state-positions.md`](member-state-positions.md)).
  - ▸ **Update — ST 10729/26 (22 Jun):** **Article 88b is now also DELETED.** The standalone automated/
    centralised machine-readable consent-signal duty is dropped — moving the Council toward France/industry and
    *against* IMCO and EDRi — after Coreper (8 Jun) flagged the centralised consent signal and its **absence of
    impact assessment** (NOTE ¶8). The cookie regime now lives entirely in the amended ePrivacy Art 5(3).
    See [GDPR extract, point 15](../extracts/council/ST-10729-2026_gdpr-art3-amendments.md#point-15--articles-88-cookies-ai-li).
  - ▸ **Reported continuation + new exemption — leaked ST 12535/26 (3 Sep 2026, Irish Presidency; not on the
    public register).** Per the leak (noyb, 21 Sep; EDRi, 24 Sep), the Irish text **deletes both Art 88a and
    Art 88b** (device-access consent stays in ePrivacy; the browser/OS machine-readable-signal recital is deleted)
    and **adds a new contextual-advertising consent exemption** — ad *measurement* "based solely on the immediate
    content displayed during an individual visit to a single web page", without profiling or retention. The Art 88b
    deletion continues the ST 10729/26 line **against** IMCO/EDRi/noyb; the ad-measurement carve-out is new.
    **Now verified against the text (ST 12535/26 transcribed 14 Dec 2026):** Arts 88a/88b stay struck and
    ePrivacy Art 5(3) gains a new point (f) for contextual-advertising measurement plus a recast media
    audience-measurement point (d) — [operative text](../extracts/council/ST-12535-2026_eprivacy-art5.md#article-5-3-terminal-equipment-consent).
- **Council — negotiating mandate (ST 14756/26, 22 Oct 2026):** Arts 88a and 88b both stay deleted; the rule stays in
  **ePrivacy Art 5(3)**: consent, plus **six consent-free purposes** (now including media audience measurement
  and contextual-advertising measurement), single-click refusal *"or equivalent means"*, no new request for
  *"at least four months"* (was six). No automated consent signal —
  [ePrivacy Art 5(3)](../extracts/council/ST-14756-2026_eprivacy-art5.md#article-5-3-terminal-equipment-consent) · [recital 44g](../extracts/council/ST-14756-2026_recitals.md#recital-44g--contextual-advertising-measurement).
- **Parliament (committee opinions, provisional):** **Update — adopted opinion (10 Nov 2026):** none of this survived. IMCO's
  [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#short-justification) has **no GDPR or
  ePrivacy amendment** — outside its remit, expressly without endorsing the Commission text. What follows is
  the rapporteur's **draft** line (8 Jun), kept for the record. **IMCO sat opposite France/industry on Art 88b** — it
  **strengthens and broadens** the machine-readable-signal duty (tech-neutral "software to access online
  interfaces", drops the SME carve-out, accelerates the browser/OS duty 48 → 18 months, adds anti-dark-
  pattern + third-party-software duties)
  ([Am 117–120](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-117)), caps gatekeeper
  consent re-prompts ([Am 115–116](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-115)),
  and opposes deleting ePrivacy Art 4
  ([Am 122](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-122)). JURI silent; joint
  ITRE/LIBE report pending.
- **Civil society:** **EDRi** publicly **welcomes** the Art 88b machine-readable signal — in a
  18 Jun 2026 ePrivacy/cookies explainer leaflet it frames machine-readable privacy-preference
  communication as a route out of consent fatigue ("rights respected by design"), and **reiterated
  this on 16 Jul 2026** ([*"The Digital Omnibus is going on summer break. Your rights are not."*](https://edri.org/our-work/the-digital-omnibus-is-going-on-summer-break-your-rights-are-not/)),
  backing a **binding privacy signal** — a single browser/device opt-out — over cookie banners;
  it **restated the binding-privacy-signal preference again on 16 Nov 2026** as its one example of *good*
  simplification in its [*"1,840 amendments"*](https://edri.org/our-work/1840-amendments-one-basic-question-will-the-data-omnibus-simplify-eu-digital-rules-or-weaken-peoples-rights/)
  analysis of the EP tabling (see [`stakeholders.md`](stakeholders.md)). **noyb (Schrems)**
  went public on 23 Jun 2026 (*"EU Member States (and Google) suddenly want to keep cookie
  banners!"*) defending Art 88b on the same side. On *this* article, civil society thus sits
  **opposite** industry and France, who want Art 88b deleted (see [`stakeholders.md`](stakeholders.md)).
  On **22 Jul 2026** this front **formalised into a joint campaign — #KillTheCookieBanner**
  ([killthecookiebanner.eu](https://killthecookiebanner.eu/)), co-led by noyb, EDRi, BEUC, Check My Ads,
  Liberties, EFF and ICCL (+ Stichting Data Bescherming Nederland, ApTI, Homo Digitalis, Digihumanism and
  the Sustainable Computing Lab), backing the once-set browser/device signal while **disclaiming the rest**
  of the Omnibus (see [`stakeholders.md`](stakeholders.md)).
  noyb/Politico further report **Germany and Poland** joining France in pressing to **delete Art 88b**
  in a **newer 18-June Council paper** — wider than the WK 3736/26 record below — but the underlying
  ST compromise text is **not yet on the public register**, so this stays a hedged stakeholder report
  pending the text (Council position tracked via the imminent Coreper II step).
- **Supervisory authority (Germany):** the **BfDI** (German Federal Data Protection Commissioner)
  published a **Datenbarometer cookie report (12 Aug 2026)** urging co-legislators to **use the Digital
  Omnibus to anchor legally binding, once-set consent signals and recognised consent-managers** — the
  **substance of Art 88b** — citing Germany's Einwilligungsverwaltungsverordnung as a model. This puts
  the German **DPA opposite the German _government_**, on the pro-signal side with IMCO, EDRi/noyb and
  German civil society (see [`stakeholders.md`](stakeholders.md#regulators)). *(The report does not cite
  "Art 88b" by number; the mapping is this repo's.)*
  **Update — EDRi, 4 Nov 2026** (reacting to the **21 Oct agreed Council position**): EDRi reiterates the call
  to **restore a legally binding, machine-readable privacy signal** over cookie banners, and — on its reading
  of the not-yet-transcribed text — reports the Council **keeps device-access rules in ePrivacy** (welcome)
  but **adds consent exemptions for audience measurement and contextual-advertising measurement** and lets
  companies **re-prompt for consent after four months**, which it opposes (single-query contextual ads can
  reveal sensitive interests) (see [`stakeholders.md`](stakeholders.md); hedged pending the primary text).
- **Why it matters:** conceptually decisive for where the cookie regime lives and which authority
  enforces it; industry wants the machine-readable signal article deleted as "consent chaos".
- → [`provisions/gdpr-art88a-88b-cookies.md`](provisions/gdpr-art88a-88b-cookies.md),
  [`instruments/eprivacy-2002-58.md`](instruments/eprivacy-2002-58.md)

## 4. Restricting data-subject access rights (abuse of rights)
- **Commission:** controllers may refuse where there are reasonable grounds to believe a request is
  made for a purpose other than data protection.
- **Council:** **retained but reformulated** — an **"abusive intention"** must be demonstrated, with
  the controller bearing the burden.
- **Council — negotiating mandate (ST 14756/26, 22 Oct 2026):** the "abusive intention" ground is again limited to **access requests
  under Art 15** (ST 10729/26 had applied it to all requests); the controller bears the burden of showing it —
  [Art 12(5)](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-4--article-12-5-abusive-requests) · [recital 35](../extracts/council/ST-14756-2026_recitals.md#recital-35--abusive-requests).
- **EDPB–EDPS:** object to tying "abuse" to the *purpose* of the access request (link it to an *abusive
  intention* instead) and want Art 12(5) kept mirrored in Art 57(4)
  ([digest](advisory/edpb-edps-jo-2-2026.md#access-requests)); noyb's empirical "reality check" found
  83.5% of access requests already go unanswered or are answered incompletely.
- **Parliament (committee opinions, provisional):** **Update — adopted opinion (10 Nov 2026):** none of this survived. IMCO's
  [adopted opinion](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#short-justification) has **no GDPR or
  ePrivacy amendment** — outside its remit, expressly without endorsing the Commission text. What follows is
  the rapporteur's **draft** line (8 Jun), kept for the record. **IMCO pushed the opposite way to the Commission/
  Council** — it removes the abuse-of-rights restriction entirely (deletes the added ground, the fee and
  refusal options and the burden clause) and adds an anti-circumvention / anti-dark-pattern duty inspired
  by DMA Art 13 ([Am 103–107](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-103)).
  JURI silent; joint ITRE/LIBE report pending.
- **Member States (WK 3736/26):** PL welcomes the burden resting on the controller but wants "abusive
  intention" read restrictively; FR wants the ground to also catch circumvention of procedures with
  their own access rules. See [`member-state-positions.md`](member-state-positions.md).
- **Civil society (EDRi, 4 Nov 2026):** on the **21 Oct agreed position**, EDRi warns the Council gives
  controllers **more room to reject or charge for "abusive" requests** ("access rights are often the only way
  to uncover unlawful surveillance") and adds a new **Art 13 transparency** exemption for low-risk processing;
  it asks MEPs to **preserve meaningful access, transparency and automated-decision safeguards**. See
  [`stakeholders.md`](stakeholders.md) (hedged pending the primary text).
- → [`provisions/gdpr-art12-57-abusive-requests.md`](provisions/gdpr-art12-57-abusive-requests.md)

<a id="5-third-country-tax-data-transfers-fatca--new-in-the-negotiating-mandate"></a>
## 5. Third-country tax-data transfers (FATCA) — added in ST 10729/26, reduced to a recital in the mandate
- **Commission:** silent — the proposal did **not** touch GDPR Chapter V or Article 49.
- **Council (ST 10729/26):** **adds** a derogation pathway — a "slight amendment" to **Article 49(1)(d)/(4)**
  plus interpretive **recital 40b** — characterising **periodic/automated transfers of personal data to third
  countries for tax cooperation** (FATCA-style) as falling within the Art 49(1)(d) **public-interest**
  derogation. Added at "several delegations'" request via the Antici Group, **with no impact assessment**
  (NOTE ¶¶12–13).
- **Council — negotiating mandate (ST 14756/26, 22 Oct 2026):** the operative Art 49 amendment is **gone** — dropped in ST 12535/26
  (3 Sep 2026) and not restored. Only **recital 40b** remains: transfers under Art 49(1)(d) and (f)–(g) need not
  be non-repetitive, and tax-administration exchanges are named *"even where those transfers are repetitive"* —
  [Art 49 note](../extracts/council/ST-14756-2026_gdpr-art3-amendments.md#point-10a--article-49-tax-transfers) · [recital 40b](../extracts/council/ST-14756-2026_recitals.md#recital-40b--third-country-tax-transfers).
- **Civil society:** **Fabien Lehagre / Association of Accidental Americans** condemns it as smuggling
  FATCA-enabling language into the mandate through an "innocuous" recital, bypassing debate and an impact
  assessment, and pre-empting the courts (see [`stakeholders.md`](stakeholders.md#association-of-accidental-americans-aaa--fatca)).
- **Why it matters:** it would shore up the Council/Member-State reading that **bulk, automated** bank-data
  transfers to a third-country tax authority have a valid Chapter V basis — the very question now before the
  CJEU in **C-804/25**. A recital is being used to settle a contested fundamental-rights question at the
  mandate stage. Cuts directly against the **NL "clean cut"** position (fundamental-rights GDPR changes belong
  in a separate, impact-assessed process).
- → [`provisions/gdpr-art49-third-country-tax-transfers.md`](provisions/gdpr-art49-third-country-tax-transfers.md)

## Secondary tensions
- **Single-entry point** architecture and ENISA resourcing (broadly supported, but operational doubts);
  the **IMCO draft** added a non-regression safeguard that the single entry point must not lower protection or limit
  supervisory powers ([draft Am 110](../extracts/parliament/IMCO-PA-789877_draft-opinion.md#amendment-110)) — not carried
  over; the adopted opinion instead amends the NIS2 side (guidance, confirmation of submission, mandatory
  single notification, common template: [Am 106–109](../extracts/parliament/IMCO-AD-789877_committee-opinion.md#amendment-106))
  → [`provisions/cyber-single-entry-point.md`](provisions/cyber-single-entry-point.md).
- **Repeal scope** of the data acquis — P2B is only **partially** amended in the May text, and
  data-altruism provisions (DGA) attract Member State defence. **Both Parliament committees (JURI + IMCO)
  oppose the P2B repeal** — confirmed in both adopted opinions (Nov 2026) — and push back on the data-acquis
  deregulation (smart contracts and cloud switching: kept in amended form rather than struck outright; DGA
  registration/neutrality) — the strand where the committee drafts concentrate
  ([what-changed: data acquis](what-changed.md#data-acquis-data-act-20232854--dga--parliament-committee-focus))
  → [`provisions/final-repeals-p2b.md`](provisions/final-repeals-p2b.md).
