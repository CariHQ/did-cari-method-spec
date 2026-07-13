# The `did:cari` DID Method Specification

**Status:** Draft
**Version:** 0.1.0
**Method name:** `cari`
**Registry entry:** registered in the W3C DID Extensions registry ([w3c/did-extensions#735](https://github.com/w3c/did-extensions/pull/735))
**Resolver driver:** https://api.cari.global/1.0/identifiers/ (W3C DID Resolution HTTP(S) Binding)
**Maintainer:** Kenroy George, Cari Global (https://cari.global), contact: hello@cari.global
**License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Copyright © 2026 Cari Global. No trademark rights in the "Cari" name are granted by this specification.

This specification defines syntax, CRUD operations, and both **Security Considerations** (section 4) and **Privacy Considerations** (section 5).

## 1. Introduction

The `did:cari` method identifies participants in the Cari citizen empowerment
platform: government and institutional credential issuers, citizen identity
holders, and AI agent identities. It backs the platform's W3C Verifiable
Credentials (skills, training, and civic credentials issued in partnership
with Caribbean and emerging-market institutions).

`did:cari` is a ledger-less, registry-based method: DID documents are managed
by the Cari platform's DID registry and served over the W3C DID Resolution
HTTP(S) Binding. Keys are Ed25519; verification uses the
`Ed25519VerificationKey2020` suite.

## 2. Method Syntax

```
did-cari      = "did:cari:" type ":" uuid
type          = "issuer" / "user" / "agent"
uuid          = 8HEXDIG "-" 4HEXDIG "-" 4HEXDIG "-" 4HEXDIG "-" 12HEXDIG
```

- `type` scopes the identifier's role:
  - `issuer`: government/institutional credential issuers
  - `user`: citizen identity holders
  - `agent`: AI agent identities
- `uuid` is a lowercase or uppercase RFC 4122 UUID; matching is
  case-insensitive on the hex digits.

**Examples**

```
did:cari:issuer:bcfb86fb-5d53-4147-beb0-242579a8eb42
did:cari:user:1d3d2cd8-8508-443c-8f2d-d7b99ea55401
```

## 3. Method Operations

### 3.1 Create

DIDs are created by the Cari platform on behalf of an authenticated principal
(platform account or authorized service). Creation generates an Ed25519 key
pair in the platform key management service; private keys are stored in a
database-backed, encrypted Veramo key store and never leave the platform KMS.
The DID document is registered in the platform DID registry and immediately
resolvable.

### 3.2 Read (Resolve)

Resolution is served over the W3C DID Resolution HTTP(S) Binding:

```
GET https://api.cari.global/1.0/identifiers/{did}
```

The response is a DID Resolution Result
(`https://w3id.org/did-resolution/v1`): `didDocument`,
`didDocumentMetadata`, and `didResolutionMetadata`. Errors use the registered
`invalidDid` and `notFound` codes.

A full example of a resolved DID document is in
[Appendix A](#appendix-a-example-did-document).

A `did:web` issuer document is additionally published at
`https://api.cari.global/.well-known/did.json` for verifiers that do not
consume `did:cari` directly.

### 3.3 Update

**Not supported.** `did:cari` identifiers are immutable: key rotation, adding
or removing keys, and adding or removing services are all rejected by the
method. A principal that needs new key material creates a new DID; credential
issuance then continues under the new identifier.

### 3.4 Deactivate

The controlling principal (or the platform, for compromised identifiers) may
deactivate a DID. Deactivated DIDs cease to resolve; `didDocumentMetadata`
reports the deactivation where applicable. Deactivation is permanent.

## 4. Security Considerations

- **Key material.** Ed25519 private keys are generated and held in the
  platform's encrypted, database-backed key store (Veramo KMS). They are not
  exportable through any public API.
- **Immutability as rotation policy.** Because documents are immutable,
  a key compromise is handled by deactivating the DID and issuing a
  replacement, which bounds the blast radius of any single key.
- **Registry trust.** `did:cari` is a platform-registry method: resolution
  correctness depends on the Cari platform's integrity and TLS. Verifiers
  requiring ledger-anchored trust should treat `did:cari` accordingly; the
  method's purpose is institutional credential exchange where the platform
  operator is already a trusted party to both issuer and verifier.
- **Transport.** The resolution endpoint is HTTPS-only.

## 5. Privacy Considerations

- DID documents contain only public key material, the controller, and the
  type prefix; no personal data is ever included in a DID document.
- `user` DIDs are pairwise-random UUIDs with no derivable relationship to the
  citizen's civil identity; correlation requires data the platform does not
  publish.
- Resolution requests are not used for tracking; the platform logs standard
  operational metadata only.
- Verifiable Credentials referencing these DIDs may carry personal claims;
  their disclosure is governed by holder consent in the Cari applications,
  not by this method.

## 6. Conformance

The method conforms to [DID Core](https://www.w3.org/TR/did-core/) (v1.0) and
implements resolution per the
[DID Resolution](https://w3c-ccg.github.io/did-resolution/) HTTP(S) binding.
A Universal Resolver driver entry is proposed in
[universal-resolver PR #558](https://github.com/decentralized-identity/universal-resolver/pull/558).

## 7. Reference Implementation

The registry and resolver are implemented with [Veramo](https://veramo.io)
(custom `CariDIDProvider`) inside the Cari platform backend. The resolution
endpoint, `did:web` document, and credential issue/verify APIs are live at
`https://api.cari.global`.

## 8. Verifiable Data Registry

The verifiable data registry for `did:cari` is the Cari platform DID registry:
a database-backed registry internal to the Cari backend, served over the W3C
DID Resolution HTTP(S) Binding at `https://api.cari.global/1.0/identifiers/`.
There is no distributed ledger. The registry operator (Cari Global) is the
root of trust for resolution, which is consistent with the method's purpose of
institutional credential exchange, where the platform operator is already
trusted by both issuer and verifier.

## 9. Contact

- Maintainer: Kenroy George, Cari Global, https://cari.global
- Contact email: hello@cari.global

## 10. License

This specification is published under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
The `did:cari` method and its reference implementation may be used by any party
under those terms. No trademark rights in the "Cari" name are granted by this
specification.

## Appendix A. Example DID Document

Resolving `did:cari:issuer:1af01566-bfb1-46ac-b890-0fce21545779`:

```json
{
  "@context": [
    "https://www.w3.org/ns/did/v1",
    "https://w3id.org/security/suites/ed25519-2020/v1"
  ],
  "id": "did:cari:issuer:1af01566-bfb1-46ac-b890-0fce21545779",
  "verificationMethod": [
    {
      "id": "did:cari:issuer:1af01566-bfb1-46ac-b890-0fce21545779#key-1",
      "type": "Ed25519VerificationKey2020",
      "controller": "did:cari:issuer:1af01566-bfb1-46ac-b890-0fce21545779",
      "publicKeyMultibase": "z6MkfExampleEd25519PublicKeyMultibaseValue"
    }
  ],
  "assertionMethod": [
    "did:cari:issuer:1af01566-bfb1-46ac-b890-0fce21545779#key-1"
  ],
  "authentication": [
    "did:cari:issuer:1af01566-bfb1-46ac-b890-0fce21545779#key-1"
  ]
}
```
