# Phase 1: SLIP-0010 Derivation

**Shipped in:** ✅ 0.0.6-dev  
**Files:** [lib/src/crypto/slip10/slip10_ed25519.dart](https://github.com/nemorixgroup/solana-flutter-sdk/blob/main/lib/src/crypto/slip10/slip10_ed25519.dart), [lib/src/crypto/solana_keypair.dart](https://github.com/nemorixgroup/solana-flutter-sdk/blob/main/lib/src/crypto/solana_keypair.dart), [test/src/crypto/slip10/slip10_ed25519_test.dart](https://github.com/nemorixgroup/solana-flutter-sdk/blob/main/test/src/crypto/slip10/slip10_ed25519_test.dart)

## Summary

`Slip10Ed25519.derivePath()` implements SLIP-0010 hierarchical deterministic key derivation, restricted to Ed25519's hardened-only derivation. `SolanaKeypair.fromMnemonic()` builds on it to go directly from a `Bip39Mnemonic` to a real `SolanaKeypair`, closing the loop from `0.0.5-dev`'s mnemonic seed to an actual usable keypair.

## Library Choice: Built From Scratch, Same HMAC-SHA512 Already In Use

Confirmed principle for this SDK: minimize third-party dependencies. SLIP-0010 for a single curve is a short, fully specified algorithm (two HMAC-SHA512 calls per derivation step, no elliptic curve math of its own for ed25519), so no dedicated derivation package was added.

`package:cryptography`'s `Hmac.sha512()` was already a dependency (used for the BIP-39 seed's PBKDF2 derivation in `0.0.5-dev`), and it is the only building block SLIP-0010 needs here. No new package dependency was added.

## Design Decision: Hardened-Only, By the Spec Itself

The SLIP-0010 spec is explicit that ed25519 supports only hardened derivation: both private-to-private non-hardened derivation and any public-to-public derivation are undefined for this curve. `Slip10Ed25519` does not attempt to support either, it only implements the hardened case the spec actually defines. A path component without a hardened marker is rejected with an `ArgumentError` rather than silently treated as hardened or silently failing differently later.

## Design Decision: A Generic Path Parser, Not a Hardcoded Default

Rather than hardcoding Solana's default path (`m/44'/501'/0'/0'`) as the only option, `derivePath()` accepts any hardened path string, parsed component by component. This matches `solana-keygen`'s own `--derivation-path` flag, which accepts an arbitrary hardened path, and covers wallets that derive multiple accounts from one mnemonic (changing the account index) without revisiting this code later. Both `'` and `H` are accepted as the hardened marker, since both appear in common BIP-32/SLIP-0010 notation (the spec's own human-readable labels use `H`, Solana's tooling and docs use `'`).

`SolanaKeypair.fromMnemonic()` defaults `derivationPath` to `SolanaKeypair.defaultDerivationPath` (`m/44'/501'/0'/0'`), the same default `solana-keygen` falls back to when `--derivation-path` is given with no value, confirmed against the actual constant in `clap-v3-utils/src/keygen/derivation_path.rs`.

## Design Decision: Seed Length Bounds, Not Just Any Byte Array

`derivePath()` requires the input seed to be between 16 and 64 bytes, the range the SLIP-0010 spec defines for a valid master seed. This is a defensive check: the SDK's own `Bip39Mnemonic.toSeed()` always produces exactly 64 bytes, but `derivePath()` is a public, generic entry point that could otherwise receive a seed of the wrong shape (e.g. a 32-byte key passed by mistake) and silently derive something meaningless.

## What 0.0.6-dev Tests Actually Check

Tests cover `derivePath()` and `fromMnemonic()` in `test/src/crypto/slip10/slip10_ed25519_test.dart`:

1. Three official SLIP-0010 test vectors for ed25519, independently reproduced in Python (`hmac`/`hashlib` plus `pynacl`) before writing the Dart tests, including a 5-level-deep path and the maximum hardened index (`2147483647'`).
2. `'` and `H` hardened markers derive identical results from the same path.
3. Path validation: missing `m` prefix, a non-hardened segment, an empty segment, an index at or above `2^31` before the hardened offset, and a path with no derivation levels at all.
4. Seed length validation: rejects a seed shorter than 16 or longer than 64 bytes.
5. `fromMnemonic()` matches the manual `toSeed()` + `derivePath()` + `fromSeed()` chain exactly, is deterministic, derives a different keypair for a different account index, and forwards the passphrase to seed derivation.

## Out of Scope for 0.0.6-dev

- Consolidated exception types across keypair generation, import, signing, and derivation: deferred to the Phase 1 error-handling pass (`0.0.7-dev`).
- Non-hardened derivation or public-key-only derivation: not supported for ed25519 by SLIP-0010 itself, so not planned.

## Related

- [Phase 1: BIP-39 Mnemonic Support](https://github.com/nemorixgroup/Solana-Knowledge-Base/blob/main/docs-sdk/phase1/bip39-mnemonic/README.md), the seed this derivation consumes.
- [CHANGELOG.md, 0.0.6-dev entry](https://github.com/nemorixgroup/solana-flutter-sdk/blob/main/CHANGELOG.md), the release notes this document expands on.

## Sources

- [SLIP-0010: Universal private key derivation from master private key](https://github.com/satoshilabs/slips/blob/master/slip-0010.md)
- [SLIP-0044: Registered coin types for BIP-0044](https://github.com/satoshilabs/slips/blob/master/slip-0044.md), coin type 501 for Solana
- [solana-keygen derivation path default (clap-v3-utils source)](https://github.com/anza-xyz/agave/blob/master/clap-v3-utils/src/keygen/derivation_path.rs)
