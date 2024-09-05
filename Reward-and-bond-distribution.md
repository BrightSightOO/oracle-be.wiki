```mermaid
---
title: Distribution of reward and bonds
---
graph TD
  A{{"Assertion disputed?"}}
  A -->|No| B
  A -->|Yes| C
  
  subgraph ClaimAssertion
  B[/"Reward: asserter"/] --> D[/"Asserter bond: asserter"/]
  end
  
  C{{"Asserter correct?"}}
  C --> |Yes| E --> B
  C --> |No| G --> H
  
  subgraph ClaimVote
  E[/"Disputer bond: voters + fee"/]
  G[/"Asserter bond: voters + fee"/]
  end
  
  subgraph ClaimDispute
  H[/"Reward: disputer"/] --> I[/"Disputer bond: disputer"/]
  end
```