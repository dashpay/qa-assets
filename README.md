# Dash QA Assets

Fuzz testing seed corpora for [dashpay/dash](https://github.com/dashpay/dash).

## Structure

- `fuzz_seed_corpus/` — Seed corpus inputs organized by fuzz target name

## Corpus Sources

- **VM continuous fuzzing** — libFuzzer-generated inputs from ~34h of continuous fuzzing on aarch64-linux
- **Mainnet chain extraction** — Real serialized data extracted from a fully synced Dash mainnet node via `contrib/fuzz/seed_corpus_from_chain.py`

## Usage

```bash
# Run a fuzz target with this corpus
./src/test/fuzz/fuzz_target_name fuzz_seed_corpus/target_name/
```

## Stats

- 16,779 corpus inputs across 97 target directories
- Chain data extracted from block 2429744 (1,000 blocks scanned)
- Includes: blocks, transactions, ProRegTx, CbTx, asset lock/unlock, governance objects, CoinJoin messages, BLS operations, LLMQ messages, masternode data
