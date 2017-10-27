All bitshare events are stored in a DHT, where the key is just a has of the bitshare block. The key to the bitshare block is stored on the bitshare block chain, which is a separate block chain for every type of bitshare relating to a company. Unlike the blockchain which must be maintained by every node in the network. The bitshare block is only stored on a subset of peers in the network. 

This is designed to reduce the total amount of storage required to store each bitshare block, making it more scalable than would otherwise be the case if every node had to store the bitshare block. Each bitshare block contains multiple bitshare events. 

Let's first examine an example bitshare event.

```json
{
   "owner" : "<the public key of the owner / customer of the event>",
   "organization" : "<the public key of the organization who owns the bitshares>",
   "verifier" : "<the public key of the third party verifier who verified the event",
   "verifier DNS" : "<the DNS name of the verification organization>",
   "type" : "<a code to signify the event type>",
   "payload" : {
                  "bitshares" : "<the number of bitshares exchanged for the event>",
                  "description": "<description of the event>",
                  "currency" : "<the currency type i.e USD, EUR, bitcoins>",
                  "amount" : "<the amount of currency>",
                  "transaction" : "<a pointer to the transaction i.e. transaction id, blockchain hash etc>"
   }

}
```

The payload is typically encrypted with the private key of the verifier to prove the verification entity did indeed verify the transaction. 