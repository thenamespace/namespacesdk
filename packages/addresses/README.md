<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/thenamespace/namespacesdk/release/assets/namespace-logo-light.png">
  <img alt="Namespace" src="https://raw.githubusercontent.com/thenamespace/namespacesdk/release/assets/namespace-logo-dark.png" width="320">
</picture>

# Namespace SDK - Addresses

[![npm version](https://img.shields.io/npm/v/@thenamespace/addresses.svg)](https://www.npmjs.com/package/@thenamespace/addresses)

## Overview

`@thenamespace/addresses` is a lightweight library containing all Namespace and ENS contract addresses across the networks they are deployed on. Use it to look up the right contract address by chain instead of hardcoding values in your app.

## Installation

```sh
npm install @thenamespace/addresses
```

## Usage

```typescript
import {
  getL1NamespaceContracts,
  getL2NamespaceContracts,
  getEnsContracts,
  getEnsV2Contracts,
  getNamespaceV2Contracts,
} from "@thenamespace/addresses";

// Namespace L1 contracts (Ethereum Mainnet / Sepolia)
const l1 = getL1NamespaceContracts(1); // mainnet
console.log(l1.mintController);

// Namespace L2 contracts (Base / Optimism and their testnets)
const l2 = getL2NamespaceContracts(8453); // Base
console.log(l2.controller);

// Core ENS contracts
const ens = getEnsContracts(1); // mainnet
console.log(ens.ensRegistry);

// ENSv2 contracts (isTestnet: false = mainnet, true = Sepolia)
const ensV2 = getEnsV2Contracts(false);
console.log(ensV2.ethRegistrar, ensV2.paymentTokens);

// Namespace's ENSv2 subname contracts, null where not deployed
const namespaceV2 = getNamespaceV2Contracts(true);
console.log(namespaceV2?.activationManager);
```

## API

### `getL1NamespaceContracts(chainId)`

Returns Namespace L1 contract addresses for the given chain (Ethereum Mainnet or Sepolia):
`mintController`, `nameWrapperProxy`, `hybridResolver`, `oldHybridResolver`, `bulkEnsRegistrar`.

### `getL2NamespaceContracts(chainId)`

Returns Namespace L2 contract addresses for the given chain (Base, Optimism and their testnets):
`controller`, `resolver`, `registryResolver`, `emitter`.

### `getEnsContracts(chainId)`

Returns the core ENS contract addresses for the given chain:
`nameWrapper`, `ensRegistry`, `publicResolver`, `ethRegistrarController`, `universalResolver`, `unwrappedRegistrarController`, `baseRegistrar`.

### `getEnsV2Contracts(isTestnet = false)`

Returns ENSv2 contracts for Ethereum Mainnet, or Sepolia when `isTestnet` is `true`.
`universalHelper` locates registries and owners in the ENSv2 hierarchy.
`ensV1Resolver` is the `ENSV1Resolver` mirror used to resolve ENSv1 names through ENSv2.
`publicResolverV2` is the shared public resolver that checks ENSv2 ownership and operator approvals.
`userRegistryFactory` deploys `UserRegistry` proxies of `userRegistryImpl`; HCAs and PermissionedResolvers stay on `verifiableFactory`.
Addresses follow the [official ENS deployment table](https://docs.ens.domains/learn/deployments/).

```typescript
const { universalHelper, ensV1Resolver, publicResolverV2 } = getEnsV2Contracts(); // mainnet
const sepoliaContracts = getEnsV2Contracts(true);
```

## License

This project is licensed under the MIT License.

## Links

- [Namespace Website](https://namespace.ninja)
- [Documentation](https://docs.namespace.ninja)
- [GitHub Repository](https://github.com/thenamespace/namespacesdk)
