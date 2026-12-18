# Majikah Solutions

![Majikah logo](https://github.com/user-attachments/assets/af9d998f-a482-4a79-8633-6f954a440028)

> **Software and cryptographic infrastructure for a more verifiable digital world.**

**Majikah Solutions OPC** is a Philippine software and cryptographic technology company building privacy-first applications, reusable developer foundations, and security-conscious digital systems.

We work across digital signing and verification, encrypted files and communication, cryptographic identity, signed web claims, trusted timestamps, and verifiable records. We build products people can use and the underlying libraries, protocols, and integrations developers can build on.

[**Company website**](https://majikah.solutions) · [**About Majikah**](https://majikah.solutions/about) · [**Developer portal**](https://developers.majikah.solutions) · [**Contact**](mailto:business@majikah.solutions)

[![GitHub](https://img.shields.io/badge/GitHub-Open%20Source-181717?logo=github&logoColor=white)](https://github.com/orgs/Majikah/repositories)
[![npm](https://img.shields.io/badge/npm-%40majikah-CB3837?logo=npm&logoColor=white)](https://www.npmjs.com/~majikah)
[![Technical whitepaper](https://img.shields.io/badge/Technical%20Whitepaper-Zenodo-1682D4?logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.23208491)

---

## What we build

| Focus | What it covers |
|---|---|
| **Digital trust** | Content signing, verification, file integrity, multi-party signing, timestamps, and verifiable records. |
| **Cryptographic foundations** | Key management, hybrid and post-quantum cryptography, encrypted containers, protocol specifications, and developer SDKs. |
| **Identity and provenance** | Cryptographic identity profiles, signed URL claims, key-bound attestations, and public verification. |
| **Privacy-first applications** | Secure messaging, encrypted file workflows, and business tools designed around user control. |
| **Bespoke engineering** | Web and desktop applications, APIs, integrations, and workflow systems for organizations. |

**Majik Signature is our flagship product.** The wider ecosystem is built from reusable foundations rather than isolated product-specific cryptographic implementations.

## The modern Majikah architecture

The core repositories have undergone coordinated major-version migrations and modernization across TypeScript, Rust, protocol formats, clients, and desktop integrations. The current architecture emphasizes explicit protocol versioning, algorithm agility, strict compatibility boundaries, and native implementations for performance-sensitive workflows.

The protocol versions are intentionally independent. **“V2” is not a blanket version number for every format**: Signature and MUID use V2, encrypted file containers use MJKB V4, and encrypted message envelopes use MJKMSG V1.

| Foundation | Current generation | Purpose |
|---|---|---|
| **[Majik Key](https://github.com/Majikah/majik-key)** | TypeScript 1.4 / Rust 1.4 | Shared cryptographic account, deterministic key derivation, namespaced key registry, encrypted key storage, and recovery. |
| **[Majik Signature](https://github.com/Majikah/majik-signature)** | Protocol V2 | Algorithm-agile content signing and public-key verification, detached and embedded signatures, multi-party policies, and signed batch manifests. |
| **[Majik File](https://github.com/Majikah/majik-file)** | MJKB V4 | Post-quantum encrypted file containers with chunked processing and an authenticated final manifest. |
| **[Majik Envelope](https://github.com/Majikah/majik-envelope)** | MJKMSG V1 | Hybrid encrypted message envelopes, selectable KEM profiles, and multi-recipient delivery. |
| **[Majik Universal ID](https://github.com/Majikah/majik-universal-id)** | Protocol V2 | Cryptographically anchored identity profiles, versioned public-key sets, attestations, and encrypted private information. |
| **[Majik SLink](https://github.com/Majikah/majik-slink)** | SDK 2.x | Signed claims that associate a cryptographic identity with a canonical public URL. |
| **[Majik Notary](https://github.com/Majikah/majik-notary)** | SDK 1.x | Chain-agile anchoring and verification of sealed content hashes through pluggable chain adapters. |

### Protocol and compatibility model

- **Majik Signature V2** is the default for new signing operations. Its default profile is hybrid **Ed25519 + ML-DSA-87 (FIPS 204)**. The version-aware verifier handles declared protocol versions; failed V2 verification is not silently retried as V1.
- **MJKB V4** is the default for new Majik File containers. It uses deterministic CBOR metadata, **ML-KEM-768**, HKDF-SHA-256, and AES-256-GCM with chunked encrypted records and an authenticated final manifest. Existing MJKB V1–V3 files remain readable.
- **MJKMSG V1** is the current Majik Envelope writer. Its default hybrid key-establishment profile combines **ML-KEM-768 + X25519**, followed by HKDF-SHA-256 and AES-256-GCM. Historical MJKMSG V3 envelopes remain readable through a compatibility adapter.
- **MUID V2** is the default for new identity creation and verification. The package retains an explicit V1 compatibility API; loading a historical identity does not silently re-sign or rewrite it.
- **Majik Key** provides one recoverable account model with a namespaced registry for classical and post-quantum keys. Its standard core set includes X25519, Ed25519, ML-KEM-768, and ML-DSA-87, with additional algorithms available through the registry and supported profiles.

This separation allows each format to evolve on its own schedule while preserving deliberate compatibility with earlier data. Consult each repository's specification, API reference, changelog, and security notes for exact behavior and migration guidance.

## TypeScript SDKs

The following public packages provide the TypeScript foundations and higher-level application clients. The npm links show the current published package pages.

| Package | What it provides |
|---|---|
| [@majikah/majik-key](https://www.npmjs.com/package/@majikah/majik-key) · [Source](https://github.com/Majikah/majik-key) | Shared account and cryptographic key management. |
| [@majikah/majik-signature](https://www.npmjs.com/package/@majikah/majik-signature) · [Source](https://github.com/Majikah/majik-signature) | Signature protocol V2, verification, file handlers, detached envelopes, manifests, and CLI. |
| [@majikah/majik-file](https://www.npmjs.com/package/@majikah/majik-file) · [Source](https://github.com/Majikah/majik-file) | MJKB V4 encrypted file containers and streaming workflows. |
| [@majikah/majik-envelope](https://www.npmjs.com/package/@majikah/majik-envelope) · [Source](https://github.com/Majikah/majik-envelope) | MJKMSG encrypted message envelopes. |
| [@majikah/majik-universal-id](https://www.npmjs.com/package/@majikah/majik-universal-id) · [Source](https://github.com/Majikah/majik-universal-id) | MUID V2 identity and verification protocol. |
| [@majikah/majik-slink](https://www.npmjs.com/package/@majikah/majik-slink) · [Source](https://github.com/Majikah/majik-slink) | Signed URL claims and identity-to-resource attestations. |
| [@majikah/majik-notary](https://www.npmjs.com/package/@majikah/majik-notary) · [Source](https://github.com/Majikah/majik-notary) | Blockchain anchoring for sealed signature records. |
| [@majikah/majik-key-client](https://www.npmjs.com/package/@majikah/majik-key-client) · [Source](https://github.com/Majikah/majik-key-client) | Shared account state and client-side key-management workflows. |
| [@majikah/majik-signature-client](https://www.npmjs.com/package/@majikah/majik-signature-client) · [Source](https://github.com/Majikah/majik-signature-client) | Higher-level Signature V2 and V1-compatibility client, contacts, history, stamps, and backups. |

Supporting public libraries include [Majik Contact](https://github.com/Majikah/majik-contact), [Majik Bytes](https://github.com/Majikah/majik-bytes), [Majik CJSON](https://github.com/Majikah/majik-cjson), [Majik BIP-39](https://github.com/Majikah/majik-bip-39), and [Majik API](https://github.com/Majikah/majik-api).

## Rust and native application stack

Core cryptographic capabilities are also implemented in Rust, with native client layers and Tauri v2 integrations for desktop applications.

| Repository | Role |
|---|---|
| [majik-key-rs](https://github.com/Majikah/majik-key-rs) | Native Rust implementation of the Majik Key account and multi-algorithm key model. |
| [majik-signature-rs](https://github.com/Majikah/majik-signature-rs) | Rust implementation of algorithm-agile signing and verification, including post-quantum signature families. |
| [majik-file-rust](https://github.com/Majikah/majik-file-rust) | Native MJKB V4 encrypted file engine. |
| [majik-key-client-rs](https://github.com/Majikah/majik-key-client-rs) | Rust account/session client and repository abstractions. |
| [majik-signature-client-rs](https://github.com/Majikah/majik-signature-client-rs) | High-level signing client, persistence, contacts, and bounded-memory streaming. |
| [tauri-plugin-majik-signature-client](https://github.com/Majikah/tauri-plugin-majik-signature-client) | Tauri v2 plugin exposing native signature-client capabilities to application webviews. |
| [majik-signature-client-tauri](https://github.com/Majikah/majik-signature-client-tauri) | Typed TypeScript facade for the Tauri signature plugin. |
| [majik-key-client-tauri](https://github.com/Majikah/majik-key-client-tauri) | Tauri-facing key and account client integration. |

The Rust and TypeScript repositories have independent release cycles. Check each project's release notes and compatibility documentation before upgrading a dependent application.

## Products

Majikah's products apply the shared foundations to practical workflows.

| Product | What it does | Explore |
|---|---|---|
| **[Majik Signature](https://majikah.solutions/products/majik-signature)** | Digital signing and file verification for documents, PDFs, Office files, images, audio, video, source code, and other digital assets. Includes multi-party signing workflows through SignRoom. | [Web app](https://signature.majikah.solutions) · [Documentation](https://majikah.solutions/products/majik-signature/docs) · [Desktop releases](https://github.com/Majikah/majik-signature-desktop-releases/releases/latest) |
| **[Majik Message](https://majikah.solutions/products/majik-message)** | Private communication built around cryptographic identity, encrypted messaging, and file sharing. | [Web app](https://message.majikah.solutions) · [Source](https://github.com/Majikah/majik-message) |
| **[Majik Universal ID](https://majikah.solutions/products/majik-universal-id)** | Cryptographic identity profiles and public verification. | [Public identity profiles](https://id.majikah.solutions) · [Source](https://github.com/Majikah/majik-universal-id) |
| **[Majik SLink](https://majikah.solutions/products/majik-slink)** | Signed public-link claims for ownership, attribution, and reference use cases. | [SLink](https://slink.majikah.solutions) · [Source](https://github.com/Majikah/majik-slink) |
| **[Majik Buwiz](https://majikah.solutions/products/majik-buwiz)** | Offline-first invoicing and business workflows for Windows. | [Product information](https://majikah.solutions/products/majik-buwiz) |

Availability and feature maturity vary by product and platform. The official product pages, documentation, and release notes are the source of truth for current availability.

## Standards and portable formats

We build on published cryptographic standards and publish versioned formats so that signatures, encrypted data, and identity artifacts can be independently inspected and verified with the appropriate implementation and trust material.

| Format | Media type | Purpose |
|---|---|---|
| .mjksig | [application/vnd.majikah.mjksig](https://www.iana.org/assignments/media-types/application/vnd.majikah.mjksig) | Portable detached signature envelope. |
| .mjksmap | [application/vnd.majikah.mjksmap](https://www.iana.org/assignments/media-types/application/vnd.majikah.mjksmap) | Signed folder and batch manifest. |
| .mjkmsg | [application/vnd.majikah.mjkmsg](https://www.iana.org/assignments/media-types/application/vnd.majikah.mjkmsg) | Encrypted message envelope. |
| .muid | [application/vnd.majikah.muid](https://www.iana.org/assignments/media-types/application/vnd.majikah.muid) | Portable cryptographic identity artifact. |
| .mjkb | [application/vnd.majikah.bundle](https://www.iana.org/assignments/media-types/application/vnd.majikah.bundle) | Encrypted Majik Binary Container. |

Relevant standardized primitives include **ML-KEM (FIPS 203)**, **ML-DSA (FIPS 204)**, and **SLH-DSA (FIPS 205)**, alongside established classical algorithms and authenticated encryption. Algorithm availability depends on the protocol, implementation, and selected profile.

## Developer resources

- [Developer portal](https://developers.majikah.solutions) — API documentation and developer resources.
- [OpenAPI reference](https://developers.majikah.solutions/openapi/docs) — public service API specification.
- [API Early Access](https://developers.majikah.solutions/early-access) — application path for production API access.
- [Documentation hub](https://majikah.solutions/docs) — product and technical guides.
- [Majik Key technical whitepaper](https://doi.org/10.5281/zenodo.23208491) — architecture and cryptographic identity design.
- [All public repositories](https://github.com/orgs/Majikah/repositories) — source, specifications, examples, and release history.
- [Published npm packages](https://www.npmjs.com/~majikah) — TypeScript packages.

For local TypeScript development, start with the key and signature foundations:

\`\`\`bash
npm install @majikah/majik-key @majikah/majik-signature
\`\`\`

See the [Majik Signature API reference](https://github.com/Majikah/majik-signature/blob/main/API_REFERENCE.md) and [Majik Key documentation](https://github.com/Majikah/majik-key) for complete examples and operational guidance.

## Security approach

We aim to make security understandable, inspectable, and appropriately bounded.

- **Standards-led engineering.** We use published cryptographic standards where applicable and document algorithm and protocol choices.
- **Explicit versioning.** Readers and writers identify the protocol formats they support. Compatibility paths are deliberate rather than implicit downgrade behavior.
- **Privacy and local control.** Products are designed to keep sensitive key operations local where their architecture allows it, and to minimize unnecessary disclosure.
- **Verifiable outcomes.** Signatures, file containers, identity artifacts, and public anchors are designed for independent verification using the relevant specifications and trusted public keys.
- **Clear trust boundaries.** A cryptographic signature proves that data verifies against a public key; it does not alone prove the real-world identity, authority, intent, or legal capacity of the key holder.

Use of NIST-standardized algorithms does **not** mean a Majikah product is NIST-certified. Public source code, test coverage, and a technical whitepaper are not substitutes for an independent security audit of the complete product. Post-quantum algorithms do not protect against compromised devices, malware, exposed recovery phrases, weak passphrases, social engineering, or implementation defects. Review the security notes and threat model for the specific repository and deployment.

## About Majikah

Majikah Solutions OPC is a founder-led Philippine software company. The company was recognized as a **Qualified Startup Business** under the Philippine Innovative Startup Act (Republic Act No. 11337) on November 22, 2026. This is a company-level startup recognition, not a product certification or government endorsement of an individual product.

- [Company profile](https://majikah.solutions/about)
- [Startup Philippines profile](https://startup.gov.ph/startups/view/?id=6a71f10688cff71ca40b9fcf)
- [Verify Certificate ISA-2026-00024](https://startup.gov.ph/verify/ISA-2026-00024)
- [Founder and Lead Developer](https://majikah.solutions/developer)

## Connect

| | |
|---|---|
| **Website** | [majikah.solutions](https://majikah.solutions) |
| **Developer portal** | [developers.majikah.solutions](https://developers.majikah.solutions) |
| **Documentation** | [majikah.solutions/docs](https://majikah.solutions/docs) |
| **Partner program** | [partners.majikah.solutions](https://partners.majikah.solutions) |
| **GitHub** | [github.com/Majikah](https://github.com/Majikah) |
| **npm** | [npmjs.com/~majikah](https://www.npmjs.com/~majikah) |
| **Business and partnership inquiries** | [business@majikah.solutions](mailto:business@majikah.solutions) |
| **Founder** | [Josef Elijah Fabian on GitHub](https://github.com/jedlsf) · [thezelijah.world](https://thezelijah.world) |

---

<p align="center">
  <strong>Digital trust, made practical.</strong><br>
  Built in the Philippines. Designed to be verified.<br><br>
  <a href="https://majikah.solutions">majikah.solutions</a>
</p>
