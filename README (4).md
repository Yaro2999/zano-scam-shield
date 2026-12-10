# Zano Scam Shield

Paste a suspicious DM, email or chat post about Zano. The page checks it **offline, in your browser** and shows what is wrong, with the problems highlighted in the text.

Live: https://yaro2999.github.io/zano-scam-shield/

## What it detects

- **Fake look-alike links**: `zano.org@evil.com`, `zano.org.evil.com`, homoglyphs (Cyrillic "а" in `zаno.org`), `xn--` domains, `zano-wallet-verify.com`-style names, shorteners, raw IPs, plain http. Official means exactly `zano.org` or `*.zano.org`, plus `github.com/hyle-team` and `x.com/zano_project`. Everything else is "not a Zano site" until you verify it.
- **Zano addresses**: every `Zx`, `iZ`, `aZx`, `aiZX` address is checked with the real Keccak-256 checksum (same core as the Zano Address Inspector). Broken, mistyped or other-coin (Monero) addresses are flagged.
- **Secret requests**: asks for a seed phrase or private keys, with sentence-level negation so "never share your seed phrase" is not flagged; a pasted text that looks like a seed phrase; 64-hex strings.
- **Social-engineering patterns**: pretending to be Zano staff, moving you to Telegram/WhatsApp/Discord, remote-access tools (AnyDesk, TeamViewer), "send X get 2X back", airdrop/bonus bait, pressure language (counted only when other flags exist).
- **Copy safe report**: a text report with links defused (`hxxps://zano[.]org`), safe to post in a group chat.

English and Russian. Single file, no dependencies, no network requests (CSP `default-src 'none'`), nothing stored.

## Honest limits

- It is a rule set, not an oracle. "No red flags" does not mean "safe".
- It sees only the text: it cannot tell whether a site is alive or who owns it.
- A valid address checksum proves only that there is no typo, not who owns the address.
- Context note about CoinEx (trading stopped 29 September, withdrawal deadline 22 December) and "the team never DMs first" comes from Zano's Monthly Project Update #24 (blog.zano.org).

## Tests

```
node test_shield.js index.html     # 113 checks: link table, addresses, seed-like text, samples EN/RU, fuzzing, speed
python3 ui_test_shield.py index.html shot.png   # Playwright UI test
```

MIT license. Community tool, not affiliated with the Zano project.
