    ZIP: Unassigned
    Title: Bonsai Address Signatures
    Owners: PQWeb3 <PQWeb3@outlook.com>
    Credits: None
    Status: Draft
    Category: Standards Track / Wallet
    Created: 2026-12-27gi
    License: MIT
    Pull-Request: <https://github.com/zcash/zips/pull/???>


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document
are to be interpreted as described in BCP 14 [^BCP14] when, and only when,
they appear in all capitals.

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’. [^protocol-networks]

Bonsai
:   The hash-based signature scheme specified in ZIP 274 [^zip-0274].

Bonsai public key
:   The 40-byte value `S || PK.root` defined in ZIP 274.

Bonsai signature
:   The 7,812-byte encoding defined in ZIP 274.

PQ receiver
:   The Unified Address receiver with typecode `0x04`, as specified in
    ZIP 273 [^zip-0273]. Its data is a `scheme` byte followed by a
    32-byte `commitment`.

Single-key body
:   The 42-byte body `0x28 || pk || 0xba` for a Bonsai public key `pk`,
    specified in ZIP 273.

Commitment
:   `BLAKE2b-256("ZcashIP273Script", body)` as specified in ZIP 273.

Key origin
:   As defined in ZIP 333 [^zip-0333].

Signing budget
:   2^21 signatures for a regular key and 2^28 for a high-volume key, as
    defined in ZIP 274. This ZIP does not impose any additional budget
    check; a signer is responsible for not exceeding the budget of its
    key, as ZIP 274 requires.


# Abstract

This ZIP defines Bonsai Address Signatures: a procedure by which a holder
of a post-quantum transparent receiver (typecode `0x04`) proves control of
that receiver by signing a message with the Bonsai key to which the
receiver's commitment binds. A signature envelope carries the Bonsai public
key and signature. Verification runs ZIP 274 verification first, then
recomputes the single-key body commitment from the public key and checks
it against the commitment extracted from the receiver. This ZIP supports
single-key bodies only.


# Motivation

A holder of a PQ transparent receiver may need to prove control of it
without spending, for example to authenticate to a service, to sign a
statement, or to bind a reply address. ZIP 273 defines the receiver and
how it is spent, but no message-signing procedure. ZIP 304 [^zip-0304]
covers Sapling only, and ZIP 322 [^zip-0322] (a generic signed message
format) is a Reserved stub. Bonsai keys are derived by ZIP 333 and used
for spends by ZIP 273, but no ZIP defines signing arbitrary messages with
them.


# Privacy Implications

A Bonsai Address Signature reveals the signer's Bonsai profile after a
few signatures (ZIP 274, "Privacy Implications"), consumes the key's
signing budget, and publicly links the address to every message it has
signed. A signer SHOULD use a dedicated key for message signing where
possible, and SHOULD NOT use a long-lived spending key for frequent
message signing.

The envelope carries the Bonsai public key in the clear. Anyone holding a
signature can read the public key and its public seed `S`, and can link
signatures made with the same key. This is inherent: the commitment in a
PQ receiver is a hash and does not reveal the key, so a verifier needs the
key from somewhere, and this ZIP chooses to carry it in the envelope.


# Requirements

* **Authentication:** a signature MUST NOT verify for any other receiver.
* **Binding:** a signature MUST NOT verify after any modification,
  extension, or truncation of the message.
* **Domain separation:** an address signature MUST NOT verify as a ZIP 273
  spend authorization, and a ZIP 273 spend authorization MUST NOT verify
  as an address signature.
* **Key binding:** a verifier MUST reject a signature whose public key
  does not commit to the receiver's commitment under the single-key body.
* **Non-malleability:** without the signing key, no second valid encoding
  of the same signature for the same receiver and message is possible.


# Non-requirements

* Bodies other than the single-key body, such as threshold bodies for
  multisignature wallets. An address whose commitment is not the
  commitment of a single-key body is out of scope; verification under
  this ZIP will reject it.
* Retiring or restricting ECDSA transparent outputs.
* Deriving Bonsai keys from a wallet seed; ZIP 333 specifies this.
* The protocol by which a verifier obtains a decoded Unified Address.
* A standalone address encoding for a single PQ receiver.


# Conventions

The following constants and functions used in this ZIP are defined in
ZIP 273 and ZIP 274:

* `BLAKE2b-256(p, x)`: BLAKE2b with a 32-byte output, personalization
  `p`, and input `x` [^zip-0273].
* The single-key body `0x28 || pk || 0xba` and the commitment
  `BLAKE2b-256("ZcashIP273Script", body)` [^zip-0273].
* The PQ receiver data `scheme || commitment`, 33 bytes, and the Unified
  Address typecode `0x04` [^zip-0273] [^zip-0316].
* Bonsai public keys, signatures, pure-mode encoding, message digest,
  signing, and verification [^zip-0274].
* The ZIP 333 key origin and Bonsai key derivation [^zip-0333].

In this ZIP, `mode` denotes the pure-mode encoding of ZIP 274. Signers
and verifiers MUST use pure mode for address signatures.


# Specification

## Context string

The Bonsai context `ctx` for address signatures is the 27-byte ASCII
string

    Zcash Bonsai Signed Message

with no terminating zero byte and no newline. Signers and verifiers MUST
use exactly this string and MUST reject any other. It differs from the
ZIP 273 spend context `ZcashT`.

## Signed message

The Bonsai message `M` is the application message bytes. The Bonsai
context `ctx` is the string above. The pure-mode encoding `M'` and the
digest `D` are formed as ZIP 274 specifies. Verifiers MUST use the
complete `M` as supplied and MUST NOT truncate, extend, or otherwise
modify it before forming `M'`.

## Signature envelope

An address signature is the following 7,854-byte encoding, with offsets
zero-based and the end excluded:

| Bytes      | Field                              |
|------------|------------------------------------|
| 0..1       | version = 1                        |
| 1..2       | scheme = 1 (Bonsai)                |
| 2..42      | Bonsai public key `pk` (40 bytes)  |
| 42..7854   | Bonsai signature (7,812 bytes)     |

There are no other fields and no trailing bytes. A verifier MUST reject
unless the envelope is exactly 7,854 bytes, the version is 1, the scheme
is 1, the public key is exactly 40 bytes, and the signature is exactly
7,812 bytes.

## Signing

A signer holds a Bonsai key derived under ZIP 333 for a key origin whose
receiver is the address's PQ receiver. Before signing, the signer MUST
check that

    BLAKE2b-256("ZcashIP273Script", 0x28 || pk || 0xba)

equals the receiver's commitment, where `pk` is the key's Bonsai public
key. If it does not, the signer MUST NOT sign.

Otherwise the signer:

1. Forms `M` and `ctx` as specified above.
2. Runs ZIP 274 signing in pure mode with the key's `SK.seed`, `SK.prf`,
   `pk`, `M`, and `ctx`, using a randomizer generated locally by the
   signer.
3. Emits the envelope above with `pk` and the resulting signature.

A signer MUST NOT sign with a randomizer chosen by another party, as ZIP
274 requires. A signer MUST NOT exceed the signing budget of its key.

## Verification

Given a decoded Unified Address, a message `M`, and an envelope:

0. Reject unless the envelope is exactly 7,854 bytes.
1. Extract the receiver with typecode `0x04` from the address. Reject
   unless the address contains exactly one receiver with typecode `0x04`
   and its data is 33 bytes. Split the data into `scheme` and
   `commitment` (32 bytes). Reject unless `scheme` equals 1 and equals
   the envelope's scheme field. Other receivers in the address, of
   typecodes other than `0x04`, do not affect verification.
2. Read `pk` from bytes 2..42 of the envelope and the signature from
   bytes 42..7854.
3. Run ZIP 274 verification in pure mode with `pk`, `M`, `ctx`, and the
   signature. Reject if it does not accept.
4. Compute `body = 0x28 || pk || 0xba` and
   `c = BLAKE2b-256("ZcashIP273Script", body)`. Reject unless `c` equals
   `commitment`.
5. Accept.

A verifier MUST NOT reject a signature because its position is not one a
regular signer uses, or because its counter is not the smallest
qualifying one, as ZIP 274 requires. This is a supplementary constraint
on the ZIP 274 verification step and does not define additional envelope
fields.

Verification MUST reject an address whose PQ receiver commitment is not
the commitment of a single-key body.

## Encoding

The envelope is encoded as the 7,854 raw bytes above. No human-readable
encoding is defined by this ZIP.


# Rationale

The receiver commits to a body, not to a key. Verification therefore
carries the candidate public key in the envelope, runs ZIP 274
verification with it, and then checks that the key commits to the
receiver's commitment under the single-key body. Without the commitment
check, any Bonsai key could claim any receiver.

The envelope carries the full 40-byte public key rather than only the
20-byte public seed `S`, so that verification can call ZIP 274 directly
with the same byte string that the commitment check hashes. The cost is
40 bytes in an envelope that already carries a 7,812-byte signature.

The context string is distinct from the ZIP 273 spend context `ZcashT`,
so that an address signature and a spend authorization cannot be replayed
as each other. A signature made under one context does not verify under
the other.

The scheme byte lets a future signature scheme reuse this envelope format.
A future format, which changes the encoding of the PQ output, takes a
typecode of its own, as ZIP 273 specifies.

Only single-key bodies are supported. A threshold body commits to a policy
rather than to one key, and verifying a signature against it would require
evaluating the body. That is a script-verification problem, and this ZIP
does not address it.

Verification runs the ZIP 274 check before the commitment check. Either
order is safe, because the commitment check does not depend on signature
validity; running the ZIP 274 check first makes the more fundamental
condition fail first.

Pure mode is used because this ZIP defines a standalone message-signing
procedure, not a spend authorization; ZIP 274's pure-mode encoding is the
mode intended for such use. The explicit envelope length check and the
explicit pure-mode requirement make the encoding canonical and remove
ambiguity for implementers.


# Deployment

This ZIP specifies no consensus change. It is available on a network once
ZIP 273, ZIP 274, and ZIP 333 are active there.

The typecode `0x04` is provisional until ZIP 273 reaches Proposed status
and the ZIP Editors add it to the ZIP 316 registry. Until that
registration, implementations SHOULD NOT use this ZIP for production
signing on Mainnet. [^protocol-networks]


# Reference implementation

TBD. This is required before this ZIP can advance to Proposed status.


# Open issues

* Whether to reuse the ZIP 322 generic signed message format instead of a
  dedicated envelope.
* Whether the context string should bind the network or the SLIP 44 coin
  type, as ZIP 304 does.
* Whether to define a human-readable encoding, such as a Base64 form with
  a `zipNNN:` prefix, for use in RPC interfaces.
* Whether a verifier should be able to obtain `pk` out of band instead of
  from the envelope.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification, Version 2025.6.3 [NU6.1]. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Protocol](zip-0273.md)

[^zip-0274]: [ZIP 274: Bonsai: A Post-Quantum Transparent Signature Scheme](zip-0274.md)

[^zip-0304]: [ZIP 304: Sapling Address Signatures](zip-0304.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-0322]: [ZIP 322: Generic Signed Message Format](zip-0322.rst)

[^zip-0333]: [ZIP 333: Post-Quantum Transparent Key and Address Derivation](zip-0333.md)    ZIP: Unassigned
    Title: Bonsai Address Signatures
    Owners: PQWeb3 <PQWeb3@outlook.com>
    Credits: None
    Status: Draft
    Category: Standards Track / Wallet
    Created: 2026-12-27
    License: MIT
    Pull-Request: <https://github.com/zcash/zips/pull/???>


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document
are to be interpreted as described in BCP 14 [^BCP14] when, and only when,
they appear in all capitals.

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’. [^protocol-networks]

Bonsai
:   The hash-based signature scheme specified in ZIP 274 [^zip-0274].

Bonsai public key
:   The 40-byte value `S || PK.root` defined in ZIP 274.

Bonsai signature
:   The 7,812-byte encoding defined in ZIP 274.

PQ receiver
:   The Unified Address receiver with typecode `0x04`, as specified in
    ZIP 273 [^zip-0273]. Its data is a `scheme` byte followed by a
    32-byte `commitment`.

Single-key body
:   The 42-byte body `0x28 || pk || 0xba` for a Bonsai public key `pk`,
    specified in ZIP 273.

Commitment
:   `BLAKE2b-256("ZcashIP273Script", body)` as specified in ZIP 273.

Key origin
:   As defined in ZIP 333 [^zip-0333].

Signing budget
:   2^21 signatures for a regular key and 2^28 for a high-volume key, as
    defined in ZIP 274. This ZIP does not impose any additional budget
    check; a signer is responsible for not exceeding the budget of its
    key, as ZIP 274 requires.


# Abstract

This ZIP defines Bonsai Address Signatures: a procedure by which a holder
of a post-quantum transparent receiver (typecode `0x04`) proves control of
that receiver by signing a message with the Bonsai key to which the
receiver's commitment binds. A signature envelope carries the Bonsai public
key and signature. Verification runs ZIP 274 verification first, then
recomputes the single-key body commitment from the public key and checks
it against the commitment extracted from the receiver. This ZIP supports
single-key bodies only.


# Motivation

A holder of a PQ transparent receiver may need to prove control of it
without spending, for example to authenticate to a service, to sign a
statement, or to bind a reply address. ZIP 273 defines the receiver and
how it is spent, but no message-signing procedure. ZIP 304 [^zip-0304]
covers Sapling only, and ZIP 322 [^zip-0322] (a generic signed message
format) is a Reserved stub. Bonsai keys are derived by ZIP 333 and used
for spends by ZIP 273, but no ZIP defines signing arbitrary messages with
them.


# Privacy Implications

A Bonsai Address Signature reveals the signer's Bonsai profile after a
few signatures (ZIP 274, "Privacy Implications"), consumes the key's
signing budget, and publicly links the address to every message it has
signed. A signer SHOULD use a dedicated key for message signing where
possible, and SHOULD NOT use a long-lived spending key for frequent
message signing.

The envelope carries the Bonsai public key in the clear. Anyone holding a
signature can read the public key and its public seed `S`, and can link
signatures made with the same key. This is inherent: the commitment in a
PQ receiver is a hash and does not reveal the key, so a verifier needs the
key from somewhere, and this ZIP chooses to carry it in the envelope.


# Requirements

* **Authentication:** a signature MUST NOT verify for any other receiver.
* **Binding:** a signature MUST NOT verify after any modification,
  extension, or truncation of the message.
* **Domain separation:** an address signature MUST NOT verify as a ZIP 273
  spend authorization, and a ZIP 273 spend authorization MUST NOT verify
  as an address signature.
* **Key binding:** a verifier MUST reject a signature whose public key
  does not commit to the receiver's commitment under the single-key body.
* **Non-malleability:** without the signing key, no second valid encoding
  of the same signature for the same receiver and message is possible.


# Non-requirements

* Bodies other than the single-key body, such as threshold bodies for
  multisignature wallets. An address whose commitment is not the
  commitment of a single-key body is out of scope; verification under
  this ZIP will reject it.
* Retiring or restricting ECDSA transparent outputs.
* Deriving Bonsai keys from a wallet seed; ZIP 333 specifies this.
* The protocol by which a verifier obtains a decoded Unified Address.
* A standalone address encoding for a single PQ receiver.


# Conventions

The following constants and functions used in this ZIP are defined in
ZIP 273 and ZIP 274:

* `BLAKE2b-256(p, x)`: BLAKE2b with a 32-byte output, personalization
  `p`, and input `x` [^zip-0273].
* The single-key body `0x28 || pk || 0xba` and the commitment
  `BLAKE2b-256("ZcashIP273Script", body)` [^zip-0273].
* The PQ receiver data `scheme || commitment`, 33 bytes, and the Unified
  Address typecode `0x04` [^zip-0273] [^zip-0316].
* Bonsai public keys, signatures, pure-mode encoding, message digest,
  signing, and verification [^zip-0274].
* The ZIP 333 key origin and Bonsai key derivation [^zip-0333].

In this ZIP, `mode` denotes the pure-mode encoding of ZIP 274. Signers
and verifiers MUST use pure mode for address signatures.


# Specification

## Context string

The Bonsai context `ctx` for address signatures is the 27-byte ASCII
string

    Zcash Bonsai Signed Message

with no terminating zero byte and no newline. Signers and verifiers MUST
use exactly this string and MUST reject any other. It differs from the
ZIP 273 spend context `ZcashT`.

## Signed message

The Bonsai message `M` is the application message bytes. The Bonsai
context `ctx` is the string above. The pure-mode encoding `M'` and the
digest `D` are formed as ZIP 274 specifies. Verifiers MUST use the
complete `M` as supplied and MUST NOT truncate, extend, or otherwise
modify it before forming `M'`.

## Signature envelope

An address signature is the following 7,854-byte encoding, with offsets
zero-based and the end excluded:

| Bytes      | Field                              |
|------------|------------------------------------|
| 0..1       | version = 1                        |
| 1..2       | scheme = 1 (Bonsai)                |
| 2..42      | Bonsai public key `pk` (40 bytes)  |
| 42..7854   | Bonsai signature (7,812 bytes)     |

There are no other fields and no trailing bytes. A verifier MUST reject
unless the envelope is exactly 7,854 bytes, the version is 1, the scheme
is 1, the public key is exactly 40 bytes, and the signature is exactly
7,812 bytes.

## Signing

A signer holds a Bonsai key derived under ZIP 333 for a key origin whose
receiver is the address's PQ receiver. Before signing, the signer MUST
check that

    BLAKE2b-256("ZcashIP273Script", 0x28 || pk || 0xba)

equals the receiver's commitment, where `pk` is the key's Bonsai public
key. If it does not, the signer MUST NOT sign.

Otherwise the signer:

1. Forms `M` and `ctx` as specified above.
2. Runs ZIP 274 signing in pure mode with the key's `SK.seed`, `SK.prf`,
   `pk`, `M`, and `ctx`, using a randomizer generated locally by the
   signer.
3. Emits the envelope above with `pk` and the resulting signature.

A signer MUST NOT sign with a randomizer chosen by another party, as ZIP
274 requires. A signer MUST NOT exceed the signing budget of its key.

## Verification

Given a decoded Unified Address, a message `M`, and an envelope:

0. Reject unless the envelope is exactly 7,854 bytes.
1. Extract the receiver with typecode `0x04` from the address. Reject
   unless the address contains exactly one receiver with typecode `0x04`
   and its data is 33 bytes. Split the data into `scheme` and
   `commitment` (32 bytes). Reject unless `scheme` equals 1 and equals
   the envelope's scheme field. Other receivers in the address, of
   typecodes other than `0x04`, do not affect verification.
2. Read `pk` from bytes 2..42 of the envelope and the signature from
   bytes 42..7854.
3. Run ZIP 274 verification in pure mode with `pk`, `M`, `ctx`, and the
   signature. Reject if it does not accept.
4. Compute `body = 0x28 || pk || 0xba` and
   `c = BLAKE2b-256("ZcashIP273Script", body)`. Reject unless `c` equals
   `commitment`.
5. Accept.

A verifier MUST NOT reject a signature because its position is not one a
regular signer uses, or because its counter is not the smallest
qualifying one, as ZIP 274 requires. This is a supplementary constraint
on the ZIP 274 verification step and does not define additional envelope
fields.

Verification MUST reject an address whose PQ receiver commitment is not
the commitment of a single-key body.

## Encoding

The envelope is encoded as the 7,854 raw bytes above. No human-readable
encoding is defined by this ZIP.


# Rationale

The receiver commits to a body, not to a key. Verification therefore
carries the candidate public key in the envelope, runs ZIP 274
verification with it, and then checks that the key commits to the
receiver's commitment under the single-key body. Without the commitment
check, any Bonsai key could claim any receiver.

The envelope carries the full 40-byte public key rather than only the
20-byte public seed `S`, so that verification can call ZIP 274 directly
with the same byte string that the commitment check hashes. The cost is
40 bytes in an envelope that already carries a 7,812-byte signature.

The context string is distinct from the ZIP 273 spend context `ZcashT`,
so that an address signature and a spend authorization cannot be replayed
as each other. A signature made under one context does not verify under
the other.

The scheme byte lets a future signature scheme reuse this envelope format.
A future format, which changes the encoding of the PQ output, takes a
typecode of its own, as ZIP 273 specifies.

Only single-key bodies are supported. A threshold body commits to a policy
rather than to one key, and verifying a signature against it would require
evaluating the body. That is a script-verification problem, and this ZIP
does not address it.

Verification runs the ZIP 274 check before the commitment check. Either
order is safe, because the commitment check does not depend on signature
validity; running the ZIP 274 check first makes the more fundamental
condition fail first.

Pure mode is used because this ZIP defines a standalone message-signing
procedure, not a spend authorization; ZIP 274's pure-mode encoding is the
mode intended for such use. The explicit envelope length check and the
explicit pure-mode requirement make the encoding canonical and remove
ambiguity for implementers.


# Deployment

This ZIP specifies no consensus change. It is available on a network once
ZIP 273, ZIP 274, and ZIP 333 are active there.

The typecode `0x04` is provisional until ZIP 273 reaches Proposed status
and the ZIP Editors add it to the ZIP 316 registry. Until that
registration, implementations SHOULD NOT use this ZIP for production
signing on Mainnet. [^protocol-networks]


# Reference implementation

TBD. This is required before this ZIP can advance to Proposed status.


# Open issues

* Whether to reuse the ZIP 322 generic signed message format instead of a
  dedicated envelope.
* Whether the context string should bind the network or the SLIP 44 coin
  type, as ZIP 304 does.
* Whether to define a human-readable encoding, such as a Base64 form with
  a `zipNNN:` prefix, for use in RPC interfaces.
* Whether a verifier should be able to obtain `pk` out of band instead of
  from the envelope.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification, Version 2025.6.3 [NU6.1]. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Protocol](zip-0273.md)

[^zip-0274]: [ZIP 274: Bonsai: A Post-Quantum Transparent Signature Scheme](zip-0274.md)

[^zip-0304]: [ZIP 304: Sapling Address Signatures](zip-0304.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-0322]: [ZIP 322: Generic Signed Message Format](zip-0322.rst)

[^zip-0333]: [ZIP 333: Post-Quantum Transparent Key and Address Derivation](zip-0333.md)