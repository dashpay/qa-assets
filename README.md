# Dash QA Assets

Coverage-minimized fuzz testing seed corpora for [dashpay/dash](https://github.com/dashpay/dash).

## Structure

- `fuzz_corpora/<target_name>/` — Minimized, crash-free seed corpora organized by fuzz target name (matching `bitcoin-core/qa-assets` layout).

## Summary

- **Targets**: 145 Dash-specific and Dash-extended fuzz targets (all inherited Bitcoin Core targets continue to use `bitcoin-core/qa-assets/fuzz_corpora/`).
- **Inputs**: 39,605 minimized inputs (~21 MiB total, down from ~156 MiB of duplicated unminimized corpora across `fuzz/corpora/` and `fuzz_seed_corpus/`).
- **Verification**: Every target corpus is minimized via libFuzzer `-merge=1` and verified crash-free under Clang ASan + UBSan + IntegerSanitizer + Float-Divide-By-Zero.

## Usage

```bash
# Replay a single target against its corpus
FUZZ=evo_snapshot_decode ./build/src/test/fuzz/fuzz -runs=0 fuzz_corpora/evo_snapshot_decode/

# Replay all targets via the Dash Core fuzz runner
python3 contrib/fuzz/fuzz_expand.py \
  --fuzz-bin ./build/src/test/fuzz/fuzz \
  --seed-dir /path/to/qa-assets/fuzz_corpora \
  --crash-dir /tmp/fuzz-crashes \
  --mode replay
```
