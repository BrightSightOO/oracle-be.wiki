The protocol supports different configurations to allow for platforms to customize their usage. When making a `getProgramAccounts` RPC request, request accounts can be filtered by the config they were made for.

The structure of a config account can be seen in the [state/config.rs](https://github.com/BrightSightOO/oracle-be/blob/main/programs/oracle/src/state/config.rs) file.

## Config variables

### Authority

The authority for a config can modify that config, they can change the variables or set a new authority.

By setting the authority to the default address `11111111111111111111111111111111`, the config can be made effectively immutable.


### Bond fee

The fee taken, in basis points, from the bond of the incorrect party in a dispute.


### Dispute window

The dispute window is the period of time in seconds, after a party makes an assertion, during which another party can make a dispute.


### Voting window

The voting window is the duration in seconds of a single round of voting.

When an assertion is disputed, the protocol moves to a round of voting during which stake holders can vote for the correct value to resolve the request. If a round of voting fails to reach a threshold at the end of the voting window, then a new round of voting will open.


### Arbitration window

The arbitration window is the period of time in seconds, after voting ends, during which a nominated party (arbitrator) may override the voting result and resolve the request a different value.

Supporting arbitration is optional and the window may be set to zero, in which case the request will immediately resolve when voting ends.


## Creating a config

Here is an example of creating a config with the JS SDK:

```ts
import type { Umi } from "@metaplex-foundation/umi";

import { defaultPublicKey, generateSigner } from "@metaplex-foundation/umi";
import { createConfigV1 } from "optimistic-oracle";

const umi: Umi = /* umi context */;

// Generate a new address for the config account.
const config = generateSigner(umi);

const txBuilder = createConfigV1(umi, {
  config,
  authority: defaultPublicKey(), // immutable config
  bondFeeBps: 100, // 1% fee
  disputeWindow: 8 * 60 * 60, // 8 hours
  votingWindow: 24 * 60 * 60, // 24 hours
  arbitrationWindow: 0, // no arbitration window
});
const txSig = await txBuilder.sendAndConfirm(umi);
```

## Creating a currency

Each config configures the tokens that are allowed to be used for bonds and rewards, such as USDC or wrapped SOL.

Here's an example of creating a currency for an existing config with the JS SDK:

```ts
import type { PublicKey, Signer, Umi } from "@metaplex-foundation/umi";

import { publicKey, generateSigner } from "@metaplex-foundation/umi";
import { bounds, createCurrencyV1 } from "optimistic-oracle";

const umi: Umi = /* umi context */;

const config: PublicKey = /* config address */;
const authority: Signer = /* config authority */;

const txBuilder = createCurrencyV1(umi, {
  config,
  mint: publicKey("EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v"), // USDC mint
  authority,
  rewardRange: bounds(1_000_000n), // minimum 1 USDC for a reward
  bondRange: bounds(5_000_000n), // minimum 5 USDC for a bond
});
const txSig = await txBuilder.sendAndConfirm(umi);
```