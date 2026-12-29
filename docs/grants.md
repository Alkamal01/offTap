# Funding notes

Notes for grant applications. Check each funder's current rules before applying.

## The pitch in one paragraph

Market traders in Northern Nigeria already save together through adashe and trust their market associations, but they lose sales when bank transfers fail, and most bitcoin tools need a smartphone, data and English. offTap lets a market association hold its members' money together in a Fedimint federation, and lets each member save, pay and check their balance from any phone, by keypad or by speaking Hausa. No company holds the funds and nobody needs to read.

## What already exists, and what does not

| Service | What it does | What it does not do |
|---|---|---|
| Machankura | Bitcoin over USSD, WhatsApp and an app in about 10 African countries, Nigeria included | Held by one company; text menus only. It is working on self-custody through the SIM card |
| BitText | Open-source, non-custodial bitcoin over SMS | Status unclear; text only |
| Fedi and Fedimint | Community custody; Bitsacco runs group savings on it in Kenya | Needs a smartphone |
| offTap | Community custody from any phone, voice in Hausa, adashe built in | Not yet piloted |

Do not claim open source or self-custody alone as the difference; others have both or are building them. The difference is the combination: **community custody, feature phones, and voice in a local language.**

Describe the others as allies. offTap can sit in front of any federation, including ones already on Fedi.

## Why now

- Nigeria's 2026 rules require crypto platforms to be locally licensed with ₦2 billion in capital. A small team cannot hold traders' money as a company. Software that a community runs for itself avoids that model. Get a Nigerian lawyer to confirm this before the pilot.
- Literacy in parts of the north is far below the national figure, so text menus leave many traders out.

## Funders to look at

| Funder | Why it fits |
|---|---|
| HRF Bitcoin Development Fund | Funds bitcoin tools for people facing financial repression; 2026 rounds funded African projects, including a Lightning to M-Pesa bridge and a bitcoin glossary in African languages |
| OpenSats | Funds open-source bitcoin and Nostr infrastructure; offTap as a feature-phone and voice front end for any federation fits |
| Fedi and the Fedimint community | offTap brings their users to feature phones |
| Btrust | Supports bitcoin developers in Africa; check current programmes |
| Geyser | Crowdfunding in sats, good for a pilot budget and for showing demand |

## What reviewers will want to see

1. **Evidence from traders.** The interview notes from milestone 0 of the [roadmap](../ROADMAP.md), then the pilot report.
2. **A partner.** A market association willing to run the federation, named in the application with their agreement.
3. **A maintained project.** Regular commits, issues answered, CI green.
4. **Deliverables and a budget per milestone.** Use roadmap milestones 0 to 3 for a first grant.
5. **Honesty about risk.** Link the [threat model](threat-model.md). Say how traders will be told about bitcoin's price moving and why amounts stay small.

## Application outline

1. Problem: failed transfers and POS, agent fees, and tools that need a smartphone, data and English.
2. Who: Hausa-speaking traders and their market associations, starting in Kano.
3. Solution: community custody through Fedimint, reached by USSD and Hausa voice, with adashe as the first use.
4. What exists today: the repo, 121 tests, the threat model, the live simulator and the demo video.
5. What the grant pays for: milestones 0 to 3, with dates and amounts.
6. How success is measured: traders interviewed, groups formed, payments made, failure and voice error rates, and a second community running offTap.
7. After the grant: the code stays open so any community can run it; the association decides whether to charge its members a small fee for running costs.
