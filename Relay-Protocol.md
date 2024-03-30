Relay protocol is done through TCP, before you start relaying you must first handshake to ensure the connection is secure. You should make sure that all nodes within the circuit are on different IPs, or better different ASNs to prevent nodes from being able to decrypt traffic.

The client should be the first one to send a message, the example is below.
```
+---------------+
| 2 Byte Header |
+---------------+
```
The header is a constant which is `SR`.
You then should proceed with a [Handshake](https://github.com/DrBrad/ShadowRouter/wiki/Relay-Handshake).

At this point the server should send the header above, and a server [Handshake](https://github.com/DrBrad/ShadowRouter/wiki/Relay-Handshake).

The Encryption currently only supports `AES/CTR/NoPadding` `256`. All messages after the handshake should be encrypted. We will create the secret using a `SHA-256` of the Diffie Helmen generated secret.

The user will now send a [Command](https://github.com/DrBrad/ShadowRouter/wiki/Relay-Commands).
Once the server has finished the command it will send the client one of the following bytes.

| Method | Values |
| ------------- | ------------- |
| CONNECTED | 0x00 |
| ERROR | 0x01 |

Now the relay will start relaying all data from the client to the requested server.
