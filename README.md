# causal-interventions

When small LLMs answer a causal-reasoning question wrongly, is the correct answer really encoded inside the model, and can we find and use it?

## Status

Planning. No experiments have been run yet.

## Motivation

Ding & Zhang, "Causal Tongue-Tie" (EMNLP 2026, [arXiv:2605.25891](https://arxiv.org/abs/2605.25891)), report that linear probes recover the evidence-supported answer on anti-commonsense CLadder items (~0.97), while the models' Yes/No outputs are much worse (~0.35-0.53). My earlier project, [causal-probe](https://github.com/skape007-ult/causal-probe), found that on Corr2Cause a classifier that never sees the premises reaches AUROC 0.895, and no probe beat text-only baselines. So the question is whether the probe-output gap reflects real internal knowledge or a shortcut in the question format. This project tests that with interventions and matched controls rather than with probes alone.

## Planned stages

1. **Baselines and minimal pairs.** Text-only and order-matching baselines on the same items, plus minimal pairs where the wording cue and the true answer disagree.
2. **Localization** (only if the signal survives stage 1). Attribution patching as a screen, then activation patching by layer and position, on Qwen2.5 0.5B-3B, confirmed at 7B.
3. **Repair test.** Interventions on the identified components versus matched random controls.

If the text-only baselines account for the probe signal in stage 1, that is the result, and stages 2 and 3 are not run.

## Methods commitments

- Preregistration before the main experiments.
- Item-clustered bootstrap confidence intervals.
- Holm correction for multiple comparisons.
- Matched random controls for every intervention.
- A held-out confirmatory split, used only after the analysis plan is fixed.

## Related

- [causal-probe](https://github.com/skape007-ult/causal-probe): earlier probing study on Corr2Cause.

## License

MIT. See [LICENSE](LICENSE).
