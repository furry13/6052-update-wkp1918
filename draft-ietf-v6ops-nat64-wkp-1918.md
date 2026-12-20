---
title: "Using the Well-Known IPv6 Prefix to Represent Non-Globally Reachable IPv4 Addresses"
abbrev: "nat64-wkp-1918"
category: std

docname: draft-ietf-v6ops-nat64-wkp-1918-latest
submissiontype: IETF
updates: 6052
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "IPv6 Operations"
keyword:
  - ipv6
  - nat64
  - wkp
venue:
  group: "IPv6 Operations"
  type: "Working Group"
  mail: "v6ops@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/v6ops/"
  github: "furry13/6052-update-wkp1918"

author:
 -
    name: Warren Kumari
    ins: W. Kumari
    organization: Google, LLC
    email: warren@kumari.net

 -
    fullname: Jen Linkova
    organization: Google, LLC
    email: furry13@gmail.com

normative:
  RFC6052:
  RFC8190:
  IANA-IPv4-Special:
    title: "IPv4 Special-Purpose Address Space"
    target: https://www.iana.org/assignments/iana-ipv4-special-registry
    author:
      org: IANA

informative:
  RFC1918:
  RFC5735:
  RFC6147:
  RFC6877:
  RFC6598:
  RFC6890:
  RFC7050:
  RFC7225:
  RFC8781:
  RFC8215:
  EID5547:
    title: "Errata ID 5547: NAT64 Well-Known Prefix SHOULD NOT be used for Private Use IPv4 Addresses"
    target: https://www.rfc-editor.org/errata/eid5547


...

--- abstract

This document modifies the deployment guidance provided in Section 3.1 of RFC 6052 (IPv6 Addressing of IPv4/IPv6 Translators)
that IPv4/IPv6 Translators must not use the Well-Known Prefix 64:ff9b::/96
to represent non-globally reachable IPv4 addresses, defined in the IANA "IPv4 Special-Purpose Address Space" registry.
This change enables IPv6-only nodes to reach IPv4-only services with non-globally reachable addresses
by leveraging the Well-Known Prefix.

This document updates RFC 6052 to allow packets in which an address is composed of the
Well-Known Prefix and non-globally reachable IPv4 addresses to be translated.

--- middle

# Introduction

The deployment guidance in {{Section 3.1 of !RFC6052}} prohibits IPv4/IPv6 translators from using the
Well-Known Prefix (WKP, 64:ff9b::/96) to represent non-globally reachable IPv4
addresses, such as those defined in {{?RFC1918}} or listed in {{Section 2.2.2 of ?RFC6890}}. That guidance
was meant to avoid ambiguous translation that might be experienced with such non-globally unique addresses. However, there
are deployment contexts where that consideration is not an issue.

This restriction is relatively straightforward to implement in DNS64 {{?RFC6147}}:
a DNS64 server simply avoids synthesizing an AAAA resource record using the WKP if the
original A resource record contains a non-globally reachable IPv4 address. However, this
deployment guidance introduces operational challenges for systems that do
not rely on DNS64 and instead use local synthesis such as Customer-side
Translator (CLAT) {{?RFC6877}} or similar approaches.

Enterprise and other closed networks may require IPv6-only nodes to
communicate with both internal (e.g., using {{?RFC1918}} addresses) and external
(Internet) IPv4-only destinations. The restriction in {{Section 3.1 of RFC6052}}
prevents such networks from utilizing the WKP and, consequently, from relying
on public DNS64 servers (e.g., forwarding requests for external zones to public
DNS64 servers) that utilize the WKP in order to maximize compatibility.

Because public DNS64 resolvers are not expected to return A records or synthesize AAAA records containing non-globally reachable IPv4 addresses, it might appear that using public DNS64 prevents hosts from accessing non-globally reachable IPv4 destinations anyway.
However, this is not the case.
Even if public DNS64 is used, hosts may still need to access non-globally reachable IPv4 destinations in several scenarios, including, but not limited to:

* IPv4 literals: The network signals public DNS64 servers to hosts, but hosts must reach certain IPv4 destinations directly by their IPv4 addresses without using DNS.
* Split-horizon DNS: Dedicated internal DNS servers resolve private corporate zones, while all other queries are forwarded to a public DNS64 server.

Using two Network Address and Protocol Translation from IPv6 Clients to IPv4 Servers (NAT64) prefixes {{?I-D.ietf-v6ops-rfc6146-bis}} — the WKP for Internet destinations and a
Network-Specific Prefix (NSP) for non-globally reachable IPv4 addresses — is
not a feasible solution for nodes performing local synthesis or running CLAT.
None of the widely deployed NAT64 Prefix Discovery mechanisms ({{?RFC7050}},
{{?RFC8781}}) provide a method to map a specific NAT64 prefix to the subset of
IPv4 addresses for which it should be used.  While {{RFC7225}} defines
such a mapping through an optional IPv4 prefix list in the PCP PREFIX64 option,
PCP-based NAT64 prefix discovery is not widely deployed.

According to {{Section 3 of RFC7050}}, a node must use all learned prefixes when
performing local IPv6 address synthesis. Consequently, if a node discovers both
the WKP and an NSP, it will use both prefixes to represent globally reachable
IPv4 addresses. This duplication significantly complicates security policies,
troubleshooting, and other operational aspects of the network.


{{?RFC8215}} introduces the Local-Use prefix (64:ff9b:1::/48) for local use within domains that enable IPv4/IPv6 translation mechanisms.
The Local-Use prefix is similar to the WKP as it is not unique and can be reused between domains.
At the same time, as Local-Use prefix is different from the WKP,  the restrictions on the use of the WKP described in Section 3.1 of {{RFC6052}}} do not apply to the Local-Use prefix.
However, combining the WKP with the Local-Use prefix or just using the Local-Use prefix alone introduces exactly the same challenges as using the WKP with an NSP or using an NSP alone.

Prohibiting the WKP from representing private IPv4 addresses {{RFC1918}} and shared addresses {{RFC6598}}
offers no substantial benefit to some IPv6-only or IPv6-mostly deployments.
It might also complicate network design and the behavior of nodes.

Given operational experience in deploying IPv6-only and IPv6-mostly
networks, it is desirable to allow translators to use a single prefix
(including the WKP) to represent IPv4 addresses regardless of their
globally reachable or non-globally reachable status.
In particular, allowing translators to use the WKP to represent
private IPv4 addresses (e.g., {{RFC1918}} and {{RFC6598}}) will improve
the utility of the WKP in enterprise networks.

This document updates {{!RFC6052}} to relax a restriction on the use of the WKP ({{update}}). {{sec-example}} provides examples to illustrate the updated behavior.
Note that while other documents (such as {{?RFC6877}}) mention limitations on using CLAT to reach private IPv4 addresses, this document focuses solely on {{!RFC6052}}.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

## Terminology

This document reuses terms defined in {{!RFC6052}} and {{!RFC8190}}.

Additionally it uses the following terms, loosely based {{RFC6877}}:

* CLAT: a customer-side translator that complies with {{!RFC7915}}. CLAT behaviour is further specified in {{?I-D.ietf-v6ops-claton}}.
* PLAT: PLAT is provider-side translator that complies with {{?I-D.ietf-v6ops-rfc6146-bis}}. It translates IPv6 addresses to IPv4 addresses, and vice versa.


# RFC 6052 Update {#update}

This document updates the first paragraph of {{Section 3.1 of !RFC6052}} ("Restrictions on the Use of the
Well-Known Prefix") as follows. {{security}} discusses recommendations for existing implementations in more detail.

OLD TEXT:

{: quote}
> The Well-Known Prefix MUST NOT be used to represent non-global IPv4 addresses,
> such as those defined in [RFC1918] or listed in Section 3 of [RFC5735]. Address
> translators MUST NOT translate packets in which an address is composed of the
> Well-Known Prefix and a non-global IPv4 address; they MUST drop these packets.

NEW TEXT:

{: quote}
> The Well-Known Prefix MAY be used by address translators to represent non-globally reachable IPv4 addresses
>(ones listed in the IANA "IPv4 Special-Purpose Address Space" registry {{IANA-IPv4-Special}} with the 'Globally Reachable' value {{RFC8190}} set to 'false').
>
> Client-side translators (CLATs) that do not provide a corresponding configuration option,
> MUST translate packets in which an
> address is composed of the Well-Known Prefix and these non-globally reachable
> IPv4 addresses by default.
>
> Provider-side translators (PLATs) MUST translate such packets
> unless the corresponding configuration option is set to drop such packets.
> Because administrators may rely on dropping these packets as an
> implicit security policy, the translator MUST provide a configuration option
> to disable translation of such packets and drop them.
> All other translators MUST NOT drop those packets unless configured otherwise.


The default value for the configuration option controlling the translation of these non-globally reachable IPv4 addresses using the WKP may vary.
As discussed in {{security}}, existing PLAT implementations compliant with {{RFC6052}} SHOULD NOT alter their default dropping behavior, meaning they should have this translation disabled by default.
New implementations comply with this document as long as they provide the configuration option, regardless of its default value.

# Operational Considerations

There may be cases in which it is desirable to ignore translation of private
IPv4 addresses due to internal policy or overlapping internal networks.
In such environments, operators need to create configurations
which address the filtering of private use IPv4 addressing
if there is an expectation of compliance with
the original {{Section 3.1 of !RFC6052}}.

## Existing Behavior

Testing and operational experience with existing CLAT implementations (both
mobile and non-mobile) have revealed highly inconsistent behavior regarding the
original restriction in {{Section 3.1 of !RFC6052}} and the scope set in {{Section 1 of RFC6877}}. While some implementations
strictly comply with the original guidance and drop packets destined for
non-globally reachable IPv4 addresses, many other widely deployed CLATs
completely ignore this restriction and translate the packets.

This inconsistency creates significant operational challenges. Network
operators are unable to predictably determine how unmanaged, client-side
devices will handle traffic directed to internal IPv4 services. This
unpredictable dropping or translating of packets on the client side severely
complicates network design, security policies, and troubleshooting.

By formalizing the requirement that unmanaged CLAT implementations must
translate these packets by default (as updated in Section 3), and allowing PLAT
devices to translate these packets, this document provides clear, standardized
instructions to implementers. This resolves the current operational ambiguity,
ensuring predictable behavior across all client ecosystems and aligning the
standard with the practical realities of modern IPv6-mostly and IPv6-only
deployments.

Furthermore, where client-side translation and local synthesis are used, it is
not feasible at the time of writing this document to employ more than one translation prefix, especially
if different prefixes must be used for different IPv4 destinations. None of the
widely deployed NAT64 Prefix Discovery mechanisms ([RFC7050], [RFC8781])
provide a method to map a specific NAT64 prefix to a subset of IPv4 addresses
for which it should be used.

Some NAT64 implementations provide a configuration parameter to
relax the {{RFC6052}} restriction for handling non-globally reachable addresses. Refer to {{security}} for a recommendation about such existing implementations.

Public DNS64 servers require no changes, as they are not expected to serve A or AAAA records containing non-globally reachable IPv4 addresses.
Enterprises and other closed networks forwarding external zone queries to public DNS64 servers must ensure their own servers correctly perform DNS64 synthesis for non-globally reachable IPv4 addresses, or rely on host-based CLAT and local synthesis.


This update also permits a DNS64 server using the Well-Known Prefix
to synthesize AAAA records for the A records of the Well-Known Name
ipv4only.arpa, specified by {{?RFC7050}}.

## Coexistence and Incremental Deployment

In environments where customer-side and network-side translators are upgraded independently, implementations supporting the behavior defined in this document can safely coexist with legacy translators (i.e., translators which follow recommendations in {{Section 3.1 of RFC6052}}}).
To fully benefit from the changes proposed in this document, both the CLAT and the PLAT must support the updated behavior.
If a CLAT implements the new behavior while the PLAT does not, the CLAT will emit translated IPv6 packets containing RFC 1918 addresses that the legacy PLAT will drop, resulting in an end-to-end outcome effectively identical to the pre-update state.
If a CLAT does not support those changes, communication remains restricted to legacy behavior regardless of whether the PLAT has been upgraded.

Consequently, an incremental rollout is straightforward and fully backward-compatible.
Once an operator enables the updated behavior on the PLAT, upgraded CLAT clients can immediately benefit from it, while behavior for legacy CLAT clients remains completely unchanged.
Furthermore, as recommended in {{security}}, existing managed PLAT implementations should maintain their default behavior out-of-the-box and provide administrative configurability.
This ensures that the migration from legacy to updated translation behavior remains entirely under administrator control.

The following table summarizes the end-to-end outcomes across all combinations of legacy and updated translator implementations:

| CLAT Implementation | PLAT Implementation | Resulting Behavior | Operational Outcome |
|---|---|---|---|
| **Legacy** | **Legacy** | Legacy translation rules applied. | Baseline pre-update behavior. |
| **Legacy** | **Updated** | Legacy translation rules applied. | Fully backward-compatible; no impact on legacy clients. |
| **Updated** | **Legacy** | CLAT transmits packets; PLAT drops them. | Functionally unchanged from legacy (traffic fails as before). |
| **Updated** | **Updated** | Updated translation rules applied end-to-end. | Full functionality and intended operational benefits realized. |


## Use of Network-Specific or Local-Use Prefix

Use of an NSP or the Local-Use prefix (64:ff9b:1::/48)
[RFC8215] does not preclude the removal of
the first paragraph of {{Section 3.1 of RFC6052}} as a "MUST" level requirement.

Whether a network employs an NSP or 64:ff9b:1::/48, the behavior of synthesizing from a private use IPv4 address is not prohibited by [RFC6052].
The changes specified in this document are not impactful to networks using NSPs or the Local-Use
prefix as defined in [RFC8215].

As discussed in [Introduction](#introduction), utilizing an NSP or
the Local-Use prefix will typically prevent the use of a public DNS64
resolver in the vast majority of cases, as large scale public DNS64 resolvers
use the WKP to maximize compatibility.


## Monitoring Translator Behaviors

Given that distinct behaviors may be exposed by existing and future implementations, it is RECOMMENDED that managed translators
support a mechanism to expose their default value for handling non-globally reachable addresses (e.g., as a managed object such as a YANG augmentation to {{?RFC8512}}).
Such augmentations are out of scope for this document.

Moreover, operators should ensure (e.g., by enforcing explicit configuration or using the mechanism described in {{Section 4.6.2 of ?RFC8158}}) that their managed translations are compliant with the intended policy for packets with non-globally reachable addresses.

These recommendations may not be easily followed for unmanaged translators (e.g., CLAT).

Forwarding of packets with non-globally reachable destination addresses, when done on purpose, requires adequate routing policies to be enforced at the translator and/or its servicing routers.
In particular, operators utilizing the WKP to translate non-globally reachable IPv4 addresses need to ensure that:

* IPv4 packets with non-globally reachable addresses are not leaked outside of the domain;
* IPv6 packets with the destination addresses from the WKP range are routed to the translators and are not leaked outside of the domain.

# Security Considerations {#security}

Legitimizing packets where the IPv6 destination address is composed of the WKP
and a non-globally reachable IPv4 address does not, inherently, introduce new
security considerations. Whether a specific traffic flow between an IPv6-only
source and a non-globally reachable IPv4 destination (or any flow to a
non-globally reachable IPv4 destination) is legitimate is a matter of local
network topology and administrative policy. However, existing NAT64
implementations compliant with {{RFC6052}} are expected to drop such packets.
Administrators may be relying on this implicit filtering as a built-in security
mechanism to prevent unauthorized access to private IPv4 infrastructure, rather
than implementing explicit security policies. This reliance is particularly
prevalent in managed NAT64 (PLAT) environments.

For example, a translator's default dropping behavior may have
served as an implicit defense against DNS rebinding attacks, in
which an externally controlled name resolves to an AAAA record
composed of the WKP and a non-globally reachable IPv4 address.
DNS rebinding protections implemented in resolvers to filter
A records  containing private-use addresses
may not recognize such IPv4 addresses when
embedded in AAAA records.

Modifying the recommended behavior to allow such address compositions may, in
the absence of explicit filtering, enable traffic flows that were previously
prohibited by the translator's default logic.
To mitigate this risk, existing managed PLAT implementations
compliant with {{RFC6052}} SHOULD NOT alter their default dropping
behavior. As specified in [Update](#update),
PLAT implementations must provide a configuration knob to
control this functionality, ensuring that the transition to supporting
non-globally reachable addresses is an intentional administrative
action accompanied by a review of local security policies.

Furthermore, administrators should not rely on the internal verification logic
of a translator to enforce security boundaries. Instead, explicit policies
such as Access Control Lists (ACLs), firewall policies, or NAT filtering rules must be
used to define authorized traffic patterns through the translator.
NAT64 translation can obscure the actual source address of a network flow. Consequently, enforcing access or filtering policies for IPv4 destinations may require deploying distinct translation targets, duplicating existing policies for the WKP-equivalents of the targeted addresses, or embedding these policies directly within the NAT64 translation rules.

Allowing the WKP to represent non-global IPv4 addresses means that translated IPv4 packets may contain a special or non-global IPv4 address as their source or destination. For example, an attacker could craft an IPv6 packet using 64:ff9b::127.0.0.1 as the destination or source; this packet would be translated into an IPv4 packet to 127.0.0.1 by a PLAT or from 127.0.0.1 by a CLAT. However, because this is already achievable using an NSP or the Local-Use prefix, this document introduces no new security considerations.

# IANA Considerations

This document has no IANA actions.


--- back

# Erratum 5547

As noted in Erratum 5547 [eid5547]:

{: quote}
>IPv4 packets with private addresses are routinely translated to IPv4 packets with global addresses in NAT44. If a 464XLAT CLAT (stateless NAT64) cannot translate a private address to an IPv6 /96 prefix with that address as an IID (or whatever it's called), then the packet may not be translated to an IPv4 packet with a global address by the 464XLAT PLAT (stateful NAT64). This changes the intent of the sender, and in so doing violates the end to end principle.

The erratum was rejected as those changes require the IETF consensus.
This document removes the restriction in {{Section 3.1 of RFC6052}} addresses this erratum.

# Example Flow {#sec-example}

To illustrate the updated normative behavior, consider an IPv6-only network
utilizing 464XLAT {{?RFC6877}} where an administrator wants to provide access to
an internal, IPv4-only corporate service hosted at 10.1.2.3.

## Scenario A: Unmanaged CLAT to Managed PLAT Flow

An IPv4-only application on an unmanaged client device generates an IPv4 packet
destined for 10.1.2.3.

The local CLAT intercepts the IPv4 packet and synthesizes an IPv6 destination
address by prepending the WKP per the translation rules defined in {{Section 2 of !RFC6052}}: 64:ff9b::10.1.2.3.

CLAT Behavior: Under the updated guidance in Section 3, the CLAT must translate
this packet by default, ignoring the non-globally reachable nature of the
embedded IPv4 address, and forward the resulting IPv6 packet to the network.

The IPv6 network forwards the packet to a managed PLAT (NAT64 function).

PLAT Behavior: Upon receiving the packet destined for 64:ff9b::10.1.2.3, the
PLAT evaluates its local configuration:

Permit: If the administrator has explicitly enabled translation for
non-globally reachable addresses (or left the default translation behavior
enabled), the PLAT translates the packet back to IPv4 and forwards it to
10.1.2.3 if it has a valid route for that address.

Drop: If the administrator relies on a default-drop posture for non-globally
reachable addresses or has explicitly configured an ACL rule
blocking this range, the PLAT drops the packet.

## Scenario B: Native IPv6 Host to Managed PLAT

An IPv6-capable host (without a local CLAT) needs to communicate with the same
internal service. It acquires the destination address 64:ff9b::10.1.2.3 (e.g.,
via DNS64, local synthesis, or explicit application configuration).

The host transmits the IPv6 packet, which is routed to a PLAT.

PLAT Behavior: The PLAT applies the same configuration logic as in Scenario A.
It translates the packet to IPv4 and forwards it to 10.1.2.3 unless local
administrative policy configures it to drop such packets.

# Acknowledgments
{:numbered="false"}

The authors would like to thank Mikael Abrahamsson, Mike Bishop, Mohamed Boucadair, Nick Buraglio, Brian Carpenter, Lorenzo Colitti, Deb Cooley, Glenn Deen, Goetz Goerisch, Wes Hardaker, Mahesh Jethanandani, Suresh Krishnan, David Lawrence, Ted Lemon, Patrick Mevzek, Jordi Palet, Suraj Sharma, Ketan Talaulikar, XiPeng Xiao, and Andrew Yourtchenko for their helpful comments and suggestions on this document.
