
Threat model
============

This section explains which Kea deployment aspects are trusted and how to
evaluate potential vulnerabilities. It evolves with the attack landscape
and our understanding.

Trust boundaries
----------------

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

Broadly speaking, Kea deals with several types of inputs:

- DHCPv4, DHCPv6 packets sent over network by clients are untrusted.
- Configuration files, command-line arguments and environment variables are
  trusted.
- API commands that are expected to be executed by administrators.
- Lease and other auxiliary files (such as DUID or PID files) that are expected
  to be under administrator's control and be fully trusted. Sane deployments
  should protect the API access with mutual TLS certification, firewall and/or
  authentication using RBAC or basic HTTP authentication.
- Databases: SQL databases (MySQL/MariaDB or PostgreSQL). The databases are
  assumed to be under administrator's control, but they can be corrupted or stale.
  The databases are assumed to not have their schemas altered.
- Kea can optionally interact with other services: DNS, RADIUS,
  Kerberos servers. Those are generally considered trusted and under administrator's
  control, but the connection to them can be unavailable or return stale data.
- Communication between DHCP and DHCP-DDNS (D2) daemons is considered trusted.
- Kea ping-check hook sends ICMP echo requests and receives ICMP replies. These
  are not trusted.

Following the DHCP philosophy
-----------------------------

The DHCP protocol is one of the first protocols used when unknown devices connect
to a network. In the overwhelming majority of cases, there is no relationship established
between the client and the server, so the client is untrusted. On the other hand, when the client
decides to join a network, it will trust the server to provide reasonable configuration.
This is by design of the DHCP protocol. If you consider this a vulnerability, you
should not use DHCP.

The DHCP server is a service that provides, among other things, address (or IPv6 prefix)
leases to devices that request it. The address space is limited. You can exhaust it by
sending many requests. This is not a vulnerability. Exhaustion attacks are possible,
but they must be more sophisticated than just sending many requests.

There are few mechanisms in the DHCP protocol that can be considered security
defenses. There is authentication, but it is not mandatory, so few clients support
it, much less use it. The localization (called subnet selection in Kea terminology)
is a mechanism that describes the topology of the served network. Clients not located
within the recognized topology will not be assigned any resources and will be given
only very generic answers.

The server is expected to discard invalid requests. Requests that cause the server to
substantially slow down, terminate, go into infinite loops or consume substantial
resources are potential CVE candidates.

The protocol uses broadcast (IPv4) or multicast (IPv6) under certain circumstances.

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

Kea provides a set of hooks. Only issues related to the hooks provided with
Kea sources are valid. Issues related to third party hooks should be reported to
their respective maintainers. It is in general assumed the data passed back by
hooks is trusted (e.g. there is no mechanism available to check if the pointer is
valid or not). Hooks returning bogus or invalid data are not a basis for CVE.
External inputs, such as packets or commands, causing hooks to return bogus or
invalid data, are CVE candidates.

CVSS Scoring Guidelines
-----------------------

Kea uses CVSS v3.1 scoring guidelines. See the following for more details:
https://kb.isc.org/docs/isc-cvss-scoring-guidelines
