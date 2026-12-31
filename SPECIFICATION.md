# Dausos Protocol Specification

```
Dausos Protocol Specification, version 1.0
Copyright (c) 2026 Netflow UAB (Surfshark)
Licensed under the Creative Commons Attribution 4.0 International License
(CC BY 4.0).
Attribute as: "Dausos Protocol Specification by Surfshark (Netflow UAB)",
https://github.com/surfshark/dausos.

"Dausos" is a trademark of Surfshark Holding B.V. Software built on the
official Dausos code may describe itself as compatible with this version
as set out in TRADEMARKS.md.

Patent notice

Netflow UAB (Surfshark) holds patent applications that may cover
implementations of this specification. A licence under those
applications and any patents granted on them is granted only as
provided in the Apache License 2.0 for the official Dausos code.
No other patent licence is granted by this document.

If you wish to implement this specification without using the official
Dausos code, or otherwise need a patent licence beyond the scope of the
Apache License 2.0, please contact legal@surfshark.com. Netflow UAB (Surfshark) will
consider such requests at its discretion.

The notice above is also kept in PATENTS.md.

This document is changed only by the Dausos Steering Committee; see
GOVERNANCE.md.
```

This document specifies protocol version 1. It is normative: the
reference implementation (dausos-crypto, dausos-core, dausos-client,
dausos-server, dausos-windows-kernel) conforms to it, and where the two
disagree the implementation has a bug; please report it. Changes to the
protocol are made in this document first (GOVERNANCE.md, section 5),
then in the code.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be
interpreted as described in RFC 2119 and RFC 8174.

## 1. Overview

Dausos is a client-server VPN protocol for consumer devices. Every client
connection is a *session* with its own tunnel interface on the server,
its own /31 address pair, its own leased UDP ports and its own keys.

| Part | Transport | Purpose |
| --- | --- | --- |
| Control plane | HTTPS (TLS 1.3) | `/connect`, `/rekey`, `/disconnect`, `/check`: authentication, hybrid key exchange, protocol version, port lease, addresses |
| Data plane | UDP | IPv4 packets sealed with an AEAD, one UDP datagram per packet, one or more server ports per session |

The control plane is protected by TLS 1.3 with a hybrid post-quantum key
share and an ML-DSA-87 server certificate chain (section 3). The data
plane keys come from a hybrid X25519 + ML-KEM-1024 exchange carried inside
the control plane (section 4). Each direction of the data plane has its
own key.

### 1.1 Notation

- `a || b` is byte concatenation.
- `LE64(n)` is `n` as a 64-bit little-endian integer; `BE32(n)` is `n` as
  a 32-bit big-endian integer.
- `F(x)` is `BE32(len(x)) || x`, a length-prefixed field.
- `SHA-256`, `SHAKE256`, `HKDF-SHA256`, `X25519`, `ML-KEM-1024`,
  `ML-DSA-87` are as in the references (section 10).
- All JSON byte-string fields are base64 (RFC 4648 section 4, standard
  alphabet, with padding).

### 1.2 Out-of-band configuration

Client and server MUST agree, before the first connection, on:

| Item | Notes |
| --- | --- |
| Server hostname | The TLS SNI, the HTTP `Host` and the name checked against the server's leaf certificate (section 3.3) |
| Server address | The IP address the client dials for the control plane; the data plane goes to the same address |
| Root certificates | One or more self-signed ML-DSA-87 X.509 roots the server's TLS chain may chain to (section 3.3). They are the client's only trust anchors; more than one allows a root to be rotated |
| Shared label | Non-empty string mixed into the session secret (section 4.3); an empty label is a configuration error |

## 2. Protocol version

This document specifies version 1. The client sends the newest version
it supports as `protocol_version` in `/connect`; the reference client
sends 1. The server answers with the version the session uses: the
client's version, capped at the newest version the server supports. A
version below the server's configured minimum is answered `400`.

Version 0 is not defined by this document. The reference server's
minimum is configurable between 0 and 1; configured with 0 it accepts
`protocol_version` 0 and treats it exactly as version 1, because the
number selects nothing in the key schedule or on the wire. A client MUST
reject a response whose `protocol_version` is above the newest it
supports; the reference client accepts 0 and 1.

The version is fixed for the life of a session; `/rekey` answers with
the same version. The version is carried into the key schedule by the
`dausos/v1` strings of sections 4.3 and 4.4; a future version MUST
change them. Future versions will be defined by revisions of this
document.

## 3. Control plane

### 3.1 Transport

- HTTPS over TCP. The reference client dials port 443 unless configured
  otherwise; the server's listen address is configuration.
- TLS 1.3 only. Both sides offer only the `SecP384r1MLKEM1024` key share, so
  the TLS handshake is itself hybrid post-quantum. A server or client
  without that group cannot connect.
- The server presents one certificate chain of exactly two ML-DSA-87
  certificates: its leaf, then the intermediate that issued it (section
  3.3). TLS authenticates the server with an ML-DSA-87 `CertificateVerify`
  signature. There is no classical certificate and no application-layer
  signature.
- The client trusts only the roots configured out of band, never the
  system store. It verifies the presented chain against those roots
  with the configured hostname, and rejects a chain in which any
  certificate is not ML-DSA-87 keyed and ML-DSA-87 signed (section 3.3).
- ALPN is optional. The reference client offers exactly the protocols
  it is configured with, none by default; with none, its ClientHello
  has no ALPN extension. The reference server offers `http/1.1`,
  followed by any protocols it is configured with, and accepts a
  client that offers no ALPN. It speaks HTTP/1.1 whichever of them is
  selected, refuses a client that offers only other protocols with the
  TLS alert `no_application_protocol`, and closes the connection after
  each response. The reference client opens a new connection for every
  request and never follows redirects.
- Requests and responses are JSON. The reference client sends
  `Content-Type: application/json` and so does the reference server on
  a SessionResponse; a client MUST NOT require one.
  Request bodies above 16 KiB are rejected with `400`; the reference
  client refuses response bodies above 16 KiB.

### 3.2 Endpoints

| Method | Path | Request body | Success | Purpose |
| --- | --- | --- | --- | --- |
| POST | `/connect` | ConnectRequest | `200` SessionResponse | Authenticate, create a session, exchange keys |
| POST | `/rekey` | RekeyRequest | `200` SessionResponse | Exchange new keys, extend the session |
| POST | `/disconnect` | DisconnectRequest | `200` empty | End the session |
| any | `/check` | none | `200` empty | Liveness |

Status codes:

| Code | Meaning |
| --- | --- |
| `400` | Malformed body, unsupported protocol version |
| `401` | `/connect`: unknown user or wrong password. `/rekey`: wrong `control_key` or `username`, or credentials rejected by the authorization backend. `/disconnect`: any failure, including an unknown session |
| `404` | `/rekey` for an unknown or removed session; unknown path |
| `405` | Method other than POST on `/connect`, `/rekey`, `/disconnect` |
| `429` | `/connect`: the user's concurrent-session limit is reached. `/rekey`: less than a second after the session's last successful rekey. `/connect`, `/rekey`, `/disconnect`: the source is over the server's request limit |
| `500` | Server failure (no free ports, tunnel creation failed, unknown algorithm, a key share the server cannot use, authorization backend error) |

Error responses from the endpoints have an empty body; `404` for an
unknown path and `405` carry a short text. Clients MUST NOT rely on the
body of an error. A client that receives `404` on `/rekey` cannot
recover the session and has to start over with `/connect`. The
reference client reports the session as lost on `404` or `401`, and on
a `200` it cannot accept (section 4.5); on any other error status, or no
response, it retries `/rekey` every 30 seconds
until 15 seconds before the deadline of section 6.3 and then reports
the session as expired.

#### ConnectRequest

```json
{
  "username": "alice",
  "password": "secret",
  "curve_key": "<base64, 32 bytes: X25519 public key>",
  "kem_key": "<base64, 1568 bytes: ML-KEM-1024 encapsulation key>",
  "link_mtu": 1424,
  "encryption_algorithm": 0,
  "encrypt_transport_count": 1,
  "decrypt_transport_count": 1,
  "tun_reader_count": 1,
  "udp_reader_count": 1,
  "expected_multistream": 1,
  "protocol_version": 1
}
```

| Field | Meaning |
| --- | --- |
| `username`, `password` | Credentials, checked by the server's authorization backend |
| `curve_key`, `kem_key` | The client's ephemeral public keys (section 4.1) |
| `link_mtu` | The largest tunnel MTU the client can use (section 6.1). Despite the name it is a tunnel MTU, not a link MTU |
| `encryption_algorithm` | AEAD for the session: 0, 1 or 2 (section 5.1); absent means 0 |
| `expected_multistream` | Number of UDP ports requested; the server caps it at its own limit and treats 0 as 1 (section 6.2) |
| `encrypt_transport_count`, `decrypt_transport_count`, `tun_reader_count`, `udp_reader_count` | Worker counts the client asks the server to use for this session; the server caps them; the reference server accepts `decrypt_transport_count` and does not use it. They do not affect the wire |
| `protocol_version` | Section 2 |

#### SessionResponse

```json
{
  "exit_ip": "203.0.113.10",
  "ports": [10001],
  "internal_address": "10.46.192.2/31",
  "peer_address": "10.46.192.3/31",
  "session_id": "<64 hex characters>",
  "curve_key": "<base64, 32 bytes: server X25519 public key>",
  "cipher_text": "<base64, 1568 bytes: ML-KEM-1024 ciphertext>",
  "confirmation_tag": "<base64, 32 bytes: HMAC-SHA256, section 4.5>",
  "tunnel_mtu": 1424,
  "rekey_interval_seconds": 3600,
  "rekey_grace_period": 60,
  "protocol_version": 1
}
```

| Field | Meaning |
| --- | --- |
| `exit_ip` | The public address the server reports for itself: the address the client's TCP connection arrived on, or an operator override. Informational; the reference client does not use it |
| `ports` | The server UDP ports leased to this session (section 6.2). Their order is the port index both ends use in section 5.6; it is otherwise arbitrary |
| `internal_address` | The client's tunnel address, CIDR /31 |
| `peer_address` | The server's tunnel address, the other half of the /31 |
| `session_id` | Opaque identifier, 64 hex characters; presented on `/rekey` and `/disconnect` |
| `curve_key`, `cipher_text` | The server's half of the key exchange (section 4.2) |
| `confirmation_tag` | Proof that the server derived the same secret (section 4.5). The client MUST verify it before installing keys |
| `tunnel_mtu` | The tunnel MTU both sides use (section 6.1) |
| `rekey_interval_seconds` | Seconds after this response at which the session expires unless rekeyed (section 6.3). 60 to 3600 in the reference server; the reference client rejects a value outside that range |
| `rekey_grace_period` | Seconds after expiry during which the server still accepts `/rekey`. 60 to 1800 in the reference server; the reference client rejects a value outside that range |
| `protocol_version` | Section 2 |

The data-plane server address is the address the client dialed for the
control plane.

#### RekeyRequest

```json
{
  "session_id": "<64 hex>",
  "username": "alice",
  "password": "secret",
  "control_key": "<base64, 32 bytes: section 4.6>",
  "curve_key": "<base64, 32 bytes>",
  "kem_key": "<base64, 1568 bytes>"
}
```

The server looks up the session, checks that `username` is the
session's user and that `control_key` is the session's current control
key (section 4.6), both in constant time, then passes the credentials to
the authorization backend, then performs a fresh key exchange (section
4). The credentials are forwarded and not retained: the server keeps a
SHA-256 of the username, and no password and no digest of it. The
response is a SessionResponse with
the session's existing `session_id`, `ports`, `internal_address`,
`peer_address`, `tunnel_mtu`, `protocol_version` and `exit_ip`, new
`curve_key`, `cipher_text` and `confirmation_tag`, and a fresh
`rekey_interval_seconds`. The
existing values MUST NOT change across a rekey; the reference client
takes only the keys, the timers and the session id from a rekey
response.

#### DisconnectRequest

```json
{
  "username": "alice",
  "session_id": "<64 hex>",
  "control_key": "<base64, 32 bytes: section 4.6>"
}
```

The server looks up the session, checks `username` and `control_key` as
on `/rekey`, then tears the session down and releases its ports. No
password is sent. Any failure, including an unknown session id, is
answered `401`. A session that is
never disconnected is removed `rekey_interval_seconds +
rekey_grace_period` after its last `/connect` or `/rekey` (section 6.3).

### 3.3 Server authentication

The server authenticates the TLS handshake with an X.509 hierarchy that
uses ML-DSA-87 (FIPS 204, OID 2.16.840.1.101.3.4.3.19) for every key and
signature. It is independent of the web PKI.

| Certificate | Requirements |
| --- | --- |
| Root | Self-signed CA, ML-DSA-87 key. Distributed to clients out of band (section 1.2); never sent on the wire. A client may hold several, for rotation |
| Intermediate | CA, ML-DSA-87 key, signed by the root with ML-DSA-87. Sent in the TLS `Certificate` message after the leaf |
| Leaf | Not a CA, ML-DSA-87 key, signed by the intermediate with ML-DSA-87. Subject alternative names include the server hostname. Sent first in the TLS `Certificate` message; its private key signs `CertificateVerify` |

Client verification, in order; any failure MUST abort the handshake:

1. Standard X.509 path validation from the leaf through the presented
   intermediate to one of the configured roots (signatures, validity
   periods, basic constraints), with the configured hostname as the
   expected DNS name. No other root is consulted.
2. Every certificate of the verified chain, the root included, has an
   ML-DSA-87 public key and an ML-DSA-87 signature. Any other algorithm
   anywhere in the chain is rejected.
3. The leaf either carries no extended key usage or includes
   `serverAuth`; the reference client inherits this rule from its TLS
   library. Operators SHOULD issue the leaf with `serverAuth`.

Key and certificate files: the private key is PKCS#8 in a `PRIVATE KEY`
PEM block, in the seed form or the seed-plus-expanded-key form; the
reference implementation rebuilds the key from the seed in both cases.
Each certificate is one `CERTIFICATE` PEM block. The reference server
reads the first block of each of its files and ignores the rest; the
reference client reads every block of its root file as a root.

Server start-up checks: the reference server checks that its private key
is an ML-DSA-87 key and that the leaf and the intermediate each hold an
ML-DSA-87 key and an ML-DSA-87 signature. It does not check that the key
matches the leaf, that the intermediate signed the leaf, or that the
leaf names the host. Such a misconfiguration starts and is detected by
clients as a failed handshake.

A TLS-terminating proxy in front of the server must hold the server's
ML-DSA-87 key and chain; a proxy that presents any other chain cannot be
connected to.

## 4. Key exchange

A key exchange happens on `/connect` and on every `/rekey`. The client is
the initiator.

### 4.1 Client

The client generates an ephemeral X25519 key pair and an ephemeral
ML-KEM-1024 key pair, and sends the X25519 public key (32 bytes) as
`curve_key` and the ML-KEM-1024 encapsulation key (1568 bytes) as
`kem_key`. Both key pairs MUST be fresh for every request and discarded
after the response is processed.

### 4.2 Server

The server generates an ephemeral X25519 key pair, computes
`ss_X = X25519(sk_server, pk_client)`, runs
`(ss_M, ct) = ML-KEM-1024.Encaps(kem_key)`, and answers with its X25519
public key as `curve_key` and `ct` (1568 bytes) as `cipher_text`.

The client computes `ss_X = X25519(sk_client, curve_key)` and
`ss_M = ML-KEM-1024.Decaps(sk_kem, cipher_text)`.

Implementations MUST reject an X25519 public key that is not 32 bytes or
is a low-order point, and an encapsulation key or ciphertext of the wrong
length or form. The reference implementation relies on its libraries for
these checks. ML-KEM implicit rejection of a malformed ciphertext yields
a different `ss_M` without an error; section 9 discusses the consequence.

### 4.3 Session secret

```
secret = SHAKE256(F("dausos/v1/exchange") || F(label) || F(ss_X) || F(ss_M)
                  || F(pk_X_client) || F(pk_X_server) || F(ek_M) || F(ct_M), 32)
```

`F` is the length-prefixed field of section 1.1. `label` is the shared
label (section 1.2) as UTF-8 bytes; `ss_X` and `ss_M` are the 32-byte
shared secrets; `pk_X_client` and `pk_X_server` are the two X25519
public keys (32 bytes each); `ek_M` is the ML-KEM-1024 encapsulation key
(1568 bytes) and `ct_M` the ciphertext (1568 bytes). The output is 32
bytes. The secret itself is never used as a key.

The secret binds the whole exchange transcript. A label that differs
between the two sides produces a different secret on each side; the
client detects this through the confirmation tag of section 4.5 and
rejects the response.

### 4.4 Derived keys

Every key of a session is derived from the secret with HKDF-SHA256
(RFC 5869), empty salt, 32-byte output, and an `info` of the form
`"dausos/v1/" || alg || "/" || label`:

```
key_c2s     = HKDF-SHA256(IKM = secret, salt = empty,
                          info = "dausos/v1/" || alg || "/client-to-server", L = 32)
key_s2c     = HKDF-SHA256(IKM = secret, salt = empty,
                          info = "dausos/v1/" || alg || "/server-to-client", L = 32)
key_confirm = HKDF-SHA256(IKM = secret, salt = empty,
                          info = "dausos/v1/" || alg || "/confirm", L = 32)
key_control = HKDF-SHA256(IKM = secret, salt = empty,
                          info = "dausos/v1/" || alg || "/control", L = 32)
```

`alg` is the name of the session's AEAD from section 5.1: `aegis256x2`,
`chacha20poly1305` or `aes256gcm`. The client seals data with `key_c2s`
and opens with `key_s2c`; the server the reverse. All three AEADs take a
32-byte key. `key_confirm` keys the confirmation tag of section 4.5 and
is never sent. `key_control` is the control key of section 4.6. The
secret MUST be exactly 32 bytes; the reference implementation refuses
any other length. Distinct labels give distinct keys; none of the four
reveals another.

### 4.5 Key confirmation

The server proves that it derived the same secret as the client by
sending, in every SessionResponse:

```
confirmation_tag = HMAC-SHA256(key_confirm, curve_key_server || ct_M)
```

over the raw bytes of its own X25519 public key (32 bytes) and the
ML-KEM-1024 ciphertext (1568 bytes), in that order, without length
prefixes. The client computes the same value and compares it in
constant time. On mismatch the client MUST reject the response and MUST
NOT install any key from it; the reference client treats a failed
confirmation on `/connect` as a failed connect and on `/rekey` as a
lost session, because the server has already installed its new keys
(section 4.7). A mismatch means the two sides hold different secrets: a
different label, a different algorithm, an altered message or an ML-KEM
implicit rejection.

The client does not send a confirmation. The server learns that the
client holds the secret from the first datagram it opens under
`key_c2s`, and from the control key on the next `/rekey`.

### 4.6 Control key

`key_control` is the proof, on `/rekey` and `/disconnect`, that a
request comes from the session's owner. Both sides derive it with the
data keys. The client sends it as `control_key`; the server compares it
in constant time with the value it derived at the last exchange and
answers `401` on mismatch. With a SHA-256 of the username it is all the
server retains to authenticate a session's later requests: the
credentials of `/connect` are passed to the authorization backend and
forgotten.

The control key changes with every rekey. A `/rekey` request carries the
current control key; once the client has verified the response it
derives the new one, as the server already has. Only the current control
key is valid: a `/rekey` response lost on the way leaves the client with
the previous key, and its later `/rekey` and `/disconnect` requests are
answered `401`; the client then treats the session as lost (section 3.2)
and connects again, while the old session stays on the server until it
expires (section 6.3) and counts against the user's session limit until
then. The control key travels only inside TLS and MUST NOT appear
in logs on either side.

### 4.7 Rekey

On `/rekey` both sides derive a new `secret` and new direction keys and
install them for both directions at once: the nonce counter restarts at
1 and the replay window is cleared (section 5). The reference server
installs its new keys before it writes the response; the reference
client installs them after it reads the response. No reference
implementation keeps the previous receive key, so datagrams sealed under
the old key during that window fail authentication and are dropped.

A rekey changes nothing but the keys, the control key among them:
algorithm, ports, addresses, MTU and session id stay. The reference implementations refuse to install a
secret equal to the one already installed.

A client MUST rekey before `rekey_interval_seconds + rekey_grace_period`
elapse. The reference client attempts a rekey once
`rekey_interval_seconds` have elapsed, checking every 30 seconds,
retries at the same cadence on failure, and stops 15 seconds before the
deadline, reporting the session as expired to its embedder. The
reference server accepts `/rekey` until its sweep removes the session
(section 6.3).

## 5. Data plane

### 5.1 Algorithms

| Value | Algorithm | Name in `info` | Key | Nonce | Tag | Overhead |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | AEGIS-256X2 | `aegis256x2` | 32 bytes | 32 bytes | 16 bytes | 48 bytes |
| 1 | ChaCha20-Poly1305 | `chacha20poly1305` | 32 bytes | 12 bytes | 16 bytes | 28 bytes |
| 2 | AES-256-GCM | `aes256gcm` | 32 bytes | 12 bytes | 16 bytes | 28 bytes |

The client chooses the algorithm in `/connect`; it is fixed for the
session. The Windows kernel driver implements AES-256-GCM only; in the Go
reference AEGIS-256X2 needs cgo.

### 5.2 Packet format

Every tunnelled IPv4 packet becomes exactly one UDP datagram:

```
+-------------------+----------------------------------+-------------+
| nonce             | AEAD ciphertext of the inner     | tag         |
| (12 or 32 bytes)  | IPv4 packet                      | (16 bytes)  |
+-------------------+----------------------------------+-------------+
```

There is no header, no padding, no inner framing and no length field;
the UDP length delimits the packet. The plaintext is the raw IPv4 packet
as handed to the tunnel interface. Only IPv4 inner packets are
specified. Receivers MUST drop any other inner packet: the reference
server and the reference userspace client do so with their inner-packet
check (sections 5.6 and 9), the Windows driver drops non-IPv4 in both
directions. The reference userspace sender does not filter what it
reads from its tunnel interface. The outer transport MAY be IPv4 or
IPv6; the reference server listens on both families when bound to a
wildcard address.

### 5.3 Associated data

The AEAD associated data is the ASCII string naming the direction, the
same string that ends the HKDF `info` for that direction's key:

| Direction | AAD |
| --- | --- |
| Client to server | `client-to-server` (16 bytes) |
| Server to client | `server-to-client` (16 bytes) |

A packet opened with the wrong AAD fails authentication.

### 5.4 Nonce

```
nonce   = prefix || LE64(counter)
prefix  = marker || zeros, nonce_length − 8 bytes in all
marker  = 0x00 on datagrams the client sends, 0x80 on datagrams the server sends
counter = 64-bit, starts at 1, incremented by 1 per datagram sent, keepalives included
```

Each sender keeps one counter per sending key, shared by all of its
sockets and worker threads. A counter value MUST NOT be reused under one
key; a sender that cannot guarantee this MUST stop sending under that
key and rekey. The counter is 64 bits and no reference implementation
checks for exhaustion: the timed rekey replaces the key long before the
counter could wrap.

Receivers MUST NOT interpret or check the prefix; only the counter is
used, and a counter of 0 is rejected before authentication. Since each
direction has its own key, nonce uniqueness depends on the counter
alone. The Windows driver sends with the client marker only.

### 5.5 Replay protection

A receiver keeps one window per receiving key, shared by all ports of
the session: `top`, the highest counter accepted, and a bitmap of the
`W` counters ending at `top`. The reference uses `W = 1024`. `W` MUST be
at least 1024. The check runs only after the packet authenticates, so
forged packets cannot move the window. A receiver MUST reject:

- counter 0;
- a counter `W` or more below `top`;
- a counter already marked in the bitmap.

A counter above `top` advances the window and is accepted; a jump of
`W` or more clears the bitmap.

### 5.6 Ports, flows and roaming

The server leases `ports` to the session (section 6.2) and listens on
each. Index `i` of the list is port `i` on both ends. The client sends
every datagram to one of those ports from any source address and port;
the reference userspace client uses one connected UDP socket per port,
the Windows driver one unconnected socket per port.

Both ends choose the port for an inner packet with the same function:

```
P     = src_port ⊕ dst_port   when the protocol is TCP or UDP, else 0
h     = fmix32(src_addr ⊕ dst_addr ⊕ P)
index = h mod N
```

Addresses and ports are taken as big-endian integers, ⊕ is bitwise XOR,
and `fmix32` is the murmur3 finaliser (`h ^= h >> 16; h *= 0x85ebca6b;
h ^= h >> 13; h *= 0xc2b2ae35; h ^= h >> 16`). The function is
symmetric in source and destination, so a reply uses the port its
request arrived on and every packet of a flow leaves through one port.
The Windows driver reads the port pair only when `ihl + 4 ≤ length`; the
Go reference reads it unconditionally from its fixed-size buffer.
Fragments are not treated specially: in a TCP or UDP fragment after the
first, the four bytes after the IP header are payload and are hashed as
ports, so the fragments of one datagram may leave through different
ports.

The server learns the client's address per port from every
authenticated datagram that passed the replay window on that port,
keepalives included, and seals replies on a port to that port's last
address. Until a port has received one such datagram the server has
nowhere to send on it. Consequently:

- a client that changes its network address or source port simply keeps
  sending; the server follows after the next authenticated datagram on
  each port;
- a client receives nothing on a port it has never sent on, so it MUST
  send on every port before traffic can arrive there. The keepalive of
  section 5.7 exists for this.

The Windows driver accepts inbound datagrams only from the configured
server address and the port its socket was created for; the reference
userspace client's connected sockets have the same effect. The reference
server accepts datagrams from any source and relies on the AEAD; after
authentication it drops any inner packet that is not IPv4 with a full
header or whose source address is not the client's `internal_address`
(section 9).

### 5.7 Keepalive

A keepalive is a datagram whose plaintext is empty: `nonce || tag`, 28
or 48 bytes, sealed with the normal key, AAD and counter. This version
defines keepalives from the client to the server only.

The server MUST authenticate a keepalive, apply the replay window, learn
the endpoint as in section 5.6, and deliver nothing. The reference
server gets this from its inner-packet check, which rejects anything
shorter than an IPv4 header after the endpoint has been learned.

A server MUST NOT send a keepalive: the Windows driver drops any inbound
datagram without plaintext before authentication, and the reference
userspace client drops an empty plaintext after it.

The reference userspace client sends a keepalive on every port when
the session starts, after every socket rebuild (reconnect) and, when a
keepalive interval is configured, on every port at every interval; it
has no default interval. The Windows driver sends one on every socket
when the tunnel is activated, when its sockets are rebuilt, when the
adapter restarts, including resume from sleep, when a configure sets the
keepalive interval, and at every configured interval. A client SHOULD send a keepalive on every port when the
session starts and often enough to keep NAT mappings alive; 25 seconds
is a common interval.

## 6. Session parameters

### 6.1 MTU

Both sides must agree on the tunnel MTU so that no sealed datagram
exceeds the path MTU. With `overhead` from section 5.1:

```
link_mtu   = min(client_link_mtu, 1500) − 20 (IPv4) − 8 (UDP) − overhead
tunnel_mtu = min(1500 − 20 − 8 − overhead, max(link_mtu, 576))   when link_mtu > 0
```

The client computes the first line for its link and sends the result as
`link_mtu`, which therefore carries a tunnel MTU. The server answers with
the second line. Defaults for a 1500-byte link: 1424 for AEGIS-256X2,
1444 for the others. The reference server raises a smaller request to
576, and the reference implementations reject a `tunnel_mtu` outside
576..1500 when the tunnel device is created (dausos-core).
The formula assumes an IPv4 outer header; over IPv6 transport the tunnel
MTU SHOULD be reduced by a further 20 bytes.

### 6.2 Ports and addresses

The server holds a UDP port range `[port_from, port_to]` and leases
`expected_multistream` free ports from it to each session, capped at the
server's configured maximum; they need not be consecutive and are listed
in no particular order. The reference implementations accept at most
16 ports per session. Port numbers are 1..65535.

The session's tunnel addresses are one /31 inside the server's internal
subnet, chosen by a session number `ident` the server allocates
independently of the ports:

```
client_address   = subnet_base + 2 + 2·(ident − 1)   (/31), ident ≥ 1
server_address   = client_address + 1                (/31)
```

The subnet holds `(hosts − 1) / 2` sessions, `hosts` being the number of
addresses in it minus one. The reference server walks `ident` through
the subnet from a random start and wraps around, so a freed /31 is not
reused until the rest of the subnet has been; it refuses to start with
a subnet that has fewer /31s than ports in its range. The client learns
its addresses only from the response and MUST NOT derive them from the
ports.

### 6.3 Lifetime

| Event | Effect |
| --- | --- |
| `/connect` | `expires = now + rekey_interval_seconds` |
| `/rekey` | New keys; `expires = now + rekey_interval_seconds` |
| `expires + rekey_grace_period` passes | Server removes the session; ports and addresses are reusable |
| `/disconnect` | Server removes the session immediately |

The reference server removes expired sessions on a periodic sweep, so
removal happens up to one sweep interval late, and it accepts `/rekey`
until the removal. A server MAY limit concurrent sessions per user, as
the reference server always does; the limit is reported as `429` on
`/connect`.

## 7. Conformance

The official components (section 8) are checked against this section.
It is not a licence to implement the protocol; see the patent notice at
the top of this document. A component conforms to this version if it:

1. speaks the control plane of section 3: as a client, verifies the
   server's ML-DSA-87 chain against its configured roots as in
   section 3.3; as a server, presents such a chain and signs the
   handshake with ML-DSA-87;
2. performs the key exchange of section 4 and derives the keys of
   section 4.4; as a server, sends the confirmation tag of section 4.5
   and checks the control key of section 4.6; as a client, verifies the
   confirmation tag before installing keys and presents the control key;
3. seals and opens data packets exactly as in section 5, with the AAD of
   section 5.3, the nonce of section 5.4, a replay window of at least
   1024 counters, the port selection of section 5.6 and, as a server,
   the keepalive handling of section 5.7;
4. implements at least AES-256-GCM.

A data-path-only component (a kernel driver that receives the two
direction keys from a control-plane component) conforms if it
satisfies items 3 and 4.

## 8. Reference implementation profile

| Component | Role | AEADs (section 5.1) | Notes |
| --- | --- | --- | --- |
| dausos-client + dausos-core | Client, userspace (Linux, macOS; Android and iOS builds); on Windows the control plane over dausos-windows-kernel | 0, 1, 2 | AEGIS needs cgo; keepalives at session start and on reconnect, and at an interval only when one is configured; drops inner packets that are not IPv4 with a full header; drops the old receive key on rekey; at most 16 ports |
| dausos-server + dausos-core | Server, userspace, Linux | 0, 1, 2 | Drops the old receive key on rekey; inner source check; UDP on both address families from a wildcard bind; never sends keepalives; retains no credential, only a SHA-256 of the username and the session's control key (section 4.6), and forwards the credentials of every `/connect` and `/rekey` to the authorization backend; at most 16 ports per session |
| dausos-windows-kernel | Client data path, Windows kernel | 2 | Receives both direction keys from userspace; drops the old receive key on rekey; inbound filtered by server address and port; drops datagrams without plaintext before authentication; drops inner IPv6 both ways; at most 16 ports; keepalive timer in the driver |

## 9. Security considerations

THREAT-MODEL.md in this repository states the assets, the adversaries
and the guarantees in prose; this section records the reasoning behind
individual rules.

**Threat model.** The server is trusted with the client's credentials and
traffic. The network is hostile. The control plane is confidential and
authenticated against a quantum adversary through the hybrid TLS key
share and the ML-DSA-87 certificate chain; its security against such an
adversary is only as strong as the weakest key in that chain, which is
why section 3.3 rejects any classical certificate anywhere in it. The
data plane relies on the hybrid exchange of section 4 and on the AEAD.

**Credentials.** `username` and `password` travel in the body of
`/connect` and `/rekey`, protected by TLS, so that the authorization
backend can decide at every rekey whether the user still has access.
The server passes them to the backend and retains only a SHA-256 of the
username; `/disconnect` carries no password. Ownership of a session is
shown with the control
key of section 4.6, which is derived from the session secret and
changes at every rekey, so a captured session id alone neither rekeys
nor ends a session. The client holds the password for the life of the
session; what the backend does with it is outside this document. A
client MUST verify the TLS chain of section 3.3.

**Session secret.** The combiner of section 4.3 binds the label, both
shared secrets, both X25519 public keys, the ML-KEM encapsulation key
and the ciphertext, so an exchange whose messages were altered in
transit yields different secrets on the two sides. The HKDF of section
4.4 binds the algorithm and the label of each key. The confirmation tag
of section 4.5 lets the client detect a label mismatch, an altered
message or an ML-KEM implicit rejection before any key is installed;
the server detects the same at the first datagram and at the next
`/rekey`. Operators MUST keep the label identical on both sides.

**Direction separation.** Each direction has its own key, its own AAD
and its own nonce marker, so a captured packet cannot be reflected back
at its sender, and the two senders' nonce counters are independent.

**Nonce exhaustion.** The counter is 64 bits and no reference
implementation checks it; the timed rekey bounds the number of
datagrams under one key. Senders SHOULD rekey well before any AEAD's
per-key limit.

**Replay.** The window of section 5.5 stops replay within a key. Rekey
clears it; packets sealed under the old key are not accepted under the
new one because the key differs.

**Roaming.** Because the server follows the last authenticated datagram
per port, an on-path attacker who replays a captured client datagram
from another address can redirect that port's ciphertext to itself until
the client's next datagram on that port. The replay window limits this
to datagrams the server has not yet seen. No plaintext is exposed. The
session's owner is not limited by the window: a client that sends
authenticated datagrams with a forged source address moves its ports'
return address to that address, and the server then sends the session's
traffic there until the owner sends from elsewhere. The server does not
validate a new address before using it. The server holds a per-session
record linking the session to the account only while the session lives;
it is not retained after disconnect. The protocol defines no logging.

**Inner source addresses.** The reference server drops any
authenticated packet whose inner source address is not the client's
tunnel address, so a client cannot inject packets on behalf of another
address; the reference client applies no such check to what it receives.

**Denial of service.** Every control request is a new TLS connection and
costs the server an ML-DSA-87 signature before any authentication. The
reference server limits TLS handshakes and control requests per source
address, bounds request sizes and timeouts, and serves HTTP/1.1 only. It
does not cap concurrent connections. Servers SHOULD rate-limit
handshakes and control requests.

## 10. References

- RFC 2119, RFC 8174: Requirement levels
- RFC 2401, appendix C: Sliding replay window
- RFC 4648: Base64
- RFC 5280: X.509 path validation
- RFC 5869: HKDF
- RFC 7748: X25519
- RFC 8439: ChaCha20-Poly1305
- RFC 8446: TLS 1.3
- FIPS 202: SHA-3, SHAKE256
- FIPS 203: ML-KEM
- FIPS 204: ML-DSA
- NIST SP 800-38D: AES-GCM
- draft-irtf-cfrg-aegis-aead: AEGIS
- draft-ietf-tls-ecdhe-mlkem: SecP384r1MLKEM1024 for TLS 1.3
- draft-ietf-tls-mldsa: ML-DSA in TLS 1.3
