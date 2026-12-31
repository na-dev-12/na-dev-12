# Nabil Azim

Co-founder and CTO at [Bitewing](https://bitewing.ai/) in New York. We build dental reimbursement intelligence. Studied neuroscience at Columbia, play violin, and still root for the Mets.

Outside work I build [quantcheck](https://github.com/na-dev-12/quantcheck), [evalcheck](https://github.com/na-dev-12/evalcheck), [prefixcheck](https://github.com/na-dev-12/prefixcheck), and [diffuselint](https://github.com/na-dev-12/diffuselint).

I ran [64 model answers to one AIME problem](https://nabilazim.com/rollouts#four) through an archived build of LightEval. Fifty-seven boxed `106`, but 11 passed. Passing the answer key first raised that to 15. Then I fed it `1+1=106`. It passed too.

I flipped two bits in a copy of a Qwen GGUF model. `ggml` caught the NaN. My own checker had [skipped 884,736 scales](https://github.com/na-dev-12/quantcheck/pull/1), including the one I broke. My [audit of 5.19 billion Hub scales](https://huggingface.co/datasets/nabilbw/hub-quant-integrity-registry) has a column called `scanner_blind_spot`.

I counted [the 235 pitches](https://nabilazim.com/lastout) the Mets saw down to their last out at Citi Field in 2026. One came in a win. I owe a Yankees reliever a thank-you note.

Merged fixed-point cast getters into [APyTypes](https://github.com/apytypes/apytypes/pull/1117).

[nabilazim.com](https://nabilazim.com/) · [@justnabil](https://x.com/justnabil) · [Hugging Face](https://huggingface.co/nabilbw)
