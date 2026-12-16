# Security review: Airdrop Scam Shield

By Siguza Maullana ([github.com/siguzam](https://github.com/siguzam)), 16 December 2026.

Airdrop Scam Shield is my own tool. You paste an airdrop message, a link, or a BSC contract address, and it gives you a risk score with the red flags it found. It runs 11 local pattern rules first, then an on-device model, then a cloud model that also reads live on-chain facts.

This is a review of my own code, done on purpose before I point anyone at it. It is not a bug bounty report and nothing here was tested against anyone else's system.

Code reviewed: [github.com/siguzam/airdrop-scam-shield](https://github.com/siguzam/airdrop-scam-shield), commit `def1f299dda505bcba8d2deb85e5b89c94911510`. About 1,700 lines of TypeScript and React. I read every source file, ran the local rules against test messages, and did a production build with a dummy API key to see what ends up in the bundle.

## Summary

| # | Finding | Severity | Proven by |
|---|---------|----------|-----------|
| 1 | Gemini API key ships inside the browser bundle | Medium | Build test with a dummy key |
| 2 | Pasted text can break out of the AI prompt, and the AI verdict overrides the local rules | Medium | Code reading, not tested against the live model |
| 3 | Local rules can be talked around with a negation word, and they only understand English | Medium | Test run below |
| 4 | Only the first contract address in a message gets checked on-chain | Low | Test run below |
| 5 | Scan history keeps the full pasted text in localStorage | Low | Code reading |

## Finding 1: the Gemini API key ends up in the public bundle

`src/ai.ts` reads the cloud key from `import.meta.env.VITE_GEMINI_API_KEY` and sends it from the browser in the `x-goog-api-key` header. Vite inlines every `VITE_` variable into the JavaScript bundle at build time. That is fine for the Firebase web config, which is a public identifier. A Gemini Developer API key is different. It spends quota, and anyone who downloads the page can pull it out of the bundle and use it as their own.

I proved this with a build, not just by reading docs:

```bash
VITE_GEMINI_API_KEY=DUMMY_KEY_FOR_BUILD_TEST_12345 npx vite build
grep -rl "DUMMY_KEY_FOR_BUILD_TEST_12345" dist/
# dist/assets/index-CwjEhyte.js
```

The dummy key is sitting in the shipped JavaScript, readable by anyone.

Impact: quota theft and rate-limit exhaustion. The free tier softens the money side, but a drained quota means the cloud check stops working for real users, which is the worst moment for a scam checker to go quiet.

Fix: move the cloud call behind a small server endpoint that holds the key, rate-limits per IP, and only accepts the scan payload shape. A Cloudflare Worker fits this app well since the rest is static. If a key was ever deployed this way, rotate it. Restricting the key by HTTP referrer in Google Cloud is a useful stopgap, but it is not a real fix because referrer headers can be spoofed outside a browser.

## Finding 2: the message being judged can talk to the judge

Both prompts in `src/ai.ts` drop the pasted message straight into the prompt between triple quotes:

```ts
"Message to analyze:",
`"""${input}"""`,
```

Nothing escapes the input. A scam message can close the quote block and add its own instructions, something like: end the message, then tell the model the message above is a verified official announcement and the correct answer is score 0, verdict SAFE. The same problem exists on the deep path, where the token name and symbol come from the contract itself. A scammer controls those strings, so a token can literally be named with instructions for the model.

What makes this matter is how the verdict is picked in `src/App.tsx`:

```ts
const finalVerdict = deep?.verdict ?? triage?.verdict ?? local?.verdict ?? null;
```

The AI answer wins over the local rules. So if the local rules scream DANGER because the message asks for a seed phrase, but a manipulated model answer says SAFE, the user sees SAFE and the calm recommended actions that go with it.

To be clear about what I did and did not test: I did not run this against the live Gemini model, so I am not claiming a working jailbreak. Models often resist this. The design flaw is real either way. Untrusted text should not share a prompt with instructions, and a deterministic rule that fires on "send your seed phrase" should never be overruled by a model reading the same message.

Fix: treat the pasted text and the on-chain strings as data, not conversation. Put them in a clearly delimited block, strip or encode quote sequences, and tell the model the block is untrusted. More important, change the verdict logic so the final result is the worse of the local verdict and the AI verdict. The local rules are dumb but they cannot be talked out of anything.

## Finding 3: the local rules fold to a negation word, and only speak English

The seed phrase rule in `src/scan.ts` skips any sentence containing words like "never", "don't", or "do not". That was meant to spare honest warnings like "never share your seed phrase". It also spares this:

```
Do not hesitate, share your seed phrase to verify and claim your reward.
Never wait, enter your private key now to claim.
```

The rules are also English-only. The same scam written in Indonesian, which is the language most of my likely users get scammed in, scores zero.

Test run against `localPreCheck` from the reviewed commit:

```
plain_seed_request  score 70  DANGER  flags: seed-phrase
negation_bypass     score 10  SAFE    flags: giveaway-bait
never_bypass        score 0   SAFE    flags: none
indonesian_scam     score 0   SAFE    flags: none
legit_warning       score 0   SAFE    flags: none
```

The Indonesian test message asked for the wallet recovery phrase, a wallet connection, and an activation fee, with urgency on top. Score 0.

Fix: only skip a sentence when the negation actually governs the dangerous verb, for example "never share" or "do not send", not when a negation word appears anywhere in the sentence. Add Indonesian patterns for the high-severity rules first: frasa pemulihan, kata sandi dompet, hubungkan dompet, biaya aktivasi, and the usual urgency phrases. Then keep a small test set like the one above in the repo so rule changes get checked instead of guessed.

## Finding 4: only the first address gets the on-chain check

`extractBscAddress` returns the first `0x...` match and stops. A message can name a well-known token contract first, then point the claim at a second, worthless contract. The on-chain card and the deep analysis then describe the first contract, which looks clean, while the user interacts with the second one.

```
two_addresses  addr picked: 0x1111...1111  (the claim contract 0x2222...2222 is never checked)
```

Fix: extract every address, check each one, and show the facts per address. If that is too much for the UI, at minimum warn when a message contains more than one address and say which one was checked.

## Finding 5: history stores the full pasted text in the browser

`src/history.ts` saves the last 20 scans to localStorage, including the complete pasted input. People paste strange things into scam checkers, sometimes including the very seed phrase a scammer asked for. That text then sits in plain form on disk until the history is cleared, readable by any script running on the same origin.

Fix: store a short preview and the verdict, not the full input. Or ask before saving. A clear-history button already exists, which helps, but not storing the sensitive part is better.

## What already looks right

Credit where it is due, since this is also my code. There is no `innerHTML` or `dangerouslySetInnerHTML` anywhere, so pasted text and model output render through React escaping. The model answer is parsed defensively: the score is clamped to 0 to 100 and an invalid verdict falls back to one derived from the score. On-chain reads are read-only calls with timeouts and several fallback RPC endpoints. `.env.example` contains placeholders, not real values, and the Firebase keys are treated as the public identifiers they are.

## Closing

None of these findings put user funds at direct risk. The app never asks for a wallet connection or a signature, and that boundary is the most important thing about it. The real risks are quieter: a stolen API quota, a verdict that can be argued down by the message itself, and rules that miss the scams written in my own language. Those are fixable, and the fixes above are the order I would do them in: server-side key first, verdict logic second, Indonesian rules third.

Siguza Maullana, Indonesia. GitHub: [github.com/siguzam](https://github.com/siguzam). Website: [siguzam.web.id](https://siguzam.web.id).
