<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&pause=1200&color=7B61FF&center=true&vCenter=true&width=650&lines=Lumens-pay+Labs+%E2%9C%A6;Open+payments+on+Stellar;Stream+it.+Send+it.+Lend+it." alt="Lumens-pay Labs" />

<br/>

### Money should move like light: instant, borderless and fair.

We build **open-source payment infrastructure on [Stellar](https://stellar.org)**: real-time payment streams, and credit for the millions of people who send money home every month.

<br/>

<a href="https://github.com/Lumens-pay-Labs/lumenspay"><img src="https://img.shields.io/badge/LumensPay-Remittance%20Lending-7B61FF?style=for-the-badge&logo=stellar&logoColor=white" /></a>
<a href="https://github.com/Lumens-pay-Labs/flowfi"><img src="https://img.shields.io/badge/FlowFi-Payment%20Streaming-22D3EE?style=for-the-badge&logo=stellar&logoColor=white" /></a>
<a href="https://soroban.stellar.org"><img src="https://img.shields.io/badge/Smart%20Contracts-Soroban-F5A623?style=for-the-badge&logo=rust&logoColor=white" /></a>

</div>

<br/>

## ✦ Why we exist

Every year, migrant workers send **hundreds of billions of dollars** home. They lose a big share of it to fees, and almost none of those payments count towards their credit. Payroll and subscriptions still move in slow monthly batches.

Stellar settles in seconds for a fraction of a cent. We build on it so that:

- 💸 **Sending money costs almost nothing.** No middlemen and no hidden spread.
- ⏱️ **Payments flow in real time.** Earn by the second, not by the month.
- 🪪 **Your payment history is your credit history.** Reliable senders get fair loans.
- 🔐 **You keep custody.** Funds stay in your wallet and the rules are enforced by audited contracts.

<br/>

## 🚀 Products

<table>
<tr>
<td width="50%" valign="top">

### 🌍 LumensPay
**Remittance-backed lending**

LumensPay turns monthly cross-border transfers into **verifiable on-chain credit**. Borrowers get fair, transparent loans. Lenders earn real yield from audited pools.

- 🎖️ **Remittance NFTs**: proof of reliability, usable as collateral
- 📈 **Credit scoring** from indexed on-chain history
- 🏦 **Lending pools** with transparent risk and returns

[**Explore LumensPay →**](https://github.com/Lumens-pay-Labs/lumenspay)

</td>
<td width="50%" valign="top">

### 🌊 FlowFi
**Programmable payment streaming**

FlowFi streams stablecoins **by the second** through Soroban contracts, so funds unlock continuously instead of in monthly batches.

- ⏱️ **Real-time streams** for salaries, vesting and grants
- 🔁 **Recurring subscriptions** that run themselves
- 🧩 **SDK & API** for building streams into any app

[**Explore FlowFi →**](https://github.com/Lumens-pay-Labs/flowfi)

</td>
</tr>
</table>

<br/>

## 🏗️ How it fits together

```mermaid
flowchart LR
    U["👤 User<br/>Freighter / Albedo wallet"] --> F["🖥️ Web apps<br/>Next.js"]
    F --> B["⚙️ APIs & indexers<br/>Node.js · Express"]
    F -- "sign & submit" --> C
    B -- "watch events" --> C["📜 Soroban contracts<br/>Rust"]
    C --> S(("✦ Stellar<br/>network"))
    B --> D[("🗄️ PostgreSQL")]
```

<br/>

## 📦 Repositories

| Repository | What's inside | Stack |
|---|---|---|
| [**lumenspay**](https://github.com/Lumens-pay-Labs/lumenspay) | Full LumensPay protocol: contracts, backend and frontend | Rust · TypeScript |
| [**lumenspay-backend**](https://github.com/Lumens-pay-Labs/lumenspay-backend) | Loan event indexer, credit scoring API and NFT metadata | Express · PostgreSQL |
| [**lumenspay-frontend**](https://github.com/Lumens-pay-Labs/lumenspay-frontend) | Borrower & lender web app with wallet integration | Next.js · Tailwind |
| [**flowfi**](https://github.com/Lumens-pay-Labs/flowfi) | Streaming contracts, backend, frontend, SDK and docs site | Rust · TypeScript |

<br/>

## 🛠️ Built with

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,ts,nodejs,express,nextjs,react,tailwind,postgres,docker,githubactions&perline=10" />
</p>

<br/>

## 🤝 Build with us

We're open source to the core, and every contribution moves money a little more freely.

1. ⭐ **Star** the repos you care about
2. 🔎 Pick an issue labelled **`good first issue`**
3. 📖 Read the repo's `CONTRIBUTING.md`
4. 🍴 Fork, branch, and open a pull request that links the issue

> 🔐 Found a vulnerability? Please report it privately through the repo's **Security → Report a vulnerability** tab instead of opening a public issue.

<br/>

<div align="center">

<img src="https://raw.githubusercontent.com/Lumens-pay-Labs/.github/main/profile/assets/logo.png" width="72" alt="Lumens-pay Labs logo" />

**Lumens-pay Labs** · *Stream it. Send it. Lend it.* ✦

</div>
