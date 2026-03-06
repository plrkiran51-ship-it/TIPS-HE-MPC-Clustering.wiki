
***

## Page 2: Project Overview


```markdown
# Project Overview

## What is TIPS-HECluster?

TIPS-HECluster enables multiple organisations to collaboratively cluster 
cyber threat intelligence (CTI) data encoded as STIX indicators — without 
exposing raw threat records to any party. It is the secure analytics layer 
of the TIPS platform, extending the Hyperledger Fabric ledger (Chapter 4) 
with a computation layer that operates entirely on encrypted data.

## The Problem It Solves

Sharing raw threat indicators (IP addresses, attack types, severity scores) 
enables collaborative cyber defence but exposes sensitive operational data. 
TIPS-HECluster resolves this tension: organisations identify threat patterns 
collaboratively while raw STIX records remain encrypted throughout.

## End-to-End Pipeline

STIX Feed → Vectorise (4D) → CKKS Encrypt → HE Distance Computation
(Flask API) Algorithm 3 OpenFHE Squared Euclidean

HE Distances → MPC ArgMin → Cluster Assignment → Centroid Update
(Kubernetes, (label only (plaintext,
semi-honest) revealed) re-encrypted)
↑
Repeat 10 iterations


## STIX 4D Feature Vector

Each threat record maps to a fixed 4D vector `v = (s, c, a, t)`:

| Dimension | Attribute | Encoding | Range |
|-----------|-----------|----------|-------|
| `s` | Threat severity | Normalised from MITRE ATT&CK (0–100) | [0, 1] |
| `c` | Country/location | Scalar `CountryEmbed` dictionary | [0.1, 0.9] |
| `a` | Attack type | Ordinal: DDoS→0.1, Phishing→0.3, Ransomware→0.7 | [0.1, 0.9] |
| `t` | Timestamp | Normalised over 30-day window | [0, 1] |

The fixed 4D representation satisfies CKKS packing constraints (1024 vectors 
per ciphertext) and avoids the dimension explosion of one-hot encoding.

## Why Hybrid HE-MPC?

| Approach | Problem |
|----------|---------|
| Pure HE | Cannot compute `argmin` (comparison) efficiently — depth explosion |
| Pure MPC | 4× slower for distance computation than CKKS batching |
| **HE-MPC hybrid** | CKKS handles encrypted distances; MPC handles `argmin` only |

## Experimental Evolution

| Phase | Technology | Scale | Outcome |
|-------|-----------|-------|---------|
| 1 — Ch.4 | Hyperledger Fabric | Key exchange only | No computation on ciphertexts |
| 2 — Baseline | SEAL / Paillier | 1M records | Depth overflow at 5 iterations |
| 3 — OpenFHE | CKKS batching | 10M distances | Argmin gap — no full k-means |
| 4 — **This repo** | **HE-MPC hybrid** | **10M full k-means** | ARI 0.85–0.92, 4× faster than pure MPC |

## Novel Contributions

1. First STIX-to-4D encoding tailored to CKKS packing for threat intelligence
2. Hybrid design: CKKS distances + MPC argmin avoids depth explosion
3. GDPR/RTBF-compliant: only cluster labels revealed, raw features stay encrypted
4. Validated at scale: 10K to 10M STIX records

## Research Question Addressed

**RQ3** — How can secure infrastructure enable accuracy-preserving, 
privacy-compliant analytics on encrypted threat data at scale?
