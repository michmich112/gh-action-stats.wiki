# Contribution Guide
To ensure that we are able to collaborate effectively, please follow the instructions in this guide to collaborate effectively.

## Branching
When working on a feature, please create a branch for that feature or issue from the `staging` branch.
When finishing work, please create a pull request back to the staging branch and tag [@michmich112](https://github.com/michmich112) for review and merging.

```mermaid
flowchart TD
  subgraph Staging
    direction TB 
	Commit1 --> Commit2
	Commit2 -.-> Commit3
  end
  subgraph Feature
    direction TB
	FeatureCommit1 --> FeatureCommit2
  end
  Commit2 --> FeatureCommit1
  FeatureCommit2 --> Commit3
```
