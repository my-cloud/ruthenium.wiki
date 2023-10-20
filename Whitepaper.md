***
**Preamble:** A fair currency would favor the poorest over the wealthiest. It might include a mechanism that provides a universal income, while also applying demurrage fees. This way, users of the cryptocurrency would form a community separate from speculators, who would not be interested in using it. The currency would no longer be subject to excessive price fluctuations and will restore a balance of wealth between the working class and the rentiers.
***
# Introduction
### Motivation
The advent of cryptocurrencies, starting with Bitcoin, brought forth a vision of a financial system free from centralized control. However, as cryptocurrencies have gained popularity, issues such as rampant speculation and price volatility have overshadowed their original goals. Ruthenium emerges as a response to these challenges, with a focus on creating a cryptocurrency that embodies fairness, discourages speculative behavior, and ensures a universal income for its users.

### Background
To understand the genesis of Ruthenium, it is essential to delve into the history and development of cryptocurrencies. Bitcoin, introduced in 2009 by an anonymous entity known as Satoshi Nakamoto, was the pioneer in creating a decentralized digital currency. Its underlying technology, blockchain, introduced a transparent and tamper-proof ledger for recording transactions. Since then, the cryptocurrency landscape has evolved with the emergence of various alternative coins (altcoins) and innovative blockchain projects.

While cryptocurrencies like Bitcoin have offered a degree of decentralization and security, they have not fully addressed issues related to wealth inequality, speculation, and economic fairness. This whitepaper introduces Ruthenium as a cryptocurrency project aimed at aligning financial interests with the well-being of all participants, particularly the working class.

# Ruthenium : Anti-hoarding electronic cash system
Ruthenium is founded on several core design principles that guide its development and functionality:
* **Discouraging Speculation:** Ruthenium's design discourages speculative behavior by introducing mechanisms that make it less attractive for traders and speculators.
* **Universal Income:** To rebalance wealth distribution, the economic model of Ruthenium provides a universal income to its users, ensuring that even individuals with limited resources can participate and thrive within the cryptocurrency's ecosystem.

## 1. Balance Evolution
The main difference compared to most of cryptocurrencies is that the wallet balance is evolving over time. Some of them propose a basic income (like [Ğ1][1]), others have demurrage fees (like [Freicoin][2]). Ruthenium proposes an alternative combination of both income and demurrage fees.

The following will describe the balance evolution philosophy whereas the balance evolution calculus is detailed in the [balance evolution](../Bluepaper#3-balance-evolution) section of the [bluepaper](../Bluepaper).

### 1. 1. Coins Disintegration
Similar to the natural decay of the [ruthenium][3] 106 $(^{106}Ru)$ [radioisotope][4], wallet amounts in Ruthenium also experience disintegration.

The Ruthenium's half-life (373.59 days) have been chosen because it is close to one year, ensuring that a wallet balance is halved almost each year, counterbalancing the best existing speculative revenues that might sometimes reach 200% a year.

[comment]: <> (TODO: mention existing systems providing a yield of 200% a year)

### 1. 2. Income Distribution
Ruthenium introduces a unique income distribution model designed to promote fairness and economic stability. Every single human is eligible to receive an income after fulfilling the following:
* Being registered in [Proof of Humanity](#2-proof-of-humanity).
* Having spent at least one [particle](#3-currency).

### 1. 3. Combination Result
Combining [disintegration](#1-1-coins-disintegration) and [income](#1-2-income-distribution), the wallet balance will evolve differently depending on the initial balance.

As shown on the [graphical representation](#1-4-graphical-representation) **Figure 1**:
* The balance of a wallet which address is not registered in [Proof of Humanity](#2-proof-of-humanity) will simply decay.
* Concerning a wallet which address is registered in [Proof of Humanity](#2-proof-of-humanity), the behavior will be the following:
  * Above the balance limit, the wallet balance will decay to reach the balance limit.
  * Below the balance limit, the wallet balance will grow to reach the balance limit, according to the [income distribution](#1-2-income-distribution) principle.

The balance limit is set to 50,000 Rutheniums because, according to the [Global Wealth Report 2023][5], the [financial wealth per adult](../Sources#financial-wealth-per-adult) is about 50,000 USD.

[comment]: <> (TODO: explain more in details the motivation to start with a 1Ruthenium/1USD parity)

The Ruthenium's main network is set to provide an income of 1,000 coins over a period of one half-life if the wallet was initially empty and then, leading to a maximum income of around 3,300 coins for the same period with an initial wallet balance of around 15,600 coins, as shown on the [graphical representation](#1-4-graphical-representation) **Figure 2**.

[comment]: <> (TODO: why 1000? explain)

### 1. 4. Graphical Representation
|[![ruthenium-balance-evolution](https://github.com/my-cloud/ruthenium/assets/25606221/e5d8b735-33b3-4e7d-8a24-b1ffaf235257)](https://www.desmos.com/calculator/bhgeco7jek)|[![ruthenium-income-evolution](https://github.com/my-cloud/ruthenium/assets/25606221/85890c11-c101-4657-9226-8f0ca70145ec)](https://www.desmos.com/calculator/wrk2ypit4m)|
|---|---|
| <div style="text-align:center">***Figure 1** Ruthenium wallet balance evolution over time* | <div style="text-align:center">***Figure 2** Ruthenium income evolution depending on initial balance* |

## 2. Proof of Humanity
[Proof of Humanity][5] was conceptualized by [Santiago Siri][6]. It is a system combining social verification with video submission in order to create a Sybil-proof list of humans. It is meant to be used by individuals as a point-of-entry to a myriad of new use cases that require Sybil-resistance to be able to be deployed at scale and also to be plugged into a variety of existing and new applications in need for such identity systems.

This ensures that each real human owns only one registered wallet address.

## 3. Currency
The Ruthenium network includes its own built-in currency, called Ruthenium coin.

Coins can be split into smaller units to facilitate smaller transactions. A particle is the smallest denomination of Ruthenium, equivalent to 100 millionth of a Ruthenium coin.

## 4. Security Measures
Ruthenium is committed to maintaining a secure and resilient network. To achieve this, the following security measures have been implemented (see the [network operation](../Bluepaper#2-network-operation) section of the [bluepaper](../Bluepaper) for technical information).

### 4.1. Validation and Verification
Nodes within the Ruthenium network play a critical role in validating and verifying transactions. The validation process ensures that new transactions meet network criteria before being added to a new block, while verification checks the validity of new blocks.

These steps are essential for preventing fraudulent activities and maintaining network integrity.

### 4.2. Immutable Blockchain
Ruthenium's blockchain is immutable, meaning once transactions are recorded in the ledger, they cannot be altered or deleted. This feature ensures transparency and security, as transaction history remains accessible and tamper-proof.

### 4.3. Sybil Resistance
The consensus mechanism based on [Proof of Humanity](#2-proof-of-humanity) enhances security by limiting the number of validator nodes to one per real human. This reduces the risk of Sybil attacks, excessive energy consumption, and centralization, contributing to the network's robustness.

## 5. Future Developments
Ruthenium is an evolving project with a commitment to continuous improvement. Future developments may include:
* Further enhancements to scalability to accommodate a growing user base.
* Refinements to the economic model to ensure income distribution remains fair and sustainable.
* Security updates and measures to address emerging threats.
* Integration with other blockchain ecosystems to expand utility and accessibility.

Please look at the [roadmaps](../Roadmaps) for more details.

The Ruthenium community plays a crucial role in shaping the project's future. Collaboration and contributions from users, validators, and developers are encouraged to drive the network's evolution.

# Conclusion
The Ruthenium protocol is designed to eliminate any interest in speculating on the value of its coin. It would be necessary to make profits of more than 200% per year just to maintain the initial amount, which seems unrealistic and unnecessary. As a result, speculators would likely prioritize other assets. In addition, capitalization is not profitable beyond 50,000 coins. This cryptocurrency is intended for fair trade and responds to the growing demand for universal [income](#1-2-income-distribution). It is much more lucrative to benefit from the [income](#1-2-income-distribution) than to hope for dividends from financial investment. Furthermore, since the selection of nodes is based on [Proof of Humanity](#2-proof-of-humanity) rather than an energy-intensive algorithm, this protocol also addresses environmental concerns by proposing a sustainable monetary system.

This concept will only come to life with the massive participation of contributors. Each connection of a new validator node to the network will strengthen its robustness. Each user who makes transactions through this protocol will give more credit to the project.

[1]: https://monnaie-libre.fr/la-g1-june/ "La Ğ1 June website"
[2]: http://freico.in/ "Freicoin website"
[3]: https://en.wikipedia.org/wiki/Ruthenium "Ruthenium wikipedia page"
[4]: https://en.wikipedia.org/wiki/Isotopes_of_ruthenium "Isotopes of ruthenium wikipedia page"
[5]: https://www.ubs.com/global/en/family-office-uhnw/reports/global-wealth-report-2023.html#executive "Global Wealth Report 2023 - UBS website"
[6]: https://app.proofofhumanity.id/ "Proof of Humanity website"
[7]: https://www.linkedin.com/in/santisiri/ "Santiago Siri LinkedIn profile"
