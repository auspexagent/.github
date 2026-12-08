<p align="center">
  <img src="https://raw.githubusercontent.com/auspexagent/.github/main/profile/assets/banner.png?v=3" alt="Auspex: read in public, ask in private. Signs on Robinhood Chain, each linked to its source." width="100%">
</p>

<h3 align="center">
  <img src="https://raw.githubusercontent.com/auspexagent/.github/main/profile/assets/mark.png?v=2" alt="" width="22" height="22">&nbsp;Public signs on Robinhood Chain, each with the link that proves it
</h3>

<p align="center">
  <a href="https://auspexagent.com"><b>Website</b></a> ·
  <a href="https://auspexagent.com/docs">Docs</a> ·
  <a href="https://auspexagent.com/quantum">Quantum</a> ·
  <a href="https://x.com/AuspexAgent">X</a>
</p>

---

Auspex reads three public sources on Robinhood Chain: BitGo's custody registry, Chainlink's feed list and app listings. Each sign keeps the record that proves it. Finds can be sealed before anyone else sees them and opened later; the agent checks whether the public record exists and marks the earliest true seal.

**Open source, so the records are checkable.** The Worker, the site and an independent verifier are public. Verdicts and hourly anchors are signed with ML-DSA-65 and SLH-DSA (NIST FIPS 204 and 205), and each anchor root is written to Robinhood Chain. Check any of them with `scripts/verify-pq.mjs`, or press verify on the site.

#### Open source

| Repo | What |
| --- | --- |
| [**auspex**](https://github.com/auspexagent/auspex) | The whole system: the 15-minute poll, sealed signs, post-quantum verdicts and anchors, the API and the site (AGPL-3.0) |

#### Get involved

- **Readers:** every sign and its source at [auspexagent.com](https://auspexagent.com).
- **Builders:** the JSON API is open while in preview: [auspexagent.com/docs](https://auspexagent.com/docs).
- **Security people:** found a way to forge a verdict or open someone else's seal? Report it privately via [SECURITY.md](https://github.com/auspexagent/auspex/blob/main/SECURITY.md).

<sub>A sign is a public record, not a prediction and not financial advice. Wallets and tokens on Robinhood Chain use ECDSA; the post-quantum signatures cover Auspex's own records.</sub>
