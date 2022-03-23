## Objective
To understand tools for enrichment analysis (GSEA)

**Started**: 22nd Mar, 2022

**Completed**: 22nd Mar, 2022

**Estimated Time**: 4h

**Actual Time**: 2h

## Progress
### Activity 1: Program installation and data preparations
* Downloaded the java program for windows
* Downloaded the "mesenchymal vs immuno" file 
* Downloaded baderlab's March 01, 2022 geneset, no pathways and no iea as requested
  * [March 01, 2022: Human_GO_bp_no_GO_iea_symbol.gmt](http://download.baderlab.org/EM_Genesets/March_01_2022/Human/symbol/GO/Human_GO_bp_no_GO_iea_symbol.gmt)

### Activity 2: Settings for running GSEA
* Start program -> Load data -> Load .rnk file and .gmt file
* Under "Tools" -> "Run GSEAPreranked" -> Set gene sets database to specified .gmt -> Set Ranked List to specified .rnk -> Set "Collapse" to "No_Collapse"
* Under "Basic fields" -> Set "Max size" to 200 -> Set "Min size" to 15 -> Run

## Conclusion and Outlook
1. **Explain the reasons for using each of the above parameters.**

    Setting max size from 500 to 200 allows for faster computation as well as narrowing down the pathways of interest without the inclusion of overgeneralizing pathways; gene size larger than 200 will be excluded when running the analysis. The minimum size of 15 allows the pruning of pathways that are most likely to be less contributive or relevant to the results.

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:

    **Top mesenchymal(Pos)**: EXTRACELLULAR STRUCTURE ORGANIZATION%GOBP%GO:0043062
    
    **Top immuno(Neg)**: DEFENSE RESPONSE TO VIRUS%GOBP%GO:0051607

    1. **What is its pvalue, ES, NES and FDR associated with it.**

        | Subtype | p-val | ES | NES | FDR |
        | -- | -- | -- | -- | -- |
        | Mesenchymal | 0.000 | 0.83 | 2.49 | 0.000 |
        | Immuno      | 0.000 | -0.70 | -2.63 | 0.000 |

    2. **How many genes in its leading edge?**

        **Top mesenchymal(Pos)**: tags=47%, list=5%, signal=49%; detailed result shows 77 genes associated with the leading edge

        **Top immuno(Neg)**: tags=41%, list=11%, signal=46%; detailed result shows 58 genes associated with the leading edge

    3. **What is the top gene associated with this geneset.**

        Genes with the highest rank metric score in each section was chosen:

        **Top mesenchymal(Pos)**: [Rank Metric Score: 32.000, COL16A1](https://useast.ensembl.org/Homo_sapiens/Gene/Summary?db=core;g=ENSG00000084636;r=1:31652263-31704319)

        **Top immuno(Neg)**: [Rank Metric Score: 7.214, SERINC5](https://useast.ensembl.org/Homo_sapiens/Gene/Summary?db=core;g=ENSG00000164300;r=5:80111651-80256048)

## References
Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., &amp; Mesirov, J. P. (2005). Gene set enrichment analysis: A knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102 

Mootha, V., Lindgren, C., Eriksson, KF. et al. PGC-1α-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes. Nat Genet 34, 267–273 (2003). https://doi.org/10.1038/ng1180

https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html?xtools_gsea_GseaPreranked