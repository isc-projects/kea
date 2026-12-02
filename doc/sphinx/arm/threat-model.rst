
Threat model
============

This section explains how to deploy Kea safely and evaluate potential
vulnerabilities. It evolves with the attack landscape and our understanding.

Security Boundary
-----------------

Unless stated otherwise below, network data is untrusted and subject to safety
and correctness checks. No input, even malformed, should crash the server or
significantly affect other conforming traffic.

Kea assumes only administrators can access:

- All files: Kea configuration, lease files, other auxiliary files, etc.
- Command-line arguments, environment, and standard input of Kea programs
- Management API: It should be protected by TLS, firewall and/or authentication.
  In general, it should not be accessible from outside the local network
  or by unauthorized users.

Unauthorized access or misuse can cause arbitrary misbehavior and is not a
basis for CVE assignment or security-sensitive handling.

Following the DHCP philosophy
-----------------------------

The DHCP protocol is one of the first protocols used when unknown device connect
to a network. In overwhelming majority of cases, there is no relationship established
between the client, so the client is untrusted. On the other hand, when the client
decides to join a network, it will trust the server to provide reasonable configuration.
This is by design of the DHCP protocol. If you consider this a vulnerability, you
should not use DHCP.

The DHCP server is a service that provides, among other things, address leases to
devices that request it. The address space is limited. You can exhaust it by sending
many requests. This is not a vulnerability. Exhaustion attacks are possible,
but they must be more sophisticated than just sending many requests.

Unsupported Features
--------------------

Not a basis for CVE assignment or security-sensitive handling:

- Problems reproducible only in non-standard builds (sanitizers,
  fuzzing, ...) with no corresponding effect in a release build, e.g.,
  a benign data race reported by TSAN
- Test code, sample and contrib modules
- Compile-time options not exposed by the build system
- Unreasonable configurations. Kea exposes a management API, which is very powerful.
  Among other things, it allows to modify the configuration of the server, shut it
  down and conduct other operations. The security section and common sense dictate
  that this API should not be exposed to general public.
- Library code reachable only through calls Kea programs do not make

CVSS Scoring Guidelines
-----------------------

Kea uses CVSS v3.1 scoring guidelines. See the following for more details:
https://kb.isc.org/docs/isc-cvss-scoring-guidelines
