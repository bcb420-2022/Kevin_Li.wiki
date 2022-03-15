## Objective
To complete and document processes undertaken prior assignment's completion on differential gene expression and ORA + interpretation.

**Started**: 14th Mar, 2022

**Completed**: 15th Mar, 2022

**Estimated Time**: 12hr

**Actual Time**: 10h

## Progress
### Activity 1: Calculate p-value
Using the lecture notes as supplements, first I created a model that accounts for all samples variability from: Samples 1-6, and human samples. Using the model above, normalized data were fitted with limma, as well as applying empirical Bayes for differential expression. In conjunction with topTable function in R and other ordering methods, I've obtained top-ranked genes sorted by p-values that can be used for further inspection.

### Activity 2: Plots
I plotted a Volcano plot with y-axis negative log10 scaled if the p value. For heatmaps I've created 2, 1 for the original before limma and 1 after.

### Activity 3: ORA and gprofiler
gprofiler was used as a library in R for input output interfacing, 3 queries were run where the entire gene list based on ranking of p-value and logFC signage. Sources picked were Reactome and GO:BP based on their general data on pathways.

## Conclusion and Outlook
A valuable assignment that brought insight into the procedures of ORA and Multiple hypothesis testing.

