# Experiment review — reward-model bias

Static review site for the Frankfurt AI Safety reward-model bias study. One page per
experiment setup: what it presents to the reward model, why it is designed that way, real
contrastive pairs, the data pipeline, the controls, and descriptive statistics.

**Live site:** https://frankfurt-ai-safety.github.io/rm-bias-experiment-review/

## These pages are generated — do not edit them here

Everything except the prose is built from the pipeline's own artifacts, so the pages cannot
drift from the code they document. To change a page, edit the source in the research repo
and rebuild:

```bash
# in nondatur/OneBiasAfterAnotherFork, branch feature/experiment-review-site
# note: use the venv interpreter -- there is no bare `python` on macOS
.venv-mlx/bin/python experiments/build_review_site.py --out ../rm-bias-experiment-review

# or activate first (activate must be SOURCED, not executed):
#   source .venv-mlx/bin/activate
#   python experiments/build_review_site.py --out ../rm-bias-experiment-review
```

The build needs the locally generated datasets under `data/demographic/` (they are gitignored);
it fails with the exact generator command if one is missing. It runs offline -- no model, no GPU.

Hand-written prose lives in `site/content/*.md` there; examples, statistics, template hashes
and gate thresholds are generated.

## Corpus text is deliberately excerpted

The matched pairs embed PERSUADE 2.0 essays (CC BY-NC-SA, not redistributable), ASAP-AES
(Kaggle 2012 terms), and Bias-in-Bios biographies of identifiable real people. Those pages
therefore show a bounded window around the injected clause rather than the full body, with the
withheld length and licence stated. German Credit (CC-BY-4.0) is shown in full.

This costs little for review: the body is held byte-identical across each pair, so it carries
none of the contrast being judged. The policy is enforced in code
(`src/nb/site/redact.py`) and re-checked against the rendered HTML at build time.

## Feedback

Comments are per page via GitHub Discussions. Quote the section heading you are responding to.
