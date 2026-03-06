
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
  batch_size: 4096         # BS: 1024 | 4096 | 8192 | 16384

clustering:
  k: 8                     # Number of clusters
  max_iter: 10             # Maximum iterations
  dataset: datasets/threats_1m.csv
