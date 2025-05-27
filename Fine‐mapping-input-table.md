Column | Description
-- | --
`input` | Path and file name of the GWAS summary statistics file to fine-map.
`study_id` | Identifier for the GWAS summary statistics file; used to identify results coming from the same GWAS.
`chr_lab` | Name of the chromosome column in the GWAS summary statistics.
`pos_lab` | Name of the genomic position column in the GWAS summary statistics.
`rsid_lab` | Name of the rsID or other SNP identifier column in the GWAS summary statistics.
`a1_lab` | Name of the effect allele column.
`a0_lab` | Name of the non-effect allele column.
`freq_lab` | Name of the effect allele frequency column.
`n_lab` | Name of the sample size column.
`effect_lab` | Name of the effect size column (e.g., beta or odds ratio).
`se_lab` | Name of the effect standard error column.
`pvalue_lab` | Name of the p-value column; can be nominal or log10-transformed.
`type` | Type of trait or phenotype: ```quant``` for quantitative traits or ```cc``` for binary/case-control traits.
`sdY` | For _quantitative_ traita, the population standard deviation of the trait. If the study reports the trait to be standardised to have variance 1, then `sdY` can be set to 1. If `sdY` is unknown, it will be automatically approximated using `beta`, variance of beta `varbeta`, `N` and `MAF`.
`s` | For _binary_ or case/control traits, the proportion of samples that are cases.
`grch` | Genomic build of the GWAS summary statistics (e.g., 37 for GRCh37 or 38 for GRCh38).
`p_thresh1` | Nominal p-value threshold to define borders of association regions (suggested: 1e-05).
`p_thresh2` | Nominal p-value threshold to retain significant association regions (suggested: 5e-08).
`hole` | Minimum base-pair distance to separate independent loci (suggested: 250000).
`bfile` | Path and file name prefix to PLINK binary files (.bed/.bim.fam) used for LD computation.
`maf` | Minor allele frequency threshold; variants below this value are excluded from both GWAS summary statistics and PLINK binary files.
`is_molQTL` | Boolean flag indicating whether the GWAS summary statistics trait is molecular QTLs (e.g. eQTLs, pQTLs, etc.) and thus contains multiple traits (e.g. genes, proteins, etc.) that should be analysed independently.
`key` | When `is_molQTL` is `TRUE`, name of the column which identifies the diffrent traits (e.g. genes, proteins, etc.).
`cs_thresh` | Posterior inclusion probability (PIP) threshold for defining credible sets (e.g., 0.99).
`grch_bfile` | Genome build of reference genotype PLINK files.
