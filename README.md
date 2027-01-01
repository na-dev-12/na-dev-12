# Nabil Azim

I'm co-founder and CTO at [Bitewing](https://bitewing.ai/) in New York.

## A bug in my own checker

I flipped two bits in a copy of a Qwen model file. One value became `NaN`. `ggml` caught it. [quantcheck](https://github.com/na-dev-12/quantcheck) printed `PASS`.

In that file, each `IQ1_M` scale was split into four pieces. My code recognized all 90 `IQ1_M` tensors but skipped the 884,736 scales in them. [After the fix](https://github.com/na-dev-12/quantcheck/pull/1), the original passed and the copy failed.

The [first audit](https://huggingface.co/datasets/na-dev-12/hub-quant-integrity-registry) covered 5.19 billion scales across 33 repos. I expanded that to 28.68 billion across 35 repos in [v0.7.0](https://github.com/na-dev-12/quantcheck/releases/tag/v0.7.0). [Explore the results](https://huggingface.co/spaces/na-dev-12/quantcheck-inspector).

## Other things I've checked

- [Memory on my Mac](https://nabilazim.com/frontier-weights.html). On the same prompt, switching from a 16-bit KV cache to 8 bits raised peak MLX memory from 7.75 GB to 13.99 GB. With 256-token chunks it fell to 6.68 GB. [All 192 runs](https://huggingface.co/datasets/na-dev-12/mlx-kv-quant-recall-bench).
- [Grading](https://nabilazim.com/rollouts.html#four). An archived version of LightEval gave credit for 11 of 57 correct answers. With the answer key first, it gave credit for 15. It also accepted `1 + 1 = 106`.
- [Tokenization](https://huggingface.co/spaces/na-dev-12/south-asian-tokenizer-lab). Across 488 Belebele passages, Malayalam took 8.98 times as many tokens as English on Llama 3.3 70B and 1.83 times as many on Gemma 4 26B. [Data](https://huggingface.co/datasets/na-dev-12/south-asian-tokenizer-audit).

## Code

- Weights and adapters · [quantcheck](https://github.com/na-dev-12/quantcheck) · [loracheck](https://github.com/na-dev-12/loracheck)
- Grading and input formats · [evalcheck](https://github.com/na-dev-12/evalcheck) · [templatecheck](https://github.com/na-dev-12/templatecheck) · [schemalint](https://github.com/na-dev-12/schemalint)
- Serving and diffusion · [prefixcheck](https://github.com/na-dev-12/prefixcheck) · [diffuselint](https://github.com/na-dev-12/diffuselint)
- Added getters for fixed-point quantization and overflow modes in [APyTypes](https://github.com/apytypes/apytypes/pull/1117).

## Outside ML

I'm a lifelong Mets fan. [diamond-lab](https://github.com/na-dev-12/diamond-lab) lets you replay pitches. [Here's the one I'd start with](https://nabilazim.com/lastout.html).

I play [violin](https://nabilazim.com/violin-physics.html), cook [desi food](https://nabilazim.com/mughlai-kitchen.html), and read about Partition and post-1947 South Asian history. I also [simulated 5,760 walks with coffee](https://nabilazim.com/slosh.html) ([code](https://github.com/na-dev-12/slosh-lab)).

[nabilazim.com](https://nabilazim.com/) · [Hugging Face](https://huggingface.co/na-dev-12) · [@justnabil](https://x.com/justnabil) · [LinkedIn](https://www.linkedin.com/in/nabilazim/)
