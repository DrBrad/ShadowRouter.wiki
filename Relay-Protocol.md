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