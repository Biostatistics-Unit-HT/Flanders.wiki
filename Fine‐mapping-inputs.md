## GWAS summary statistics


## Genotypes for LD reference panel

Specify the path and shared filename prefix of the LD reference panel in the bfile column of the metadata and GWAS-specific parameters table, **without the file extension**. For example, use `/path/to/reference_panel` for either:

* PLINK 1: `reference_panel.bed`, `reference_panel.bim` and `reference_panel.fam`

* PLINK 2: `reference_panel.pgen`, `reference_panel.pvar` and `reference_panel.psam`

All three files for the selected format must be present. The pipeline automatically detects the format; **if complete filesets for both formats share the same path and prefix, PLINK 2 is used**.


## Metadata and GWAS-specific parameters table

Column | Description | Type | Required
-- | -- | -- | --
`input` | Path and file name of the GWAS summary statistics file to fine-map. | File path and name (string) | Mandatory
`study_id` | Identifier for the GWAS summary statistics file; used to identify results coming from the same GWAS. | String | Mandatory
`chr_lab` | Name of the chromosome column in the GWAS summary statistics. | String | Mandatory
`pos_lab` | Name of the genomic position column in the GWAS summary statistics. | String | Mandatory
`rsid_lab` | Name of the rsID or other SNP identifier column in the GWAS summary statistics. | String | Mandatory
`a1_lab` | Name of the effect allele column. | String | Mandatory
`a0_lab` | Name of the non-effect allele column. | String | Mandatory
`freq_lab` | Name of the effect allele frequency column. | String/`NA` | Mandatory. If not available in the GWAS summary statistics, set to `NA` and it will be calculated from the PLINK bfiles
`n_lab` | Name of the sample size column. | String/`NA` | Mandatory. - If not available in the GWAS summary statistics, set to `NA` and it will be calculated using MAF and standard error of effect
`effect_lab` | Name of the effect size column (e.g., beta or odds ratio). | String | Mandatory
`se_lab` | Name of the effect standard error column. | String | Mandatory
`pvalue_lab` | Name of the p-value column; can be nominal or log10-transformed. | String | Mandatory
`type` | Type of trait or phenotype: `quant` for quantitative traits or `cc` for binary/case-control traits. | `quant` or `cc` | Mandatory
`sdY` | For **quantitative** traits: the population standard deviation of the trait. Is `1` if the trait has been standardised to unit variance. | A single positive, finite numeric value, applied to all phenotypes; `NA` to estimate `sdY` separately for each phenotype; or, only when `is_molQTL = TRUE`, a TSV/CSV file containing `phenotype_id` and `sdY` columns. File-based phenotype IDs must be unique and cover all phenotypes identified by the `key` column in the summary statistics. All file-based sdY values must be positive, finite numbers; missing values are not allowed.| Mandatory. For **quantitative** traits, provide a value, an eligible file, or `NA`. When `NA`, sdY will be estimated using variance of beta, sample size (N) and MAF. For **binary** traits, set to `NA`.
`s` | Mandatory. For **binary** traits: the proportion of samples that are cases. `NA` for **quantitative** traits. | Numeric (0–1)/`NA` | Mandatory for **binary** traits. NA for **quantitative** traits
`grch` | Genomic build of the GWAS summary statistics (i.e., 37 or 38). | Integer | Mandatory
`p_thresh1` | Nominal p-value threshold to retain significant association regions (suggested: 5e-08). | Numeric | Mandatory
`p_thresh2` | Nominal p-value threshold to define borders of association regions (suggested: 1e-05). | Numeric | Mandatory
`hole` | Minimum base-pair distance to separate independent loci (suggested: 250000). | Integer | Mandatory
`bfile` | Path and file name prefix to PLINK binary files (.bed/.bim/.fam) used for LD computation. | File path and name prefix (string) | Mandatory
`maf` | Minor allele frequency threshold; variants below this value are excluded. | Numeric (0–1) | Mandatory
`is_molQTL` | Boolean flag indicating whether the trait is molecular QTL (e.g. eQTL, pQTL). | `TRUE`/`FALSE` | Mandatory
`key` | When `is_molQTL` is `TRUE`, name of the column identifying the individual traits (e.g., genes, proteins). | String/`NA` | Mandatory. Set to `NA` if `is_molQTL` is `FALSE`
`cs_thresh` | Posterior inclusion probability (PIP) threshold for defining credible sets (e.g., 0.99). | Numeric (0–1) | Mandatory
`grch_bfile` | Genome build of LD reference PLINK files (should match `grch` if no liftover is used). | Integer (37 or 38) | Mandatory
`process_bfile` | Boolean flag indicating whether the LD reference PLINK files provided need to be liftedover and/or processed by the pipeline. Can be set to `FALSE` to re-use files that have been previously processed. | `TRUE`/`FALSE` | Optional
