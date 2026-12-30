I lead engineering at [Bitewing](https://bitewing.ai) in New York. Everything linked here is independent personal work on LLM evaluation preflight checks, quantized weights, benchmarks, and public data audits, with interactive notes at [nabilazim.com](https://nabilazim.com).

### Tools & Dataset

- **[evalcheck](https://github.com/na-dev-12/evalcheck)** ([`v0.4.0`](https://github.com/na-dev-12/evalcheck/releases/tag/v0.4.0)) — Zero-dependency Python 3.10+ CLI and reusable GitHub Action (`uses: na-dev-12/evalcheck@v0.4.0`) for `lm-eval`, `OLMES`, `LightEval`, and CoT rollout logs. Catches silent task omissions, tie-break rank flips, leave-k-out instability, and truncation/extractor gaps ([live browser JSON auditor](https://nabilazim.com/checks.html#auditor)).
  ```sh
  # Audits bundled lm-eval fixture at v0.4.0 in a temp dir (exits 1: flags omitted task)
  (d=$(mktemp -d) && trap 'rm -rf "$d"' EXIT && \
   git clone -q -c advice.detachedHead=false --depth 1 --branch v0.4.0 \
     https://github.com/na-dev-12/evalcheck.git "$d" && \
   uvx --from "$d" evalcheck omissions \
     "$d/examples/fixtures/lm_eval_omission" --group demo_suite)
  ```
- **[quantcheck](https://github.com/na-dev-12/quantcheck)** ([`v0.4.0`](https://github.com/na-dev-12/quantcheck/releases/tag/v0.4.0)) — NumPy-only `safetensors` (multi-shard diffs) and `GGUF` (`IQ1_M` split scales) inspector and reusable GitHub Action (`uses: na-dev-12/quantcheck@v0.4.0`), plus optional offline trace gates and live Apple Silicon MLX / OpenAI-compatible HTTP gates. Static scans catch nonfinite GPTQ scales/biases (190,464 in one loadable `Qwen3-0.6B` build) and collapsed 4-bit groups (98,304 on local files); live MLX and trace/HTTP gates catch 8.16× higher forward KL vs. its quantized parent (`0.160475 → 1.308683` nats) and 30/64 leading no-thinking `<think>`/`</think>` leaks where WikiText-103 perplexity moved `8.1e-7` ([benchmark report](https://github.com/na-dev-12/quantcheck/blob/v0.4.0/docs/BENCHMARK_REPORT.md)).
  ```sh
  # Experimental HTTP Range scan: 507/704 float scale/bias/norm tensors (~37.5 MB,
  # 11% of shard; skips packed weights -> PASS_PARTIAL, exits 0 without --strict)
  uvx --from git+https://github.com/na-dev-12/quantcheck.git@v0.4.0 \
    quantcheck weights hf://mlx-community/Qwen3-0.6B-4bit/model.safetensors@73e3e38
  ```
- **[llm-eval-quant-regressions](https://huggingface.co/datasets/nabilbw/llm-eval-quant-regressions)** — Apache-2.0 Hugging Face dataset (8 configs, 4,933 rows, 5 synthetic binary fixtures; derived audit receipts only—no redistributed problem text, model prose, or pretrained weights) backing the CoT rollout, Global PIQA, and `Qwen3-0.6B`/GGUF quantization audits.

*Install from GitHub or run via `uvx --from git+...`—unrelated third-party packages hold the `evalcheck` and `quantcheck` names on PyPI.*

### Selected Notes

- [One bad zero: tracing BF16 partial-sum rounding in CUDA-GDB](https://nabilazim.com/zero.html) — CUDA-GDB register trace (`7 rows · BF16 R7 = 3700` vs. `8 rows · FP32 R16 = 00000000`) showing why 512 partial sums (`32 threads × 16 sums`) left a `2^-17` remainder and reproduced 378/378 `Qwen3-0.6B` next-token score lists across 151,936 logits.
- [Who's got the pink bag?: Metal 4-bit row alignment](https://nabilazim.com/pink.html) — A 4-byte weight offset restored all 81,311 shifted scores out of 151,936 logits across MLX's Metal 4-bit dispatch thresholds (`≥ 4` rows, `≥ 1,024` inputs, `≥ 512` outputs in multiples of 32, 16-byte alignment).
- [Global PIQA's omitted tasks (and all 4,656 two-task drops)](https://nabilazim.com/counted.html) — On the pinned 97-language pre-paper archive (`baber/global-piqa-evals` `4e5ffe9c`, 1.22M answers across 126 runs / 124 unique models), restoring two silently dropped languages flipped 37 byte-normalized (`acc_bytes`) pairwise rankings across 126 runs (36 across 124 deduplicated models; 0/37 cleared paired `p < 0.05`; 4,200 of 4,656 two-task drops flip more on the 126-run table; independently fixed by EleutherAI in `lm-eval` PR `#3549`).
- [46 of 82 from Row 18: auditing 5,840 CoT rollouts](https://nabilazim.com/rollouts.html) — On `open-r1/details-open-r1_OpenR1-Distill-7B` (`672f46da`; 1,920 AIME-25, 1,920 AIME-24, 2,000 unscored MATH-500), AIME-25 Row 18 (57/64 post-`</think>` `\boxed{106}` vs. 11/64 archived, `max_total_tokens=15,327`, 0 cap hits) drove 46/82 (56.1%) of AIME-25's +4.27 pp (paired SE 2.50 pp) extractor shift; across all three splits, 111 rollouts hit the 32,768-token cap with prompt-truncation flag `0` (including AIME-24 Row 7, credited 64/64 despite one unboxed 32,768-token loop).
- [CPU vs. Metal 4-bit MLX quantization divergence](https://nabilazim.com/conversion.html) — Tie-rounding (`ties-to-even` on CPU vs. `ties-away-from-zero` on Metal) diverged across 197 quantized `Qwen3-0.6B` matrices on 1,271,784 / 595,984,384 (0.21%) four-bit codes—and 1,319,596 (0.22%) decoded weights once group-scale ties are included—flipping 9/378 greedy, no-thinking replies on the same GPU.
- [234 of 235 Citi Field last-out pitches](https://nabilazim.com/lastout.html) — Every pitch the Mets faced at Citi Field trailing with two outs in the 9th+ across 2025 (0/191 in wins across 32 last-out games) and 2026 (1/235 in a win across 45 last-out games — a 79.5 mph Yankees curveball), cross-verified across MLB StatsAPI and Baseball Savant.

### Open Upstream Work

Ten evaluation and training proposals are profiled at [nabilazim.com/open.html](https://nabilazim.com/open.html) (0 of 10 merged yet)—covering stale shuffle-cache reuse (`OLMo-core`), multi-worker gather scrambling and cached `--recompute-metrics` replay (`OLMES` ×2; `#74` still has an open two-question cache-size edge case), bare-dict `0.0` RLVR reward collapse (`Open-Instruct`), and lazy repair-model lookup ([allenai/asta-bench#178](https://github.com/allenai/asta-bench/pull/178)), plus fixes in `LightEval`, `Nanotron`, `EvalScope`, `VLMEvalKit`, and `pretrain-index` (with all live open external PRs viewable signed out on [GitHub search](https://github.com/search?q=is%3Apr+is%3Aopen+author%3Ana-dev-12+-user%3Ana-dev-12+is%3Apublic&type=pullrequests)).

Public issue reports include [LitData #1056](https://github.com/Lightning-AI/litData/issues/1056) (`WindowShuffle` zero-batch rank drop under `drop_last=True`), where external contributor `@yunhemiao` reproduced the failure in open fix PR [#1058](https://github.com/Lightning-AI/litData/pull/1058) and updated it after a v1 restart check.

*Workflow: I set the questions, falsification checks, and review bar and use AI coding assistants for investigation, test runs, and drafting ([how I work](https://nabilazim.com/#work)).*
