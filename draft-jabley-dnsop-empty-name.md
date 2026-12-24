---

title: "The Empty Name in DNS Resource Record Data"
abbrev: "The Empty Name in the DNS"
category: std
updates: 1035, 2136, 2181

docname: draft-jabley-dnsop-empty-name-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - dns
 - empty name
 - root
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  github: "draft-jabley/draft-jabley-dnsop-empty-name"

author:
 -
    fullname: Joe Abley
    organization: Cloudflare
    email: jabley@cloudflare.com
 -
    fullname: Peter Thomassen
    organization: deSEC, Secure Systems Engineering
    email: peter@desec.io

normative:

informative:

--- abstract

Many DNS resource records include a field that contains a domain name,
such as the name of a host. Several specifications use the empty name,
written as a single ".", to say that there is no such thing to name.
Others give the empty name a different meaning, or do not say what it
means.

This document describes a general rule for interpreting the empty name
in such fields, which is that nothing is specified. It lists existing
specifications that are consistent with the rule and those that are
exceptions to it, and gives advice to the authors of future
specifications, including those with good reason to do something
different.

This document also specifies the meaning of an empty name in the MNAME
and RNAME fields of the SOA record. It updates RFC 1035 and RFC 2181 to
allow those fields to be empty, and RFC 2136 to specify what a Dynamic
Update client does when it finds an empty MNAME. It also requires that
the root zone contain no address records for the empty name itself.


--- middle

# Introduction

The data in many DNS resource records {{!RFC1035}} include domain
names that point at something else: a mail exchanger, a nameserver,
the host that provides a service. Sometimes it is useful to be able
to say explicitly that there is nothing to point at.

The DNS has no general way to say this. A field that holds a domain
name must hold some domain name, and the wire format has no separate
representation of a missing value. The shortest name that can be
encoded is the name of the root, which consists of a single,
zero-length label. The root is not a valid name for a host, and so a
number of specifications have used it to mean that there is no host.
Each has done so independently.

The result is a convention that is widely followed but not written
down. That has some undesirable consequences:

* Authors of new specifications have to discover the convention for
  themselves, and some have chosen a different approach.

* Some fields have no documented meaning for the empty name, even
  though it is used in them.

* Some software treats the empty name as the name of a host, and
  tries to find addresses for it.

This document describes the convention as a general rule ({{rule}}),
and lists the existing specifications that are consistent with it
({{consistent}}) and those that are not ({{exceptions}}). It applies
the rule to two fields for which no meaning had been specified, the MNAME
and RNAME fields of the SOA record ({{soa}}), prohibits address records
at the apex of the root zone ({{root}}), and provides advice for future
specifications ({{future}}).

This document does not change the meaning of the empty name in any
field for which another specification has defined one. It updates
{{!RFC1035}}, {{!RFC2136}} and {{!RFC2181}} as described in {{updates}}.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses DNS terminology as described in {{!RFC9499}}. It
also uses the following terms:

Empty name:
: The domain name that consists only of the zero-length label of the
  root. It is encoded in wire format as a single octet with value
  zero, and written in presentation format as ".".

Name field:
: A field in the RDATA of a resource record whose contents are
  syntactically a domain name. The name might be that of a host, a
  service or a mailbox, for example, but it does not have to be. The
  EXCHANGE field of an MX record is an example. For clarity, note that
  this is different from the use of NAME to mean the owner name of a
  resource record in {{Section 3.2.1 of !RFC1035}}.


# The General Rule {#rule}

An empty name in a name field means that nothing is specified: the
publisher of the record is stating that there is no domain name to
provide for the purpose that the field serves.

This rule applies unless a specification gives the empty name some other
meaning in a particular field, or the name of the root is meaningful in
that field in its own right, as described in {{names}}.

Software that uses the value of a name field to which this rule applies
MUST NOT treat an empty name in that field as the name of a host. In
particular, it MUST NOT look up addresses for the empty name, or attempt
to connect to any address that is found by doing so.

The rule says only that nothing has been specified. It does not say why,
or what the consumer of the record ought to do next. In particular, it
does not by itself mean that:

* the function concerned is unavailable by any other means;

* a consumer is prohibited from using some other method to find a
  host or service; or

* other records in the same RRSet are to be ignored.

A specification for a particular field can say any of these things,
and some do.


# Existing Uses Consistent with the General Rule {#consistent}

The specifications in this section all use the empty name to mean that
nothing is specified. They differ in what they expect a consumer of the
record to do about it, as summarised in {{consistent-table}}.

| Field                      | Meaning of the empty name                  |
|----                        |----                                        |
| SRV Target                 | The service is not available at this domain |
| MX EXCHANGE                | The domain does not accept mail            |
| SVCB TargetName, AliasMode | The service is not available or does not exist, but this is advisory |
| RP mbox-dname              | No mailbox is available                    |
| RP txt-dname               | There is no associated TXT record          |
| NS NSDNAME                 | The child zone exists, but in a different namespace, so the nameservers for the child zone are not specified |
{: #consistent-table title="Fields in which the empty name means that nothing is specified"}

## SRV

{{?RFC2782}} says that 'A Target of "." means that the service is
decidedly not available at this domain.' A client that finds a single
SRV record with an empty Target is expected to abandon its attempt to
use the service. {{?RFC6186}} makes use of this to signal that
particular mail access protocols are not supported.

## MX

{{?RFC7505}} defines the "null MX", an MX record with an empty EXCHANGE,
as an indication that a domain does not accept mail. In effect, there
is no host available to use for mail delivery. A domain that
publishes a null MX is not permitted to publish any other MX record.
The specification observes that the use of the empty name is modelled
on SRV.

## SVCB and HTTPS in AliasMode

{{Section 2.5.1 of ?RFC9460}} says that an empty TargetName in an
AliasMode record indicates that the service is not available or does
not exist. The indication is advisory, and clients are permitted to
ignore it. The meaning is different in ServiceMode; see
{{servicemode}}.

## RP

{{?RFC1183}} allows either field of an RP record to be empty, to
indicate that no mailbox is available or that there is no associated
TXT record. It also restricts additional section processing for an
empty txt-dname. This is the earliest example of the convention in this
section.

## NS

{{?I-D.ietf-dnsop-zone-cut-to-nowhere}} uses an NS RRSet that contains a
single record with an empty NSDNAME to signal that a zone cut exists,
without identifying any nameserver for the child zone. An NS RRSet that
also contains other records does not have that meaning. This is a good
example of the limits of the general rule. The rule says only that no
nameserver is specified. That the child zone exists, but in a different
namespace, is a meaning that is added by the specification.


# Exceptions to the General Rule {#exceptions}

## A Default Value

### SVCB and HTTPS in ServiceMode {#servicemode}

{{Section 2.5.2 of ?RFC9460}} specifies that an empty TargetName in a
ServiceMode record stands for the owner name of the record. A host is
specified, and the empty name is a compact way to identify it.

The two modes of the same RRType therefore interpret an empty
TargetName in different ways, and software has to examine the
SvcPriority field before it can tell which applies.

### MINFO

{{!RFC1035}} specifies that an empty RMAILBX field in an MINFO record
means that the owner of the record is responsible for itself, and that
an empty EMAILBX field means that errors are to be returned to the
sender of the message. MINFO is described in that document as
experimental.

## A Field That Is Not in Use

In some records another part of the RDATA indicates that a name field is
not in use, and the empty name is a placeholder. A consumer does not
need to interpret it.

* In an IPSECKEY record {{?RFC4025}} with a gateway type of zero, the
  gateway field is written as "." in presentation format. There is no
  gateway field in the wire format.

* In an AMTRELAY record {{?RFC8777}} with a relay type of zero, the relay
  field is written as "." in presentation format. The relay field in the
  wire format has a length of zero.

* In a NAPTR record {{?RFC3403}}, the REPLACEMENT and REGEXP fields are
  mutually exclusive. Examples in that document use "." for
  REPLACEMENT when REGEXP is in use.

This is close to the general rule in spirit, but the information is
carried by the other field and not by the empty name.

## Fields in Which the Empty Name Is Not Allowed

* {{?RFC9567}} prohibits an authoritative server from sending a
  Report-Channel EDNS(0) option in which the agent domain is the empty
  name. The option is not a resource record, but the consideration is
  the same.

* {{?RFC6763}} prohibits the empty name in the Target of a placeholder
  SRV record used with Multicast DNS, since two devices that each
  published one would not detect that their names were in conflict.

* {{?RFC9859}} requires the Target of a DSYNC record to resolve to one or
  more address records. The empty name cannot meet that requirement.

## Fields That Contain Names for Other Purposes {#names}

Some fields contain a domain name because the name itself is the
information being conveyed. An empty name in such a field is simply the
name of the root. The general rule does not apply. For example:

* the Signer's Name field in an RRSIG record {{?RFC4034}} that was
  generated for the root zone; and

* the Next Domain Name field in the last NSEC record {{?RFC4034}} in the
  root zone.

The target of a CNAME {{!RFC1035}} or DNAME {{?RFC6672}} record is
technically another example. An empty target in either record does not
follow the general rule, and keeps its original meaning, which is the
name of the root. These are degenerate cases that are not expected to be
found in practice.


# The Empty Name in SOA Records {#soa}

No earlier specification gives a meaning for the empty name in the MNAME
or RNAME fields of an SOA record. This section applies the general rule
to both.

## MNAME {#mname}

The MNAME field identifies the server that is the primary source of data
for a zone. An empty MNAME means that no such server is identified.
A zone administrator MAY use an empty MNAME, for example because the
zone does not accept Dynamic Updates {{!RFC2136}}, or because the server
that does accept them is not intended to be found in this way.

An empty MNAME does not mean that a zone cannot be updated. It says
nothing about servers that a client has been configured to use, or that
it finds using some other specified mechanism.

### Dynamic Update Clients {#update}

{{Section 4 of !RFC2136}} describes a client that sends updates to the
nameservers of a zone, and that uses MNAME only to decide which of those
nameservers to try first, if it matches one of them. An empty MNAME
matches none of them, so a client that behaves as described there will
send its updates to the servers named in the apex NS RRSet in some other
order.

Not all clients behave that way. At least one widely used client sends
updates to the server named in MNAME, whether or not that server appears
in the apex NS RRSet, and does not try any other. When MNAME is empty
it attempts to resolve addresses for the root, finds none, and sends no
update.

Some zone administrators already use an empty MNAME to avoid receiving
unwanted updates. The outcome with such a client is the one they intend,
but only because the client does not follow {{!RFC2136}}, and treats the
empty name as the name of a host. This document specifies the same
outcome without depending on either.

A Dynamic Update client that finds an empty MNAME MUST NOT look up
addresses for it, as described in {{rule}}. The client SHOULD NOT send
DNS UPDATE messages for that zone to any server, including those named in
the apex NS RRSet, unless it has been configured to use a particular
server or has found one using some other specified mechanism.

### DNS NOTIFY

{{?RFC1996}} describes a default set of servers to which NOTIFY messages
are sent, which consists of the servers in the apex NS RRSet except for
any that is also named in MNAME. An empty MNAME excludes nothing from
that set. If the primary server for a zone is named in the apex NS RRSet
and MNAME is empty, NOTIFY messages might be sent to the primary server
that would otherwise have been suppressed. These are harmless, and can
be avoided by configuring an explicit list of servers to notify.

## RNAME {#rname}

The RNAME field "specifies the mailbox of the person responsible for
this zone" {{!RFC1035}}. An empty RNAME means that no responsible person
is identified.

This interpretation does not conflict with any other. A mailbox is
encoded as a domain name by using the first label for the part of the
address to the left of the "@" sign, as described in {{Section 8 of
!RFC1035}}. The empty name has no such label, and so cannot represent a
mailbox. The interpretation is also the meaning that
{{?RFC1183}} gives to an empty mbox-dname in an RP record, which uses
the same encoding.

It is generally helpful for the administrator of a zone to be reachable,
and {{?RFC2142}} strongly recommends the use of a well-known mailbox for
this purpose. An empty RNAME is not a substitute for that. However, where
there is nobody to contact, an empty RNAME is preferable to a mailbox
that does not exist or that belongs to somebody else.


# Address Records for the Empty Name {#root}

The root zone MUST NOT contain an A or AAAA record whose owner name is
the empty name, which is the apex of the root zone.

This is a requirement on the owner name of a record, and not on a name
field, so it does not follow from the general rule. It is needed because
the specifications described in {{consistent}} depend on there being no
host with that name. {{?RFC7505}} observes that "." is not a valid host
name, but does not prohibit address records there. Software that does
not follow the general rule might look up addresses for the empty name,
and it is harmless for it to do so only because it finds none. If there
were any, that software would try to use the host at one of those
addresses for every service, in every domain, that had been described as
not specified.

There are no such records in the root zone of the global DNS at the time
of writing, so this requirement describes the root zone as it is. It is
a technical constraint that results from the way that the empty name is
used in the DNS protocol. Any other policy about the contents of the
root zone is out of scope for this document.


# Updates to Other Specifications {#updates}

## RFC 1035

{{Section 3.3.13 of !RFC1035}} is updated to allow the MNAME and RNAME
fields of an SOA record to contain the empty name, with the meanings
given in {{soa}}.

## RFC 2136

{{Section 4 of !RFC2136}} is updated to include the requirements for
clients in {{update}}. A client that finds an empty MNAME, and has no
other specified way to find a server, no longer sends the update to the
servers in the apex NS RRSet. The procedure for a client that finds any
other name in MNAME is unchanged.

## RFC 2181

{{Section 7.3 of !RFC2181}} says that the MNAME field "should contain the
name of the primary (master) server for the zone". That section is
updated to allow the field to contain the empty name instead, when no
such server is to be identified. The advice that MNAME should not contain
the name of the zone itself is unchanged.


# Advice for Future Specifications {#future}

## Following the General Rule

The authors of a specification that defines a name field need to decide
whether it is useful for a publisher to be able to say that nothing is
specified. If it is, the specification SHOULD use the empty name for that
purpose, and SHOULD describe:

* whether the empty name is a definitive statement that a consumer has
  to respect, as in a null MX, or a hint, as in an AliasMode SVCB
  record;

* what a consumer is expected to do next, and in particular whether it
  can fall back to some other way of finding a host or service; and

* what it means for a record with an empty name to appear in an RRSet
  with other records, or that this is not permitted.

If it is never sensible for nothing to be specified, the specification
SHOULD say that the empty name is not allowed, and what a consumer is to
do if it encounters one.

The following text is suggested as a starting point, where FIELD is the
name of the field:

<!-- The BCP 14 keywords in the suggested text in this section are
examples for use in other documents, not requirements of this one. Their
first letters are written as character references in the markdown source
so that they are not tagged. Please leave them untagged. -->

> The FIELD field &#77;AY contain the empty name, which means that
> \[no such name is specified\]. This is consistent
> with the general rule in RFC XXXX. A client that finds an empty FIELD
> \[does this next\].

or, if the empty name is not allowed:

> The FIELD field &#77;UST NOT contain the empty name. A client that finds
> an empty FIELD \[does this next\].

{RFC Editor: please replace XXXX throughout with the number assigned to
this document, and remove this note.}

A specification SHOULD NOT use some other name to indicate that nothing
is specified. For example, {{?RFC9432}} recommends that catalog zones
contain an NS record with the target "invalid.". A name like that looks
like the name of a host, and software that does not recognise it will
try to resolve it. The empty name can be recognised without a list of
special cases.

## Departing from the General Rule

There may be good reasons for a specification to give the empty name a
different meaning. SVCB in ServiceMode is an example: it avoids
repeating the owner name in a common case, and it works when the owner
name was synthesised from a wildcard and is not known in advance.

A specification that does this:

* MUST state clearly that the meaning is different from the general rule
  described in this document;

* SHOULD explain why the benefit justifies the exception, and why the
  same information could not be conveyed in some other way, such as by
  using a separate field or parameter; and

* SHOULD describe how to indicate that nothing is specified, if there is
  still a need to do so.

The following text is suggested as a starting point:

> The FIELD field &#77;AY contain the empty name, which means \[something
> else\]. This is different from the general rule in RFC XXXX, because
> \[there is a good reason\].

For example, if this document had been available when SVCB was specified,
the text for ServiceMode might have said:

> In ServiceMode, TargetName &#77;AY contain the empty name, which means
> that the owner name of the record is to be used as the TargetName. This
> is different from the general rule in RFC XXXX, because the owner name
> is a common choice of target, and is not known in advance when the
> record is synthesised from a wildcard.

A specification SHOULD NOT give the empty name different meanings in the
same field depending on the value of some other field, since software
that is unaware of the distinction will misinterpret one of them.


# Operational Considerations

Software that accepts, stores, serves, transfers or displays DNS data
needs to accept the empty name in a name field, unless the specification
for that field prohibits it. This includes user interfaces and
provisioning systems, which sometimes require names to have at least one
label or to look like host names.

Software that does not follow the general rule might look up addresses
for the empty name. There are no address records for it to find
({{root}}), and the resulting negative response can be cached. Most such
queries can therefore be expected to be answered by a resolver without
involving a root server.

Zone administrators need to be aware that existing software might not
interpret an empty name as described here, particularly in the fields
discussed in {{soa}}. A Dynamic Update client that behaves as originally
described in {{!RFC2136}} might respond to an empty MNAME by sending
updates to the servers in the apex NS RRSet. An administrator who
replaces the name of a dedicated server with an empty MNAME could see
those servers receive updates that they did not receive before.

A name field with an empty name can be surprising to people as well as
to software. It is easy to misread "." as punctuation, and in a record
with more than one such field it is easy to put it in the wrong one.
Both of the following SOA records are syntactically valid. The first has
an empty MNAME, and the second has an empty RNAME:

~~~
example.org. 3600 IN SOA . hostmaster.example.org. (
                           1 7200 3600 1209600 3600 )

example.net. 3600 IN SOA ns1.example.net. . (
                           1 7200 3600 1209600 3600 )
~~~


# Security Considerations

A statement that nothing is specified can be used to deny service. An
attacker who can forge a response can use an empty name to convince a
client that a service does not exist. {{Section 12 of ?RFC9460}}
describes this attack on AliasMode records, and advises clients that
might be subject to it to ignore them. An attacker in that position
could often achieve a similar result by forging a negative response, or
by specifying a host that does not exist. DNSSEC validation {{?RFC4033}}
allows a client to detect all of these. Specifications that define a
meaning for the empty name need to consider the effect of a forged one.

Specifying nothing can also be a security improvement. The alternative
is often to name a host that is not intended to be used. Clients that
attempt to use it disclose information to its operator, or to whoever
later gains control of the name. An empty name does not specify a host,
so there is nobody to receive that information. Dynamic Update is a good
example, since DNS UPDATE messages can contain the names and addresses
of devices on private networks. The AS112 project operates a server
whose name appears in MNAME for a number of reverse zones, and which
receives mainly Dynamic Update traffic ({{Section 2.3 of ?RFC7534}}).

An attacker who can forge an SOA record with an empty MNAME can prevent
a client from sending updates. The same attacker could instead name a
server of their choosing, and receive the updates.

If address records were published for the empty name, the operator of the
host at those addresses could receive traffic from any software that
does not follow the general rule, on behalf of a large number of
unrelated domains. The requirement in {{root}} prevents that. Software
that follows the general rule does not look up those addresses, and does
not depend on the requirement being met.


# IANA Considerations

This document has no actions for IANA in relation to any protocol
registry.

The requirement in {{root}} concerns the contents of the root zone, which
is managed as one of the IANA functions. The root zone already meets that
requirement, and no change to it is needed.


--- back

# Change History

This section is intended to be removed before publication.

## draft-jabley-dnsop-empty-name-00

This document replaces {{?I-D.jabley-dnsop-missing-mname}}, which was
first published in 2008, revised in 2025, and described the use of an
empty MNAME only. The scope is now the use of the empty name in
resource record data in general.

The specification of an empty MNAME has been retained, with some changes.
An empty MNAME now means that no server is identified, and not that the
zone does not support Dynamic Update. Clients are advised not to send
updates to the servers in the apex NS RRSet instead, which the earlier
document did not address. The example SOA record in the earlier document
had the MNAME and RNAME fields in the wrong order.

A specification of an empty RNAME has been added, and so has the
requirement that the root zone contain no address records for the empty
name.

The summary of existing uses of the empty name includes those that were
collected in {{Section 8 of ?I-D.ietf-dnsop-zone-cut-to-nowhere}}.

# Acknowledgments
{:numbered="false"}

This document includes ideas from an earlier one by the same authors,
{{?I-D.jabley-dnsop-missing-mname}}. Raffaele Sommese provided
measurements of the use of an empty MNAME for that document. The general rule was also prompted by work on
{{?I-D.ietf-dnsop-zone-cut-to-nowhere}} by Joe Abley, Wes Hardaker and
Warren Kumari.

Mark Andrews pointed out the difference between the specified and
observed behaviour of Dynamic Update clients in 2008. It has taken a
while to write it down.

This document was prepared with the help of two AI tools. Claude Code
(Claude Opus 5.6, Anthropic) was used to explore ideas, to research
prior work, to check statements about other documents, and to check the
document for internal consistency. Lumo (Lumo Max 2.0, Proton) was used
for an independent review of the document before submission. The text was
written and edited by the authors and by both tools, and it is difficult
to assess precisely how much each contributed. The authors reviewed the
final text and are responsible for its content.
