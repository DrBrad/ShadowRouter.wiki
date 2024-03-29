The Ping command will verify that the Node is alive. This is used after receiving Nodes from a FIND_NODE response, which occurs during the Bucket/Stale Refresh and the JoinNode.

Example
-----
The example below shows the message in a JSON format for readability, however all Nodes should be sent and received as Bencode.

Request
-----
The `y`, `q`, `t` is all described within the [DHT Protocol](https://github.com/DrBrad/ShadowRouter/wiki/DHT-Protocol)

```
{
	t: TRANSACTION_ID - 6 BYTES
	v:1.0
	y:q
	q:ping
	a:{
		id: UID IN BYTES
		k: PUBLIC_KEY IN BYTES
	}
}
```

Response
-----
The `y`, `r`, `t` is all described within the [DHT Protocol](https://github.com/DrBrad/ShadowRouter/wiki/DHT-Protocol),
and the node encoding is described in [Secure Nodes](https://github.com/DrBrad/ShadowRouter/wiki/Secure-Nodes).
The `ip` is a packed, 4 bytes for IPv4 and 16 bytes for IPv6 with an additional 2 bytes for port.

```
{
	t: TRANSACTION_ID - 6 BYTES
	v:1.0
	y:r
	r:{
		id: UID IN BYTES
		k: PUBLIC_KEY IN BYTES
		nodes: UP TO 20 NODES IN BYTES - DESCRIBED IN SecureNode page
	}
	ip: REQUESTERS_ADDRESS IN BYTES
}
```