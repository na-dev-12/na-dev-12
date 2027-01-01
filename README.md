# Nabil Azim

I'm co-founder and CTO at [Bitewing](https://bitewing.ai/) in New York.

## A bug in my own checker

I flipped two bits in a copy of a Qwen model file. One value became `NaN`. `ggml` caught it. [quantcheck](https://github.com/na-dev-12/quantcheck) printed `PASS`.

In that quantized format (`IQ1_M`), each scale is packed into four pieces. My code recognized all 90 tensors but skipped the 884,736 scales inside them. [After the fix](https://github.com/na-dev-12/quantcheck/pull/1), the original passed and the copy failed.

The [first audit](https://huggingface.co/datasets/na-dev-12/hub-quant-integrity-registry) covered 5.19 billion scales across 33 repos. I expanded that to 28.68 billion across 35 repos in [v0.7.0](https://github.com/na-dev-12/quantcheck/releases/tag/v0.7.0). [Explore the results](https://huggingface.co/spaces/na-dev-12/quantcheck-inspector).

## Other things I've checked

- [Memory on my Mac](https://nabilazim.com/frontier-weights.html). Does 8-bit MLX KV-cache compression actually shrink 32K peak memory, or does prefill chunking decide? Try the scope or inspect [all 192 runs](https://huggingface.co/datasets/na-dev-12/mlx-kv-quant-recall-bench).
- [Grading](https://nabilazim.com/rollouts.html#four). On one AIME-25 problem (64 responses), replaying an archived LightEval grader credited 11 of 57 boxed `106` answers—or 15 when swapping the two inputs. In a separate synthetic grader control, the same scorer accepted `1+1=106` in either order, while dollar-delimited `$1+1=106$` depended on argument order.
- [Tokenization](https://huggingface.co/spaces/na-dev-12/south-asian-tokenizer-lab). Across 488 Belebele passages, Malayalam took 8.98 times as many tokens as English on Llama 3.3 70B versus 1.83 times on Gemma 4 26B ([lab](https://nabilazim.com/mother-tongue-tax.html) · [data](https://huggingface.co/datasets/na-dev-12/south-asian-tokenizer-audit)).

## Code

- Weights and adapters · [quantcheck](https://github.com/na-dev-12/quantcheck) · [loracheck](https://github.com/na-dev-12/loracheck)
- Grading and input formats · [evalcheck](https://github.com/na-dev-12/evalcheck) · [templatecheck](https://github.com/na-dev-12/templatecheck) · [schemalint](https://github.com/na-dev-12/schemalint)
- Serving and diffusion · [prefixcheck](https://github.com/na-dev-12/prefixcheck) · [diffuselint](https://github.com/na-dev-12/diffuselint)
- Added getters for fixed-point quantization and overflow modes in [APyTypes](https://github.com/apytypes/apytypes/pull/1117).

## Outside ML

I'm a lifelong Mets fan. [diamond-lab](https://github.com/na-dev-12/diamond-lab) lets you replay pitches. [Here's the one I'd start with](https://nabilazim.com/lastout.html).

I play [violin](https://nabilazim.com/violin-physics.html), cook [desi food](https://nabilazim.com/mughlai-kitchen.html), and read South Asian history. I also [simulated 5,760 walks with coffee](https://nabilazim.com/slosh.html) and ran a [100-seed replication on two mug widths](https://nabilazim.com/slosh.html#method) (86 mm vs. 93 mm): raising rim headroom (10 → 14 mm) beat changing between those two widths in all 100 seeds ([slosh-lab](https://github.com/na-dev-12/slosh-lab)).

[nabilazim.com](https://nabilazim.com/) · [Hugging Face](https://huggingface.co/na-dev-12) · [@justnabil](https://x.com/justnabil) · [LinkedIn](https://www.linkedin.com/in/nabilazim/)
