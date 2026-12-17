# When a weak signal follows the tip in conductive AFM

En-Shuo Zhang and Amine Ait Elamiri · University of Cincinnati · [Code](https://github.com/en-shuo-zhang/mic-hackathon-3) · [Video](https://youtu.be/5uEEfLgv1oU)

In conductive AFM, a dark patch can signal an insulating region or a failing tip. Testing an odd reading with a nearby one is a known idea. We add three things: a check of each curve’s shape, a repeat reading before we reject a lone point, and return visits that reveal a weak tip. Our version of the closest earlier rule caught at most 21% of added artifacts. Our four checks caught 92%, mostly thanks to the shape check.

## Four checks caught 92% of added artifacts

We start with ten measurements and use a Gaussian process to predict log current. We check each curve’s shape and compare it with the prediction. When a reading differs by more than three standard deviations, we test nearby sites. If they disagree, we measure the original point again.

Across 400 simulated scans, the four checks caught 990 of 1,076 injected artifacts. They discarded 3 of 18,924 unmodified readings, all at the same pixel. We wrote the shape check for these four kinds of artifact. Of five other kinds we caught only 38%, and of bad readings with a normal shape 17%. In 24 new scans, an [AI agent](agent.md) running the simulator caught 41 of 42 of those five kinds; our rules caught 18 of 35. [Other kinds](regions-and-new-kinds.md) · [Robustness tests](robustness.md)

In the [README benchmark](../README.md#challenge-314-novelty-or-artifact), repeats cut false rejections from 180 to 3 but reduced artifacts caught from 1,041 to 990. The simulator replays each recorded curve exactly. On a real microscope, repeat readings will be noisier.

| Sampling strategy | No checks | Four checks | Maps improved |
|---|---:|---:|---:|
| Random | 0.937 | 0.847 | 77 / 100 |
| Spatial spread | 0.952 | 0.816 | 91 / 100 |
| Uncertainty | 0.965 | 0.892 | 68 / 100 |
| Upper confidence bound | 1.307 | 1.253 | 62 / 100 |
| All strategies | 1.040 | 0.952 | 298 / 400 |

Four strategies shared 100 seeds on one recording. Each pair started at the same sites with a budget of 50 readings and the same simulated faults (spikes, saturation, contact loss or noise). We divided map RMSE by the clean map’s spatial standard deviation and averaged across scans. Lower is better; always guessing the true average gives 1.0.

A robust model (Student-t weights) with no checks has a slightly lower average map error, 0.932. But it smooths away what is new. Inside the three regions we look for, its error is 2.84, against 2.63 with no checks and 2.29 with ours (all still large). It also cannot tell novelty from artifacts, and that is what our checks add. [Simpler methods](simpler-methods.md)

## How often should we investigate?

![Threshold sweep across 400 runs per setting](../results/threshold.png)

Lowering the threshold from 3 to 2.5 raised confirmations from 216 to 243 across one known spot and two added regions. Flags at unlabeled sites rose from 141 to 219. We kept the threshold at 3. [Threshold sweep](threshold.md)

## When nearby readings agree for the wrong reason

A weak tip can lower every reading in a neighborhood. We revisit two previously conductive sites to check for a broader change. If both currents fall below half their starting values, we stop and refit the map without the batch since the last check.

![Recorded target with two added regions, the local map after 50 calls and the reference map after 20 calls](../results/summary-maps.png)

Sensitivity fell 90% at call 15. Local checks kept 36 affected readings. Reference visits stopped the scan at call 20. The resulting map was too sparse to show any of the three regions. [Replay](../notebooks/novelty_3_14.ipynb)

## A warning alone did not improve the map

| Simulated loss | Local checks | With adaptive visits | Action in 80 scans |
|---|---:|---:|---|
| Healthy | 0.769 | 0.780 | No warnings |
| Sudden 30% loss | 0.818 | 0.835 | 80 warnings, no stops |
| Sudden 90% loss | 2.090 | 0.966 | 80 stops |

In a separate test, adaptive visits warned when both sites fell below 82% of baseline. At 30% loss, warnings came a median of ten measurements after onset. The model kept 22 affected readings on average. At 90% loss, no affected readings remained. [Step tests](step.md)

Adaptive visits caught 79 of 80 gradual 30% losses. On healthy scans they cost 45% fewer readings than fixed visits. Sample changes could also weaken both sites. [Gradual loss](drift.md)

## Testing a different voltage cycle

On three PTO recordings, comparing matching phases of each cycle cut false rejections from 624 to 36 of 2,859 unmodified readings. We caught 89 of 141 artifacts, up from 48. Map error was slightly higher with cycle checks (0.604) than without checks (0.599). [PTO tests](transfer.md)

## What our Valency MCP (Bond) searches changed

Testing a surprising reading with a nearby one is not new. [Ahmed et al.](https://arxiv.org/abs/2112.00600) proposed it in 2021. Bond found their paper after we had built our checks, so we tested their rule on our scans. We add the shape check, the repeat reading and the tip check. Our version of their rule caught 20–21% of our artifacts, but it did better than our checks on bad readings with a normal shape (27–41% against 17%). [Comparison](robustness.md)

We also asked Bond whether our artifacts were realistic. It found [Jiang et al.](https://doi.org/10.3390/ma12030459), who observed a weak state before tip failure. That finding led to our reference visits; we chose the simulated loss levels. We had already planned to remeasure isolated points. [Martinez-Cantin et al.](https://arxiv.org/abs/1712.04567), also found with Bond, reconsider outliers as their model improves, which supported our choice. [All searches](valency-log.md)

## Data and contributions

We replayed artificial_defect_cAFM and three PTO_BEPS datasets from [mexpsimu](https://pypi.org/project/mexpsimu/0.1.1/). Before kickoff we built the simulator interface, sampler, plots and the first three checks (shape, surprise and neighbors). We then added the repeat reading, the tip checks and the experiments. Claude Code and Codex helped with code and drafts. We checked results against unit tests and run logs.
