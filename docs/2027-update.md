# 2027 update: stateful AI workloads on Kubernetes

This repo started with classic stateful systems: databases, Kafka, Elasticsearch, Redis. In 2027 the same patterns carry a new class of tenants. Inference services, vector databases, and training jobs are stateful too, and they stress the same foundations this repo covers: storage classes, operators, disruption budgets, and backup hooks. This document maps the existing guidance onto AI workloads and adds the pieces that are new.

## 1. GPU node pools and scheduling for inference

Treat GPU nodes as a separate failure and cost domain, the same way `docs/PDB_HA.md` treats quorum members.

- Run dedicated GPU node pools with taints and tolerations so general workloads never land on accelerator nodes, and inference pods never compete with batch jobs for the device.
- Label nodes by GPU model, memory size, and interconnect (for example `gpu.example.com/model`, `gpu.example.com/memory`). Schedule by label, not by node name.
- Use the NVIDIA GPU Operator (or the vendor equivalent) and apply the operator checklist from `docs/OPERATORS.md`: CRD versioning, upgrade path, metrics endpoints. The DRA (Dynamic Resource Allocation) model in newer Kubernetes versions is the direction to watch for GPU and other device claims.
- For multi-GPU pods, set topology spread constraints across nodes only when the interconnect supports it. A pod split across slow links loses more than it gains.
- Set resource requests for `nvidia.com/gpu` as whole devices by default. Fractional sharing (time-slicing, MIG) is a deliberate choice for dev and low-traffic inference, never a silent default, because it breaks performance isolation.
- Protect inference pods with a PodDisruptionBudget during node upgrades, but keep `maxUnavailable` realistic: draining a GPU node means reloading models, which is slow. Coordinate drains with the serving layer so traffic shifts before the node goes away.

## 2. Model artifact storage and versioning

A model is a stateful artifact with a lifecycle, closer to a database backup than to a container image.

- Store model weights in object storage (S3, GCS, Azure Blob) as the source of truth. Treat the local disk or PVC as a cache, never as the only copy.
- Version every artifact immutably: model name, version, training data snapshot id, and a checksum. Deploy by digest or version tag, the same discipline as image digests.
- Keep a model registry (MLflow, or the cloud vendor registry) as the index of what exists, and let Kubernetes pull from object storage at pod start or through an init container.
- Mind the storage access pattern from `docs/STORAGE.md`: model loading is read-heavy and sequential. RWX volumes or shared caches help when many replicas load the same weights; RWO local NVMe is faster for a single large replica. Choose per serving pattern, not by habit.
- Set a reclaim and retention policy for old model versions. Weights are large; an unbounded cache of every version ever deployed will fill the same volumes your databases need.

## 3. Vector databases as stateful workloads

Vector stores (pgvector, Milvus, Qdrant, Weaviate, Elasticsearch with dense vectors) are databases and inherit every rule in this repo.

- Prefer mature operators where they exist and run the `docs/OPERATORS.md` checklist before adopting one: backup CR support matters more than feature lists.
- Plan shard and replica counts for recall and latency, not only for storage size. Rebuilding an index after a node loss is compute heavy; replication factor is your recovery time control.
- Apply the PDB and anti-affinity guidance from `docs/PDB_HA.md` unchanged: never let a voluntary disruption take out a quorum or all replicas of a shard.
- Watch index build and merge jobs as part of capacity planning. A bulk re-embedding run looks like a backup restore in resource terms.
- Keep embedding model version attached to the index. An index built with one embedding model is not queryable by another; versioning here is a correctness issue, not bookkeeping.

## 4. Checkpointing for training jobs

Training is a long-running stateful workload where the state is the checkpoint.

- Write checkpoints to object storage on a schedule driven by cost math: checkpoint interval should balance write cost against the recompute cost of lost progress. For most jobs that lands between 15 and 60 minutes.
- Use asynchronous, incremental checkpoints where the framework supports them (for example distributed checkpointing in PyTorch) so the job does not stop the world on every save.
- Treat checkpoint storage like backup storage in `docs/STORAGE.md`: snapshot and retention policy, lifecycle to cheaper tiers, and a tested restore path. A checkpoint you have never resumed from is a hope, not a checkpoint.
- Resume drills belong in the runbook: kill a training pod on purpose in staging and measure time to resume. That number is your real RTO for training.
- Keep optimizer state with the weights. A weights-only checkpoint restarts training quality, not training progress.

## 5. Storage class choices for hot model data

Hot model data (weights being served, KV cache spill, feature stores) has a different profile from classic database storage: huge sequential reads at pod start, then steady random reads.

- Tier storage deliberately: local NVMe for the serving cache of active models, network block storage for warm data, object storage for the archive of versions.
- Test volume attach and model load time together during node drain drills, extending the RTO test in `docs/STORAGE.md`. For inference, attach time plus model load time is the number users feel.
- Use volume snapshots before major model rollouts on stateful serving tiers, so a bad model version rolls back at the storage layer as well as the deployment layer.
- Watch cost per gigabyte by tier with the same discipline as database storage. GPU nodes with large idle local disks are a common silent cost.

## 6. Backup and DR for AI data

AI estates have three data classes, each with its own recovery target.

- Training data and feature data: versioned in object storage with cross-region replication for anything that cannot be regenerated. If it can be regenerated, document the regeneration path and its cost instead of backing it up blindly.
- Model artifacts: replicate the registry and the artifact store together. A registry without weights, or weights without the registry, is not a recovery.
- Vector indexes: snapshot through the database operator, and test restore plus reindex time. Restoring the data is only half the job if queries stay slow until indexes warm up.
- Run one combined drill: region loss for an inference service, covering node pool recreation, model pull, index restore, and traffic shift. Record RPO and RTO per data class, not one blended number.

## Checklist

- [ ] GPU node pools tainted, labeled by model and memory, with the GPU operator passing the operator checklist
- [ ] Models versioned immutably in object storage, deployed by version or digest
- [ ] Vector databases running under operators with tested backup and restore
- [ ] Training checkpoints on a cost-based schedule, with resume drills in staging
- [ ] Storage tiers chosen per access pattern, with attach plus load time measured on drain
- [ ] DR drill covers registry, artifacts, and indexes, with RPO and RTO per data class
