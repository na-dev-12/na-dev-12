# How do you lose 100 rows and still score 65%?

The missing task also scored 65%. Even a tolerance of zero would let that one through.

I’m Nabil. I lead engineering at [Bitewing](https://bitewing.ai). These are my personal projects. On [my site](https://nabilazim.com/) I write about grading language models and [when to get a hot dog at Citi Field](https://nabilazim.com/mets.html).

## Try it

**[evalcheck](https://github.com/na-dev-12/evalcheck)** comes with two reports. One covers 300 rows, the other 200. Comparing the headline scores will never tell them apart. Check the list of tasks and you’ll find the one that dropped out.

<details>
<summary>Run both checks</summary>

From the root of [evalcheck v0.4.0](https://github.com/na-dev-12/evalcheck/tree/a54b03b8d08affbe173b584891210d3707636877) with Python 3.10 or newer, run these separately on macOS or Linux.

```sh
PYTHONPATH=src python3 -B -m evalcheck.cli omissions examples/fixtures/lm_eval_clean --group demo_suite
PYTHONPATH=src python3 -B -m evalcheck.cli omissions examples/fixtures/lm_eval_omission --group demo_suite
```

The first exits with 0. The second exits with 1 and names the missing task, `mrl_slk_latn`. This checks the summary. To see which answers were actually saved, check the logs.

</details>

**[quantcheck](https://github.com/na-dev-12/quantcheck/releases/tag/v0.4.0)** catches a different problem. Write the numbers 0 through 7 eight times. Keep the bias at zero and change the scale from 1 to 2. All 64 codes stay the same. How many weights change? 56. [Here’s the test.](https://github.com/na-dev-12/quantcheck/blob/f951137d4460ec0e44c0b504ff9cc383e737d4a4/tests/test_fingerprint.py#L134-L177)

Get both tools from GitHub. The packages with those names on PyPI belong to other projects.

## What changed upstream

- **APyTypes.** How do you tell which rounding and overflow rules a fixed-point cast will use? [My patch](https://github.com/apytypes/apytypes/pull/1117) added `get_fixed_quantization_mode()` and `get_fixed_overflow_mode()`. Both follow nested cast contexts. The patch is merged into `main`.
- **LitData.** I [posted a restart test](https://github.com/Lightning-AI/litData/pull/1058#issuecomment-8217731183) with one batch left. Four came back. The [patch author](https://github.com/Lightning-AI/litData/pull/1058) reproduced it, revised the patch and got just the last batch on Windows. That test covers one restart.
- **GBrain.** I filed two bug reports. Other contributors wrote the merged fixes for [a lock that expired while its owner was still working](https://github.com/garrytan/gbrain/pull/2128) and [a health check that stayed green while searches lost their reranking step](https://github.com/garrytan/gbrain/pull/3139).

[My open pull requests in other projects](https://github.com/search?q=is%3Apr+is%3Aopen+author%3Ana-dev-12+-user%3Ana-dev-12+is%3Apublic&type=pullrequests) · [Tests you can replay](https://nabilazim.com/open)

## A grader I wouldn’t trust

On [64 answers to the same math question](https://nabilazim.com/rollouts#four), the grader gave credit for 11. Putting the answer key first raised that to 15. It also gave credit for `$1+1=106$`.

I use Codex and Gemini to write code, run tests, challenge the results and draft these notes.
