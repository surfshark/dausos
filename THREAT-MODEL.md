# Dausos threat model

What the protocol protects, against whom, and what it leaves to the
deployment. The rules themselves are in SPECIFICATION.md; this document
explains the reasoning behind them so that a reader can judge the
protocol without working it out from the code. It describes protocol
version 1.

## Assets

- The content of the user's traffic inside the tunnel.
- The user's credentials and the session they open.
- The server's identity: a client talks to the operator's server and to
  nothing else.
- The server's capacity: one party cannot take it from the others.
- Isolation: one user cannot reach or impersonate another through the
  server.

## Who is trusted

- The server operator, with the user's traffic and credentials. A VPN
  moves trust from the network to the operator; the protocol cannot hide
  traffic from the server that decrypts it.
- The root certificate the client is configured with. It is the client's
  only trust anchor. The web PKI plays no part.
- The authorization backend the operator plugs in, with the credentials
  it receives.

## Adversaries and what each can do

**A network attacker**, on the path or off it, who can read, delay,
drop, replay, reorder, forge and inject packets, and who may have a
large quantum computer at some point in the future.

- Cannot read or alter control traffic. TLS 1.3 with a hybrid
  post-quantum key share and an ML-DSA-87 certificate chain; a classical
  certificate anywhere in the chain is rejected.
- Cannot read or alter tunnel traffic. A hybrid ML-KEM-1024 and X25519
  exchange, bound to its transcript, derives a key per direction. A
  recorded session cannot be decrypted later by a quantum computer, and
  the classical half keeps its security if the lattice scheme falls.
- Cannot impersonate the server. The leaf must chain to the configured
  root and name the host, and the client verifies the server's key
  confirmation before it installs any key.
- Cannot replay or reflect. A 1024-entry window per key, separate keys
  and markers per direction, and counters that restart only with a new
  key.
- Can see that a Dausos session exists, its endpoints, its packet sizes
  and timing, and which of the leased ports each packet uses. The
  protocol does not pad, shape or hide the fact of its use.
- Can, by replaying a captured client datagram from another address,
  make the server send that port's ciphertext to the wrong place until
  the client's next datagram arrives. Nothing is exposed; that traffic
  is lost until then.
- Can send junk to the server's ports at line rate. Each datagram costs
  an AEAD open and is dropped. The control plane is rate-limited per
  source, and the deployment guide adds connection limits in the
  firewall.

**A malicious or careless client** holding valid credentials.

- Cannot read, alter or inject traffic of another session. Every session
  has its own keys, its own /31 and its own tunnel interface, and the
  server drops any packet whose inner source address is not the
  session's own.
- Cannot reach other clients or the host through the server when the
  isolation rules from the deployment guide are installed. Without them,
  isolation is whatever the host's routing does; the server's README
  says so.
- Can hold at most `session_limit` sessions and is subject to the
  per-source request and handshake limits.
- Can direct its own session's return traffic to any address by sending
  from a forged source, because the server follows the last
  authenticated datagram and does not validate the path. The server
  holds a per-session record linking the session to the account only
  while the session lives; it is not retained after disconnect.

**A compromised or impersonated server**, meaning anyone with a
certificate that chains to the configured root.

- Learns everything a legitimate server learns: the traffic, the
  credentials at connect and rekey, the client's addresses.
- Cannot get more than that from the client. The client checks that
  every address it is given is an IPv4 /31, bounds the timers and the
  port count, and installs nothing before the key confirmation verifies.
- Is limited by the root. A chain that does not reach the configured
  root is refused, so a certificate from any other authority is useless.

**A local attacker** on the client machine.

- The reference command-line client runs with administrative rights and
  reads its credentials from a file. Protecting that file and the
  machine is the user's job, as with any VPN client. The Windows kernel
  driver accepts configuration only from administrators.

**A compromised server host.** The keys of live sessions are in memory,
and a session's control key is a bearer secret while the session lives.
An attacker with the host has the traffic anyway. Nothing on disk
reveals past sessions: no password is stored, and the server keeps only
a hash of the username.

## What the protocol does not provide

- Hiding that a VPN is in use, or resistance to blocking. Dausos is as
  identifiable on the wire as TLS plus UDP.
- Protection of the user's traffic from the operator.
- Protection against traffic analysis of packet sizes and timing.
- Authentication of the client beyond what the operator's backend does
  with the username and password. The protocol carries them; the
  backend decides.
- Protection of a client machine that is itself compromised.

## Notices

Behaviour a reader should know about. Each is a decision for version 1,
documented in the specification, and may change in a later version.

- Roaming follows the last authenticated datagram per port, without
  path validation (section 5.6).
- One control key is valid at a time. If a `/rekey` response is lost in
  transit, the client treats the session as lost and reconnects
  (section 4.6).
- A rekey switches both directions at once; datagrams in flight under
  the old key are dropped (section 4.7).
- There is no per-key message budget; the timed rekey bounds how long a
  key is used (section 5.4).
- The replay window is consulted after authentication (section 5.5).
- The reference client's firewall protects the host while connected.
  What a killed client leaves behind differs per operating system and
  is described in its README.
- Inner traffic is IPv4 only.
