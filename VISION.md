# Dausos vision

Where the Dausos protocol and its reference implementation are going.
Proposals and pull requests are judged against this document: a change
that does not fit it is declined even if the work is good. It states
what we intend, not what we promise, and Netflow UAB (Surfshark) may change it at
any time (GOVERNANCE.md).

## Purpose

Dausos is a VPN protocol for individual users on consumer devices. It
was designed for that from the start instead of being adapted from
enterprise or site-to-site use. Every connection gets its own tunnel,
its own addresses and its own keys. The key exchange combines
ML-KEM-1024 with X25519, the control plane runs over TLS 1.3 with
ML-DSA-87 certificates, and packets are sealed with AEGIS-256X2,
ChaCha20-Poly1305 or AES-256-GCM.

We publish it as open source for three reasons: so anyone can check the
security claims, so anyone can run a server or build on the client, and
because developing in public keeps us careful.

## Who it is for

- People who want to audit what protects their traffic.
- Developers embedding a VPN protocol in an app or appliance.
- Operators running their own Dausos servers.
- Surfshark, which ships it to its users and maintains the project.

## What you can do with it

- Use, change, embed and redistribute the official code under the
  Apache License 2.0. The licence includes a patent licence for the
  code (section 3), so a product built on dausos-client or a server
  running dausos-server is covered by it, on its terms.
- Fork it under a different name and say it is based on Dausos by
  Surfshark (TRADEMARKS.md).
- Read the specification, compare it with the code and tell us where
  they disagree. The specification is CC-BY-4.0.
- Build on the official code if you want Dausos in your product. The
  specification is published so the code can be checked against it. It
  is not an invitation to implement the protocol from scratch: Netflow
  UAB (Surfshark) holds patent applications that may cover such
  implementations, and the specification licence grants no patent
  rights. If you need to implement it without the official code, write
  to legal@surfshark.com first (PATENTS.md).

## Priorities, in order

When two of these conflict, the higher one wins.

1. **Security and privacy.** Post-quantum key exchange and
   authentication, forward secrecy, isolation between users, as little
   metadata as possible. No feature ships before its security analysis.
2. **Compatibility.** The wire protocol is frozen per version. Library
   APIs are stable from `v1.1.0`, the first public release. We intend
   servers to support the previous protocol version for at least twelve
   months, so users do not have to upgrade all at once.
3. **Performance on consumer hardware.** Throughput on phones and
   laptops, battery and memory on mobile, fast reconnects when the
   network changes. A performance claim in a pull request comes with a
   benchmark.
4. **Simplicity.** A core one person can read in a week. Well-maintained
   dependencies, the standard library first. No configuration option
   without a user who needs it.
5. **Extensibility through the proposal process.** Extensions are
   versioned and go through GOVERNANCE.md, section 5. The protocol does
   not negotiate arbitrary options.

## Design decisions

- **A fixed, short list of cipher suites per protocol version.**
  Protocol version 1 has three: AEGIS-256X2, which the reference
  implementation uses by default, ChaCha20-Poly1305 and AES-256-GCM. A
  client picks one for its session. The Windows kernel driver uses
  AES-256-GCM because the platform provides it. Adding or removing a
  suite is a protocol version change; there is no negotiation from an
  open-ended set.
- **The Go implementation is the reference; kernel data paths exist for
  speed.** The Go code must work everywhere. A kernel data path must
  behave like the reference on the wire. Today that is checked with
  tests against the reference; a conformance test suite is on the
  roadmap.
- **Authorization is an interface, outside the protocol.** The protocol
  authenticates the peers. Deciding who may connect is an interface with
  a reference implementation, and nothing Surfshark-specific lives in
  the core.
- **Small attack surface.** Few message types, fixed-size headers where
  possible, nothing parsed from untrusted data before authentication.
- **Signed releases.** CI builds the Go binaries from a version tag and
  attaches a GitHub build-provenance attestation that ties them to the
  tag and the workflow. The Windows driver package is built, signed with
  Netflow UAB (Surfshark)'s code-signing key and uploaded by the Steering Committee
  offline, because Windows requires that. Reproducible builds are a
  goal.

## What to expect from us

- Security fixes as soon as possible. Other releases when there is
  something worth releasing; there is no fixed schedule yet.
- Deprecations announced one minor release ahead; removal no earlier
  than the next major release.
- Public security advisories, and public comment on significant
  specification changes before they are decided.
- Maintainers appointed by the Steering Committee (GOVERNANCE.md).

## Roadmap

See [ROADMAP.md](ROADMAP.md).

## Non-goals

- A general-purpose networking stack or SDN toolkit.
- Site-to-site or mesh networking as a primary use case.
- Replacing WireGuard, OpenVPN or IKEv2, or interoperating with them.
- Account management, billing, content filtering, DNS policy. These
  belong in the products that embed Dausos.
- Supporting every platform. A platform is added when a maintainer
  commits to it and CI can test it.
