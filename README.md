# 🔒 Secure Edge AI - Intrusion Detection with TinyTCN + QAT

Real-time network flow classification with **TinyTCN**, **Quantization-Aware Training**,  
and **FastAPI** deployment for edge devices.

## 📂 Project Structure
```bash
app/          # Core code (API, features, models, metrics, utils)
bench/        # Benchmarking scripts (p50/p95/p99 latency)
configs/      # Experiment & model configs
data/         # Dataset (gitignored raw files)
deploy/       # Model artifacts & Dockerfile
scripts/      # Preprocessing & training
tests/        # Unit tests
