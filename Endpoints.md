# Proposed Routes

`/explorer/v1/hash/:id`

This resolves the relevant block-id, txid, address, etc. There will be a master hash map that maps all the ids to its relevant bucket-type. 

`/explorer/v1/addr/:addr`

This endpoint resolves the wallet details of a single public address.

`/explorer/v1/block/:height`

Given a valid block-height, this endpoint will return the block details.

`/explorer/v1/status`

This will give the web-app details of current statistics (network difficuty, current block, active hosts, etc).

`/explorer/v1/sync`

This endpoint will send back the sync status of the consensusdb.

`/explorer/v1/peers`

Peers will return the number of peers the current siad module is connected to.

`/explorer/v1/estfee`

This will return the estimated fee of the network.





