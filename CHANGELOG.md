# Changelog

All notable changes to the Dausos specification are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Section 3.1: ALPN is optional. The reference client offers only the
  protocols it is configured with, none by default, instead of always
  offering `http/1.1` first. The reference server offers `http/1.1`
  followed by any protocols it is configured with, and speaks HTTP/1.1
  on each; it still serves a client that offers no ALPN. The protocol
  and its version are unchanged.

## [1.0] - 2026-12-16

The repository is tagged with the release line of the code: `v1.1.0` is the
first public tag, as for every Dausos repository (0.x.y were pre-release,
1.0.x internal). The document version, 1.0, is the protocol specification
version and changes only when the protocol does.

### Added

- Protocol version 1.
- Surfshark's ML-DSA-87 root certificate, `surfshark-ml-dsa-root.pem`.
