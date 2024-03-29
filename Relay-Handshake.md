Handshakes are different for Clients and Servers as both have different data to send.

Client
-----
We will not sign anything to prevent the relay from knowing who the requester is.
The Diffie Helmen Key Pair should be generated per connection.
The IV should be generated per connection and Sudo Random.

```
+-----------------------------+---------------+------------+
| 4 BYTE DH PUBLIC_KEY LENGTH | DH PUBLIC_KEY | 16 BYTE IV |
+-----------------------------+---------------+------------+
```

Server
-----
The Servers handshake is almost identical to the Clients, however it contains a signature. The Signature should be the Diffie Helmen Public Key signed by the Node RSA Public Key. The RSA key used to sign should match the one used in the Kademlia DHT.

```
+-----------------------------+---------------+--------------------+
| 4 BYTE DH PUBLIC_KEY LENGTH | DH PUBLIC_KEY | 256 BYTE SIGNATURE |
+-----------------------------+---------------+--------------------+
```