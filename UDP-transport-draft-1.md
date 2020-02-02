# Draft transport planned features
- single-packet handshake, no round-trip whatsoever
- congestion control
- flow control
- multiple logical streams within single connection
- compression
- basic encryption: known keys, fixed hardcoded cipher, no x509/CA

# Basic network structure

Client -SOCKS-> [SUCKS SOCKS server] -[UDP transport]-> [SUCKS Exit node] -TCP-> Server

# Implementation stages
## P01: Single-stream prototype
### Overview
Operate in logical streams. Each stream can be identified in u8 id.
Stream is sliced into fragments with variable size (either client-provided chunk, or MTU, whichever is less).
Each fragment is a single unit of delivery that requires acking. Single packet can contain several fragments.

Sender maintains a window of fragments to send. It has a cursor to first non-acked fragment. Received in each reply packet acks all previously received fragments from the windows cursor position. Sender is responsible for cursor advance, as it basically acks the acks.

### Packet
```
u8: stream_id -- to uniquely identify current stream
u8: recv_fragment_offset -- as fragment_offset but for receiving (see below)
u16: recv_fragment_mask -- bit mask of received fragments (see below)
u8: fragment_offset -- this is the first fragment described in this packet; wraps around after 256 fragments (which is fine because we ensure that receiving endpoint acked previous segments); 
u16: fragment_mask -- bits set tell which fragments are contained in this packet payload. Lowest bit corresponds to fragment_offset+0, second lowest to fragment_offset+1, etc
u16[]: sizes for all fragments
u8[sum(sizes)]: all fragments payload concatenated
```
### Connection
New connection will have session_id = 0 (means we want to create new connection). Reply (send to packet origin) will contain real session_id to be used for this connection allocated by exit node.
First fragment contains request:
```
u8: host type: 00 - domain/string, 01 -- ipv4
if domain:
  u8 len
  u8[len] string w/o null terminator
elif ipv4:
  u8[4] ipv4 addr
u16 port
```
Second fragment contains client request payload. (can both request and payload be in a single fragment?)

Reply:
```
u8 result_code: 00 = success, ...
if result_code != 0:
  u8 len
  u8[len] error_string w/o null terminator
  stream close
else
  payload
```

TODO:
- close connection (zero-sized fragment?)

Concerns:
- limited by 255 concurrent connection. Should be fine for initial tests though.
- fragment window width vs bandwidth. 16 max fragments in flight means (16 * 1.5kb) / 0.25s * 10bits = 960kbit/s
  Requires better fragment metadata
- asymmetric fragment metadata: sending needs only to signal a handful of fragments, but receiver needs to sends all received and unacknowledged fragments
- on UDP retries with session_id=0 if more than one request is received, then exit node will create several new connections. We should figure out how to filter out duplicate attempts (client ip:port pair? unique client_session_id in request?)

## P02
- Better fragment metadata

## P03
- Multiple streams in a single packet/logical SOCKS-Exit connection
- Connection modelling:
  - Flow control
  - Congestion avoidance

## P04
- Compression

## P05
- Encryption