---
name: verify-pqc
description: >-
  Deterministically verify source files, TLS/SSH/JWT/KMS configs, and dependency manifests for
  post-quantum cryptography (PQC) compliance using OpenPremise Assure's Lean 4.35.0 + Rust kernel.
  Use whenever auditing or upgrading code for ML-KEM, ML-DSA, SLH-DSA, hybrid TLS (X25519MLKEM768),
  or FIPS 203/204/205 readiness.
---

# Verify Post-Quantum Cryptography (PQC) with OpenPremise Assure

Use the `check_pqc` MCP tool on `openpremise-assure` to formally check source files and configs across 11 Lean-backed PQC packs (Go TLS, Rustls, OpenSSL 3.5, OpenSSH, Python `cryptography`, Node `tls`, Java JCA, Kubernetes, Envoy/NGINX, Terraform, and FIPS 203/204/205).

## Workflow

1. **Collect relevant files:** Read the user's TLS, SSH, KMS, JWT, Terraform, Kubernetes, or dependency files into a map of relative path -> UTF-8 content (never send secrets or private keys).
2. **Run `check_pqc`:** Call `check_pqc` with `files` (and optional `profile` defaulting to `pqc-all-boundaries`, optional plain-English `requirement`, and `floor: "general"`).
3. **Report the exact honest verdict:**
   - **`HOLDS`** or **`HOLDS under named premises`** — list the exact named premises and bounds returned by the tool.
   - **`DISPROVEN`** — show the exact offending file/line witness, apply the hybrid PQC fix (e.g., upgrading `tls.X25519` to `tls.X25519MLKEM768`), and re-run `check_pqc` to confirm the fix holds.
   - **`NOT ESTABLISHED`** — state the exact stopping gap returned by the tool without claiming the code passed.
