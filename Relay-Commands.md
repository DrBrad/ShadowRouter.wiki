Their are a couple different command options. You must first send the command byte then whatever is required by each.

Resolve Port
-----
Command Byte `0x00` followed by the [Address](https://github.com/DrBrad/ShadowRouter/wiki/Relay-Commands#address)
The server should then do a DHT get_port request to get the port and connect to the node.

Relay
-----
Command Byte `0x01` followed by the [Address](https://github.com/DrBrad/ShadowRouter/wiki/Relay-Commands#address)
The server should then do a DHT get_port request to get the port and connect to the node.

Address
-----
Addresses require you to send one of the following type bytes.
With domains you must also send an extra byte before indicating the length of the domain.
The extra 2 bytes in the length is for the 2 byte port.

| TYPE | Values | Length |
| ------------- | ------------- | ------------- |
| IPv4 | 0x00 | 6 bytes |
| IPv6 | 0x01 | 18 bytes |
| DOMAIN | 0x02 | n+3 bytes |
