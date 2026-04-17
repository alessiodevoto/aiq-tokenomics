# Tokenomics report (cost and profiling)

After a successful `nat eval` run, NAT writes profiling artifacts into **`eval.general.output_dir`** (the `aggregated_results_*` folder when using `scripts/run_workflow_save_per_item.sh`).

## What you get from the eval

| File | Purpose |
|------|---------|
| `all_requests_profiler_traces.json` | Per-query traces (LLM/tool calls, tokens, timestamps) |
| `standardized_data_all.csv` | Same data in CSV form + NAT metrics (optional enrichment for the HTML report) |

**Dependency:** The eval config’s `eval.general.profiler` block requires **`nvidia-nat-profiler`** (included via `nvidia-nat[...,profiler]` in the project’s `pyproject.toml`). Run `uv sync` if imports fail at the end of eval.

## Generate the HTML tokenomics report

From the **repository root** (`aiq`), replace `aggregated_results_YYYYMMDD_HHMMSS` with your run folder:

```bash
PYTHONPATH=src python -m aiq_agent.tokenomics.report \
  --trace frontends/benchmarks/deepresearch_bench_II/aggregated_results_YYYYMMDD_HHMMSS/all_requests_profiler_traces.json \
  --config frontends/benchmarks/deepresearch_bench/configs/config_tokenomics_pricing.yml \
  --output frontends/benchmarks/deepresearch_bench_II/aggregated_results_YYYYMMDD_HHMMSS/tokenomics_report.html
```

Open **`tokenomics_report.html`** in a browser (self-contained; no server).

- **`--config`:** Pricing YAML for models and tools. Adjust keys/rates to match your providers. You can copy that file and point `--config` at your copy.
- **`--output`:** Optional; if omitted, the module picks a path next to the trace or from `eval.general.output_dir` in the pricing config.

## More detail

Full profiler and pricing documentation: `docs/source/profiling/index.md` (Sphinx docs) or the same content under the docs build.
