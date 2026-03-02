<p align="center">
  <img src="logo-full.png" alt="NixProtocol" width="400">
</p>

<p align="center">
  <a href="https://nixprotocol.com">Website</a> |
  <a href="https://x.com/TheNixProtocol">Twitter/X</a> |
  <a href="mailto:contact@nixprotocol.com">Contact</a>
</p>

---

## NixProtocol

NixProtocol is a UTXO-based privacy pool for EVM chains. Users deposit ERC-20 tokens into a shared pool, then transfer and withdraw privately using zero-knowledge proofs. Built with Noir circuits, UltraHonk proving, and Solidity smart contracts.

## Project structure

| Repository | Description |
|:-----------|:------------|
| [nixprotocol](https://github.com/nixprotocol/nixprotocol) | Core monorepo - Noir circuits, Solidity contracts, SDK, relayer, and web app |
| [poseidon2-go](https://github.com/nixprotocol/poseidon2-go) | Pure-Go Poseidon2 hash over BN254 |
| [ultrahonk-go](https://github.com/nixprotocol/ultrahonk-go) | Pure-Go UltraHonk proof verifier for BN254 |

## Key features

1. **Private transfers and withdrawals** using zero-knowledge proofs (Noir + UltraHonk)
2. **Client-side proving** - proofs generated entirely in the browser via WASM
3. **UTXO model** - 2-input/2-output transaction model for flexible private transfers
4. **Gas abstraction** - optional relayer submits transactions on behalf of users
5. **EVM compatible** - deploy on any EVM chain (currently live on Base Sepolia and Avalanche Fuji)

## Architecture

```
Noir Circuits (ZK proofs) --> Solidity Contracts (on-chain pool)
                                      ^
TypeScript SDK (client)  -------------|
                                      |
Express Relayer (gas abstraction) ----|
                                      |
Next.js Web App (browser proving) ----|
```

## Status

NixProtocol is deployed on **Base Sepolia** and **Avalanche Fuji** testnets. The web app supports in-browser proof generation, deposits, private transfers, and withdrawals.