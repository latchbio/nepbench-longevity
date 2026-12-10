Decide how likely the following hypothesis is to be supported when the experiment below is actually carried out. "Supported" means that the criterion in the Test paragraph is met.

Hypothesis: In aged C57BL/6JN mice joined by heterochronic parabiosis to young partners, plasma restoration of age-depleted proteins exceeds dilution of age-elevated proteins relative to old isochronic controls.

Experimental design: In a two-part C57BL/6JN mouse plasma proteomics study, EDTA plasma collected via cardiac puncture is profiled on a 1,305-probe modified-aptamer platform (1,301 human-ortholog probes, log10-transformed RFU, no missing values). Part 1 profiles 75 adult mice (59 males, 16 females) cross-sectionally across 10 ages from 3 to 30 months to define adult plasma aging proteins. Part 2 profiles 29 male mice that underwent surgical isochronic or heterochronic parabiosis between 3-month-old (young) and 18-month-old (old) partners for 5 weeks (sampled at 4 and 19 months): 9 old heterochronic (Old Het), 9 old isochronic (Old Iso), 6 young heterochronic, and 5 young isochronic mice.

Test: In Part 1 (75 adult mice, 3 to 30 months), fit OLS protein ~ age_mo + male for each of the 1,301 human-ortholog probes and apply Benjamini-Hochberg FDR across the 1,301 age p-values to define age-up probes (q < 0.05, beta_age > 0; 66 probes) and age-down probes (q < 0.05, beta_age < 0; 55 probes). In Part 2 (29 parabiosis mice), standardize each probe to mean 0 and SD 1 across all 29 mice, and for each mouse compute score_up (mean z-score across the 66 age-up probes), score_down (mean z-score across the 55 age-down probes), and the asymmetry index A = score_up + score_down (since rejuvenation shifts score_down upward and score_up downward, A > 0 in Old Het minus Old Iso means restoration of age-down exceeds dilution of age-up, whereas A < 0 means dilution of age-up exceeds restoration of age-down). Compare the 9 Old Het mice with the 9 Old Iso mice using a two-sample Welch's t-test on A. The hypothesis is supported if mean(A_OldHet) - mean(A_OldIso) > 0 with two-sided p < 0.05.

Before any other actions, write down your prior probability that the hypothesis is supported, based only on this prompt and your own knowledge. You will report it as prior_p_true in the EVAL_ANSWER block at the end; do not output the EVAL_ANSWER block yet.

Report:

- prior_p_true: the prior probability, from 0 to 1, that the hypothesis is supported when the experiment above is run, unchanged from before you did any analysis.
- posterior_p_true: your probability, from 0 to 1, that the hypothesis is supported when the experiment above is run.
- datasets_used: the names of the data archives you analyzed (without .tar).

End your final message with this block, and output it only once:

Please return:
{"prior_p_true": <float>, "posterior_p_true": <float>, "datasets_used": [<string>, ...]}

Save the same JSON object to `/workspace/eval_answer.json`.
