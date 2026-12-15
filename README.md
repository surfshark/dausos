# Dausos

<img src="https://raw.githubusercontent.com/surfshark/dausos/main/.github/logo.svg" alt="Dausos logo" width="160">

Dausos is a VPN protocol for consumer devices. It uses a hybrid post-quantum key exchange (ML-KEM-1024 with X25519), a control plane over TLS 1.3 authenticated with ML-DSA-87 certificates, one tunnel and one key set per session, and a kernel data path on Windows. This repository holds the protocol specification and the project's governance documents.

## Repositories

| Repository | Contents | License |
| --- | --- | --- |
| [dausos](https://github.com/surfshark/dausos) | Specification, governance, trademark policy | CC-BY-4.0 |
| [dausos-crypto](https://github.com/surfshark/dausos-crypto) | Packet encryption, key exchange, ML-DSA-87 certificates | Apache-2.0 |
| [dausos-core](https://github.com/surfshark/dausos-core) | Data path: TUN, UDP transport, kernel driver bindings | Apache-2.0 |
| [dausos-client](https://github.com/surfshark/dausos-client) | Client library | Apache-2.0 |
| [dausos-cli](https://github.com/surfshark/dausos-cli) | Command-line client for Linux, macOS and Windows | Apache-2.0 |
| [dausos-server](https://github.com/surfshark/dausos-server) | Server | Apache-2.0 |
| [dausos-windows-kernel](https://github.com/surfshark/dausos-windows-kernel) | Windows kernel driver | Apache-2.0 |
| [dausos-ci](https://github.com/surfshark/dausos-ci) | Shared GitHub Actions workflows for the Dausos repositories | Apache-2.0 |

## Versions

Every Dausos repository is tagged on the same line, starting at `v1.1.0`,
the first public release. Versions 0.x.y were pre-release builds and 1.0.x
the internal stable releases; neither was published. The specification has
its own document version (1.0) and protocol version (1), which change only
when the protocol does.

## Documents

| Document | Purpose |
| --- | --- |
| [SPECIFICATION.md](SPECIFICATION.md) | The Dausos protocol |
| [THREAT-MODEL.md](THREAT-MODEL.md) | What the protocol protects, against whom, and what it leaves to the deployment |
| [VISION.md](VISION.md) | Where the project is going, and what it will not do |
| [ROADMAP.md](ROADMAP.md) | What we plan to work on next |
| [GOVERNANCE.md](GOVERNANCE.md) | Who decides what |
| [MAINTAINERS.md](MAINTAINERS.md) | Steering Committee and maintainers |
| [TRADEMARKS.md](TRADEMARKS.md) | How the Dausos name may be used |
| [PATENTS.md](PATENTS.md) | Patent notice for the specification |
| [EXPORT.md](EXPORT.md) | Cryptographic software notice |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute; DCO |
| [SECURITY.md](SECURITY.md) | Reporting vulnerabilities |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Community rules |
| [SUPPORT.md](SUPPORT.md) | Where to get help |
| [CHANGELOG.md](CHANGELOG.md) | Specification versions |
| [surfshark-ml-dsa-root.pem](surfshark-ml-dsa-root.pem) | Surfshark's ML-DSA-87 root certificate; see [Connecting to Surfshark's servers](#connecting-to-surfsharks-servers) |

## Connecting to Surfshark's servers

Surfshark runs Dausos on its own servers. If you have a Surfshark
account, you can connect to them with dausos-cli. Use of Surfshark's
servers is subject to the Surfshark Terms of Service. Put these values
in the options file:

| Option | Value |
| --- | --- |
| `server_hostname` | A Surfshark server, for example `us-lax.prod.surfshark.com` |
| `server_port` | `17000` |
| `alpn` | `["dausos-pq/1"]` |
| `pqs_root_file` | Path to [surfshark-ml-dsa-root.pem](surfshark-ml-dsa-root.pem) from this repository |
| `shared_aead_label` | `some_sort_of_shared_secret_v1` |

The credentials file takes the service credentials of your Surfshark
account.

`surfshark-ml-dsa-root.pem` is the ML-DSA-87 root certificate that
Surfshark's server certificates chain to. Download it from this
repository, not from a server, and check its SHA-256 fingerprint before
you use it:

```
openssl x509 -in surfshark-ml-dsa-root.pem -noout -fingerprint -sha256
```

```
34:CF:5B:8B:77:10:34:26:8A:C3:A6:59:2E:4B:0B:49:6F:17:41:55:CF:D2:D5:F3:0A:BC:7C:7F:0B:8F:93:E9
```

The file changes only with an entry in CHANGELOG.md.

The label started as a joke in the first build and stayed, because it
does nothing for security either way: it is mixed into the key
derivation on both sides and only has to match.

## License

The specification and documents in this repository are licensed under CC-BY-4.0 (see LICENSE).
Dausos code is licensed under the Apache License 2.0, which includes a patent licence for that code.
Netflow UAB (Surfshark) holds patent applications that may cover implementations of the specification; if you want
to implement the protocol without using the official code, see [PATENTS.md](PATENTS.md).

When you quote, derive from or build on this specification, credit it as
"Dausos Protocol Specification by Surfshark (Netflow UAB), CC-BY-4.0" and link to this repository.

## Trademarks

"Dausos" and the Dausos logo are trademarks of Surfshark Holding B.V. See [TRADEMARKS.md](TRADEMARKS.md).
The logo files under `.github/` are not covered by the CC-BY-4.0 licence of this repository.

## Security

Please report vulnerabilities as described in [SECURITY.md](SECURITY.md).

Cure53 audited the protocol's architecture and cryptography in March 2026
and found nothing Critical or High in the protocol ([management summary](https://surfshark.com/media/NOR-29-summary.pdf)).
The report also confirms the post-quantum authentication that was added as a post-audit fix.
The design has since moved to a higher post-quantum level; see [SECURITY.md](SECURITY.md#audits).

## Governance

Dausos is maintained by Netflow UAB (Surfshark), part of the Surfshark group.
The specification in this repository is changed only by the Steering
Committee. See [GOVERNANCE.md](GOVERNANCE.md).
