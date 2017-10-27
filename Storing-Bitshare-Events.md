All bitshare events are stored in a DHT, where the key is just a has of the bitshare block. The key to the bitshare block is stored on the bitshare block chain, which is a separate block chain for every type of bitshare relating to a company. Unlike the blockchain which must be maintained by every node in the network. The bitshare block is only stored on a subset of peers in the network. 

This is designed to reduce the total amount of storage required to store each bitshare block, making it more scalable than would otherwise be the case if every node had to store the bitshare block. Each bitshare block contains multiple bitshare events. 

Let's first examine an example bitshare event.

```json
{
   "owner_public_key" : "<the public key of the owner / customer of the event>",
   "organization_public_key" : "<the public key of the organization who owns the bitshares>",
   "verifier_public_key" : "<the public key of the third party verifier who verified the event>",
   "owner DNS" : "<the DNS name of the owner>",
   "organization DNS" : "<the DNS name of the organization",
   "verifier DNS" : "<the DNS name of the verification organization>",
   "type" : "<a code to signify the event type>",
   "owner_hash" : "<the hash of the payload signed with the owner's private key>",
   "organization_hash" : "<the hash of the payload signed with the organization's private key>",
   "verifier_hash" : "<the hash of the payload signed with the verifier's private key",
   "transaction" : "<this is a pointer to the transaction on the block chain to prevent double spending>",
   "payload" : {
                  "owner_account_id" : "<the account_id of the owner / customer of the event>",
                  "organization_account_id" : "<the account_id of the organization who owns the bitshares>",
                  "verifier_account_id" : "<the account_id of the third party verifier who verified the event>",
                  "bitshares" : "<the number of bitshares exchanged for the event>",
                  "description": "<description of the event>",
                  "currency" : "<the currency type i.e USD, EUR, bitcoins>",
                  "amount" : "<the amount of currency>",
                  "crypto_transaction" : "<a pointer to the transaction on the block chain for the cryptocurrency used"
   }

}
```

In the case of a cryptographic transaction, there is no verifier present in which case this field can be disregarded. The bitshare hash is a hash of the payload signed by the private key of each respective party. To validate the bitshare event, the owner_hash,  organization_hash and verifier_hash must match when decrypted with each respective public key. Also most important is the transaction which allows the bitshare event to be uniquely identified in time on the bitshare block chain to avoid double spending. The transaction on the block chain should have an equivalent pointer to this bitshare event, creating a isolated closed loop.

A bitshare block is just a collection of bitshare events that have been collected by a miner who first finds the cryptographic hash solution. Once this occurs. the bitshare block chain is updated and the a bitshare block is inserted into a DHT.