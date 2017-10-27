Bitshare mining differs from that specified in the bitcoin protocol in the way the bitshare is distributed to both the miner and the organization which the bitshare represents. The miner who finds a solution to the cryptographic problem is allowed to insert a bitshare reward for themselves, but they must also assign a percentage of the bitshare reward to the organization. This allows the organization to further distribute the bitshare in accordance with transactions that take place between the organization and the customer. 

The ledger for a given bitshare mining process would thus be updated as follows 

```json
"ledger" : [
   {"account_x" : "<the bitshare amount of user x>"},
   {"account_y" : "<the bitshare amount of user y>"},
   {"account_miner" : "<the updated bitshare amount for the chosen miner - chosen by the network>"}
   {"account_organization" : "<the updated bitshare amount for the chosen organization - chosen by the network>"}

]
```