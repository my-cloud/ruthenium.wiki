***
**Preamble:** A fair currency would favor the poorest over the wealthiest. It could intrinsically provide a universal income for small wallets, while also applying fees proportional to capital. This way, users of the cryptocurrency would form a community separate from speculators, who would not be interested in using it. The currency would no longer be subject to price fluctuations that negatively impact small wallets.
***
# Introduction
As cryptocurrencies have risen in popularity, many protocols have introduced innovative ideas based on blockchain technology, such as smart contracts and NTFs. Despite their benefits, the public remains skeptical about the value and legitimacy of cryptocurrencies and blockchain. Many politicians, financial regulators, and others see these technologies solely as an industry for gambling and speculation. This is because a large proportion of cryptocurrency holders use them for speculative purposes, which overshadows the primary motivation that inspired the creators of the first blockchains. It's important to remember that the original purpose of Bitcoin was to protect its holders from the risks of a centralized monetary system. Based on a decentralized system, Bitcoin and most cryptocurrencies meet this need; there is no authority with power over price, liquidity, and transaction validation for most cryptocurrencies. This creates a separation of power between money and state. Additionally, most cryptocurrencies are deflationary. If we look at the long term, the value of the tokens of the main cryptocurrencies has never fallen below their initial price. However, there is price volatility that has no equivalent among non-digital assets. This volatility is mainly due to excessive speculation around the price of crypto assets. This is proof that, although we can talk about the separation of power between money and state, there is no separation of power between money and finance. The only way to achieve this is to eliminate incentives for traders who use a currency as a financial asset.

# Ruthenium : Anticapitalist electronic cash system
The Ruthenium blockchain is in many ways similar to the Bitcoin blockchain, although it does have some differences. The main differences are: 
* Wallet amount decreases over time.
* Each wallet receives an [income](#income) based on its amount if it is registered in [Proof of Humanity](#proof-of-humanity).
* Each validator node must be registered in [Proof of Humanity](#proof-of-humanity).

## Transaction
In Ruthenium, the term "transaction" refers to a signed data package that stores an amount to be sent from a sender wallet to a recipient wallet. Each transaction contains:
* The creation timestamp
* The wallet recipient’s address.
* The wallet sender’s address.
* The sender’s public key.
* The signature.
* The amount.
* The fee.

The sender’s public key is needed to verify the transaction signature when [verifying](#verification) a new [block](#block).

## Block
In Ruthenium, the term "block" refers to a signed data package that stores [transacions](#transaction). Each block contains:
* The creation timestamp.
* The previous block hash.
* The [transactions](#transaction).
* The addresses registered in the [Proof of Humanity](#proof-of-humanity) registry at this block creation time.

## Network
The steps to run the network are as follows:
1. New [transactions](#transaction) are broadcast to all nodes.
1. Every minute, each node [collects](#validation) new [transactions](#transaction) into a [block](#block).
1. Every 10 seconds, each node [verifies](#verification) the new [blocks](#block) of the neighbor’s nodes, selects one of them and broadcasts it to all nodes.
1. Nodes accept the [block](#block) only if all [transactions](#transaction) in it are [valid](#verification) and not already spent. Nodes favor the longest chains and select the one created by the oldest validator.
1. Nodes express their acceptance of the [block](#block) by including it in their local copy of the blockchain; [creating](#validation) the next [block](#block) in the chain, using the hash of the accepted [block](#block) as the previous hash.

## Validation
Each node validates the pending [transactions](#transaction) before adding them to the next block. The algorithm for checking if the [transactions](#transaction) are valid is as follows:
1. Check that the timestamp of the [transaction](#transaction) is greater than that of the previous [block](#block) and is less than 2 minutes in the future.
1. Check that there is one or only one [reward](#reward) per [block](#block).
1. Check that each [transaction](#transaction) timestamp is valid.
1. Check that each [transaction](#transaction) signature is valid.
1. Check that the total [transactions](#transaction) amount to and from a wallet address is less than the wallet amount.

Then, all valid transactions are added to a new [block](#block) with an additional [reward](#reward) [transaction](#transaction).

## Verification
Each node checks the blockchain by checking all new [blocks](#block). A [block](#block) whose reference is not known by the validator node is considered a new [block](#block). The algorithm for checking if a new [block](#block) is valid is as follows:
1. Check if the previous [block](#block) referenced by the [block](#block) exists and is valid.
1. Check that the timestamp of the [block](#block) is exactly 1 minute greater than that of the previous [block](#block) and is not in the future.
1. Check that there is one or only one [reward](#reward) per [block](#block).
1. Check that the [reward](#reward) amount is valid.
1. Check that each [transaction](#transaction) timestamp is valid.
1. Check that each [transaction](#transaction) signature is valid.
1. Check that the total [transactions](#transaction) amount from a wallet address is less than the wallet amount.
1. Check that the [reward](#reward) recipient’s [Proof of Humanity](#proof-of-humanity) is valid for the last [block](#block).

## Proof of Humanity
In Ruthenium, trust is not based on Proof of Work or Proof of Stake. Instead, the protocol uses Proof of Humanity to ensure that only one node is run by a real human.

[Proof of Humanity][1] was conceptualized by [Santiago Siri][2] and ensures that each real human owns only one wallet address.

Using this principle:
* Ruthenium allows only one node per real human. Each validator must be registered in the Proof of Humanity registry with the same Ethereum wallet address that is used by their validator node.
* Ruthenium pays a basic [income](#income) to humans registered in the Proof of Humanity registry with the same Ethereum wallet address used by their wallet.

Among the trusted nodes, the one which have not been selected for the longest time is selected to [create](#validation) the next block.

## Reward
A validator gets a reward each time he [validates](#validation) a new [block](#block). The reward amount is equivalent to the addition of the fees of each [transaction](#transaction) of the [created](#validation) [block](#block).

## Income
Each single human is eligible to receive an income. To receive this income, only the two following things are needed:
* Being registered in the [Proof of Humanity](#proof-of-humanity) registry with an Ethereum wallet address.
* Having spent some tokens from a Ruthenium wallet having the same address as the Ethereum one used to register in the [Proof of Humanity](#proof-of-humanity) registry.

It means that, if the [Proof of Humanity](#proof-of-humanity) registration expires, a new registration and a new spending is required to get the income.

For each minute, the income calculus formula is as follows:

${N}$: the wallet amount  

$$
income=N^{0.54692829}
$$

The figure below presents the evolution of the income amount depending on the wallet amount. We can see that the highest income amount (0.0282 Ruthenium per minute) is reached for a wallet amount of around 26,000 Rutheniums.

![image](https://user-images.githubusercontent.com/25606221/195637687-f41f2ef2-7108-4d39-bbce-5343ada5a2ea.png)

## Disintegration
The [ruthenium][3] 106 $(^{106}Ru)$ [radioisotope][4] has a half-life of 373.59 days. In the same vein, Ruthenium wallets amounts also disintegrate. The wallet amount is calculated on demand by reading the blockchain [transactions](#transaction). The following formula is applied before each [transaction](#transaction) and after the last one, to obtain the disintegrated wallet amount:

${λ}$: the decay constant  
${t_{1/2}}$: the $^{106}Ru$ half-life  
${t}$: the elapsed time  
${N_0}$: the wallet initial amount  
${N_t}$: the wallet amount at time ${t}$

$$
λ=log⁡(2)/t_{1/2}
$$

$$
N_t=N_0e^{-λt}
$$

As we can see in the figure below, combining the disintegration with the [income](#income), any wallet amount tends to 100,000 Rutheniums:
* If a human holds more than 100,000 Rutheniums, his wallet amount will decrease over time.
* If a human holds less than 100,000 Rutheniums, his wallet amount will increase over time.

![image](https://user-images.githubusercontent.com/25606221/195612116-a86a6a97-695a-4c68-8462-17bc81c2ce3b.png)

## Wallet
*To be described*
## Node
*To be described*
## Scalability
*To be described*
## Deflation
*To be described*


# Conclusion
The Ruthenium protocol is designed to eliminate any interest in speculating on the value of its token. It would be necessary to make profits of more than 200% per year just to maintain the initial amount, which seems unrealistic and unnecessary. As a result, speculators would likely prioritize other assets. In addition, capitalization is not profitable beyond 100,000 tokens. This cryptocurrency is intended for fair trade and responds to the growing demand for universal [income](#income). It is much more lucrative to benefit from the [income](#income) or [rewards](#reward) than to hope for dividends from financial investment. Furthermore, since the selection of nodes is based on [Proof of Humanity](https://chat.openai.com/chat/be93e043-aea3-44da-a574-b23620789302#proof-of-humanity) rather than an energy-intensive algorithm, this protocol also addresses environmental concerns by proposing a sustainable monetary system.

This concept will only come to life with the massive participation of contributors. Each connection of a new validator node to the network will strengthen its robustness. Each user who makes [transactions](#transaction) through this protocol will give more credit to the project.

[1]: https://app.proofofhumanity.id/ "Proof of Humanity website"
[2]: https://www.linkedin.com/in/santisiri/ "Santiago Siri LinkedIn profile"
[3]: https://en.wikipedia.org/wiki/Ruthenium "Ruthenium wikipedia page"
[4]: https://en.wikipedia.org/wiki/Isotopes_of_ruthenium "Isotopes of ruthenium wikipedia page"