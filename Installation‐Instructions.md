# Installation Instructions

## System Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| RAM | 16 GB | 32 GB |
| CPU | 4 cores | 8+ cores |
| OS | macOS 12+ / Ubuntu 20.04+ | Apple M1/M2 or Linux |
| Disk | 10 GB free | 20 GB free |

## Dependencies

| Dependency | Version | Purpose |
|-----------|---------|---------|
| [OpenFHE](https://github.com/openfheorg/openfhe-development) | ≥ 1.1.0 | CKKS and BGV schemes |
| CMake | ≥ 3.16 | C++ build system |
| GCC / Clang | ≥ 11 | C++17 required |
| yaml-cpp | ≥ 0.7.0 | Runtime config loading |
| Python | ≥ 3.9 | STIX vectoriser and API |
| Docker | ≥ 20.x | MPC worker containers |
| Kubernetes | ≥ 1.24 | MPC worker orchestration |

---

## Step 1 — Clone the Repository

```bash
git clone https://github.com/plrkiran51-ship-it/TIPS-HE-MPC-Clustering.git
cd TIPS-HE-MPC-Clustering
git checkout HE
