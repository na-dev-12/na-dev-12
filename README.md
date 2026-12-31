# Nabil Azim

I’m co-founder and CTO at [Bitewing](https://bitewing.ai/) in New York, where I also studied neuroscience and statistics at Columbia. Our software helps dental groups check insurance payments against their contracts and fee schedules, with every number tied back to its source. I dig into Partition and post-1947 South Asian history, play violin, and cook desi food, which is how a fingerboard and a cast-iron pan ended up in my code.

Outside of work, I build open-source checks for silent bugs in ML systems and publish interactive labs at [nabilazim.com](https://nabilazim.com/). One early reality check: I flipped two bits in a local Qwen model. `ggml` caught the NaN, while my own checker [skipped 884,736 scales](https://github.com/na-dev-12/quantcheck/pull/1).

### Selected audits

- **Quantized weights:** Audited [5.19 billion scales](https://huggingface.co/datasets/na-dev-12/hub-quant-integrity-registry) across 33 Hugging Face repos (logging float-scanner misses under `scanner_blind_spot`), then expanded to 28.68 billion scales across 35 public repos in [`quantcheck v0.7.0`](https://github.com/na-dev-12/quantcheck/releases/tag/v0.7.0), plus a [browser weight inspector](https://huggingface.co/spaces/na-dev-12/quantcheck-inspector).
- **Apple silicon memory & `float32`:** Traced why 8-bit MLX KV-cache quantization at 32K context spiked peak RAM by 80.5% (7.75 GB to 13.99 GB) until setting `prefill_step_size=256` cut it 52.2% to 6.68 GB ([192-run benchmark](https://huggingface.co/datasets/na-dev-12/mlx-kv-quant-recall-bench), [write-up](https://nabilazim.com/frontier-weights.html)), plus [38 of 86 Metal `float32` diffusion steps](https://nabilazim.com/m5-max-numerics.html) escaping bounds.
- **Language, evals & mirages:** Measured why South Asian scripts pay up to 4.40× more tokens than English across five frontier models ([Same word, four times the rent](https://nabilazim.com/mother-tongue-tax.html))—expanding up to 8.98× across 12 languages and 9 tokenizers in the companion [Hugging Face dataset](https://huggingface.co/datasets/na-dev-12/south-asian-tokenizer-audit) and [interactive Space](https://huggingface.co/spaces/na-dev-12/south-asian-tokenizer-lab)—built a 60-second blind test of [six AI mirages](https://nabilazim.com/six-mirages.html), caught an archived LightEval build passing 11 of [57 right answers](https://nabilazim.com/rollouts.html#four) (`15` after flipping argument order, plus `1 + 1 = 106`), and wrote up why missing fields can never default to zero ([Unknown is never zero](https://nabilazim.com/unknown-is-never-zero.html)).
- **Upstream:** Contributed fixed-point quantization and overflow mode getters merged into [APyTypes (#1117)](https://github.com/apytypes/apytypes/pull/1117).

### Open-source tools

- **Weights & adapters:** [quantcheck](https://github.com/na-dev-12/quantcheck) · [loracheck](https://github.com/na-dev-12/loracheck)
- **Evals, schemas, serving & diffusion:** [evalcheck](https://github.com/na-dev-12/evalcheck) · [templatecheck](https://github.com/na-dev-12/templatecheck) · [schemalint](https://github.com/na-dev-12/schemalint) · [prefixcheck](https://github.com/na-dev-12/prefixcheck) · [diffuselint](https://github.com/na-dev-12/diffuselint)
- **Playgrounds:** [diamond-lab](https://github.com/na-dev-12/diamond-lab) (MLB Markov & Statcast) · [slosh-lab](https://github.com/na-dev-12/slosh-lab) (3D coffee-slosh simulator)

### Outside ML

- **Mets play-by-play:** [234 of the 235 pitches](https://nabilazim.com/lastout.html) the Mets saw down to their last out at Citi Field in 2026 came in losses (the Yankees gave us the other one), plus [324 Mets games](https://nabilazim.com/mets-leverage.html) showing the bullpen wasn’t what broke 2026.
- **Coffee, violin & kitchen:** [5,760 simulated coffee walks](https://nabilazim.com/slosh.html) showing why a wider 93 mm mug spills less than an 86 mm mug, a [328 mm violin fingerboard lab](https://nabilazim.com/violin-physics.html), [desi kitchen physics](https://nabilazim.com/mughlai-kitchen.html) (sealed biryani steam, six-hour nihari & 1,100°F seekh charcoal), and [cast-iron pan physics](https://nabilazim.com/pan-physics.html) tying French onion soup and *bhunaai* to the same 212°F boiling clamp.

[nabilazim.com](https://nabilazim.com/) · [@justnabil](https://x.com/justnabil) · [Hugging Face](https://huggingface.co/na-dev-12)
