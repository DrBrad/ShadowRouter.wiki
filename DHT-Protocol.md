The DHT Protocol uses UDP Kademlia similar to BitTorrent, however we have added some changes to stop various attack methods. These changes are adding PUBLIC_KEY to all messages along with a signature. All messages should be sent and received as Bencode.

> [!NOTE]
> Error Messages will not contain `id` (UID), `k` (Public-Key), or `s` (Signature)

Example
-----
The PUBLIC_KEY is within the inner object of the message at the same level as the UID using the key `k`.

```
{
    d: {
        //MESSAGE DATA
    }
    s: SIGNATURE AS 256 BYTES
}
```

All request and response messages should contain the following, which is inside the `d`.

```
{
	t: TRANSACTION_ID - 6 BYTES
	v:1.0
	y:r
	r:{
		id: UID IN BYTES
		k: PUBLIC_KEY IN BYTES
	}
}
```

The `y` key defines the message type. These are the allowed methods:
| Method | Values | Inner Key |
| ------------- | ------------- | ------------- |
| REQUEST | q | a |
| RESPONSE | r | r |
| ERROR | e | e |