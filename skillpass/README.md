# SkillPass

SkillPass is a Sui Move smart-contract project for issuing and managing digital credential objects. It was built for the Sui HackerHouse competition. The repository contains the Move package, TypeScript transaction-building examples, and small JavaScript/PowerShell utilities; it is not a hosted application or a complete frontend.

## What is in this repository

The Move package is in `skillpass/`:

- `sources/skillpass.move` defines a shared `CertificateRegistry` and transferable `Certificate` objects.
- An administrator can authorize issuer addresses.
- An authorized issuer can mint a certificate to a student's Sui address. The contract supports certificate revocation, grade updates, and optional evidence references.
- `tests/skillpass_tests.move` contains Move tests.
- `test-mint-certificate.ts` shows how to construct a transaction using `@mysten/sui`.
- `test-certificate-minting.js` and the PowerShell scripts are older demonstration utilities; see the notes below before running them.

The contract stores credential and grade fields as byte vectors. Although the source includes functions named for encrypted certificates and SEAL-related metadata, this repository does not include a SEAL encryption implementation or perform encryption/decryption itself. Likewise, the evidence feature stores a blob identifier; it does not upload evidence to Walrus. Treat those fields and integrations as application-provided data, not completed cryptographic or storage integrations.

## Requirements

- Node.js and npm
- TypeScript/Node dependencies from `package.json`
- Sui CLI, for building/testing the Move package or using the PowerShell utilities
- A Sui wallet and testnet SUI to submit transactions

## Install and build

From the repository root:

```bash
cd skillpass
npm install
npm run typecheck
npm run build
```

To build or run the Move tests, with a compatible Sui CLI installed:

```bash
sui move build
sui move test
```

These commands build/check the local sources; they do not deploy the package or submit a transaction.

## Use the TypeScript transaction example

`test-mint-certificate.ts` exports `createMintCertificateTransaction()` and `createMintCertificateNoGradeTransaction()`. Each returns a Sui `Transaction` that calls `certificate_registry::mint_certificate` using the package and registry identifiers currently hard-coded in that file.

A client application needs to:

1. Connect a Sui wallet configured for the same network as the deployed package.
2. Build the transaction using one of the exported functions.
3. Have the connected signer be an address authorized as a university in the registry. The sample transaction's student address is also hard-coded and should be replaced with the intended recipient.
4. Ask the wallet to sign and execute the transaction, then inspect the result and emitted events.

For example, the integration shape is:

```ts
import { createMintCertificateTransaction } from './test-mint-certificate';

const transaction = createMintCertificateTransaction();
// Pass `transaction` to the connected wallet's sign-and-execute method.
// The exact method depends on the wallet adapter and SDK version in your app.
```

The helper constructs a transaction only; it does not connect to a wallet, sign, execute, or verify a transaction. The hard-coded sample calls the legacy `mint_certificate` function, which stores the supplied byte data without encrypting it.

## Network and deployment configuration

The source package is configured in `Move.toml` with the named address `skillpass = "0x0"`, which is suitable for local development configuration and is not a published package address. The documentation and examples currently contain Sui testnet identifiers:

- Package ID: `0xf1cb82954194f281b4bcddee3b8922b81322cd742d2ab23d169dfaf11883c736`
- Registry ID: `0x6c0bab54d2c4ba3caba62063cb7e972370e60deb9dbbe2fd46f825897bde0bdd`
- Network: Sui testnet

These are values recorded in the repository, not a guarantee that the deployment is still available or matches the current source. Confirm the package and registry on the target network before using them. Do not send mainnet funds to example configurations.

## Current limitations and cautions

- There is no web application, hosted API, or backend in this repository.
- The contract does not implement credential encryption. The `mint_encrypted_certificate` entry point accepts byte arrays supplied by its caller; it does not validate that they are encrypted. The access-proof argument in `verify_decryption_access` is currently unused.
- The evidence functions store a blob ID only; no Walrus upload/retrieval client is included.
- The JavaScript test command in `package.json` runs `test-certificate-minting.js`, which imports the older `@mysten/sui.js` package path, while `package.json` declares `@mysten/sui`. It may need updating to match the installed SDK before `npm test` works.
- The PowerShell examples contain hard-coded addresses and demonstration values. In particular, do not treat their placeholder encryption metadata as real cryptography or run them against a valuable account without reviewing and adapting the command.

## Project layout

```text
skillpass/
├── sources/skillpass.move
├── tests/skillpass_tests.move
├── scripts/
├── test-mint-certificate.ts
├── test-certificate-minting.js
├── mint-certificate-cli.ps1
├── verify-certificate.ps1
├── Move.toml
├── package.json
└── README.md
```

For contract behavior, start with `sources/skillpass.move`. For deployment details and the fuller function reference, see `DEPLOYMENT_GUIDE.md` and the existing contract documentation, and verify those instructions against the source and current Sui SDK before relying on them.
