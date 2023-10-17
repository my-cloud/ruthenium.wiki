## 1. Blockchain Structure
Ruthenium's blockchain structure shares similarities with Bitcoin, as it serves as the underlying ledger for all transactions within the network.
It does have some differences though. The main differences are:
* The [block](#1.-1.-Block) data structure holds additional fields for added and removed registered addresses.
* The [output](#1.-4.-Output) data structure holds an additional field to know whether the address is registered in the [Proof of Humanity](#2.-8.-Proof-of-Humanity) registry or not.

### 1. 1. Block
The term "block" refers to a data package that stores [transactions](#1.-2.-Transaction). Each block contains:
* The creation timestamp.
* The previous block hash.
* The [transactions](#1.-2.-Transaction).
* The addresses newly added in the [Proof of Humanity](#2.-8.-Proof-of-Humanity) registry.
* The addresses newly removed from the [Proof of Humanity](#2.-8.-Proof-of-Humanity) registry.

### 1. 2. Transaction
The term "transaction" refers to a data package that stores inputs and outputs. Each transaction contains:
* The ID.
* The [inputs](#1.-3.-Input).
* The [outputs](#1.-4.-Output).
* The creation timestamp.

### 1. 3. Input
The term "input" refers to a data package that stores a reference to an [output](#1.-4.-Output). Each input contains:
* The output index.
* The transaction ID.
* The public key.
* The signature.

### 1. 4. Output
The term "output" refers to a data package that stores an amount to be sent to a wallet address. Each output contains:
* The address.
* Whether the address is registered in the [Proof of Humanity](#2.-8.-Proof-of-Humanity) registry or not.
* The value.

## 2. Network Operation
The noticeable specificities of Ruthenium's network are:
* The [blocks](#1.-1.-Block) are [created](#2.-2.-Validation) at fixed intervals of time.
* The [consensus mechanism](#2.-7.-Consensus-Mechanism) is based on [Proof of Humanity](#2.-8.-Proof-of-Humanity).

### 2. 1. Process
The steps to run the network are as follows:
1. Every 10 seconds, each node is randomly connected to 8 other nodes called neighbors.
1. New [transactions](#1.-2.-Transaction) are broadcast to all nodes.
1. Every minute, each node [collects](#2.-2.-Validation) pending [transactions](#1.-2.-Transaction) into a [block](#1.-1.-Block).
1. Every 10 seconds, each node [verifies](#2.-3.-Verification) the new [blocks](#1.-1.-Block) of the neighbor’s nodes and [selects](#2.-7.-Consensus-Mechanism) one of them.
1. Nodes express their acceptance of the [block](#1.-1.-Block) by including it in their local copy of the blockchain; [creating](#2.-2.-Validation) the next [block](#1.-1.-Block) in the chain, using the hash of the accepted [block](#1.-1.-Block) as the previous hash.

### 2. 2. Validation
Each node [checks](#2.-3.-2.-Transaction-Checking) the [pending transactions](#2.-4.-Transactions-Pool) before adding them to the next block.

Each rejected [transaction](#1.-2.-Transaction) is removed from the transactions pool.

Additionally, the following checks are done:
1. Check that each registered [transaction](#1.-2.-Transaction) [output](#1.-4.-Output) address that is not in the [local registered addresses](#2.-5.-Registered-Addresses-Pool) is registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity). The address will be included to the next [block](#1.-1.-Block) as added registered address if true.
1. Check that each [local registered address](#2.-5.-Registered-Addresses-Pool) is registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity). The address will be included to the next [block](#1.-1.-Block) as removed registered address if false.

Then, all valid transactions are added to the next [block](#1.-1.-Block) with an additional [reward](#2.-9.-Reward) [transaction](#1.-2.-Transaction).

### 2. 3. Verification
Each node verifies neighbor's blockchain by [checking](#2.-3.-1.-Block-Checking) all new [blocks](#1.-1.-Block). A [block](#1.-1.-Block) whose reference is not known by the validator node is considered a new [block](#1.-1.-Block).

Additionally, the following checks are done for the last block:
1. Check that the [reward](#2.-9.-Reward) recipient’s address is registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity).
1. Check that each added registered address is registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity).
1. Check that each removed registered address is not registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity).

#### 2. 3. 1. Block Checking
The algorithm for checking if a [block](#1.-1.-Block) is valid is as follows:
1. Check if the previous [block](#1.-1.-Block) referenced by the [block](#1.-1.-Block) exists and is valid.
1. Check that the [block](#1.-1.-Block) timestamp is valid.
1. Check that there is one or only one [reward](#2.-9.-Reward) per [block](#1.-1.-Block).
1. Check that the [reward](#2.-9.-Reward) amount is valid.
1. Check that each [transaction](#1.-2.-Transaction) is [valid](#2.-3.-2.-Transaction-Checking).
1. Check that each registered [transaction](#1.-2.-Transaction) [output](#1.-4.-Output) address is in the [local registered addresses](#2.-5.-Registered-Addresses-Pool).

#### 2. 3. 2. Transaction Checking
The algorithm for checking if a [transaction](#1.-2.-Transaction) is valid is as follows:
1. Check that the [transaction](#1.-2.-Transaction) timestamp is valid.
1. Check that each [transaction](#1.-2.-Transaction) [output](#1.-4.-Output) signature is valid.
1. Check that each [transaction](#1.-2.-Transaction) [output](#1.-4.-Output) has not [already been spent](#2.-6.-Unspent-Transaction-Outputs-Pool).

### 2. 4. Transactions Pool
The transactions pool is a local node storage for transactions that have not already been included into a block.

The pool is updated each time the blockchain changes and each time a transaction is broadcast to the node.

### 2. 5. Registered Addresses Pool
The registered addresses pool is a local node storage for addresses that are known to be registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity).

The pool is updated each time the blockchain changes.

### 2. 6. Unspent Transaction Outputs Pool
The unspent transaction outputs (UTXOs) pool is a local node storage for transaction outputs that are not already referenced by an input that is in the blockchain.

The pool is updated each time the blockchain changes.

### 2. 7. Consensus Mechanism
A fundamental aspect of Ruthenium's design is its unique consensus mechanism based on [Proof of Humanity](#2.-8.-Proof-of-Humanity). Unlike traditional Proof of Work (PoW) or Proof of Stake (PoS) systems, [Proof of Humanity](#2.-8.-Proof-of-Humanity) ensures that only one validator node is run by a real human.

The validator node adds a [reward](#2.-9.-Reward) [transaction](#1.-2.-Transaction) to the newly created [block](#1.-1.-Block). The [output](#1.-4.-Output) address is considered as the validator address.

A validator is trusted only if its address is registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity). The network will only accept [blocks](#1.-1.-Block) that have been created by a trusted validator node

Among trusted nodes, the system selects the one with the longest blockchain that has not been selected for the longest period. Each node, upon [verifying](#2.-3.-Verification) this selected node's blockchain, will substitute its own with the selected one.
Nodes favor the longest chains and select the one created by the oldest validator

### 2. 8. Proof of Humanity
[Proof of Humanity][1] was conceptualized by [Santiago Siri][2]. It is a system combining social verification with video submission in order to create a Sybil-proof list of humans. It is meant to be used by individuals as a point-of-entry to a myriad of new use cases that require Sybil-resistance to be able to be deployed at scale and also to be plugged into a variety of existing and new applications in need for such identity systems.

This ensures that each real human owns only one registered wallet address.

### 2. 9. Reward
A validator adds a reward [transaction](#1.-2.-Transaction) to a newly created [block](#1.-1.-Block). The reward amount is equivalent to the addition of the fees of each [transaction](#1.-2.-Transaction) of the [created](#2.-2.-Validation) [block](#1.-1.-Block).

The reward [transaction](#1.-2.-Transaction) does not contain any [input](#1.-3.-Input) and contains a single [output](#1.-4.-Output).

## 3 Currency
The Ruthenium network includes its own built-in currency, called Ruthenium as well.

Rutheniums can be split into smaller units to facilitate smaller transactions. A particle is the smallest denomination of Ruthenium, equivalent to 100 millionth of a Ruthenium.

## 4. Balance Evolution
The main difference compared to most of cryptocurrencies is that the wallet balance is evolving over time. Some of them propose a basic income (like [Ğ1][3]), others have demurrage fees (like [Freicoin][4]). Ruthenium includes both.

### 4. 1. Income Distribution
Ruthenium introduces a unique income distribution model designed to promote fairness and economic stability. Every single human is eligible to receive an income after fulfilling the following:
* Being registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity).
* Having spent at least one [particle](#3-Currency).

### 4. 2. Disintegration
Similar to the natural decay of the [ruthenium][5] 106 $(^{106}Ru)$ [radioisotope][6], wallet amounts in Ruthenium also experience disintegration.

The balance of a wallet which address is not registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity) will simply decay.

Concerning a wallet which address is registered in [Proof of Humanity](#2.-8.-Proof-of-Humanity), the behavior will be the following:
* Above the balance limit, the wallet balance will decay to reach the balance limit.
* Below the balance limit, the wallet balance will grow to reach the balance limit.

### 4. 3. Formula

${x}$: the time in days  
${h}$: the $^{106}Ru$ half-life in days  
${N_0}$: the wallet initial balance  
${l}$: the balance limit  
${i}$: the income after a period of h for x = 0

Balance evolution formula for non-registered addresses:

$f(x)=N_0·e^{-x·ln(2)/h}$

Balance evolution formula for registered addresses above the balance limit ($l$):

$g_L(x)=(N_0-l)·e^{-x·ln(2)/h}+l$

Balance evolution formula for registered addresses below the balance limit ($l$):

$g_l(x)=-l·e^{-(x·ln(2)/(k_2·h)+(-ln((l-y)/l))^{1/k_1})^{k_1}}+l$

with:
* $k_1=3-2ln(2i)/ln(l)$
* $k_2=ln(2)/(-ln(1-i/l))^{1/k_1}$

| Ruthenium wallet balance evolution over time | Ruthenium income evolution depending on initial balance |
|---|---|
|[![ruthenium-balance-evolution](https://github.com/my-cloud/ruthenium/assets/25606221/e5d8b735-33b3-4e7d-8a24-b1ffaf235257)](https://www.desmos.com/calculator/bhgeco7jek)|[![ruthenium-income-evolution](https://github.com/my-cloud/ruthenium/assets/25606221/85890c11-c101-4657-9226-8f0ca70145ec)](https://www.desmos.com/calculator/wrk2ypit4m)|

[1]: https://app.proofofhumanity.id/ "Proof of Humanity website"
[2]: https://www.linkedin.com/in/santisiri/ "Santiago Siri LinkedIn profile"
[3]: https://monnaie-libre.fr/la-g1-june/ "La Ğ1 June website"
[4]: http://freico.in/ "Freicoin website"
[5]: https://en.wikipedia.org/wiki/Ruthenium "Ruthenium wikipedia page"
[6]: https://en.wikipedia.org/wiki/Isotopes_of_ruthenium "Isotopes of ruthenium wikipedia page"
