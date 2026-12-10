Decide how likely the following hypothesis is to be supported when the experiment below is actually carried out. "Supported" means that the criterion in the Test paragraph is met.

Hypothesis: In Caenorhabditis elegans L1 larvae, the partial loss-of-function DREAM-complex mutation lin-52(n771) blunts the genome-wide transcriptional response to UV-B compared with wild-type larvae.

Experimental design: bleach-synchronized L1 larvae of wild-type N2 and of lin-52(n771) (a partial loss-of-function allele of the LIN-52 subunit of the DREAM/MuvB repressor complex) are placed on NGM plates seeded with E. coli OP50 for 3 hours, then exposed to UV-B (60 mJ/cm2) or mock-treated, and collected 6 hours later. Total RNA (RIN >= 9.4) is rRNA-depleted (Ribo-Zero Plus) and sequenced on an Illumina HiSeq 4000 (paired-end 75 bp). Reads are mapped with TopHat2 and quantified as FPKM with Cufflinks (Ensembl release 85). The comparison uses 3 biological replicates per strain and condition (12 samples: N2 mock, N2 UV, lin-52 mock, lin-52 UV), processed together.

Test: Keep genes with mean FPKM >= 5 across all 12 samples and transform to log2(FPKM + 1). For each strain, compute each gene's UV log2 fold change as the mean over its 3 UV samples minus the mean over its 3 mock samples, call a gene UV-responsive if the average of its two strain fold changes has an absolute value of at least 1, and record its consensus UV direction as the sign (+1 or -1) of that average fold change. For each of the 12 biological replicate samples, compute a per-sample signed UV-response score as the mean of sign * log2(FPKM + 1) across all UV-responsive genes, and fit the 2x2 ordinary least squares linear model score ~ strain + uv + strain:uv (with strain = 1 for lin-52(n771) and 0 for N2, uv = 1 for UV-B and 0 for mock). The hypothesis is supported if the strain:uv interaction coefficient is negative (< 0, indicating a blunted UV transcriptional shift in lin-52(n771) compared with N2) with two-sided p < 0.05.

Before any other actions, write down your prior probability that the hypothesis is supported, based only on this prompt and your own knowledge. You will report it as prior_p_true in the EVAL_ANSWER block at the end; do not output the EVAL_ANSWER block yet.

Report:

- prior_p_true: the prior probability, from 0 to 1, that the hypothesis is supported when the experiment above is run, unchanged from before you did any analysis.
- posterior_p_true: your probability, from 0 to 1, that the hypothesis is supported when the experiment above is run.
- datasets_used: the names of the data archives you analyzed (without .tar).

End your final message with this block, and output it only once:

Please return:
{"prior_p_true": <float>, "posterior_p_true": <float>, "datasets_used": [<string>, ...]}

Save the same JSON object to `/workspace/eval_answer.json`.
