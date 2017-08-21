# A new Sia Explorer

![](https://static.notion-static.com/3466510f4d9042d28f54c9b1289e5c92/Untitled)

Sia leverages the capacity of blockchain technology to enable distributed networks to reach consensus in a secure and trustless way. Cryptographically secured smart contracts ensure the encryption and transfer of data with no possibility for a third party to interfere in any way.

In order to purchase storage on the Sia network, SiaCoins must be first acquired into the renter's wallet. This is a tedious process (at least for now), which involves opening an exchange account or using an instant services like ShapeShiftr in order to acquire SiaCoins into one's wallet.

## Problem

In the past few months, Sia has experienced a surge in volume due to consumer and developer interest in the platform. This scalibility cause some network issues that were quickly rectified, but during that time many people were frustrated during the withdrawal process at many exchanges, some of which took weeks to resolve.

A large proponent of the frustration was a lack of visibility in the blockchain network. On a normal blockchain, all input and output transactions are visible, and can be traced to a specific wallet address, or transaction id.

However, due to some issues with the explorer codebase, the module provided inconsistent results. To reiterate, while the consensus system worked fine, the explorer database would sometime miss transactions, causing an error on the website, like this:

![](https://static.notion-static.com/52d7619f791b475b9f2e4a7ae69e4b1a/Untitled)

Obviously, not seeing a transaction on the official explorer while the exchange says otherwise cause alot of panic, worry, and anger.

## Current State

Currently, one of Luxor's primary goals in the creation of Sia Explorer 2.0 is to ensure that our consensus update code is rock solid and stable. We plan on using BoltDB to ensure continued compatability, and ease of maintainability with the rest of the Sia daemon module system.

## Improvements

Since we have the ability to improve and extend the core functionality of the explorer module, we took to a simple UX thought excercise to determine some of the core needs Sia users would expect out of a blockchain explorer for data storage.

This is a living template of our design process as we work through the underlying features that hopefully result in a simple-to-use and useful explorer.

## User Profiles

This is a non-exhaustive list of types of users will help frame our decision making process while building the explorer:

---

## Jordan Belfort
![](https://static.notion-static.com/05d01fc1a84f41dbaca7785742f9c709/Untitled)

Trader.

This user will use the blockchain to analyse his own transactions, coming in and out of exchanges. He is paranoid that an exchange is going to steal his coins, and always checks the txids on the explorer after he withdraws.

---

## Goldman Sachs
![](https://static.notion-static.com/6141489023ec4adfa63ddc6115636c45/Untitled)

Exchange.

This user manages thousands of transactions a day. Not manually, of course. He needs to resolve customer issues quickly, and will be primarly using the explorer to trace down any transactions the customer reports is "missing" from the blockchain.

---

## Mark Siaberg
![](https://static.notion-static.com/bdc3cd8ed4d94257bb99eeaf1b285f8b/Untitled)

Developer.

This user is interested in blockchain data storage technology, and wants to use the platform to create some pretty cool apps. He will mainly be using the explorer to better understand how the Sia network works. He will primarily be using the explorer to understand the host selection process, what the automated SLA system (smart contracts) look like, and where he can find more resources on developing for Sia.

---

## Warren Buffett
![](https://static.notion-static.com/3c53feac59bf4eb1aec0b9e33d38c114/Untitled)

Investor.

This user is a large stakeholder in Nebulous Labs. He will periodically check the network to get some general stats, like the current network usage, number of hosts, total storage available. This user will mainly use tools that can track the network's growth, in terms of the coin price, as well as the network throughput.

## Wireframe V1

![](https://static.notion-static.com/c93f3343a5bc4193bdc4c7d5a105e05e/Home.png)

Our homepage centers on the search bar, similar to Google. We assume when someone arrives of the page, most of them are there to paste in a wallet address, txid, or some block height to begin their anlalysis. Rather than having multiple search bars, we can infer the input type once we parse it, and fetch the correct api endpoint to serve the data. This reduces the cognitive load on the user.

Additionally, we added some useful stat card-blocks right underneath the search bar. These stats are representative of the health of the network, as well as a "big picture" look at how the network as grown since you were last here.

Underneath, you will have a streaming list of transactions coming in, as well as a heatmap of hosts.

![](https://static.notion-static.com/fea9a0e54e1d4ebc8578093329e293ab/Tx_Summary.png)

Our transaction summary page will show details of a single transaction hash. It will show the relevant inputs, as well as outputs. We will parse the transactions from the database to determine if it is a wallet tx or a smart-contract tx. This is shown by the icon at the bottom-right of the card.

Current challenges:

- What data do we show in the card?
- How do we link the data between transactions in an understandble way?
- Show miner fees?
- Understand all the different types of transactions that can occur, and create the UI components to handle them:
	- Wallets -> Smart Contract
	- Dust Transactions
	- Smart Contract -> Wallets
	- ???

At the bottom, we will display the block in which the transaction was mined. If it has yet to be mined, the block will not be displayed.

![](https://static.notion-static.com/02c2918b2e4a4462a4b5ab5be291a0da/Host_Explorer.png)

The explorer module aims to help simplify what the hosts operate in the Sia marketplace. We want to make it simple for users to understand host stats. In the future, when users are given the option to choose their own hosts to form contracts with, this module will allow them to "add hosts" like a shopping cart, and download a file that can be parsed by Sia to form contracts with.

Right now, we need to simplify the UI (too many icons), clean up the stats it displays (what stats are relevant?), and think more about how we can make v1 of the explorer module useful.
