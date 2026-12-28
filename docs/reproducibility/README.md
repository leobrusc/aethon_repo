# Reproducibility index

For maintained environments, consult [dependency profiles](../modernization/DEPENDENCIES.md), [reproducibility procedures](../REPRODUCIBILITY.md), and the relevant experiment protocol. Historical reproduction must pin a full source commit, dependency environment, dataset sources and checksums, split, parameters, random seeds, threshold policy, and output records.

The manifests under `versions/v1`, `versions/v2`, and `versions/v3` record only supported evidence and explicit gaps. A candidate commit is not a release boundary. Serialized model files must be handled as executable-risk artifacts and must not be deserialized merely to infer provenance.
