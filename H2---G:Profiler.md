## Objective
Understand the workflow of enrichment analysis and familiarization of the tool g:Profiler

**Started**: 8th Mar, 2022

**Completed**: 8th Mar, 2022

**Estimated Time**: 1hr

**Actual Time**: 1 hr

## Progress
### Activity 1: Querying
* Using the provided genes [here](https://raw.githubusercontent.com/bcb420-2020/Student_Wiki/master/genelist.txt) as query input to [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost)
* Select "Bejamini-Hochberg FDR" as Significance threshold under "Advanced Option"
* Deselect/clear all under "Data sources", select only "Reactome", "WikiPathways" and "GO biological process".
* Run query and inspect the results

### Activity 2: Research regarding ovarian cancer subtypes
* Google query: "ovarian cancer expression subtypes"
* Read the first article "Subtypes of Ovarian Cancer and Ovarian Cancer Screening"

### Activity 3: Obtaining results for pathways related to TFEC
* Tick all pathways related to TFEC in "Detailed Results"
* Tick "Show only selected" in "Detailed Results"
* Get all names using jQuery:
```
let y = $$("span[ref=eCellValue].ag-cell-value").filter(function(x){
    return /^[a-zA-Z ]*$/.test(x.innerHTML)
})
var x = "";
for(var i = 0; i < y.length; i++){
    x += y[i].innerHTML;
    x += ", "
}
```

## Conclusion and Outlook
1. **What is the top term returned in each data source?**

    "Immune system" related processes are returned as the top terms in both GO:BP and Reactome; even for WikiPathways, querying the top WP id (WP3945) would reveal that the pathway is related to "innate immune response pathway".

2. **How many genes are in each of the above gene sets returned?**

    GO:BP: 2748 terms(T)
    REAC: 2041 terms(T)
    WP: 63 terms(T)

3. **How many genes from our query are found in the above gene sets?**

    GO:BP: 287 terms returned that are also in our query input (T&Q)
    REAC: 218 terms returned that are also in our query input (T&Q)
    WP: 27 terms returned that are also in our query input (T&Q)

4. **Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

    Yes for the gene sets returned for GO:BP and Reactome.

5. **Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

    Based on the top results of each of the data set, it would most likely represent the Type II carcinoma subtype (High-Grade Serous Carcinoma
). The refined top results are often related to antigens, immune receptors modification, modification to immune pathways and lymphoid tissues; High-Grade Serous Carcinoma can also be classified into 4 subtypes of gene expression(Koshiyama et al. 2017), 2 of which are (mesenchymal and immunoreactive) closely related to our refined top results.

6. **The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

    Not for the refined results(Term size 5-200). However there are many associations with the gene when reverting to the original results, 23 results were found to be associated with the gene TFEC. They are under the terms: 

    regulation of cellular process, biological regulation, regulation of biological process, positive regulation of cellular process, positive regulation of macromolecule metabolic process, positive regulation of metabolic process, negative regulation of cellular process, negative regulation of biological process, regulation of gene expression, regulation of metabolic process, regulation of macromolecule metabolic process, positive regulation of cellular metabolic process, positive regulation of nitrogen compound metabolic process, cellular process, negative regulation of metabolic process, response to abiotic stimulus, positive regulation of cellular biosynthetic process, positive regulation of biosynthetic process, negative regulation of macromolecule metabolic process, response to stimulus, response to stress, cellular response to stimulus, positive regulation of biological process


## References
Koshiyama, M., Matsumura, N., & Konishi, I. (2017). Subtypes of Ovarian Cancer and Ovarian Cancer Screening. Diagnostics (Basel, Switzerland), 7(1), 12. https://doi.org/10.3390/diagnostics7010012