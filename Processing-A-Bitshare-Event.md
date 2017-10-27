Every time a customer interacts with a merchant possibly through a third party verifier, a bitshare event needs to be distributed on the network. This is done by creating three separate copies of the event each of which has been signed by the public key of the merchant, the customer and a possible third party verifier like a payment processing system.

The bitshare event in this case would look have one of the following three structures.

```json
{
   "owner_public_key" : "<the public key of the owner / customer of the event>",
   "owner DNS" : "<the DNS name of the owner's account>",
   "owner_hash" : "<the hash of the payload signed with the owner's private key>",
   "payload" : {
                  "owner_account_id" : "<the account_id of the owner / customer of the event>",
                  "organization_account_id" : "<the account_id of the organization who owns the bitshares>",
                  "verifier_account_id" : "<the account_id of the third party verifier who verified the event>",
                  "type" : "<a code to signify the event type>",
                  "bitshares" : "<the number of bitshares exchanged for the event>",
                  "description": "<description of the event>",
                  "currency" : "<the currency type i.e USD, EUR, bitcoins>",
                  "amount" : "<the amount of currency>",
   }

}
```

```json
{
   "organization_public_key" : "<the public key of the organization who owns the bitshares>",
   "organization DNS" : "<the DNS name of the organization",
   "organization_hash" : "<the hash of the payload signed with the organization's private key>",
   "payload" : {
                  "owner_account_id" : "<the account_id of the owner / customer of the event>",
                  "organization_account_id" : "<the account_id of the organization who owns the bitshares>",
                  "verifier_account_id" : "<the account_id of the third party verifier who verified the event>",
                  "type" : "<a code to signify the event type>",
                  "bitshares" : "<the number of bitshares exchanged for the event>",
                  "description": "<description of the event>",
                  "currency" : "<the currency type i.e USD, EUR, bitcoins>",
                  "amount" : "<the amount of currency>",
   }

}
```

```json
{
   "verifier_public_key" : "<the public key of the third party verifier who verified the event",
   "verifier DNS" : "<the DNS name of the verification organization>",
   "verifier_hash" : "<the hash of the payload signed with the verifier's private key",
   "payload" : {
                  "owner_account_id" : "<the account_id of the owner / customer of the event>",
                  "organization_account_id" : "<the account_id of the organization who owns the bitshares>",
                  "verifier_account_id" : "<the account_id of the third party verifier who verified the event>",
                  "type" : "<a code to signify the event type>",
                  "bitshares" : "<the number of bitshares exchanged for the event>",
                  "description": "<description of the event>",
                  "currency" : "<the currency type i.e USD, EUR, bitcoins>",
                  "amount" : "<the amount of currency>",
   }

}
```

Essentially the payload of each bitshare event has been signed with the private key of each respective party and stored as the hash before being broadcast. If an bitshare event does not have a verifier this field is left blank and not verified by the miners. Each of these bitshare events are then cached at each of the respective miners and combined into a single bitshare event by the winning miner. 