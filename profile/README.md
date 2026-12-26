<p align="center">
  <img src="logo-full-2026.png" alt="NixProtocol" width="400">
</p>

<p align="center">
  <a href="https://nixprotocol.com">Website</a> |
  <a href="https://nixprotocol.com/en/wallet">NixWallet</a> |
  <a href="https://wallet.nixprotocol.com">Sepolia app</a> |
  <a href="https://x.com/TheNixProtocol">Twitter/X</a> |
  <a href="mailto:contact@nixprotocol.com">Contact</a>
</p>

---

## NixProtocol

**Making the world quantum-safe.** NixProtocol builds post-quantum money
infrastructure: a non-custodial post-quantum software wallet for EVM on desktop
and mobile (NixWallet), a lattice-native settlement chain (Nixeon), and a
design-stage permissioned L1 for regulated stablecoins (NixPay). Three products,
one trust path for signatures and state. Every residual is named.

| Product | Status | What it is | Links |
|:--------|:-------|:-----------|:------|
| **NixWallet** | Beta candidate · Sepolia testnet | Non-custodial post-quantum software wallet for EVM. Every wallet action requires an on-chain SLH-DSA-SHA2-128s signature (final FIPS 205). No owner, no admin, no wallet code upgrade. | [Product page](https://nixprotocol.com/en/wallet) · [Sepolia app](https://wallet.nixprotocol.com) |
| **Nixeon** | Testnet alpha | Lattice-native settlement chain. Every spend is authorized by ML-DSA, state is committed through a lattice tree, and four permissioned validators finalize with BFT. | [pq.nixprotocol.com](https://pq.nixprotocol.com) |
| **NixPay** | Design stage | Permissioned L1 for regulated stablecoin settlement: ML-DSA signatures authorize owners and validator votes, ML-KEM protects node transport, and freeze, seize and reserve attestation are protocol instructions. | [nixprotocol.com/en/nixpay](https://nixprotocol.com/en/nixpay) |

## NixWallet repositories (public, MIT)

| Repository | Description |
|:-----------|:------------|
| [slh-dsa-sha2-128s-verifier](https://github.com/nixprotocol/slh-dsa-sha2-128s-verifier) | Standalone Solidity verifier for final FIPS 205 SLH-DSA-SHA2-128s |
| [slh-dsa-sha2-128s-signer](https://github.com/nixprotocol/slh-dsa-sha2-128s-signer) | Artifact-only in-house SLH-DSA-SHA2-128s (FIPS 205) C/WASM signer: C sources, pinned Emscripten build, native tests, WASM release artifact |
| [nix-wallet-contracts](https://github.com/nixprotocol/nix-wallet-contracts) | NixWallet SLH-DSA-SHA2-128s smart wallet contracts: PQWallet, PQWalletFactory, deploy script, tests |

The wallet web client source is not public yet.

## Legacy and research

NixProtocol's earlier work was private transfers on public blockchains, using
zero-knowledge proofs and homomorphic encryption. That era's web app, NixPay
(Legacy), is archived at https://nixprotocol.com/en/nixpay-v1. Its components
are kept here:

| Repository | Description |
|:-----------|:------------|
| [confidential-module](https://github.com/nixprotocol/confidential-module) | Cosmos SDK module for confidential token transfers: ElGamal ciphertext balances, Bulletproofs and Sigma protocols |
| [cosmos-nixpool](https://github.com/nixprotocol/cosmos-nixpool) | Cosmos SDK shielded UTXO pool: Poseidon2 note commitments, nullifier-based spends, Noir/UltraHonk proofs verified natively in Go |
| [elgamal-bn254](https://github.com/nixprotocol/elgamal-bn254) | Additively homomorphic ElGamal over BN254 with the Sigma protocols needed on-chain |
| [bulletproofs-bn254](https://github.com/nixprotocol/bulletproofs-bn254) | Bulletproofs range proofs over BN254 in Go, including aggregated proofs |
| [ultrahonk-go](https://github.com/nixprotocol/ultrahonk-go) | Pure-Go UltraHonk proof verifier for BN254: verify Noir circuit proofs natively in Go |
| [poseidon2-go](https://github.com/nixprotocol/poseidon2-go) | Pure-Go Poseidon2 hash over BN254, matching Noir stdlib and Barretenberg |
| [poseidon2-merkle-go](https://github.com/nixprotocol/poseidon2-merkle-go) | Incremental Poseidon2 Merkle tree over BN254 for zero-knowledge note commitments |
| [grumpkin-go](https://github.com/nixprotocol/grumpkin-go) | Grumpkin key types and ECIES for Cosmos SDK chains |
| [pqe-hawk](https://github.com/nixprotocol/pqe-hawk) | ARCHIVAL: Rust port of the HAWK-512 signature scheme (withdrawn from NIST standardization in 2026). Research and reference only |

## Status

- **NixWallet** is a beta candidate, live on the Sepolia testnet only. Unaudited.
  No value caps, no recovery.
- **Nixeon** is testnet alpha. **NixPay** is in design; nothing is built yet.
- No product has an external audit.
- Report anything you find to contact@nixprotocol.com.
