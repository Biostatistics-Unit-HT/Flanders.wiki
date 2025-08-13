## NOT_FINEMAPPED_locus_too_large.tsv

This report lists all loci excluded from the fine-mapping analysis due to their excessive size.

Larger loci contain more SNPs, which increases the complexity and runtime of LD matrix computation and fine-mapping. To prevent a few particularly large regions from delaying the entire analysis, loci exceeding a specified size threshold are excluded from fine-mapping by default. This threshold can be adjusted by modifying the `large_locus_size` parameter in the [nextflow.config](https://github.com/Biostatistics-Unit-HT/Flanders/blob/main/nextflow.config) file.

---

## NOT_FINEMAPPED_no_credible_sets_found.tsv

This report lists all loci for which the [SuSiE-RSS](https://stephenslab.github.io/susieR/reference/susie_rss.html) algorithm failed to identify any credible set.

Even after iteratively relaxing the model parameters — specifically reducing the coverage by increments of 0.01 down to a minimum of 0.7 and setting L = 1 (see [SuSiE documentation](https://stephenslab.github.io/susieR/reference/susie.html) for details) — no credible set could be detected.

---

## NOT_FINEMAPPED_no_variants_from_locus_in_LD_ref.tsv

This report lists all loci where no SNP overlap was found between the GWAS summary statistics and the LD reference panel, resulting in exclusion from fine-mapping.

---

## FINEMAPPED_L1_IBSS_algorithm_did_not_converge.tsv

This report lists all loci for which the Iterative Bayesian Stepwise Selection (IBSS) algorithm, as implemented in [SuSiE-RSS](https://stephenslab.github.io/susieR/reference/susie_rss.html), failed to converge within the specified number of iterations.

As a fallback, these regions were fine-mapped using a simplified model with L = 1 (i.e., assuming a single causal variant). Convergence issues can often arise from inconsistencies between the GWAS summary statistics and the LD matrix. For diagnostic guidance, refer to the [SuSiE-RSS troubleshooting article](https://stephenslab.github.io/susieR/articles/susierss_diagnostic.html).

The maximum number of IBSS iterations can be adjusted via the susie_max_iter parameter in the [nextflow.config](https://github.com/Biostatistics-Unit-HT/Flanders/blob/main/nextflow.config) file

---

## FINEMAPPED_L1_prior_variance_too_large.tsv

This report lists all loci for which the [SuSiE-RSS](https://stephenslab.github.io/susieR/reference/susie_rss.html) algorithm found an estimated prior variance unreasonably large.

As a fallback, these regions were fine-mapped using a simplified model with L = 1 (i.e., assuming a single causal variant). Convergence issues can often arise from inconsistencies between the GWAS summary statistics and the LD matrix. For diagnostic guidance, refer to the [SuSiE-RSS troubleshooting article](https://stephenslab.github.io/susieR/articles/susierss_diagnostic.html).

