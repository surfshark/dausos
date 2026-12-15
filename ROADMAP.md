# Dausos roadmap

What we plan to work on, in order. These are intentions; each item goes
through the proposal process in GOVERNANCE.md, section 5, before it is
specified.

1. **Client certificates.** In protocol version 2 the client
   authenticates with an ML-DSA-87 certificate in the TLS handshake, as
   the server does today, instead of a username and password. The
   authorization backend still decides whether a certificate is
   acceptable or revoked, and the application still handles how a
   client obtains and renews one.

2. **Kernel conformance tests.** A test harness that sends the same
   sessions and datagrams to the Go reference and to a kernel data path
   and compares what each one accepts, drops and delivers. A kernel
   component is accepted when the two agree.

3. **IPv6 inside the tunnel.** The tunnel carries IPv4 only today: every
   receiver drops inner IPv6 and the clients block it outside the
   tunnel. This gives the session an IPv6 address next to the /31 and
   carries IPv6 through every data path with the same source check.

4. **Seamless rekeys.** Both sides switch keys at the same moment today,
   so datagrams in flight are dropped, and a lost rekey response leaves
   the client holding a control key the server no longer accepts. The
   fix keeps the previous receive key for a short window, tags each
   datagram with a key generation, and accepts the previous control key
   once. Protocol version 2.

5. **Linux kernel data path.** A kernel module for Linux, the
   counterpart of dausos-windows-kernel, with the same driver interface
   and the same behaviour on the wire. The control plane stays in
   userspace.

6. **Syscall batching (research).** Measure what the userspace data
   path gains from `sendmmsg` and `recvmmsg`, then from `io_uring`, on
   the UDP socket and on the TUN device.

7. **Segmentation offload (research).** Measure UDP GSO and GRO
   (`UDP_SEGMENT`, `UDP_GRO`) and TUN offload with a virtio-net header,
   so the kernel moves one large buffer per call. Together with item 6
   this is how the userspace path gets close to kernel throughput.

8. **Hash-based signatures (analysis).** Should the certificate chain
   use SLH-DSA (FIPS 205) at the root, or at every level, instead of
   ML-DSA-87? A hash-based root takes the lattice assumption out of the
   trust anchor, but its signatures are tens of kilobytes. The analysis
   covers handshake cost, how often each level signs, and what each
   platform's TLS library can verify.
