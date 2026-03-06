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

##  Step 2 — Install OpenFHE
git clone https://github.com/openfheorg/openfhe-development.git
cd openfhe-development
mkdir build && cd build
cmake .. -DBUILD_EXTRAS=ON -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
sudo make install
cd ../..

Verify: ls /usr/local/lib | grep OpenFHE

## Step 3 — Install yaml-cpp
brew install yaml-cpp

## Step 4 — Build the HE Pipeline
mkdir build && cd build
cmake .. -DOpenFHE_DIR=/usr/local/lib/cmake/OpenFHE
make -j$(nproc)

##Step 4 — Build the HE Pipeline
mkdir build && cd build
cmake .. -DOpenFHE_DIR=/usr/local/lib/cmake/OpenFHE
make -j$(nproc)

Expected: ./build/tips_he_cluster binary created.

##Step 5 — Python Dependencies

pip install -r requirements.txt

## Step 6 — Docker (MPC Workers)
docker build -t tips-mpc-worker:latest .

##Troubleshooting examples
If error persists OpenFHE not found by CMake:
export OpenFHE_DIR=/usr/local/lib/cmake/OpenFHE
cmake .. -DOpenFHE_DIR=$OpenFHE_DIR

Port conflict on Flask API:
Edit src/api/app.py and change port=5000 to port=5001

Apple M1 — OpenFHE build fails:
cmake .. -DBUILD_EXTRAS=ON -DCMAKE_OSX_ARCHITECTURES=arm64
