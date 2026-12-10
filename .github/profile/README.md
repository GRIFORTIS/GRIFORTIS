# GRIFORTIS

Open-source research and reference tools for long-horizon, human-verifiable cryptocurrency self-custody: backup, recovery and setup design.

[![Security: Unaudited](https://img.shields.io/badge/Security-Unaudited-orange)](https://github.com/GRIFORTIS/.github/blob/main/SECURITY.md)

## DuraShare

**DuraShare: BIP39-Native Threshold Backup over GF(2053) with Full Manual Fallback and Per-Share Audit**

DuraShare is a human-first, software-assisted **k-of-n** threshold secret sharing protocol for BIP39 mnemonics with one arithmetic layer and two operational paths: a recommended computational deployment and a **full manual fallback**. It applies Shamir Secret Sharing over the prime field GF(2053) directly to the 1-indexed BIP39 word indices (1..2048), word by word, producing durable, human-readable shares that can be validated and recovered either by hand (modular arithmetic + precomputed Lagrange coefficients) or via an air-gapped tool (with a digital envelope). It also allows **individual geographically distributed shares to be verified** before recovery, without gathering a threshold or revealing the secret.

Key features:
- One math, two paths: software or fully manual (no black box, no lock-in)
- BIP39-native: split the seed you already have (no new word list, no moving funds)
- Flexible k-of-n (up to 256-of-256); fewer than k shares reveal nothing
- Optional nesting: groups of groups with individual k-of-n each (up to 4 layers)
- Human-readable shares: print locally (USB/air-gapped printer only) or copy by hand
- Built-in error detection: guarantee to catch any copy mistakes or damage (up to 3 cells per share)
- Per-share audit: check one share where it lives, without gathering the others or revealing the secret (catches substitution, not just damage)
- Post-recovery checks including wallet derivation and BIP39 passphrase (passphrase is not stored and demands its own backup)

DuraShare **modifies existing, well-established cryptographic techniques** for human-friendly threshold backup. Reference implementations are thoroughly tested, published in good faith **as is**, and have **not** been independently audited. See [Disclaimer](#disclaimer).

## Serecolipringo

Serecolipringo is a self-custody design framework. Bitcoin self-custody is not one problem but seven that compete: Security, Resilience, Coercion, Liquidity, Privacy, Inheritance and Governance. Serecolipringo turns plain facts about a setup into seven scores for each pile of funds, each read against a floor set by what that pile is for, without ever asking for a secret. It is a draft: its questions, scores and floors have **not** been independently reviewed, and it is not financial, legal or tax advice.

## Links

- **Canonical specification**: [durashare](https://github.com/GRIFORTIS/durashare)
  - Standing review guide: [docs/review](https://github.com/GRIFORTIS/durashare/blob/main/docs/review.md)
- **Implementations**:
  - HTML (single-file, air-gapped): [durashare-html](https://github.com/GRIFORTIS/durashare-html)
  - JavaScript/TypeScript: [durashare-js](https://github.com/GRIFORTIS/durashare-js)
  - Python: [durashare-py](https://github.com/GRIFORTIS/durashare-py)
- **Serecolipringo** (specification and single-file, air-gapped tool): [serecolipringo](https://github.com/GRIFORTIS/serecolipringo)

## Community and contact
- **Discussions (canonical repo)**: [durashare/discussions](https://github.com/GRIFORTIS/durashare/discussions)
- **Security contact**: `security@grifortis.com`

## People

### Renato Schiavinato Lopez — Founder & Protocol Author
- Creator of DuraShare and Serecolipringo.
- [LinkedIn](https://www.linkedin.com/in/renato-agile-coach/) · [GitHub](https://github.com/renatoslopes)

### Jeroen van de Graaf — Chief Scientist; Advisory Board
- Professor, DCC–UFMG. Cryptographer (ZK, MPC, privacy, applied protocols); PhD, Université de Montréal (1997).
- [DCC/UFMG](https://dcc.ufmg.br/professor/jeroen-van-de-graaf/) · [DBLP](https://dblp.org/pid/27/6925.html) · [Lattes](http://lattes.cnpq.br/0069989873499216) · [Google Scholar](https://scholar.google.com.br/citations?user=-w8olWwAAAAJ)

## License
- This repository: [MIT License](../../LICENSE)

## Disclaimer

Software has been thoroughly tested and is not known to contain errors. It is made available in good faith, as is, so use at your own risk. The author does not assume any responsibility for any damage, financial or other, that may result from using this software. Reference implementations have not been independently audited. **Do not use with real funds.** See [SECURITY](https://github.com/GRIFORTIS/.github/blob/main/SECURITY.md).

---

**Maintained by**: [GRIFORTIS](https://github.com/GRIFORTIS)
