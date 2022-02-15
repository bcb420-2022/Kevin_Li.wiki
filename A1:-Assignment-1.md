## Objective
To complete and document processes undertaken prior assignment's completion

**Started**: 14th Jan, 2022

**Completed**: 15th Jan, 2022

**Estimated Time**: 10hr

**Actual Time**: 9 hr

## Progress
### Activity 1: Data set selection
During the assignment, I've written code and queries for GEOmetadb to help expedite the process of finding the right data set. There are many important factors into choosing my data set.

* My data set of interest
* Data set must contain "counts" file
* Published in the recent decade(<10y of age)
* Large coverage, mapped to many genes
* Many biological replicates

The SQL query returned more than a handful results, at which I've began to find experiments with published papers included such that I could better understand the experiment. To ensure that it has many biological replicates, and maps to many genes, I've looked for counts supplementary files >500Kb. Thus, I've settled on GSE12425(Synchrony and asynchrony between an epigenetic clock and developmental timing).

### Activity 2: Data filtering
Fortunately, the supplementary file comes with pre-mapped HUGO symbols as the first column, this expedited the process exponentially compared to having to use other package to cross-reference ensemblIDs to retrieve HUGO symbols.

However, not every symbols are HUGO-approved symbols, meaning that they do not appear in the search of the HUGO website. Some symbols even have alternative naming, where the recorded symbol might have been deprecated.

I've searched for packages on Google to help validate HGNC/HUGO symbols, such package was "HGNChelper". It's a minimal package that allows for checking symbol vectors. All I had to do was:
* Replace deprecated HUGO symbol with suggested HUGO symbol
* Remove HUGO symbol with no suggested alternative symbols
* Remove newly replaced HUGO symbol that overlaps with current HUGO symbol(there are few cases).

Then the data is further filtered in accordance to edgeR's protocol where the total cpm expression values below n(# of samples) is removed. This leaves us to more than half of the original data to work with.

### Activity 3: Normalization
I've followed the lecture slide and plotted a box plot and a density plot before choosing a normalization method for my data set. The plots were straightforward adaptation to the lecture 4's slide.

I've decided that TMM was a suitable method, since I want to calculate the normalization across samples.

When replotting the box and density plot, there is a slight significant observation where the normalized data set's median across all samples are much more aligned with the median of each sample. However the density plot did not exhibit a significant change that is observable.

### Activity 4: Ensure notebook is compilable on base docker image
I've modified the command on Quercus' assignment 1's page to work on windows to make sure that it can be knitted on the base docker image

`docker run --rm -it -v ${PWD}:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image:winter2022 /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/assignment1.Rmd',output_file='/home/rstudio/projects/assignment1.html')"`

And successfully knitted to html.

## Conclusion and Outlook
* The process of data selection and normalizing was smooth, might be due to the supplementary file that I've been given.
* Much of the time spent was R server crashing and freezing, might have to figure something out.
* Should start early for next assignment, if I wasn't sick and swamped with other course work.

