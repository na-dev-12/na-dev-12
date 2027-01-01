# Nabil Azim

I'm co-founder and CTO at [Bitewing](https://bitewing.ai/) in New York.

## A bug in my own checker

I flipped two bits in a copy of a Qwen model file. One value became `NaN`. `ggml` caught it. [quantcheck](https://github.com/na-dev-12/quantcheck) printed `PASS`.

In that quantized format (`IQ1_M`), each scale is packed into four pieces. My code recognized all 90 tensors but skipped the 884,736 scales inside them. [After the fix](https://github.com/na-dev-12/quantcheck/pull/1), the original passed and the copy failed.

The [first audit](https://huggingface.co/datasets/na-dev-12/hub-quant-integrity-registry) covered 5.19 billion scales across 33 repos. I expanded that to 28.68 billion across 35 repos in [v0.7.0](https://github.com/na-dev-12/quantcheck/releases/tag/v0.7.0). [Explore the results](https://huggingface.co/spaces/na-dev-12/quantcheck-inspector).

## Other things I've checked

- [Memory on my Mac](https://nabilazim.com/frontier-weights.html). Compressing a model's memory to 8-bit was supposed to save RAM on my Mac. On long prompts it used more memory until I changed how the prompt was split into chunks. Open the interactive check or inspect [all 192 runs](https://huggingface.co/datasets/na-dev-12/mlx-kv-quant-recall-bench).
- [Grading](https://nabilazim.com/rollouts.html#four). I swapped two inputs to a math grader. Four more answers got credit. Nobody changed their math. Of 64 replies, 57 boxed 106; swapping the grader's inputs moved credited answers from 11 to 15.
- [Tokenization](https://huggingface.co/spaces/na-dev-12/south-asian-tokenizer-lab). Across 488 Belebele passages, Malayalam took 8.98 times as many tokens as English on Llama 3.3 70B versus 1.83 times on Gemma 4 26B ([lab](https://nabilazim.com/mother-tongue-tax.html) · [data](https://huggingface.co/datasets/na-dev-12/south-asian-tokenizer-audit)).

## Code

- Weights and adapters · [quantcheck](https://github.com/na-dev-12/quantcheck) · [loracheck](https://github.com/na-dev-12/loracheck)
- Grading and input formats · [evalcheck](https://github.com/na-dev-12/evalcheck) · [templatecheck](https://github.com/na-dev-12/templatecheck) · [schemalint](https://github.com/na-dev-12/schemalint)
- Serving and diffusion · [prefixcheck](https://github.com/na-dev-12/prefixcheck) · [diffuselint](https://github.com/na-dev-12/diffuselint)
- Added getters for fixed-point quantization and overflow modes in [APyTypes](https://github.com/apytypes/apytypes/pull/1117).

## Outside ML

I'm a lifelong Mets fan. [diamond-lab](https://github.com/na-dev-12/diamond-lab) lets you replay pitches. [Here's the one I'd start with](https://nabilazim.com/lastout.html).

I play [violin](https://nabilazim.com/violin-physics.html), cook [desi food](https://nabilazim.com/mughlai-kitchen.html), and read South Asian history. I also ran [5,760 coffee-slosh simulations](https://nabilazim.com/slosh.html) (120 walks across 48 mug widths, plus a 100-seed paired check on 86 mm vs. 93 mm; [slosh-lab](https://github.com/na-dev-12/slosh-lab)): would you change the mug's width or leave another four millimeters at the rim (10 → 14 mm)?

[nabilazim.com](https://nabilazim.com/) · [Hugging Face](https://huggingface.co/na-dev-12) · [@justnabil](https://x.com/justnabil) · [LinkedIn](https://www.linkedin.com/in/nabilazim/)
