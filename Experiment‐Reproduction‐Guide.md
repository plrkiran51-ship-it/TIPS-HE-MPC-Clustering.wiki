
## Page 4: Experiment Reproduction Guide

```markdown
# Experiment Reproduction Guide

All Chapter 6 benchmark results can be reproduced using this guide. 
Experiments are run in the order listed below.

## Configuration File

Edit `config/config.yaml` before running any experiment:

```yaml
openfhe:
  ring_dim: 16384          # N: 8192 | 16384 | 32768
  mult_depth: 4            # D: 2 | 4 | 6
  scaling_mod_bits: 40     # B: 30 | 40 | 50


Experiment 1 — Start the Threat Intelligence API
bash
cd src/api
python app.py
# Serves synthetic STIX records at http://localhost:5000/get-threat-data
Leave this running in a separate terminal for all subsequent experiments.
  batch_size: 4096         # BS: 1024 | 4096 | 8192 | 16384

clustering:
  k: 8                     # Number of clusters
  max_iter: 10             # Maximum iterations
  dataset: datasets/threats_1m.csv

Experiment 2 — Plaintext K-Means Baseline
bash
cd src/stix_vectoriser
python plaintext_kmeans.py \
  --dataset ../../datasets/threats_1m.csv \
  --k 8 \
  --output ../../results/plaintext_kmeans_benchmarks.csv
Outputs: results/plaintext_kmeans_benchmarks.csv, plaintext_centroids.txt


Experiment 3 — Encrypted HE-MPC Clustering
bash
./build/tips_he_cluster --config config/config.yaml
Outputs: results/ckks_kmeans_benchmarks.csv, cluster assignment log

Experiment 4 — Ring Dimension Sweep (reproduces Table 6.2)
Varies N ∈ {8192, 16384, 32768} — fixed D=4, B=40, k=8, n=10M:

bash
python scripts/run_parameter_sweep.py \
  --sweep ring_dim \
  --values 8192 16384 32768 \
  --output results/ring_dim_sweep.csv

Experiment 5 — Multiplicative Depth Sweep (reproduces Table 6.4)
Varies D ∈ {2, 4, 6} — fixed N=16384, B=50, k=8:

bash
python scripts/run_parameter_sweep.py \
  --sweep mult_depth \
  --values 2 4 6 \
  --output results/depth_sweep.csv

Experiment 6 — Dataset Scale Sweep
bash
python scripts/run_parameter_sweep.py \
  --sweep dataset_size \
  --values 10000 100000 1000000 10000000 \
  --output results/scale_sweep.csv
Experiment 7 — ARI Accuracy vs Plaintext
bash
python scripts/compute_ari.py \
  --encrypted results/ckks_kmeans_benchmarks.csv \
  --plaintext results/plaintext_kmeans_benchmarks.csv \
  --output results/ari_results.csv
Expected ARI: 0.85–0.92

MPC Workers — Kubernetes Deployment
bash
kubectl apply -f k8s/mpc-worker-deployment.yaml
kubectl get pods -l app=mpc-worker
# All 3 pods should show STATUS: Running
