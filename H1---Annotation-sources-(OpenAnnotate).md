## Objective
To understand tools presented for genome annotation and its sources. (OpenAnnotate)

**Started**: 1st Mar, 2022

**Completed**: 1st Mar, 2022

**Estimated Time**: 2hr

**Actual Time**: 1 hr

## Progress
### Activity 1: Data set selection
* Search for annotation sources
* Found [a journal](https://academic.oup.com/nar/article/49/W1/W1/6311698) with compiled sources of available bioinformatic related tools and databases.
* Begin reading the papers of interest that adds functional annotation to a set of genes


## Conclusion and Outlook
1. What sort of data is it? What sort of information does it offer us?

    The website contains 2729 chromatin accessibility samples. It is a tool for annotating and measuring the chromatin accessibility of a given gene region.

2. When and where was it published? Was it published?

    Annotation data set/tool was published in 2021 along with a paper that was affiliated with Tsinghua University. It was also mentioned in an article that comprised of compendium of tools in [19th annual Nucleic Acids Research web server issue](https://academic.oup.com/nar/article/49/W1/W1/6311698) as mentioned above.


3. Is this annotation set updated regularly or is it a static source?

    Their data sets are continued to be expanded regularly; in their "Recent news" in the about section, data sets are expanded intermittently but regularly.

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

    The data sets seem to be derivatives and compilation of data from 2 sources: [ENCODE](https://www.encodeproject.org) which has many genomic data of interests, can be downloaded from their data tab. And [ATACdb](http://www.licpathway.net/ATACdb/Download.php) that has thousands of sample data related to chromatins can also be downloaded.

5. How is the data formatted and released? Does it exist in some sort of standard file format?

    The data can be downloaded as .txt.gz format; the column values are separated by tabs and can be read when specifying as such. The closest standard file format that is a .csv file but delimiters are tabs separated instead of commas.

6. What identifiers are associated with these annotations?

    Sample types, chromosome range, chromosome ID can be accessible in the downloadable job file.

## References
Chen,S., Liu,Q., Cui,X., Feng,Z., Li,C., Wang,X., Zhang,X., Wang,Y. and Jiang,R. (2021) OpenAnnotate: a web server to annotate the chromatin accessibility of genomic regions. Nucleic Acids Res., 49, W483–W490.

Editorial: the 19th annual Nucleic Acids Research web server issue 2021, Nucleic Acids Research, Volume 49, Issue W1, 2 July 2021, Pages W1–W4, https://doi.org/10.1093/nar/gkab525
