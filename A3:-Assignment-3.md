## Objective
To understand and complete assignment on Data set Pathway and Network Analysis.

**Started**: 5th Apr, 2022

**Completed**: 5th Apr, 2022

**Estimated Time**: 12hr

**Actual Time**: 12hr

## Progress
### Activity 1: Using GSEA
1. In A2, only down & up-regulated genes were written to a file; as such, a file containing top ranking genes was written to file before proceeding with GSEA. (The file was saved as .rnk file instead of .txt)

2. GSEA
   1. Start-up GSEA(GUI version)
   2. Load data
        1. "Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt" from BaderLab
        2. "GSE124252_ranked_genes.rnk" generated from A2
   3. Navigate to "Run GSEAPreranked" and selected the ranked genes & the gene sets database, the options were:
        1. Permutations: 1000
        2. Collapse/Remap to gene symbol: No_Collapse
        3. Max size: 200
        4. Min size: 15

3. Cytoscape
   1. Install EnrichmentMap(3.3.3) through "Apps" -> "App Manager" -> Search "enrich" -> Install EnrichmentMap
   2. Create Enrichment Map through -> Apps -> Enrichment Map
   3. Click "Scan a folder for enrichment data" -> Locate GSEA results folder -> Program should recognize each files within for enrichment map creation
   4. Change "FDR q-value cutoff" to "0.01" -> Check "Filter genes by expressions" -> Build

4. Heatmap (Dark matter)
   To better understand which set of genes needed to be explored for heatmap construction:
   1. Construct Venn-diagram -> Use R's set operations to obtain set of genes of interest
   2. Referring to previous examples of heatmap construction and previous assignment's obtained expression values -> Construct heatmaps


## Conclusion and Outlook
This furthered my understanding for Enrichment analysis as well as the visualization creation especially the working pipeline of Cytoscape.
