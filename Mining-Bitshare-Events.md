An individual peer can be chosen to act as a miner for a particular organization in exchange for bitshare in that organization. A miner must supply evidence that they have a solution to the cryptographic hash of the bitshare event payload. The miner must also have a copy of the three privately signed hashes provided by each party to verify the bitshare event. If they fulfill these two requirements they can broadcast their cryptographic hash solution along with an aggregated bitshare event. 

Each peer in the network can then validate the solution and if valid, update their copy of the bitshare block chain. The bitshare event is placed in a DHT, where the hash of the bitshare event is used as the key in the DHT. The bitshare event is then linked to the bitshare block chain using this key and conversely the bitshare event is linked to the blockchain using a hash of the current entry in the block chain. In addition the miner is allowed to place a small reward in the ledger to update their bitshare ownership.

Firstly lets look at a given entry in the bitshare block chain.

```json
{
   "previous_transaction" : "<the hash of the previous transaction>",
   "bitshare_event_key" : "<a hash of the corresponding bitshare event, forms a DHT key>",
   "bitshare_ledger_key" : "<a hash of the updated bitshare ledger, forms a DHT key>",
   "miner_account_id" : "<the id of the miner that supplied the cryptographic solution",
   "cryptographic_solution" : "<the given cryptographic solution>"

}
```

The "previous_transaction" is just a hash of the entire json block. The "bitshare_ledger_key" allows the ledger to be distributed amount a subset of peers as apposed to storing the entire snapshot of ledger. A copy of the ledger after the bitshare event has been mined would look as follows.

```json
"ledger" : [
   {"account_x" : "<the bitshare amount of user x>"},
   {"account_y" : "<the bitshare amount of user y>"},
   {"account_miner" : "<the updated bitshare amount for the chosen miner - chosen by the network>"}

]
```

The updated miner bitshare ownership can be verified by the network to be the correct amount by looking at the previous ledger entry.

