# SkillSeal | AI skill marketplace and settlement

**[View 6 screenshots](#screens) · [Follow a payment](#settlement) · [See test results](#validation)**

[Simplified Chinese](docs/README.zh-CN.md) · [Video walkthrough](https://youtu.be/p0zld2clCl8) · [Architecture](docs/ARCHITECTURE.md)

SkillSeal turns an AI workflow scattered across prompts, templates and reference files into one versioned package. Buyers can recover the version they paid for on another device. Collaborators agree on their shares before release and get paid together at settlement.

- **Publish.** Bundle a Skill, set its license and price, and collect each author's approval.
- **Buy.** Check the version and payout split before signing. Free Skills need no wallet.
- **Recover.** Reinstall with the same wallet or restore a private session without paying twice.

**Solana Devnet tests** · 1 test USDC split 70/30 · Refund tested after 600 seconds · 5 of 5 files restored byte for byte. Users sign purchases with test tokens.

<a id="screens"></a>

## Interface walkthrough

The running app shows **Research Brief**, a five-file Skill that helps an AI assistant turn sources into a cited brief and flag contradictions. The MIT sample is free. A local test listing uses the same files to exercise checkout with simulated funds. The captures show separate demo sessions. Select an image to enlarge it.

**1 · Marketplace.** Find a Skill and compare its price and version before opening the listing.

![Marketplace showing Research Brief v1.0.0 with two creators and a test price](docs/assets/walkthrough/market-en.png)

**2 · Version details.** Check the license and the two approvals for the 70/30 split. A shared link identifies this exact release.

![Version page with installation command, license terms and approved shares](docs/assets/walkthrough/version-en.png)

**3 · Creator studio.** The browser validates five files before publication. This draft uses the free release option.

![Creator form with five validated files, version, description and license](docs/assets/walkthrough/creator-en.png)

**4 · Checkout.** Review the price, recipients and refund terms before signing. The local demo uses the CLI to simulate payment.

![Checkout awaiting a wallet with 70 and 30 percent shares](docs/assets/walkthrough/checkout-en.png)

**5 · License granted.** A completed demo order shows the approved shares and confirms that the installer can continue. The [Devnet record](docs/ONLINE-ACCEPTANCE.md) separately verifies the amounts received.

![Granted version license and order synchronization controls](docs/assets/walkthrough/license-en.png)

**6 · Purchase recovery.** The browser uses the existing order to decrypt the files locally and download a ZIP. Keep the recovery file private.

![Recovery screen confirming local decryption and ZIP download without another payment](docs/assets/walkthrough/restore-en.png)

<a id="settlement"></a>

## How a purchase settles

Suppose two authors agree to share a 1 test USDC payment. The buyer signs a payment into escrow. A separate settlement transaction grants the version license and pays both authors together. This prevents a partial settlement in which only one author is paid.

```mermaid
flowchart TD
  A["Download encrypted package and verify wallet"] --> B{"Wallet already licensed for this version?"}
  B -->|Yes| G["Reuse the grant without a second payout"]
  B -->|No| C["Buyer signs payment into escrow"]
  C --> D{"Order outcome"}
  D -->|Settled| E["One transaction grants access and pays 0.70 and 0.30 test USDC"]
  D -->|Still unsettled after 600 seconds| F["Original buyer can sign a refund request"]
  E --> H["Verify finalized grant and deliver sealed key"]
  G --> H
  H --> I["Decrypt and install locally"]
```

**If the connection drops after payment**, the installer can resume the saved order. The service checks finalized Solana state before releasing the key. A transaction hash alone cannot unlock the files. A settled order cannot use the timeout refund path.

<a id="validation"></a>

## Engineering validation

| Check | Observed result |
| --- | --- |
| Local application tests | 39 TypeScript tests passed. The browser recovery ZIP matched all five source files byte for byte. |
| Contract integration | Two local Rust/SBF integration tests passed in the recorded contract run. |
| Devnet payout | One test USDC settled as 0.70 and 0.30 to the two approved recipients. |
| Interrupted installation | The client exited after payment. Recovery finished with one finalized payment and one settlement. |
| Reinstallation | A fresh session reused the existing license without another charge or payout. |
| Refund | An early request returned HTTP 409. After 600 seconds the buyer reclaimed the unsettled test funds. Neither author received a payout. |
| Browser and backup recovery | Phantom checkout and ZIP recovery passed. An isolated restore verified the encrypted backup. |

[October 2026 Devnet acceptance](docs/ONLINE-ACCEPTANCE.md) · [Recorded test data](docs/ONLINE-EVIDENCE.json) · [Contract and local tests](VALIDATION.md)

## Architecture and limits

Next.js and TypeScript handle publishing, checkout and recovery. SQLite tracks orders and challenges. The Rust/Anchor program on Solana records escrow, licenses and payouts. An encrypted vault holds content keys. The service checks the grant and delivers a key sealed to the buyer's session for local decryption.

The service controls initial key delivery. Buyers can copy decrypted files, and a purchase record grants access under the version's license without establishing copyright ownership. There has been no independent security audit.

**Longer-term goal.** A wallet can identify a buyer across tools. Letting agents purchase capabilities independently will also require owner-defined budgets and permissions. Today users authorize payments on Devnet. These tests establish no mainnet revenue or customer adoption.

## Try it free

The catalog includes Research Brief and three free Apache-2.0 Skills from Anthropic: Frontend Design, Internal Communications and Brand Guidelines. [Sources and installation commands](docs/CURATED-SKILLS.md).

Requires Node.js 24+:

```sh
npm install --ignore-scripts -g https://fangnster.github.io/skillseal/downloads/skillseal-cli-0.2.0.tgz
skillseal sample --server https://fangnster.github.io/skillseal --destination ./skills/research-brief
```

Load `skills/research-brief/SKILL.md` into your AI tool, supply your own notes, and review the result. SkillSeal does not run the AI model for you.

## For developers

[Install and recover](docs/INSTALL.md) · [Architecture](docs/ARCHITECTURE.md) · [Publish Skills](docs/PLATFORM.md) · [Deploy](docs/DEPLOYMENT.md) · [Validation](VALIDATION.md) · [Competition preparation](docs/HACKATHON.md) · [Founder](docs/PITCH.md)

Run an isolated local demo from a clean clone (Node.js 24+, pnpm 11):

```sh
pnpm install --frozen-lockfile
pnpm run demo
```

This local demo simulates payment. Public Devnet evidence is recorded separately. Application source and the sample are MIT licensed; each external Skill keeps its own license.

[Hosted test checkout](https://skillseal-47-236-112-184.sslip.io/) availability may vary. The local demo runs independently.
