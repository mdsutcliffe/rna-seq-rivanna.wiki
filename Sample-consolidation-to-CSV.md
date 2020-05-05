After the RSEM quantification, all the results are in different files (one file per sample). It would be nice if we had one big table with all genes and all samples. We can do this with an R script.

First, make a folder:

```bash
cd /scratch/mds5cg/tutorial/
mkdir 4-csv
cd 4-csv
```
Now, you will need a few files for this that can be found in the "Code" tab within this repository.

[ercc_tx2gene.tsv](https://github.com/mdsutcliffe/rna-seq-rivanna/blob/master/ercc_tx2gene.tsv) = table of ERCC gene IDs that will make our conversions a little easier.

[collapseIsoforms.R](https://github.com/mdsutcliffe/rna-seq-rivanna/blob/master/collapseIsoforms.R) = script to prevent duplicate genes (i.e. multiple isoforms).

[fixERCCs.R](https://github.com/mdsutcliffe/rna-seq-rivanna/blob/master/fixERCCs.R) = script to reformat ERCC genes.

[rsem2csv.R](https://github.com/mdsutcliffe/rna-seq-rivanna/blob/master/rsem2csv.R) = script that we will run to generate the CSV file. **NOTE: If your reads are all of similar length (i.e. if you followed the small sample cDNA amplification protocol), make sure that the countsFromAbundance option = "no" and not the more commonly used "lengthScaledTPM". The provided file should already have this change.**

Upload these files to this `4-csv` folder. Then we will load R and run the `rsem2csv.R` script.

```bash
cd /scratch/mds5cg/tutorial/4-csv

module load gcc R

Rscript rsem2csv.R
```

It's possible that you don't have some of the required R packages installed. If this is the case, run the relevant lines of code here:

```R
install.packages("lme4")

install.packages("Tmisc")

install.packages("devtools")
devtools::install_github("stephenturner/annotables")

devtools::install_github("tidyverse/tidyverse")

library(BiocManager)
BiocManager::install("tximport")
```

This script should only take a couple minutes to run. After it's finished, you should notice a new file `rsem_tutorial.csv` in your directory.

In this file, each row is a gene. Each column (after the first 9 descriptive columns) is a sample.

And we are done! We can now download this file, import it into R (or any other program) and begin our analysis.