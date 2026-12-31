# Nabil Azim

Co-founder and CTO at [Bitewing](https://bitewing.ai/) in New York. We build dental reimbursement intelligence. Studied neuroscience at Columbia, play violin, and still root for the Mets.

Outside work I build [quantcheck](https://github.com/na-dev-12/quantcheck), [evalcheck](https://github.com/na-dev-12/evalcheck), [prefixcheck](https://github.com/na-dev-12/prefixcheck), and [diffuselint](https://github.com/na-dev-12/diffuselint), and publish interactive investigations at [nabilazim.com](https://nabilazim.com/).

I ran [64 model answers to one AIME problem](https://nabilazim.com/rollouts.html#four) through an archived build of LightEval. Fifty-seven boxed `106`, but 11 passed. Passing the answer key first raised that to 15. Then I fed it `$1+1=106$`. It passed too.

I flipped two bits in a copy of a Qwen GGUF model. `ggml` caught the NaN. My own checker had [skipped 884,736 scales](https://github.com/na-dev-12/quantcheck/pull/1), including the one I broke. My [audit of 5.19 billion Hub scales](https://huggingface.co/datasets/na-dev-12/hub-quant-integrity-registry) has a column called `scanner_blind_spot`.

On my M5 Max, an exact rational oracle caught [UniPC’s `b3` swinging from −2.87 to +3.31](https://nabilazim.com/m5-max-numerics.html) (valid band `(0, 0.25)`), a 1.23 GB LoRA triggering a 26.17 GiB CPU backup, and speculative decoding losing on `Verified/hr` (`236.7` vs. `304.5`). The same habit—refusing to turn missing fields into silent zeros—is written up in [Unknown is never zero](https://nabilazim.com/unknown-is-never-zero.html).

Across [324 Mets games](https://nabilazim.com/mets-leverage.html), 7th-inning holds rose to `93.8%` while nine wins vanished in home batting (`−9.31` context-neutral wins at Citi Field), and I counted [the 235 pitches](https://nabilazim.com/lastout.html) the Mets saw down to their last out at Citi Field in 2026—one came in a win. Off the diamond, 5,760 simulated coffee walks showed [why a wider 93 mm mug spills less than an 86 mm mug](https://nabilazim.com/slosh.html).

Merged fixed-point cast getters into [APyTypes](https://github.com/apytypes/apytypes/pull/1117).

[nabilazim.com](https://nabilazim.com/) · [@justnabil](https://x.com/justnabil) · [Hugging Face](https://huggingface.co/na-dev-12)
