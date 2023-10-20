## 1. Blockchain Structure
Ruthenium's blockchain structure shares similarities with Bitcoin, as it serves as the underlying ledger for all transactions within the network.
It does have some differences though. The main differences are:
* The [block](#1-1-block) data structure holds additional fields for added and removed registered addresses.
* The [output](#1-4-output) data structure holds an additional field to know whether an income should be generated based on its value or not.

### 1. 1. Block
The term "block" refers to a data structure that stores [transactions](#1-2-transaction). Each block contains:
* The creation timestamp.
* The previous block hash.
* The [transactions](#1-2-transaction).
* The addresses newly added in the [Proof of Humanity](./Whitepaper#2-proof-of-humanity) registry.
* The addresses newly removed from the [Proof of Humanity](./Whitepaper#2-proof-of-humanity) registry.

### 1. 2. Transaction
The term "transaction" refers to a data structure that stores inputs and outputs. Each transaction contains:
* The ID.
* The [inputs](#1-3-input).
* The [outputs](#1-4-output).
* The creation timestamp.

### 1. 3. Input
The term "input" refers to a data structure that stores a reference to an [output](#1-4-output). Each input contains:
* The output index.
* The transaction ID.
* The public key.
* The signature.

### 1. 4. Output
The term "output" refers to a data structure that stores an amount to be sent to a wallet address. Each output contains:
* The address.
* Whether the address is registered in the [Proof of Humanity](./Whitepaper#2-proof-of-humanity) registry or not.
* The value.

## 2. Network Operation
The noticeable specificities of Ruthenium's network are:
* The [blocks](#1-1-block) are [created](#2-2-validation) at fixed intervals of time.
* The [consensus mechanism](#2-7-consensus-mechanism) is based on [Proof of Humanity](./Whitepaper#2-proof-of-humanity).

### 2. 1. Process
The steps to run the network are as follows:
1. Every 10 seconds, each node is randomly connected to 8 other nodes called neighbors.
1. New [transactions](#1-2-transaction) are broadcast to all nodes.
1. Every minute, each node [collects](#2-2-validation) pending [transactions](#1-2-transaction) into a [block](#1-1-block).
1. Every 10 seconds, each node [verifies](#2-3-verification) the new [blocks](#1-1-block) of the neighbor’s nodes and [selects](#2-7-consensus-mechanism) one of them.
1. Nodes express their acceptance of the [block](#1-1-block) by including it in their local copy of the blockchain; [creating](#2-2-validation) the next [block](#1-1-block) in the chain, using the hash of the accepted [block](#1-1-block) as the previous hash.

### 2. 2. Validation
Each node [checks](#2-3-2-transaction-checking) the [pending transactions](#2-4-transactions-pool) before adding them to the next block.

Each rejected [transaction](#1-2-transaction) is removed from the transactions pool.

Additionally, the following checks are done:
1. Check that each yielding [transaction](#1-2-transaction) [output](#1-4-output) address that is not in the [local registered addresses](#2-5-registered-addresses-pool) is registered in [Proof of Humanity](./Whitepaper#2-proof-of-humanity). The address will be included to the next [block](#1-1-block) as added registered address if true.
1. Check that each [local registered address](#2-5-registered-addresses-pool) is registered in [Proof of Humanity](./Whitepaper#2-proof-of-humanity). The address will be included to the next [block](#1-1-block) as removed registered address if false.

Then, all valid transactions are added to the next [block](#1-1-block) with an additional [reward](#2-9-reward) [transaction](#1-2-transaction).

### 2. 3. Verification
Each node verifies neighbor's blockchain by [checking](#2-3-1-block-checking) all new [blocks](#1-1-block). A [block](#1-1-block) whose reference is not known by the validator node is considered a new [block](#1-1-block).

Additionally, the following checks are done for the last block:
1. Check that the [reward](#2-9-reward) recipient’s address is registered in [Proof of Humanity](./Whitepaper#2-proof-of-humanity).
1. Check that each added registered address is registered in [Proof of Humanity](./Whitepaper#2-proof-of-humanity).
1. Check that each removed registered address is not registered in [Proof of Humanity](./Whitepaper#2-proof-of-humanity).

If the verification succeeds, the neighbor blockchain is eligible to be [selected](#2-7-consensus-mechanism).

#### 2. 3. 1. Block Checking
The algorithm for checking if a [block](#1-1-block) is valid is as follows:
1. Check if the previous [block](#1-1-block) referenced by the [block](#1-1-block) exists and is valid.
1. Check that the [block](#1-1-block) timestamp is valid.
1. Check that there is one or only one [reward](#2-9-reward) per [block](#1-1-block).
1. Check that the [reward](#2-9-reward) amount is valid.
1. Check that each [transaction](#1-2-transaction) is [valid](#2-3-2-transaction-checking).
1. Check that each [transaction](#1-2-transaction) yielding [output](#1-4-output) address is in the [local registered addresses](#2-5-registered-addresses-pool).

#### 2. 3. 2. Transaction Checking
The algorithm for checking if a [transaction](#1-2-transaction) is valid is as follows:
1. Check that the [transaction](#1-2-transaction) timestamp is valid.
1. Check that each [transaction](#1-2-transaction) [input](#1-3-input) is [valid](#2-3-3-input-checking).
1. Check that each [transaction](#1-2-transaction) [output](#1-4-output) is [valid](#2-3-4-output-checking).

#### 2. 3. 3. Input Checking
The algorithm for checking if an [input](#1-3-input) is valid is as follows:
1. Check that each [input](#1-3-input) signature is valid.
1. Check that each [input](#1-3-input) references an existing [unspent output](#2-6-unspent-transaction-outputs-pool).
1. Check that each [input](#1-3-input) public key correspond to the address of the [output](#2-6-unspent-transaction-outputs-pool) it references.

#### 2. 3. 4. Output Checking
The algorithm for checking if an [output](#1-4-output) is valid is as follows:
1. Check that each [output](#1-4-output) has not [already been spent](#2-6-unspent-transaction-outputs-pool).
1. Check that there is only one yielding [output](#1-4-output) by address in the [already been spent](#2-6-unspent-transaction-outputs-pool).

### 2. 4. Transactions Pool
The transactions pool is a local node storage for transactions that have not already been included into a block.

The pool is updated each time the blockchain changes and each time a transaction is broadcast to the node.

### 2. 5. Registered Addresses Pool
The registered addresses pool is a local node storage for addresses that are known to be registered in [Proof of Humanity](./Whitepaper#2-proof-of-humanity).

The pool is updated each time the blockchain changes.

### 2. 6. Unspent Transaction Outputs Pool
The unspent transaction outputs (UTXOs) pool is a local node storage for transaction outputs that are not already referenced by an input that is in the blockchain.

The pool is updated each time the blockchain changes.

### 2. 7. Consensus Mechanism
A fundamental aspect of Ruthenium's design is its unique consensus mechanism based on [Proof of Humanity](./Whitepaper#2-proof-of-humanity). Unlike traditional Proof of Work (PoW) or Proof of Stake (PoS) systems, [Proof of Humanity](./Whitepaper#2-proof-of-humanity) ensures that only one validator node is run by a real human.

The validator node adds a [reward](#2-9-reward) [transaction](#1-2-transaction) to the newly created [block](#1-1-block). The [output](#1-4-output) address is considered as the validator address.

A validator is trusted only if its address is registered in [Proof of Humanity](./Whitepaper#2-proof-of-humanity). The network will only accept [blocks](#1-1-block) that have been created by a trusted validator node

Among trusted nodes, the system selects the one with the longest blockchain that has not been selected for the longest period. Each node, upon [verifying](#2-3-verification) this selected node's blockchain, will substitute its own with the selected one.
Nodes favor the longest chains and select the one created by the oldest validator

### 2. 9. Reward
A validator adds a reward [transaction](#1-2-transaction) to a newly created [block](#1-1-block). The reward amount is equivalent to the addition of the fees of each [transaction](#1-2-transaction) of the [created](#2-2-validation) [block](#1-1-block).

The reward [transaction](#1-2-transaction) does not contain any [input](#1-3-input) and contains a single [output](#1-4-output).

## 3. Balance Evolution
While the [balance evolution philosophy](./Whitepaper#1-balance-evolution) is described in the [whitepaper](./Whitepaper), this section focus on a technical and mathematical explanation of the mechanism.

### 3. 1. Principle
The [output data structure](#1-4-output) holds the initial value (*i.e.* the value at its transaction creation time). The current value of an [output](#1-4-output) is calculated on demand according to different [formula](#3-2-formula) depending on if it is yielding.  

The network will [accept](#2-3-4-output-checking) only one yielding [output](#1-4-output) by address.

### 3. 2. Formula
${x}$: the time in days  
${h}$: the $^{106}Ru$ half-life in days  
${N_0}$: the wallet initial balance  
${l}$: the balance limit  
${i}$: the income after a period of h for x = 0

#### 3. 2. 1. Balance evolution formula for non-yielding [output](#1-4-output):

f(x)=N_0·e^{-x·ln(2)/h}$

#### 3. 2. 2a. Balance evolution formula for yielding [output](#1-4-output) above the balance limit ($l$):

$g_L(x)=(N_0-l)·e^{-x·ln(2)/h}+l$

#### 3. 2. 2b. Balance evolution formula for yielding [output](#1-4-output) below the balance limit ($l$):

$g_l(x)=-l·e^{-(x·ln(2)/(k_2·h)+(-ln((l-y)/l))^{1/k_1})^{k_1}}+l$

with:
* $k_1=3-2ln(2i)/ln(l)$
* $k_2=ln(2)/(-ln(1-i/l))^{1/k_1}$
