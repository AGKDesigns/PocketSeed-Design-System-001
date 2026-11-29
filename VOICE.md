# VOICE.md, Voice, vocabulary & UX copy

> How Claimlayer talks. Read this alongside [`DESIGN.md`](DESIGN.md) before writing anything a person reads: interface text, the public profile, claimlayer.io, decks, emails.

---

## What we're doing

Brands say things about themselves, on product pages, packaging, listings and in campaigns. **Claimlayer** runs across the organisation and links every one of those claims to the products, evidence and people behind it. Teams see what's supported, find the gaps before anyone else does, and keep watching after launch, because the copy, the evidence and the rules all keep moving.

Claimlayer is made by **PocketSeed**. The product is Claimlayer; the company is PocketSeed. Write "Claimlayer" in the product and on its surfaces, "Claimlayer by PocketSeed" where both belong (footers, the lockup), and "PocketSeed" only for the company (contracts, the team, the blog's older posts).

### Who it's for

- **Brands.** Marketing, sustainability, legal, product and leadership, often a few people wearing several hats. They're already doing the hard part. Claimlayer gives them one place where the wording, the evidence and the sign-off live together.
- **Consultancies and agencies** who draft claims or gather evidence for clients. Their work stays attached to the claim it supports.
- **Suppliers, labs and certifiers**, who provide the evidence and are asked for it.
- **The public**: customers, retailers, reporters and regulators who read a brand's public profile.

---

## Voice

**Calm, precise, on their side.** Not corporate, not preachy, not alarmed.

We sound like a colleague who understands both the creative ambition and the regulatory reality, and helps bridge them. We bring structure; we don't add noise. We don't shame, moralise or scare.

| We are | We aren't |
|---|---|
| Plain | Jargon-heavy |
| Specific | Vague or hyped |
| Calm | Alarmed |
| On their side | Above them |
| Honest about limits | Overpromising |

Closest references: Stripe's docs, Linear, a good editor's margin notes.

---

## Copy rules

These shape every line. The app already follows them; reviewers reverse strings that don't.

### Plain user language
Say it the way the reader would. No internal names, no implementation detail, no AI mentions in interface copy (the reader cares what was found, not how). If a sentence needs a glossary, rewrite it.

### Describe, don't direct
State the situation and offer the tools. The reader decides.

✅ "3 claims need evidence."
❌ "Fix these 3 claims first."

### Silence over the obvious
If the screen already shows it, don't say it again. No "Here you can see your claims." An empty space is better than a sentence that adds nothing.

### Say what changed
A badge or a dot always leads to a plain list of what changed, with links. Never an unexplained mark. Tab badges are numbers or icons; the words go in the accessible label.

### Supportive, not judgmental
Most teams are doing real work in messy systems. We help them show it.

✅ "The GRS certificate covers 64% of the shell."
❌ "This claim is false."

### Opportunity first, risk as the supporting note
Lead with what they gain: clear evidence helps good work stand out, specific claims travel further. Rising scrutiny is real; mention it as context, never as a threat.

✅ "Vague claims are getting harder to stand behind. Specific ones travel further."
❌ "Brands that can't back their claims will get caught."

### Good faith, not perfection
Nobody needs to be right forever. They need a record of what they knew when they said it, and to update when things change. That's freeing, not scary.

### Never vouch
We show what's on file; the brand stands behind its words. On public surfaces: "Why Corrowen says this", never "Why Corrowen can say this" (that implies we approved it).

---

## Vocabulary

The load-bearing words. Use them exactly.

| Word | Means | Notes |
|---|---|---|
| **Claim** | Something a brand says about itself, its products or its practices | The everyday word, in the app and in public. ("Statement" is the older in-app word; prefer claim.) |
| **Evidence** | What a claim stands on: certificates, lab reports, supplier declarations, test results, spec sheets | Use real names where possible ("GRS transaction certificate"). Not "proof". |
| **Source** | Who the evidence came from: a supplier, a lab, a certifier, the brand's own team | |
| **Sign-off** | A named person in the brand confirming a claim is ready | Their name on something they stand behind. A feature, not a burden. |
| **Outcome** | The result for one part of a claim: **Supported**, **Over-claim**, **Needs evidence**, **Inconclusive**, **Not checked** | Exactly these words, this capitalisation. Always with the reason. |
| **Risk flag** | **Misleading** (a customer could reasonably take it the wrong way) or **Legal risk** (it could breach the rules where it's said) | Beside an outcome, never instead of one. |
| **NEVA** | The Claim Readiness Framework behind Claimlayer: reads each claim in parts and weighs the evidence behind each part | Name it in marketing and methodology; the interface just shows outcomes and reasons. |
| **Product** | A real thing a brand sells, with the claims made about it | |
| **Workspace** | One brand's space in Claimlayer | |
| **Public profile** | A brand's public page of claims, products and evidence on file | Hosted, or opened as a modal on the brand's site. |
| **Product Passport** | A product's public page | Exactly this phrase, capitalised. Never "DPP", "digital product passport" or "passport" alone. |
| **Evidence on file** | The one public tag on a claim | Never a verdict, never an outcome, publicly. |
| **Response pack** | What a brand sends when a retailer, reporter or regulator asks about a claim | |

### Words we don't use

- **Credential, verifiable credential, certificate (for anything we issue).** Retired from all surfaces.
- **Proof.** Say evidence. ("Public proof" in v1 diagrams is now "public profile".)
- **Verified / certified / approved** as our stamp. We don't certify claims; the brand signs off.
- **Passport** on its own, **evidence passport**, **DPP**.
- **Backed**, as a status. Publicly a claim has "Evidence on file"; in the app it has an outcome.
- **Blockchain, on-chain, tamper-proof** as a lead. Accurate where it matters (records can't be quietly changed); never the headline.
- **Compliance, audit** inside the product. They make the user feel accused. Positioning to buyers ("infrastructure for claims compliance") is fine.
- **OpenClaim.** The old name.

---

## The three-beat story

When in doubt, structure copy around this arc:

1. **See every claim.** Every claim, wherever it's said, linked to its products, evidence and people.
2. **Know where each stands.** Each part gets an outcome and a reason. Gaps show up before anyone else finds them.
3. **Answer when asked.** When a retailer, regulator or reporter asks, the evidence and who signed off are already on the record.

---

## Before shipping copy

1. Is it plain? Would the reader say it this way?
2. Does it describe, not direct?
3. Is anything here already obvious from the screen? Cut it.
4. Does it use the vocabulary exactly (outcomes, Product Passport, Evidence on file)?
5. Does it avoid the retired words?
6. Does it lead with what the reader gains?
7. Could it sit calmly in Stripe's or Linear's interface?
