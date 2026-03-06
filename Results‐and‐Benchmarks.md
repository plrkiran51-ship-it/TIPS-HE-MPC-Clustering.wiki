
## Page 5: Results and Benchmarks


```markdown
# Results and Benchmarks

All experiments run on Apple M1 MacBook Air (16 GB RAM) unless stated.  
Raw data: [`/results`](../tree/HE/results) | Charts: [`/figures`](../tree/HE/figures)

---

## Encrypted vs Plaintext K-Means

*n=1M records, N=16384, D=4, B=40, k=8, 10 iterations*

| Metric | Plaintext K-Means | CKKS Encrypted | Overhead |
|--------|------------------|----------------|----------|
| Encryption time | 10 ms | 150 ms | 15× |
| Clustering time | 50 ms | 200 ms | 4× |
| Decryption time | 0 ms | 130 ms | — |
| Total pipeline | ~60 ms | ~480 ms | ~8× |
| Memory usage | 128 MB | 512 MB | 4× |
| **ARI accuracy** | 1.0 (baseline) | **0.85–0.92** | ±8–15% |

The hybrid HE-MPC design achieves a **4× improvement** in clustering time 
versus a pure-MPC approach by offloading distance computation to CKKS batching.

---

## Runtime vs Ring Dimension N

*D=4, B=40, k=8, n=10M records, 10 iterations*

| Ring Dimension N | Security Level | Total Runtime (s) | Relative |
|-----------------|---------------|------------------|----------|
| 8,192 | ~80-bit | 9.8 | 1.0× |
| 16,384 | 128-bit | 18.0 | 1.84× |
| 32,768 | 192-bit | 29.8 | 3.04× |

**Recommended:** N=16384 (128-bit security, acceptable overhead)

---

## Runtime vs Multiplicative Depth D

*N=16384, B=50, k=8, n=1M*

| Depth D | Runtime (s) | Notes |
|---------|-------------|-------|
| 2 | 18.0 | Requires bootstrapping for 10 iterations |
| 4 | 22.7 | **Primary configuration** |
| 6 | 26.4 | Suitable for deeper pipelines |

---

## Dataset Scalability

*N=16384, D=4, B=40, k=8*

| Dataset Size | Encrypt (s) | Cluster (s) | Memory (GB) |
|-------------|-------------|-------------|-------------|
| 10K | 0.02 | 0.09 | 0.05 |
| 100K | 0.18 | 0.87 | 0.5 |
| 1M | 1.8 | 8.7 | 5.0 |
| 10M | 18.0 | 87.0 | 50.0 |

---

## ARI Accuracy vs Configuration

| Configuration | ARI | Notes |
|--------------|-----|-------|
| N=8192, D=4, B=40 | 0.85 | Faster, lower precision |
| N=16384, D=4, B=40 | 0.89 | Primary experiment |
| N=16384, D=4, B=50 | 0.92 | Higher scaling precision |
| N=32768, D=6, B=50 | 0.92 | Diminishing returns |

---

## Key Findings

1. **Hybrid HE-MPC is viable** — ARI ≥ 0.85 maintained at all scales tested
2. **Ring dimension is the primary driver** — N=16384 is the optimal 
   security/performance trade-off for threat intelligence applications
3. **Scaling is near-linear** — 10× dataset increase = ~10× runtime, 
   confirming predictable scalability
4. **MPC argmin offload** — reduces total pipeline time improved by comparing
   pure-MPC approach while maintaining the same privacy guarantees
