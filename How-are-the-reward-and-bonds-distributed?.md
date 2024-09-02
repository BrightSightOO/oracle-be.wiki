```mermaid
---
title: Distribution of reward and bonds
---
graph TD
  A{{"Assertion disputed?"}}
  A -->|No| B
  A -->|Yes| C
  
  subgraph ClaimAssertion
  B[/"Reward: Asserter"/] --> D[/"Asserter bond: Asserter"/]
  end
  
  C{{"Asserter correct?"}}
  C --> |Yes| E --> B
  C --> |No| G --> H
  
  subgraph ClaimVote
  E[/"Disputer bond: Correct Voters + Protocol Fee"/]
  G[/"Asserter bond: Correct Voters + Protocol Fee"/]
  end
  
  subgraph ClaimDispute
  H[/"Reward: Disputer"/] --> I[/"Disputer bond: Disputer"/]
  end
```