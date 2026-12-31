# Nabil Azim

Co-founder and CTO at [Bitewing](https://bitewing.ai/) in New York, where we build dental reimbursement intelligence. I studied neuroscience at Columbia, play violin, and still root for the Mets.

Outside of work, I build open-source checks for LLM evaluations, quantized weights, chat templates, JSON/MCP schemas, LoRA adapters, KV caches, and diffusion workflows ([quantcheck](https://github.com/na-dev-12/quantcheck), [evalcheck](https://github.com/na-dev-12/evalcheck), [templatecheck](https://github.com/na-dev-12/templatecheck), [schemalint](https://github.com/na-dev-12/schemalint), [loracheck](https://github.com/na-dev-12/loracheck), [prefixcheck](https://github.com/na-dev-12/prefixcheck), [diffuselint](https://github.com/na-dev-12/diffuselint)), plus a [browser weight inspector](https://huggingface.co/spaces/na-dev-12/quantcheck-inspector) and interactive notes at [nabilazim.com](https://nabilazim.com/).

I flipped two bits in a copy of a Qwen model. `ggml` caught the NaN, while my own checker [skipped 884,736 scales](https://github.com/na-dev-12/quantcheck/pull/1). That led to auditing [5.19 billion Hub weight scales](https://huggingface.co/datasets/na-dev-12/hub-quant-integrity-registry) across 33 repositories (later expanded to 28.68 billion scales across 35 frontier models in `quantcheck v0.7.0`, with a column called `scanner_blind_spot`) and catching an `+80.5%` Apple Silicon KV-cache memory spike that drops `52.2%` with one flag ([192-run benchmark](https://huggingface.co/datasets/na-dev-12/mlx-kv-quant-recall-bench), [write-up](https://nabilazim.com/frontier-weights.html)).

On an AIME problem, [57 of 64 model answers boxed `106`](https://nabilazim.com/rollouts.html#four), yet an archived build of LightEval passed 11. Flipping argument order raised that to 15, and `$1+1=106$` passed too. The same habit (never turning a missing field into a silent zero) is written up in [Unknown is never zero](https://nabilazim.com/unknown-is-never-zero.html).

For fun, I check raw logs outside ML too: [234 of the 235 pitches](https://nabilazim.com/lastout.html) the Mets saw down to their last out at Citi Field in 2026 came in losses (the Yankees gave us the other one), [324 games of Mets leverage](https://nabilazim.com/mets-leverage.html), [5,760 simulated coffee walks](https://nabilazim.com/slosh.html) showing why a wider 93 mm mug spills less than an 86 mm mug, [violin acoustics](https://nabilazim.com/violin-physics.html), and [cast-iron cooking physics](https://nabilazim.com/pan-physics.html).

Merged fixed-point cast getters into [APyTypes](https://github.com/apytypes/apytypes/pull/1117).

[nabilazim.com](https://nabilazim.com/) · [@justnabil](https://x.com/justnabil) · [Hugging Face](https://huggingface.co/na-dev-12)
