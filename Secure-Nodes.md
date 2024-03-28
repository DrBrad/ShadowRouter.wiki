We use a similar node system to BitTorrent, however we keep the public key with the node to ensure that the messages are not subject to MITM attacks. This is because unlike bittorrent where a node just needs to be connected to the network, we need to ensure the node that wishes to relay is contacting the correct nodes and not an Evil Node.

We create a UID the same way that BitTorrent would, which is a CRC32c Hash of the IP Address along with a random number 0-100. The routing table should be reset, and the node should derive a new UID assuming that consensus of the nodes IP is greater than 75% aggreance that it is not what the node is advertising.

Here is an example of a node in which it is labeled as insecure due to the fact that the address is a loopback/bogon.
`{`
    `UID: e5af59 62ac326caa14e4fc8f12738f89bce65b af,`
    `ADDRESS: 127.0.0.1,`
    `PORT: 6050,`
    `PUBLIC_KEY: BYTE-ARRAY(RSA)`
    `SECURE: false`
`}`
