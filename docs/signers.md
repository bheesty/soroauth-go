# Choosing a signer

The signer is the security boundary. `soroauth.Signer` only asks for an address and for a signature `ScVal`; the real difference between implementations is where the private key lives, what trust boundary the signer crosses, and what evidence the repository has for that path.

This repository ships several signer modes. They are all built on the same signing API, but they do not carry the same threat model or the same level of evidence.

## Short answer

- Use `NewEd25519Signer` for a single in-process key in tests, local tools, or a service that already owns the key.
- Use `NewAccountMultiSigner` for a classic Stellar account that requires multiple independent keys.
- Use `NewPasskeySigner` / `NewPasskeySignerFromAssertion` for a browser or WebAuthn-backed wallet contract whose signature shape is defined by that contract.
- Use `NewLedgerSigner`, `NewVaultSigner`, or the KMS adapters when the key must live outside the process.
- Use `remote.NewSigner` only behind authenticated, encrypted transport; the shipped example is intentionally a local reference, not production network security.
- Use `SignerFunc` only when a custom account's `__check_auth` requires a custom `ScVal` and you have reviewed that contract's layout.

## The shipped signer set

| Signer | Threat model it addresses | Evidence and caveats | Recommendation |
|---|---|---|---|
| `NewEd25519Signer` | In-process private key exposure; key compromise via process memory or local filesystem access | Golden vectors and live testnet scenarios prove the classic account shape and the signing flow on real networks | Best for a single key in a trusted process; still not a substitute for a security review |
| `NewAccountMultiSigner` | Single-key compromise on a classic account; threshold-style account policy | Unit-tested and live testnet scenario C proves a 2-of-2 threshold works | Good fit for classic accounts that require several independent keys |
| `NewPasskeySigner` / `NewPasskeySignerFromAssertion` | Browser- or authenticator-backed user signing; phishing and challenge-binding issues | Unit tests and passkey vector checks prove the built-in shape and challenge checks; live passkey scenario exists in e2e | Good for wallet UX and user-presence flows, but the contract must define and verify the exact signature shape |
| `NewLedgerSigner` | Host compromise or malware on the workstation; key stays in hardware | Unit tests cover the APDU protocol and signing checks; no live transaction proof in this repo | Good hardware-custody option when your operational flow is reviewed |
| `NewVaultSigner` | Private key exposure in a local process; keys live in Vault transit | Unit tests cover config validation, key lookup, payload mismatch and signature verification | Good for managed secret custody with Vault policy and rotation controls |
| `adapters/awskms` | Key material never leaves AWS KMS; app is a signer only | Unit-tested adapter; no live e2e proof in this repo | Good for AWS-hosted keys when your IAM, KMS policy, and key rotation are reviewed |
| `adapters/gcpkms` | Key material never leaves Google Cloud KMS; app is a signer only | Unit-tested adapter; no live e2e proof in this repo | Good for GCP-hosted keys when your KMS policy and operational controls are reviewed |
| `remote.NewSigner` | App/server separation; remote signing service handles private key material | Reference example and protocol tests exist; the shipped HTTP server is not production hardened | Only use behind authenticated TLS and an authority model you control |
| `SignerFunc` | Custom account signature rules; future or non-standard signers | No built-in verification; the caller owns the signature format | Only use when you have reviewed the contract and defined the exact `ScVal` format |

## Trust boundaries

Every shipped signer sits on a different trust boundary. The table states, for
each one, where the private key lives, what this library can see, what a
backend or remote service can see, and what an attacker gets from each
component. `docs/threat-model.md` links here rather than copying this table.

| Shipped signer | Where the private key lives | What the library sees | What the backend or remote service sees | What an attacker gets from each component |
|---|---|---|---|---|
| `NewEd25519Signer` | **In process memory**: the `*keypair.Full` private seed is held by the caller's Go process and is passed into this signer. | The address, the preimage, the payload, and its own produced signature (verified before return). | No separate backend; the calling process owns the key. | Process memory or a disk/core dump containing the seed, plus the ability to sign any payload the process will accept. |
| `NewAccountMultiSigner` | **In process memory**: every `*keypair.Full` seed is held by the process, one per signing key. | The account address, each key address, the preimage, the payload, and each verified signature. | No separate backend. | Compromise of the process exposes all configured keys (up to the protocol cap of 20), not just one. |
| `NewPasskeySigner` | Caller-defined: the callback owns the credential/key custody; this constructor holds none itself. | The address, preimage, payload, and whatever the callback returns; it checks UP/UV flags only when options request them, not the signature. | Whatever the callback contacts. | Whatever the callback's implementation exposes; a weak callback can return an unverified value. |
| `NewPasskeySignerFromAssertion` | The credential private key stays in the authenticator; the library holds only the P-256 public key and the supplied assertion. | The public key, assertion bytes, preimage, payload, and verified signature ScVal. | No backend call; the assertion arrived through the caller and the relying-party origin/type checks are the caller's. | A captured assertion is single-use only if the host nonce and caller's replay controls hold; the long-term P-256 private key is not in the process. |
| `SignerFunc` (`*FuncSigner`) | Caller-defined: the callback owns the key custody. | The address, preimage, payload, and the callback's returned ScVal; **no verification is possible**. | Whatever the callback contacts. | A malformed or wrong signature is accepted by the library and discovered only on-chain; callback compromise controls the result. |
| `NewThresholdSigner` | **In process memory**: the reference additive-share scheme stores contributed shares and the assembled signature in `session`; no single complete key is reconstructed, but the shares are secret material in memory. | The account, registered party addresses, round, shares, payload, and assembled signature bytes. | No separate backend. | Process memory exposes the contributed shares; the reference implementation is a demonstration and not a production MPC construction. |
| `NewThresholdPartySigner` | Delegated to the wrapped `Signer`; this wrapper stores no key material. | The party address, preimage, payload, and the inner signer's ScVal. | Same as the wrapped signer. | Same as the wrapped signer; the wrapper adds no separate secret. |
| `WithRetry` | Delegated to the wrapped `Signer`; no key material is stored by the retry wrapper. | The address, preimage, payload, and each inner result or error. | Same as the wrapped signer. | Same as the wrapped signer; timing/retry metadata is visible in process memory. |
| `NewLedgerSigner` | The private key is derived on the Ledger device and does not enter this process; the process holds the device's public key. | The device-derived public key, preimage, payload, and device signature (verified before return). | No remote backend; the USB/transport link and the device review screen see the preimage. | Host compromise can request signatures and read the preimage, but not the device seed; physical device access, malicious firmware, or approving the wrong review screen remain attacks. |
| `NewVaultSigner` | Key material stays in Vault's transit engine for this signer's GET-public-key and POST-sign calls; `vault.go` performs no key export request. Exportability depends on Vault key configuration and policy, which the library does not inspect or claim. | The configured address, public key read from Vault, preimage, payload, and verified signature. | Vault receives the payload and the Vault token; it does not receive the preimage from this signer. | A stolen token or misconfigured Vault policy can request signatures; network access between process and Vault exposes the payload and token unless TLS/controls protect it. |
| `adapters/awskms.NewSigner` | Key material stays inside AWS KMS for this adapter's calls; `SignerClient` exposes only `Sign`, so the adapter has no export method. Whether a key is exportable is a KMS key policy setting outside this code. | The account address, raw public key, preimage, payload, and verified signature. | AWS KMS receives the key ID, exact payload, and signing algorithm through the caller's KMS client; it does not receive the preimage. | Compromised AWS credentials or IAM/KMS policy misconfiguration can request signatures; host compromise can alter the payload before the KMS call. |
| `adapters/gcpkms.NewSigner` | Key material stays inside Google Cloud KMS for this adapter's calls; `AsymmetricSigner` exposes only `AsymmetricSign`, so the adapter has no export method. Exportability is a Cloud KMS key setting outside this code. | The account address, raw public key, key version, preimage, payload, and verified signature. | Cloud KMS receives the key version and exact payload through the caller's client; it does not receive the preimage. | Compromised GCP credentials or IAM/KMS policy misconfiguration can request signatures; host compromise can alter the payload before the KMS call. |
| `adapters/walletsdk.NewSigner` | Wherever the supplied `Keypair` implementation keeps it; an in-memory wallet-SDK keypair means **key material is in this process**. | The address, raw public key, preimage, payload, and verified signature. | Whatever backend the supplied `Keypair` implementation contacts (none for an in-memory keypair). | Same as the supplied `Keypair`: process memory compromise exposes an in-memory key, and a remote wallet implementation adds its own backend trust boundary. |
| `remote.NewSigner` | The private key lives on the remote signing server process, not in the client; the client holds only an address and URL. | The client sends the preimage, its payload hash, and address; it receives the signature ScVal without local key verification. | The server receives the full preimage, payload, and address, and its configured signer sees the same. | An unauthenticated network attacker can submit signing requests and observe the preimage; the shipped server has no authentication, authorization, rate limiting, or TLS. |

## Evidence and the production bar

This repository does not claim that any signer is audited. The library as a whole is still `v0.1.0` and `unaudited`. The ones with real live proof in this repo are the ones used in the live testnet scenarios and golden vectors:

- `NewEd25519Signer`
- `NewAccountMultiSigner`
- passkey signer path
- delegated-signer path

Those paths have direct live transaction evidence in `e2e/RESULTS.md` and corresponding golden-vector checks.

The hardware, remote, Vault, and cloud KMS signers are all well-tested in their own ways, but they are not all proven by the same live e2e path. In particular, do not recommend a signer for production use when the repository has no live e2e evidence for it; the right choice is to require your own operational review and a contract-specific verification path.

## Threat model by signer type

### 1. Single-key in-memory signing

`NewEd25519Signer` keeps the key in the process. This is the simplest model and the easiest to reason about, but it is also the easiest to compromise if the host is compromised or the application is misconfigured.

Use it when:

- the application already owns the signing secret;
- the process is trusted;
- the runtime is short-lived or tightly controlled.

Do not use it when:

- the secret must survive beyond the process boundary;
- you need operator approval or device-level custody;
- the key is not allowed to be extracted by a compromised host.

### 2. Multi-key classic accounts

`NewAccountMultiSigner` solves a different problem: a single compromised key should not grant access. A classic Stellar account can require several signatures and enforce ordering and caps exactly as the host expects.

Use it when:

- the account is a classic account with separate signing keys;
- your policy is threshold-based or separates operator roles;
- you need the host's ordering rules enforced in code.

The most important rule is that the host rejects unordered or duplicate vectors, and this library enforces that before the entry is submitted.

### 3. Passkeys and custom account contracts

A passkey signer is not a classic-account signer. A custom account decides what `ScVal` shape it accepts and what bytes it verifies. The passkey shape is therefore contract-specific, not protocol-defined.

Use it when:

- the account's `__check_auth` is a wallet contract that expects a WebAuthn/P-256 signature shape;
- the browser or authenticator is the trusted source of the challenge and signature;
- you have verified the contract's exact `ScVal` layout and challenge-binding rules.

This repository's passkey path has evidence for the wallet signature shape and for the challenge-binding logic, but it is still not a general-purpose approval layer for every custom wallet contract.

### 4. Hardware signing

`NewLedgerSigner` removes the seed from the host and asks the device to review and sign the payload. That materially reduces the risk of host compromise, but it shifts the trust model to the device, the user, and the wallet app's review flow.

Use it when:

- the operator is physically present or the device review is part of the control plane;
- you need the private key out of the application process from the start;
- your workflow accepts the extra operational steps and the device-specific failure modes.

### 5. Vault, KMS, and remote signers

Vault, AWS KMS, and GCP KMS all aim to keep the key material under somebody else's custody. That is valuable, but the trust boundary changes:

- Vault requires correct policy, token rotation, and key naming.
- AWS and GCP require IAM, key versioning, and key usage policies.
- A remote signer requires authenticated transport and a clear authorization model.

These signers are useful when company policy requires secrets to be outside the application runtime, but they are not magic. They still need operational reviews and contract-specific validation before production use.

## Do not use these as blanket recommendations

The following patterns are useful in local tests or in expert-controlled deployments, but they are not safe blanket recommendations for production without additional review:

- bare in-memory ed25519 keys in long-lived services;
- remote signers without authenticated TLS and explicit authorization;
- custom `SignerFunc` implementations whose format was never reviewed against the contract;
- any signer for which the repository has no live e2e proof and you cannot explain the operational control plane.

## Practical guidance

1. For a single app-owned account key, start with `NewEd25519Signer`.
2. For a classic account that uses multiple keys, use `NewAccountMultiSigner`.
3. For user-owned credentials, use a passkey signer bound to the wallet contract you actually deploy.
4. For operator-controlled custody, choose `NewLedgerSigner` or a KMS/Vault signer and keep the rest of the runtime minimal.
5. For service separation, use `remote.NewSigner` only behind authenticated transport and with a clear trust model for the remote signer.

## Status

All shipped signers are `unaudited` as part of this library's `v0.1.0` status. That is not a recommendation to avoid them; it is a reminder that the difference between a signer type and a safe production deployment is the operating model around the key, not just the Go implementation.
