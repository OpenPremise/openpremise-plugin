---
name: verify-code
description: >-
  Deterministically verify application security and infrastructure requirements (PostgreSQL, MySQL,
  HTTP, Flask, Django, FastAPI, Python stdlib, Express, Next.js App Router) against plain-English
  requirements using OpenPremise Assure's Lean 4.35.0 + Rust kernel.
---

# Verify Code & Infrastructure Requirements with OpenPremise Assure

Use `list_profiles` and `check_code` on `openpremise-assure` to check source code and configs against plain-English `requirements.md` with zero LLM in the verdict loop.

## Workflow

1. **Discover available profiles:** Call `list_profiles` to inspect supported core verification profiles (`postgresql-declared-model`, `python-auth-declared-model`, `express-auth-declared-model`, `nextjs-auth-declared-model`, etc.) and input bounds.
2. **Run `check_code`:** Call `check_code` with `profile`, `files` (relative path -> UTF-8 text; never include secrets or `.env` files), and optional `requirements_md`.
3. **Report the exact verdict honestly:**
   - **`HOLDS`** / **`HOLDS under named premises`** — report the verdict along with any named assumptions.
   - **`DISPROVEN`** — present the concrete witness, patch the offending code, and re-verify.
   - **`NOT ESTABLISHED`** — surface the exact stopping gap and what evidence would close it.
