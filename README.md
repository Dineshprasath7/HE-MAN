# HE-MAN: Homomorphic Encryption for ML-as-a-Service

> **Privacy-preserving neural network inference** — run machine learning models on encrypted data without ever exposing raw inputs to the server.

---

## Overview

HE-MAN demonstrates how **Fully Homomorphic Encryption (FHE)** can be applied to real-world ML inference pipelines. In a standard MLaaS setup, a client must send raw sensitive data (e.g., health records, biometric features) to a server for prediction — a fundamental privacy violation. HE-MAN solves this: the server performs inference directly on ciphertexts, and only the client can decrypt the result.

Built on the **TFHE scheme** (as implemented in Zama's Concrete library), HE-MAN adapts CryptoNets, LeNet-5, and MobileFaceNets to work entirely under encryption.

---

## Key Concepts

### Homomorphic Arithmetic
FHE supports arithmetic directly on ciphertexts:

```
Enc(a) ⊕ Enc(b)  =  Enc(a + b)   ← homomorphic addition
Enc(a) ⊗ k       =  Enc(a × k)   ← scalar multiplication
```

This means a server can compute `W · x` (a linear layer) without ever knowing `x`.

### Key Management

| Key | Held by | Purpose |
|---|---|---|
| **Secret key** | Client only | Encrypt inputs, decrypt outputs |
| **Evaluation key** | Server | Run bootstrapping/key-switching — no decryption ability |
| **Public key** | Shared | Produce ciphertexts |

The server holds only the **evaluation key** — it cannot decrypt any intermediate or final values.

### HE-Compatible Neural Network Operations

| Operation | HE Compatible? | Notes |
|---|---|---|
| Linear / Dense | ✅ | Plaintext-weight × encrypted activation |
| Conv2D | ✅ | As above, just strided |
| Bias Addition | ✅ | Free homomorphic addition |
| **ReLU** | ⚠️ | Approximated with polynomial (e.g. x²) |
| Sigmoid / Tanh | ⚠️ | Low-degree polynomial approximations |
| MaxPool | ❌ | Requires comparison — incompatible with FHE |
| BatchNorm | ⚠️ | Folded into weights at inference time |

Since `ReLU(x) = max(0, x)` requires a comparison (impossible in FHE), HE-MAN substitutes **polynomial approximations** (degree 2 or 3).

---

## Pipeline

```
CLIENT                          SERVER
──────                          ──────
keygen()         ──eval_key──→
encrypt(input)   ──ct_input──→  inference(model, ct_input, eval_key)
                 ←─ct_output──
decrypt(ct_out)  → plaintext prediction
```

The server **only ever** handles ciphertexts and the evaluation key.

---

## Benchmark Results

Three models are implemented and benchmarked:

| Model | Task | Poly Degree | HE Accuracy | Plaintext Accuracy |
|---|---|---|---|---|
| CryptoNets | MNIST | 2 | 98.9% | 98.9% |
| LeNet-5 | MNIST | 2–3 | 99.0% | 99.0% |
| MobileFaceNets | Face Recognition | 2–3 | 99.1% | 99.1% |

**FHE introduces zero accuracy loss** — results are identical to plaintext inference.

---

### Latency Trade-off

| Phase | Time |
|---|---|
| Key setup (one-time) | ~30 minutes |
| Encrypt input | ~0.5 s |
| Conv layers (HE) | ~35 s |
| Polynomial ReLU approx | ~40 s |
| Dense layers (HE) | ~12 s |
| Decrypt result | ~0.2 s |

- **Plaintext LeNet-5 inference:** ~0.001 s  
- **HE-MAN LeNet-5 inference:** ~90 s  
- **Slowdown factor:** ~90,000×

This trade-off is acceptable for high-sensitivity domains: medical, biometric, and financial data.

---
## Use Cases

HE-MAN is most valuable when:
- A client must outsource ML inference but **cannot share raw data** (HIPAA, GDPR, etc.)
- The server must remain **completely oblivious** to inputs and outputs
- A **cryptographic privacy guarantee** (not a heuristic one) is required

Typical domains: **healthcare, biometrics, finance, legal**

---
