Requests are how the optimistic oracle provides data on-chain.

## Creating a Request

Requests are created using the `CreateRequestV1` instruction. Here is an example using the JavaScript SDK.


```ts
import type { Umi } from "@metaplex-foundation/umi";
import type { ConfigV1, OracleV1 } from "optimistic-oracle";

import { defaultPublicKey, publicKey } from "@metaplex-foundation/umi";
import { RequestKind, createRequestV1, findRequestV1Pda } from "optimistic-oracle";

const umi: Umi = /* umi context */;

const oracle: OracleV1 = /* oracle account */;
const config: ConfigV1 = /* config account */;

// USDC mint.
const usdc = publicKey("EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v");

// Derive request address.
const request = findRequestV1Pda(umi, { index: oracle.nextIndex });

const txBuilder = createRequestV1(umi, {
  config,
  request,
  rewardMint: usdc,
  bondMint: usdc,
  reward: 1_000_000n, // 1 USDC reward
  bond: 5_000_000n, // 5 USDC bond
  timestamp: ..., // timestamp after which a value can be asserted for the request
  arbitrator: defaultPublicKey(), // no arbitrator
  kind: RequestKind.YesNo, // a simple yes/no request
  uri: "https://example.com/request.json", // a URI to off-chain data
});
const txSig = await txBuilder.sendAndConfirm(umi);
```