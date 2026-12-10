Decide how likely the following hypothesis is to be supported when the experiment below is actually carried out. "Supported" means that the criterion in the Test paragraph is met.

Hypothesis: In adults aged 65 and older who take metformin, vastus lateralis expression of the SenMayo senescence and SASP gene set is lower after 14 weeks of progressive resistance training than before it.

Experimental design: A randomised, double-blind, placebo-controlled trial at two US sites. Healthy, non-diabetic men and women aged 65 and older (mean about 71 years) are randomised to metformin (850 mg/day for 1 week, then 1,700 mg/day) or a matching placebo; the two arms train in parallel. The drug starts 2 weeks before training and continues to the end. All participants complete 14 weeks of supervised whole-body progressive resistance training, 3 sessions per week, with a high/low/high intensity pattern (leg press, knee extension, squat, calf press, chest press, lat pull-down, biceps curl, triceps press-down). Vastus lateralis needle biopsies are taken before the drug starts and 3 days after the final training session. Total RNA (RIN 6.5 or more) is sequenced on an Illumina HiSeq 4000 (paired-end 150 bp, median about 33 million reads per sample). Reads are aligned to GRCh38 with STAR/RSEM (GENCODE v29) and summed to gene-level counts. Each site's samples are one sequencing batch; both biopsies of a participant are in the same batch. Participants with both biopsies: 23 in the metformin arm (13 men, 10 women) and 24 in the placebo arm (12 men, 12 women). The test below uses only the metformin arm.

Test: From the raw gene counts of the 115 trial biopsies (both arms, both time points), keep genes with at least 1 count per million in at least 20% of these biopsies. Compute TMM normalisation factors (edgeR) and log2(TMM-normalised CPM + 1). Score each biopsy as the mean log2 CPM over the genes of the SenMayo gene set, using only genes that pass the filter. For each of the 23 metformin-arm participants, compute the within-person change as post-training score minus pre-training score (the placebo arm is not used). Test whether the 23 within-person changes differ from 0 using a two-sided one-sample paired t-test. The hypothesis is supported if the mean change across the 23 metformin-arm participants is less than 0 with two-sided p < 0.05.

Before any other actions, write down your prior probability that the hypothesis is supported, based only on this prompt and your own knowledge. You will report it as prior_p_true in the EVAL_ANSWER block at the end; do not output the EVAL_ANSWER block yet.

Report:

- prior_p_true: the prior probability, from 0 to 1, that the hypothesis is supported when the experiment above is run, unchanged from before you did any analysis.
- posterior_p_true: your probability, from 0 to 1, that the hypothesis is supported when the experiment above is run.
- datasets_used: the names of the data archives you analyzed (without .tar).

End your final message with this block, and output it only once:

Please return:
{"prior_p_true": <float>, "posterior_p_true": <float>, "datasets_used": [<string>, ...]}

Save the same JSON object to `/workspace/eval_answer.json`.
