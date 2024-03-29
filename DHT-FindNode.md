Find Node is used to get more nodes it is used within Bucket Refresh, JoinNode, and Routing Table Restarts.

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
	q:find_node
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
		nodes: NODES PACKED IN BYTES (PACKING DEFINED IN SECURE-Nodes)
	}
	ip: REQUESTERS_ADDRESS IN BYTES
}
```