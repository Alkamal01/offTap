# Contributing to offTap

offTap is for traders with feature phones, no mobile data and Hausa as their first language. Changes should work for them.

## Ways to help

- **Code.** Pick an issue labelled `good first issue` or `help wanted`, or open one to discuss a larger change first.
- **Language.** Check the Hausa prompts in [src/ussd/messages.ts](src/ussd/messages.ts) and [src/voice/messages.ts](src/voice/messages.ts), add number words and phrasings to [src/voice/numbers.ts](src/voice/numbers.ts) and [src/voice/intent.ts](src/voice/intent.ts), or help add another language.
- **Recordings.** Spoken payment sentences from real speakers, with consent, make the voice step better. Open an issue before sending any audio.
- **Field testing.** If you work with traders or market associations in Nigeria or elsewhere in West Africa, tell us what breaks.
- **Security review.** See [SECURITY.md](SECURITY.md) and the [threat model](docs/threat-model.md).

## Getting set up

```bash
npm install
npm test
npm run dev
```

Open http://localhost:3000/sim for the two-phone simulator. No keys are needed: wallets come from a test faucet and hold no real value.

## Before you open a pull request

- `npm run typecheck` and `npm test` pass. CI runs both.
- New behaviour has a test. Tests must run without network access.
- User-facing text stays short enough for a USSD screen (182 characters) and is written in plain Hausa.
- Nothing sensitive is logged: no PINs, phone numbers, NWC strings or request bodies.
- One logical change per pull request, with a plain commit message saying what it does.

## Conduct

Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).
