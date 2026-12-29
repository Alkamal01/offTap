# Roadmap

offTap works end to end in the simulator and on the Africa's Talking sandbox. The next step is narrower: let a market association hold its members' money together, and let every member use it from any phone, by keypad or by speaking Hausa.

Today the easy wallet is held by one operator. Nigeria's 2026 rules make that hard for a small team, and it asks traders to trust a stranger. A Fedimint federation fixes both: a few trusted members of the association, the guardians, hold the funds together, and no single person can take them. Fedi already does this for smartphone users. offTap brings it to feature phones and to people who do not read.

The first use is adashe, the rotating savings that market traders already run among people they trust. Payments between traders come with it.

## 0. Listen first

- Interview 15 to 20 traders and 2 to 3 adashe collectors in Kantin Kwari or Dawanau: how they save, who holds the money, what goes wrong, whether they would use voice, and how they feel about bitcoin's price moving.
- Talk to one market association about running a federation.
- Write up what was heard, without names, in `docs/research/`.

Done when: the notes are public and the rest of this roadmap has been checked against them.

## 1. Pay through a federation

- Add a `fedimint` wallet provider next to `faucet` and `albyhub` in [src/wallets/provider.ts](src/wallets/provider.ts), so each sign-up gets a balance in a federation instead of on the operator's node.
- Find the simplest bridge: an NWC service in front of a Fedimint client, so the rest of offTap stays as it is, or a direct client API.
- Run it against a test federation and keep the existing tests passing.

Done when: two simulator phones pay each other through a test federation.

## 2. Adashe over USSD and voice

- A collector creates a group, adds members by phone number, and sets the amount, how often, and the payout order.
- Members pay their share from the menu or by saying it. The PIN is still typed.
- SMS reminders before each due date, and a receipt to the whole group when someone pays or is paid out.
- Anyone in the group can hear or read who has paid this round.
- Every rule lives in one place and has tests: late payments, a member leaving, a payout to someone who has not paid.

Done when: a group of five completes a full cycle in the simulator.

## 3. First pilot

- One market association runs the federation, with three to five guardians it chooses.
- 20 to 50 traders, in a few adashe groups, for 8 weeks, with small amounts.
- Voice tested on a live Africa's Talking number, with Hausa prompts recorded by a native speaker.
- Session and call state kept in SQLite so a restart does not drop a call.
- Results published in `docs/pilot.md`: sign-ups, payments, failures, voice errors, and what traders and guardians said.

Done when: the pilot report is public.

## 4. Close the known security limits

From the [threat model](docs/threat-model.md):

- **SIM swap.** Re-linking a number needs the old PIN, or waits 72 hours with an SMS to the number.
- **Balance cap** per member, set by the association.
- **Private receipts.** An option to leave phone numbers out of SMS.
- An outside review of the PIN, vault, payment and adashe code.

Done when: each limit is closed in code with tests, or moved to "accepted" in the threat model with a reason.

## 5. Other communities and languages

The code assumes Nigerian numbers ([src/phone.ts](src/phone.ts)), the naira ([src/rates.ts](src/rates.ts)) and Hausa.

- **Language packs.** Prompts, number words and intents behind one interface, so a language is a folder of data plus tests. Nigerian Pidgin, Yoruba and Swahili next.
- **Country settings.** Phone format, currency and rate source per deployment.
- **Any federation.** A guide for an existing community, for example a savings group already on Fedi, to put offTap in front of its federation.

Done when: a second community, not the maintainers, runs offTap for its members.

## Later

- Trusted local agents swapping cash for sats over USSD, with the same PIN and limits.
- Saving in naira value as well as sats, if traders ask for it.

## How to help

Pick an item and open an issue to say you are on it. See [CONTRIBUTING.md](CONTRIBUTING.md).
