# Current State of Explorer Module
In the explorer today there are the following buckets.  

```json
// database buckets
BlockFacts
BlockIDs
BlocksDifficulty
BlockTargets
FileContractHistories
FileContractIDs
SiacoinOutputIDs
SiacoinOutputs
SiafundOutputIDs
SiafundOutputs
TransactionIDs
UnlockHashes

// bucketInternal is used to store values internal to the explorer
Internal

// keys for bucketInternal
BlockHeight
RecentChange
```

Bucket Notes:
Each hash is stored as its own `bucket`.

And API Endpoints:
```json
// Builds a response for the most recent block.
"/explorer"
// Builds a response for the block height.
"/explorer/blocks/:height"
//Searches for a hash.  Can be address, txid, filecontractid, siacoinoutputid, siafundOutputId, unlockhash
"/explorer/hashes/:hash"
```

# Proposed Changes
The current features are a great start. They need hardening to prove useful;  currently it's a 50/50 proposition if the data you request will be returned.

## API Changes
We will add the following features to solidify the Explorer as a completed module:
1. Difficulty/Hashrate History - Getting a history of the difficulty over time will provide the UI with a meaningful statistic to display.  Displaying hashrate history will also be interesting as Obelisks come online
2. Market Price/History & Market Cap - The UI should be able to display the current market price without having to make a callout to a 3rd party API.  We will integrate with the top 3 exchanges and get an average price. We may consider adding a price history for the last 24 hours as well. 
3. Expand the "blocks" endpoint to take range parameters.  This will allow the UI to request a range of blocks to display the most recent N blocks. 
4. Transactions in Last 24 Hours - blockchain.info includes this as really interesting stat.  It should be possible to add to the SIA explorer easily 
6. Wallet Balance - Given an address, get the balance for an address. 
7. Routes - I propose the following new routes: 
```json
"/explorer/blocks?from=${fromBlockHeight}&to=${toBlockHeight}"
"/explorer/market" //Market will return stats about the market's last 24 hour
"/explorer/tx_count" //tx_count will return the number of txs in the last 24 hours
"/explorer/blocks?from=${fromBlockHeight}&to=${toBlockHeight}"
"/explorer/network_history?from=${fromDate}&to=${toDate}" // network_history will return stats about the Sia network over the range.  
"/explorer/balance/${address}
```

## Internal Changes
1. Memory - If we want to handle large volume, we'll need to put an LRU memory cache in place to handle the requests.  It should be a configurable commandline flag.  If no flag is provided, default to None
2. Testing - I haven't investigated why, but currently, the explorer does not consistently return results for hashes we know to be valid.  To make this a useful module, we'll need to investigate and mitigate this problem.
3. Buckets - We will need to include a bucket to store addresses and their balances.  We'll need this data to keep track of wallet balances should a user request them. 
4. Wallet Hooks - We need to hook into the change events to capture wallet balance changes.  This will keep the data fresh for the explorer. 

I haven't identified a need to change the bucket structure.  Existing buckets should work as is.  We may need to add new buckets as we 

## Outstanding questions
1. Performance - We will need to profile the performance of the explorer to ensure it can handle up to 1000 QPS.  This is a minimum for consumer scale applications. 
2. Startup - Taek mentioned that the startup performance of siad is impacted by the explorer.  We'll need to investigate if there is a more efficient way to scan at startup. 