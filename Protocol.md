# Protocol

## Data Types
Table for all data types to be used. Everything is big-endian unless otherwise specified.

|Data Type|Length (Bytes)|Description|
|---------|--------------|-----------|
|String   |Indefinite    |A Unicode encoded string with the length prepended to it|
|Integer  |4 bytes       |A 32-bit integer|
|Long     |8 bytes       |A 64-bit integer|
|Float    |4 bytes       |A floating-point number|
|Double   |8 bytes       |A double-precision floating point number|
|Boolean  |1 byte        |A boolean value|

All packets are constructed following this format:

| Packet Length          | Packet Type | Packet Payload |
|---------------------|-------------|-----------------------|
|A four-byte integer signifying the length, in bytes, of the packet type + packet payload|A single byte signifying the type of packet|A payload which's structure is determined by the packet type|


## Serverbound Packets

### CS_Query
**0xFF**

Queries the server to obtain information about it. The server will return a [query response](#sc_query) with information about it.

### CS_Handshake
**0x00**

Handshake packets are sent to the server first, indicating that the client would like to establish a connection. After this, the server will send a [S->C Handshake](#sc_handshake) to the client.

There is no required payload, and any payload given will be ignored.

### CS_Identify
0x01

This identifies the client with the server. The server should then send a [ready](#sc_ready) packet and normal operation will begin. Usernames must be unique.

|Username|
|---|
|A string for the client's username.|

### Message
**0x02**


## Clientbound Packets

### SC_Query
**0xFF**

|Server Name|Online Amount|Max Users|
|---|---|---|
|String with name of server. Max length of 16 characters|Integer with number of users online|Integer with maximum possible users online|

### SC_Handshake
**0x00**

The server will send this when it is ready to begin accepting a client. After this, the client should send an [identify](#cs_identify) packet.

### SC_Ready
**0x01**

The server is ready for the client. If `success` is set to true, the `message` will be blank. Otherwise, the server is not yet ready.

|Success|Message|
|-------|-------|
|A value indicating whether or not the server is ready. If it is not, the client will need to re-identify|A message explaining what went wrong if the server is not yet ready|

