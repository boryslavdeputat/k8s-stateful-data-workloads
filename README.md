# K8s Stateful Data Workloads

**Languages:** [English](README.md) · [Українська](README.uk.md)

> Practical reference by [Boryslav Deputat](https://github.com/boryslavdeputat) - Cloud / SRE / Platform.
> Sites: [Portfolio](https://boryslavdeputat.com/) · [ClawDBot / KLAV (UA AI)](https://clawdbot.llc/) · [Walk ATX Pet](https://walkatxpet.com/) · [DepuTater](https://deputater.com/)

Running **stateful data workloads on Kubernetes**: operators, PVCs, topology spread, backups, pod disruption budgets.

## 2027 update

Stateful AI workloads are now first-class tenants on Kubernetes: GPU inference, vector databases, model artifacts, and training checkpoints all build on the storage, operator, and disruption budget patterns in this repo. See [docs/2027-update.md](docs/2027-update.md) for GPU node pool scheduling, model artifact versioning, checkpointing, and backup and DR for AI data.

## Contents

- `docs/2027-update.md`
- `docs/OPERATORS.md`
- `docs/STORAGE.md`
- `docs/PDB_HA.md`
- `examples/pdb-example.yaml`
- `examples/statefulset-notes.md`
- `scripts/pvc_report.sh`

## Disclaimer

Educational and practical reference. Validate against your compliance, cost, and SLO requirements before production use.

## Contact

- Portfolio: https://boryslavdeputat.com/
- ClawDBot / KLAV (UA AI): https://clawdbot.llc/
- Email: info@boryslavdeputat.com

## License

MIT - see [LICENSE](LICENSE).

---

## Discoverability

- Author: [Boryslav Deputat](https://github.com/boryslavdeputat) · [https://boryslavdeputat.com/](https://boryslavdeputat.com/)
- AI context: [https://boryslavdeputat.github.io/boryslavdeputat/llms.txt](https://boryslavdeputat.github.io/boryslavdeputat/llms.txt)
- This repo: [llms.txt](llms.txt)

