---
title: "Establishing SRTP and DTLS Keys Using Hybrid Public Key Encryption (HPKE) in the Session Description Protocol (SDP)"
abbrev: "SDP HPKE"
category: std

docname: draft-lennox-avtcore-sdp-hpke-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "Audio/Video Transport Core Maintenance"
keyword:
 - sdp
 - hpke
 - srtp
 - dtls
 - post-quantum
venue:
  group: "Audio/Video Transport Core Maintenance"
  type: "Working Group"
  mail: "avt@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/avt/"
  github: "JonathanLennox/sdp-hpke"

author:
 -
    fullname: Jonathan Lennox
    organization: 8x8, Inc / Jitsi
    email: jonathan.lennox@8x8.com
 -
    fullname: Martin Thomson
    organization: Mozilla
    email: mt@lowentropy.net
 -
    fullname: Philipp Hancke
    organization: Independent
    email: philipp.hancke@googlemail.com

normative:
  IANA-DTLS-SRTP:
    title: "DTLS-SRTP Protection Profiles"
    target: https://www.iana.org/assignments/srtp-protection
    author:
      - org: IANA

informative:
  WEBRTC:
    title: "WebRTC: Real-Time Communication in Browsers"
    target: https://www.w3.org/TR/webrtc/
    date: 2025-03-13
    author:
      - org: W3C
    seriesinfo:
      W3C: Recommendation


--- abstract

This document defines how to use Hybrid Public Key Encryption (HPKE) in
a Session Description Protocol (SDP) offer/answer exchange to establish
a secret shared by the two endpoints.  Keys for the Secure Real-time
Transport Protocol (SRTP) are exported from that secret, so that media
does not wait for a Datagram Transport Layer Security (DTLS) handshake.
A pre-shared key for DTLS is also exported, so that any DTLS
association in the session is authenticated without certificates and
does not need to carry a post-quantum key exchange.


--- middle

# Introduction {#intro}

> This is an outline.  Unfinished material is marked in one of two
> ways.
>
> "To be written" lists describe text that is still to be drafted,
> where the authors have a proposal for what it will say.
>
> "Open questions" lists describe design choices for which the authors
> do not yet have a proposal.  {{open-issues}} is an index of all of
> them.
>
> Text that is in neither kind of list is draft text.  All of it,
> including the proposals, is open to change.

**To be written:** the motivation, covering the following points.

* DTLS-SRTP {{!RFC5763}} {{!RFC5764}} delays media by the length of a
  DTLS handshake after connectivity is established.

* Post-quantum key exchange makes the handshake worse.  The key shares
  for X25519MLKEM768 {{?I-D.ietf-tls-ecdhe-mlkem}} are 1216 bytes from
  the client and 1120 bytes from the server, which pushes each DTLS
  flight past a single packet.

* The signaling exchange has no such size limit, and it already
  authenticates the DTLS handshake by carrying certificate fingerprints
  {{!RFC8122}}.  Performing the key encapsulation in signaling removes
  the large key shares from the media path.

* Unlike SDP Security Descriptions {{?RFC4568}}, no key appears in the
  SDP.  A signaling path that observes the exchange learns only a
  public key and a ciphertext.

* HPKE is used because it is an already specified and analyzed way to
  establish shared secrets from a public key, not because anything is
  encrypted with it.

* The cost: keys are not available until the answer has been received.
  DTLS-SRTP can complete a handshake before the answer arrives, because
  the fingerprint is only checked at the end ({{early}}).

* Relationship to earlier work on carrying the DTLS handshake itself in
  SDP {{?I-D.rescorla-dtls-in-sdp}}.

* Relationship to other work on reducing the cost of setup: embedding
  DTLS in STUN {{?I-D.hancke-webrtc-sped}}, SCTP negotiation in SDP
  {{?I-D.hancke-tsvwg-snap}}, and unsigned certificates {{?RFC9925}},
  which remove the signature from a certificate that is authenticated
  only by its fingerprint.

**Open questions:**

* Whether to include measurements from the libwebrtc prototype.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

**To be written:**

* Terminology from HPKE {{!HPKE=I-D.ietf-hpke-hpke}} (KEM, public key,
  encapsulated secret "enc", exporter) and from SDP offer/answer
  {{!RFC3264}} (offerer, answerer).


# Overview {#overview}

1. The offerer generates a fresh KEM key pair and includes the public
   key in its offer.  An offerer that supports more than one KEM can
   include a public key for each.  If the offer includes RTP media, it
   also lists the SRTP protection profiles the offerer supports.  The
   offer also contains everything needed for DTLS-SRTP, since the
   offerer does not know whether the answerer supports this
   specification.

2. An answerer that supports this specification chooses one of the
   offered public keys and one of the KDFs offered with it, encapsulates
   to the public key, and includes the encapsulated secret in the
   answer, identifying the public key and KDF it used.  If SRTP
   protection profiles were offered, it includes its choice of one.  Its
   answer contains no certificate fingerprint.

3. Both endpoints export a DTLS pre-shared key (PSK) from the HPKE
   context and, if an SRTP protection profile was chosen, SRTP keys for
   each direction.

4. SRTP packets can be sent as soon as a path is available.  No DTLS
   handshake is performed for SRTP.

5. If the session uses DTLS for anything else (for example, a WebRTC
   data channel), the DTLS handshake uses the exported PSK and no
   certificates.

An answerer that does not support this specification ignores the
attribute, and the session uses DTLS-SRTP as it does today.

The key exchange and the choice of SRTP protection profile are separate.
A session that starts with only a data channel performs the key exchange
without choosing an SRTP protection profile.  If RTP media is later
added to the same transport, a later offer and answer choose the SRTP
protection profile, and SRTP keys are exported from the HPKE context
that was established at the start; the key exchange is not repeated.

{{fig-exchange}} shows the exchange between an offerer behind a NAT
and an ICE-lite answerer, with a data channel, the offerer as DTLS
client, and DTLS embedded in STUN {{?I-D.hancke-webrtc-sped}}.  The
key exchange is post-quantum, yet every DTLS flight fits in one packet.

~~~
Offerer                                     Answerer
  |                                             |
  |--- SDP Offer (hpke:pk MLKEM768-X25519) ---->|
  |<-1 SDP Answer (hpke:enc, passive) ----------|
  |                                             |
  |--- ICE Check + ClientHello (PSK, X25519) -->|
  |    ANSWERER MEDIA READY (1.5RTT)            |
  |                                             |
  |<-2 ICE Response + DTLS ServerHello/Fin -----|
  |<== SRTP ====================================|
  |    OFFERER MEDIA/DATA READY (2RTT)          |
  |                                             |
  |=== SRTP ===================================>|
  |--- DTLS Finished + DCEP + "hello" --------->|
  |    ANSWERER DATA READY (2.5RTT)             |
  |                                             |
  |<-- DTLS ACK + DCEP ACK + "world" -----------|
~~~
{: #fig-exchange title="Offer/answer with HPKE"}


# The "hpke" SDP Attribute {#sdp-attribute}

The syntax below is a sketch.  It follows the prototype, except that
the prototype carries the SRTP protection profiles in the "pk" and
"enc" forms and names them as the "crypto" attribute does.

~~~~~~~~~~
attribute  =/ hpke-attribute

hpke-attribute = "hpke:" ( hpke-pk / hpke-enc / hpke-existing /
                           hpke-srtp )

hpke-pk       = "pk"   SP tag SP kem-name SP kdf-list SP 1*base64
hpke-enc      = "enc"  SP tag SP kdf-name SP 1*base64
hpke-existing = "existing"
hpke-srtp     = "srtp" 1*( SP srtp-profile )

kem-name      = token
kdf-list      = kdf-name *( "," kdf-name )
kdf-name      = token
srtp-profile  = token
                ; a name from the "Profile" column of the DTLS-SRTP
                ; protection profiles registry [IANA-DTLS-SRTP]
                ; tag and base64 are defined in [RFC4568]
~~~~~~~~~~
{: #figabnf title="Sketch of the ABNF for the hpke attribute"}

An offer can contain more than one "hpke:pk" attribute, in order of
preference, each with a different KEM.  Each has a tag that is unique
among the "hpke:pk" attributes in the offer.  The answer contains at
most one "hpke:enc" attribute, which carries the tag of the "hpke:pk"
attribute that the answerer used.  This is how the "crypto" attribute
identifies the answerer's choice ({{Section 5.1.2 of RFC4568}}).

A public key is specific to a KEM but not to a KDF.  Each "hpke:pk"
attribute therefore lists the HPKE KDFs that the offerer supports for
use with that public key, in order of preference, and "hpke:enc" names
the one that the answerer used.  Oblivious HTTP {{?RFC9458}} key
configurations are structured in the same way
({{Section 3.1 of RFC9458}}).  The HPKE AEAD is not signaled; it is
always the export-only AEAD, since nothing is encrypted with HPKE.

The SRTP protection profile is negotiated with the "hpke:srtp" form,
which is independent of the key exchange.  In an offer it lists the SRTP
protection profiles the offerer supports, in order of preference; in an
answer it contains the one profile the answerer chose.  The profiles are
named as in the DTLS-SRTP protection profiles registry
{{IANA-DTLS-SRTP}} {{RFC5764}}.  The form is absent when there is no
SRTP to protect, and it can appear in a later offer and answer that
contain neither "hpke:pk" nor a new encapsulated secret.

Once keys have been established for a transport, later offers and
answers contain the "hpke:existing" form in place of "hpke:pk" and
"hpke:enc".  It has no parameters, and means that the keys established
by the previous offer and answer continue to be used.  The name
follows the "existing" value of the "connection" attribute
({{Section 5 of RFC4145}}), which says the same of a transport
connection.

For example, an offer with two public keys and RTP media contains:

~~~~~~~~~~
a=hpke:pk 1 MLKEM1024-P384 HKDF-SHA384 <1665 bytes, base64>
a=hpke:pk 2 MLKEM768-X25519 SHAKE256,HKDF-SHA256 <1216 bytes, base64>
a=hpke:srtp SRTP_AEAD_AES_256_GCM SRTP_AEAD_AES_128_GCM
~~~~~~~~~~

and an answer that uses the second public key with HKDF-SHA256
contains:

~~~~~~~~~~
a=hpke:enc 2 HKDF-SHA256 <1120 bytes, base64>
a=hpke:srtp SRTP_AEAD_AES_128_GCM
~~~~~~~~~~

An offer and answer for a session with only a data channel contain the
"hpke:pk" and "hpke:enc" lines above and no "hpke:srtp".

A later offer and answer that keep the same keys each contain:

~~~~~~~~~~
a=hpke:existing
a=hpke:srtp SRTP_AEAD_AES_128_GCM
~~~~~~~~~~

If that session had started with only a data channel, a later offer
that adds RTP media to the same transport contains:

~~~~~~~~~~
a=hpke:existing
a=hpke:srtp SRTP_AEAD_AES_256_GCM SRTP_AEAD_AES_128_GCM
~~~~~~~~~~

and its answer contains "hpke:existing" and the one SRTP protection
profile chosen.

The combinations of KEM and KDF in these examples are ones for which
{{!HPKE-PQ=I-D.ietf-hpke-pq}} has test vectors
({{Appendix A of HPKE-PQ}}).  They are not a recommendation.

**To be written:**

* The final ABNF and the definition of each field.

* The attribute is used only with the offer/answer model.  The
  mechanism needs a public key from one endpoint and a secret
  encapsulated to it by the other, so it does not work with SDP that
  is used declaratively, where a single description is sent and there
  is no answer.

* Guidance on how many public keys to offer.  Each one adds its full
  size to the offer, and the offerer generates a key pair for each.

**Open questions:**

* Whether this is one "hpke" attribute with "pk", "enc", "existing"
  and "srtp" forms, as sketched, or separate attributes.

* How the answerer's choice among several public keys is identified: a
  tag, as sketched, or the KEM name alone (which requires that an offer
  not contain two public keys for the same KEM).

* Whether "hpke:pk" and "hpke:enc" are session-level only, or session-
  and media-level like "fingerprint", and their multiplexing category
  {{!RFC8859}}.

* Whether "hpke:srtp" is session-level, or media-level in the RTP "m="
  sections.

* How the KEM is named.  Names in the HPKE KEM Identifiers registry
  are not all valid SDP tokens (for example,
  "DHKEM(X25519, HKDF-SHA256)").

* How the KDF is named.  The names in the HPKE KDF Identifiers
  registry that have been looked at (for example, "HKDF-SHA256" and
  "SHAKE256") are valid SDP tokens, but whatever is decided for KEM
  names applies here too.

* Which KEM and which KDF are mandatory to implement.  The prototype
  uses MLKEM768-X25519 {{HPKE-PQ}}.

* Whether the names in the DTLS-SRTP protection profiles registry are
  constrained to be SDP tokens.  Nothing about the registry requires
  it; the names registered so far are all valid tokens, but only by
  convention.  A profile registered with a name that is not a token
  could not be used with this mechanism.  That can be accepted as it
  is, or this document can update {{RFC5764}} so that new names follow
  the token syntax.  The alternative is a registry of textual names
  for use in SDP, as {{RFC8122}} has for hash functions; the same
  question arises for KEM names, where the existing names are already
  not all tokens.


# SDP Offer/Answer Procedures {#offer-answer}

## Generating the Initial Offer {#initial-offer}

**To be written:**

* The offerer generates a KEM key pair for each KEM it offers.

* The offer includes one "hpke:pk" attribute for each KEM offered, in
  order of preference, each with a unique tag and the list of KDFs the
  offerer supports with that KEM, in order of preference.  If it
  negotiates SCTP over DTLS {{!RFC8841}} (e.g., WebRTC data channels
  {{?RFC8831}}), it includes a "setup" attribute in that "m=" section.
  If compatibility with answerers that support only DTLS-SRTP is
  desired, it follows {{!RFC8842}}.

* An offer that contains RTP media includes "hpke:srtp".

**Open questions:**

* Whether an offer with no RTP media can include "hpke:srtp", so that
  the profile is settled before media is added.

* Whether the "proto" value in the "m=" line stays as it is for
  DTLS-SRTP, given that the answerer might not perform a DTLS
  handshake to key SRTP.  The sketch leaves it unchanged, so that an
  answerer that does not support this specification can fall back.

* How long the offerer's key pair lives ({{webrtc}}).

## Generating the Answer {#answer}

**To be written:**

* An answerer that supports and chooses this mechanism selects one
  "hpke:pk" attribute whose KEM it supports and one of the KDFs listed
  in it, encapsulates to that public key, and includes a single
  "hpke:enc" with the same tag and the KDF it used.  It omits
  "fingerprint".  If the session uses DTLS, it includes "setup".

* An answerer that does not choose this mechanism, or supports no
  offered combination of KEM and KDF, omits "hpke:enc" and follows
  {{RFC8842}}.

* If the offer contains "hpke:srtp" and the answerer accepts RTP
  media, the answer includes "hpke:srtp" with the one profile chosen.
  An answerer that supports none of the offered profiles can still use
  the mechanism for DTLS, and rejects the RTP media.

* How the answerer selects the KEM, the KDF and the SRTP protection
  profile, and the weight given to the offerer's order of preference.

* "hpke:pk" attributes that the answerer cannot parse or whose KEM it
  does not recognize are ignored, but are still covered by the binding
  in {{key-derivation}}.

**Open questions:**

* Whether the answerer chooses an SRTP protection profile whenever one
  is offered, or only when it accepts RTP media.

* Whether an answer can use this mechanism for SRTP while keeping
  certificate authentication for DTLS.

* Whether the answer includes "setup" when the session has no use for
  DTLS.  Nothing uses the DTLS roles in that case; the direction of
  the SRTP keys comes from the offer/answer roles.  Including it
  always is one rule instead of two, and settles the roles in case
  DTLS is added to the transport later ({{adding-dtls}}).

## Offerer Processing of the Answer {#offerer-processing}

**To be written:**

* If the answer contains "hpke:enc", the offerer uses the private key
  for the "hpke:pk" with the same tag, derives keys as in
  {{key-derivation}}, and discards the private keys for the other
  "hpke:pk" attributes.  There is no fallback to certificate
  authentication: a DTLS handshake that does not use the PSK fails.

* If the answer does not contain "hpke:enc", the offerer discards all
  of the KEM private keys and uses DTLS-SRTP.

* Handling of an "hpke:enc" whose tag or KDF does not match what was
  offered, of more than one "hpke:enc", and of a decapsulation failure.

* Handling of an "hpke:srtp" in the answer that names a profile that was
  not offered, or that appears without "hpke:enc".

## Subsequent Offers and Answers {#subsequent}

**To be written:**

* Keys last for the lifetime of the transport.  ICE restart does not
  change them.

* While the keys are unchanged, later offers and answers do not repeat
  the public key or the encapsulated secret.  They contain
  "hpke:existing", which means that the keys from the previous offer
  and answer continue.  Either endpoint can send it, in an offer or an
  answer.

* An offer that contains "hpke:existing" is answered with
  "hpke:existing".  An answer does not contain "hpke:enc" unless the
  offer contained "hpke:pk".

* An offer with "hpke:pk" starts a new key exchange, as in
  {{initial-offer}}.  This is what an offer for a new transport
  contains.  "hpke:pk" is therefore the only signal for a new key
  exchange, and "hpke:existing" needs no identifier.

**Open questions:**

* Whether "hpke:existing" carries anything that lets an endpoint
  detect that its peer does not hold the same keys (for example, after
  the peer has lost state or the session has been moved to a different
  endpoint).  As sketched it has no parameters.

* What an answerer does with "hpke:existing" when it has no existing
  keys.

* Whether an offer can contain "hpke:pk" on an existing transport,
  that is, whether rekeying is supported.

* Whether "fingerprint" is included in later offers and answers.  In
  the prototype neither side sends it again once the mechanism is in
  use.

### Adding SRTP to an Existing Transport {#adding-srtp}

**To be written:**

* When RTP media is added to a transport whose keys were established
  without an SRTP protection profile, the offer that adds it includes
  "hpke:srtp" and the answer chooses a profile.  Either endpoint can be
  the offerer in this exchange.

* No new key pair or encapsulated secret is needed.  SRTP keys are
  exported from the existing HPKE context ({{srtp-keys}}), which both
  endpoints therefore retain for the lifetime of the transport.

* The direction of each SRTP key follows the roles in the original key
  exchange, not who sent the offer that added the media.

**Open questions:**

* Whether the SRTP protection profile can change once chosen for a
  transport.  If not, later offers and answers repeat it.

* How reuse of SRTP keys is prevented when all RTP media is removed
  from a transport and RTP media is added again ({{sec-replay}}).

### Adding DTLS to an Existing Transport {#adding-dtls}

**To be written:**

* When something that needs DTLS (for example, a data channel) is
  added to a transport that so far carried only SRTP, the DTLS
  handshake uses the PSK exported from the existing HPKE context
  ({{dtls-export}}).  No new key pair or encapsulated secret is
  needed.

**Open questions:**

* Where the DTLS roles come from: "setup" in the original answer, if
  it is always included ({{answer}}), or "setup" in the offer and
  answer that add DTLS.

## Multiple Answers and Forking {#forking}

**To be written:**

* Each answerer encapsulates independently, so each answer gives the
  offerer a distinct set of keys.

**Open questions:**

* Whether a final answer can carry a different encapsulated secret
  than a provisional answer from the same answerer.

## BUNDLE and Multiple Transports {#bundle}

**To be written:**

* With BUNDLE {{!RFC9143}} there is one transport and one set of
  keys.

**Open questions:**

* Whether sessions with more than one transport are supported.  Each
  transport needs distinct keys, from either a key exchange for each
  transport or one key exchange with a separate export for each.


# Key Derivation {#key-derivation}

## HPKE Context {#hpke-context}

**To be written:**

* The answerer is the HPKE sender and the offerer is the HPKE
  recipient.  Base mode is used.

* The HPKE KEM is that of the "hpke:pk" attribute that the answerer
  chose, and the HPKE KDF is the one named in "hpke:enc".  The AEAD is
  the export-only AEAD.

* The "info" input binds the context to the key exchange.  It includes
  every "hpke:pk" attribute in the offer (tag, KEM, list of KDFs and
  public key) and the tag the answerer chose.  A modification of any
  of these in signaling results in different keys.  The KDF the
  answerer chose is bound by HPKE itself, since its identifier is part
  of the key schedule.

* The SRTP protection profiles are not part of "info", because they
  can be negotiated after the context is established.  They are bound
  when SRTP keys are exported ({{srtp-keys}}).

* The encoding of "info".

* The context, or its exporter secret, is retained for the lifetime of
  the transport.

**Open questions:**

* What else "info" binds to this session ({{sec-binding}}).

## SRTP Keys {#srtp-keys}

**To be written:**

* SRTP keys are exported when an SRTP protection profile is chosen,
  which can be in the exchange that establishes the HPKE context or in a
  later one ({{adding-srtp}}).

* One export producing the SRTP master keys and master salts for both
  directions, of the lengths required by the chosen protection profile.
  The layout follows {{Section 4.2 of RFC5764}}, with the HPKE recipient
  in the place of the client: recipient write key, sender write key,
  recipient salt, sender salt.  The HPKE recipient is the offerer in the
  exchange that established the HPKE context, which is not necessarily
  the offerer in the exchange that chose the profile ({{adding-srtp}}).

* The exporter context includes the offered list of SRTP protection
  profiles and the chosen profile, from the offer and answer in which
  the profile was chosen.  A modification of either in signaling results
  in different keys.

* The encoding of the exporter context.  It begins with the string
  "sdp-hpke srtp".

* The same keys are used for SRTP and SRTCP, as in {{RFC5764}}.

* Any other features of DTLS-SRTP that have no equivalent here.

**Open questions:**

* Whether the SRTP Master Key Identifier (MKI) is supported.  Both
  SDP Security Descriptions {{RFC4568}} and DTLS-SRTP {{RFC5764}} can
  negotiate one, but it is not clear that it is used.  The sketch has
  no way to negotiate it.

## DTLS Pre-Shared Key {#dtls-export}

**To be written:**

* One 32-byte export for each hash algorithm used by the DTLS cipher
  suites that the endpoint supports, for example SHA-256 and SHA-384.
  Each is a PSK for use with that hash algorithm only.

* The encoding of the exporter context.  It begins with the string
  "sdp-hpke dtls psk" and names the hash algorithm.

* An endpoint that does not use DTLS exports no PSK.


# DTLS with the Exported Pre-Shared Key {#dtls-psk}

**To be written:**

* DTLS 1.3 {{!RFC9147}} uses the exported keys as external PSKs
  {{!RFC9846}}, one for each hash algorithm ({{dtls-export}}).  The
  PSK identities are "sdp-hpke sha256" and "sdp-hpke sha384".

* How the requirements of {{RFC9846}} for external PSKs are met: each
  PSK is associated with one hash algorithm
  ({{Section 4.3.11 of RFC9846}}), is used only with DTLS 1.3
  ({{Appendix F.7 of RFC9846}}), and is known to exactly two endpoints
  ({{Appendix F.8 of RFC9846}}), each of which takes one DTLS role on
  the transport.

* DTLS 1.2 is not supported.  It would need the PSK cipher suites of
  {{?RFC4279}} and a key separate from the one used with DTLS 1.3, and
  a DTLS 1.2 handshake takes two round trips even with a PSK.  An
  endpoint that cannot do DTLS 1.3 can use this mechanism for SRTP
  only.

* Certificates are not sent or requested.  A handshake that does not
  select the PSK fails.

* DTLS roles are determined by "setup" {{!RFC4145}} as in {{RFC8842}}.

* The handshake uses the "psk_dhe_ke" key exchange mode with a
  classical group such as X25519.  The post-quantum part comes from the
  PSK, so a hybrid group is not needed, and each flight still fits in
  one packet.  The (EC)DHE exchange is there because widely used
  implementations require it, not for what it adds ({{sec-fs}}):
  BoringSSL offers and accepts only "psk_dhe_ke", NSS offers only
  "psk_dhe_ke", and Bouncy Castle selects only "psk_dhe_ke" as a
  server.

* The "use_srtp" extension is not used.

* A session with no use for DTLS other than SRTP keying does not
  perform a DTLS handshake at all.  An endpoint that supports only
  SRTP needs no DTLS implementation; it rejects media that needs DTLS.

**Open questions:**

* Whether "psk_ke" is allowed as well, for implementations that
  support it.  The client can offer both modes
  ({{Section 4.3.9 of RFC9846}}) and the server selects "psk_ke" by
  sending no "key_share" in its ServerHello.

* Whether the PSKs are instead imported using {{?RFC9258}}, which
  {{?RFC9257}} recommends ({{Section 6 of RFC9257}}).  The exports in
  {{dtls-export}} already give a separate key for each hash algorithm,
  bound to this exchange.  Imported PSKs need support in the DTLS
  implementation, because they use a different binder key, and that
  support is not yet common.  The importer's context would also have
  to contain a channel binding ({{Section 5.1 of RFC9258}}).

* The hash algorithms for which PSKs are exported.

* Whether early data can be sent with the external PSK, so that the
  first SCTP packets accompany the ClientHello.


# Packets Received Before the Answer {#early}

**To be written:**

* The encapsulated secret in the answer is an input to all keys, so
  the offerer can process nothing from the answerer until it has the
  answer.  If the answerer is the DTLS client, its ClientHello can
  reach the offerer before the answer does; the offerer holds it until
  the answer arrives.  The same applies to SRTP packets from the
  answerer.

* When this happens.  Where the offerer is behind a NAT or firewall,
  packets from the answerer are not delivered until the offerer has the
  answerer's candidates, which arrive with or after the answer.  Where
  the offerer is reachable without that (a server, or a relayed
  candidate that does not enforce permissions), packets can arrive
  first.

* The resulting delay, compared with DTLS-SRTP, in terms of the
  signaling and media path delays.

* Interaction with DTLS embedded in STUN {{I-D.hancke-webrtc-sped}}.
  A session with only media does not need it; a session with a data
  channel can still use it to carry the PSK handshake.


# WebRTC Considerations {#webrtc}

**To be written:**

* JSEP {{?RFC9429}}: which attributes are generated and when.

* The WebRTC API {{WEBRTC}} exposes the state of the DTLS transport,
  and the connection state of the PeerConnection depends on it.  With
  this mechanism the transport object exists whether or not a DTLS
  handshake is performed, and is connected once the keys have been
  derived from the answer.  The keys are not exposed to the
  application.  The changes to the API are for the W3C to define.

**Open questions:**

* What the API reports when a DTLS handshake fails on a transport
  whose SRTP keys are in use, for example when a data channel is added
  to a session that is already carrying media.

* The lifetime of the offerer's key pair: one for each offer, or one
  for the life of the PeerConnection.  The second is simpler with
  respect to JSEP state (offers that are created but never applied,
  rollback, offers that the application copies, and multiple answers);
  the first is what {{sec-replay}} favors.

* Identity assertions in the WebRTC security architecture
  {{?RFC8827}} cover certificate fingerprints.  What they cover when
  there is no fingerprint.


# Security Considerations {#security}

## Authentication Model

As with certificate fingerprints, security depends on the integrity of
the signaling exchange.  The offerer is authenticated by its ability to
decapsulate; the answerer is authenticated by the encapsulated secret
in the answer.  An entity that can modify signaling can place itself
between the endpoints, as it can with DTLS-SRTP when fingerprints are
not otherwise authenticated.  Unlike {{RFC4568}}, an entity that can
only observe signaling learns no keys.

## Reuse of Keys {#sec-replay}

The HPKE export interface provides no replay protection
({{Section 5.3 of HPKE}}): the same public key and encapsulated secret
always produce the same exported values.

The same applies within one transport.  Exporting SRTP keys a second
time with the same profile gives the same keys, so an endpoint that
discards its SRTP state when RTP media is removed, and starts again
when media is added back, would reuse keys with reset packet counters.

Key generation for ML-KEM is cheap, so there is little reason to cache
or reuse a key pair, and the private key is best held for as short a
time as possible.

**To be written:**

* The requirement not to accept an encapsulated secret more than once.

**Open questions:**

* The requirement on the freshness of the offerer's key pair, which
  depends on the lifetime of the key pair ({{webrtc}}).

* What state is kept, or what is added to the exporter context, to
  prevent reuse of SRTP keys within one transport ({{adding-srtp}}).

## Binding to the Session {#sec-binding}

**To be written:**

* Unknown key-share and related attacks {{?RFC8844}}.

**Open questions:**

* What the HPKE "info" needs to include to prevent them.

## Downgrade {#sec-downgrade}

Removal of the attribute from an offer or answer results in DTLS-SRTP,
which is no worse than today but is not post-quantum unless DTLS
negotiates it.  Modification of the offered or chosen SRTP protection
profile is detected by the binding in {{srtp-keys}}.

The binding in {{hpke-context}} covers the choice of KEM and of KDF.
Removing a public key or a KDF from the offer so that the answerer
chooses a weaker one results in different keys at the two endpoints.

**To be written:**

* What that protection assumes about the weakest KEM and KDF the
  offerer is willing to offer.

## Forward Secrecy {#sec-fs}

**To be written:**

* All keys for a transport come from one KEM operation with a key
  pair that the offerer generates for the purpose.  The secrets
  involved are the offerer's KEM private key, the HPKE context (or its
  exporter secret), the DTLS PSK and the SRTP keys.

* The offerer deletes the KEM private key as soon as it has processed
  the answer, or once it knows there will be none.

* Both endpoints delete the HPKE context, the DTLS PSK and the SRTP
  keys when the transport ends.  After that, compromise of an endpoint
  does not reveal the keys for the session.

* SRTP is not forward secret with respect to the SRTP keys: anyone
  who obtains them can decrypt a recording.  This is acceptable
  because they are not long-term secrets; they exist only for the
  lifetime of one transport and are deleted with it.

* With "psk_dhe_ke", a recording of the DTLS association is protected
  against later disclosure of the PSK by the classical (EC)DHE
  exchange, not against a quantum attacker.  That protection matters
  only while the DTLS traffic secrets are better protected than the
  PSK, and both are held by the same endpoints for the same time.  It
  gives SRTP nothing.

* If "psk_ke" is allowed ({{dtls-psk}}), DTLS that uses it is not
  forward secret with respect to the PSK
  ({{Appendix F.1 of RFC9846}}): anyone who obtains the PSK can decrypt
  a recording of the DTLS association.  As with the SRTP keys, this is
  acceptable because the PSK exists only for the lifetime of one
  transport.

## Post-Quantum Security

**To be written:**

* All post-quantum confidentiality depends on the KEM, since the
  DTLS handshake uses a classical group.  The consequences of offering
  a KEM that is not a hybrid.

## Loss of Certificate-Based Properties

**To be written:**

* Anything that relies today on the DTLS certificate being stable
  across sessions.


# IANA Considerations {#iana}

**To be written:**

* Registration of the "hpke" attribute in the "attribute-name"
  registry of the "Session Description Protocol (SDP) Parameters"
  registry group, with its multiplexing category.

Further actions depend on open questions in {{sdp-attribute}}:

* If textual KEM names are defined for SDP, a registry for them (as
  {{RFC8122}} has for hash functions), or a column in the HPKE KEM
  Identifiers registry.

* If the names of DTLS-SRTP protection profiles are constrained to be
  SDP tokens, a note to that effect on the DTLS-SRTP protection
  profiles registry.


--- back

# Open Issues {#open-issues}
{:numbered="false"}

This appendix is to be removed before publication.  It indexes the
open questions in the body of the document; each is described in the
section given.

Syntax ({{sdp-attribute}}):

* One attribute with three forms, or separate attributes.

* Tag or KEM name to identify the answerer's choice.

* Session level or media level, and multiplexing category, for
  "hpke:pk" and "hpke:enc", and for "hpke:srtp".

* KEM naming.

* KDF naming.

* Mandatory-to-implement KEM and KDF.

* Restricting the syntax of names in the DTLS-SRTP protection
  profiles registry.

Offer/answer ({{offer-answer}}):

* "hpke:srtp" in an offer with no RTP media ({{initial-offer}}).

* The "proto" value ({{initial-offer}}).

* Choosing an SRTP protection profile when no RTP media is accepted
  ({{answer}}).

* This mechanism for SRTP with certificate authentication for DTLS
  ({{answer}}).

* "setup" in an answer for a session with no DTLS ({{answer}}), and
  the source of DTLS roles when DTLS is added later ({{adding-dtls}}).

* Detecting that the peer does not hold the same keys
  ({{subsequent}}).

* "hpke:existing" received with no existing keys ({{subsequent}}).

* Rekeying ({{subsequent}}).

* "fingerprint" in later offers and answers ({{subsequent}}).

* Changing the SRTP protection profile ({{adding-srtp}}).

* A different encapsulated secret in a final answer ({{forking}}).

* More than one transport ({{bundle}}).

Key derivation and DTLS ({{key-derivation}}, {{dtls-psk}}):

* What else "info" binds ({{hpke-context}}, {{sec-binding}}).

* Support for the SRTP MKI ({{srtp-keys}}).

* Allowing "psk_ke" as well.

* Use of the external PSK importer.

* Hash algorithms for which PSKs are exported.

* Early data.

Key lifetime and reuse:

* Lifetime of the offerer's key pair ({{webrtc}}, {{sec-replay}}).

* Reuse of SRTP keys when RTP media is removed and added again
  ({{adding-srtp}}, {{sec-replay}}).

Other:

* Identity assertions without a fingerprint ({{webrtc}}).

* What the WebRTC API reports when a DTLS handshake fails after SRTP
  is keyed ({{webrtc}}).

* Measurements from the prototype ({{intro}}).


# Acknowledgments
{:numbered="false"}

TODO acknowledge.
