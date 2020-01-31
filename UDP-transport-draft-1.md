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
## Single-stream prototype
Packet header:
u8: stream_id -- to uniquely identify current stream
u8: recv_fragment_offset -- as fragment_offset but for receiving (see below)
u16: recv_fragment_mask -- bit mask of received fragments (see below)
u8: fragment_offset -- this is the first fragment described in this packet; wraps around after 256 fragments (which is fine because we ensure that receiving endpoint acked previous segments); 
u16: fragment_mask -- bits set tell which fragments are contained in this packet payload. Lowest bit corresponds to fragment_offset+0, second lowest to fragment_offset+1, etc
u16[]: sizes for all fragments
u8[]: all fragments payload concatenated

Concerns:
- fragment window width vs bandwidth. 16 max fragments in flight means (16 * 1.5kb) / 0.25s * 10bits = 960kbit/s
  Requires better fragment metadata
- asymmetric fragment metadata: sending needs only to signal a handful of fragments, but receiver needs to sends all received and unacknowledged fragments

