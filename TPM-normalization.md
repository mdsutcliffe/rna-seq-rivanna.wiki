Our CSV file that we generated provides the data as raw counts (technically "pseudocounts" because of RSEM's transcript estimation procedure, which is why they are not all integers). However, these raw counts don't account for "sequencing depth". If more of sample A was loaded onto the cartridge than sample B, then we would expect to see more aligned reads for sample A. We want to account for this difference in sequencing depth. Essentially, this  is the RNA-seq equivalent of normalizing to a loading control.

A very common method of doing so is through a "transcripts per million" (TPM) normalization. Instead of using only one or a few genes as a loading control in a Western Blot, we will use the total counts across all genes. Continuing with the Western Blot analogy, this is the equivalent of blotting for every single gene and taking the total density as the normalization factor.

After dividing each gene by the total counts, we multiply by 1 million (hence the "per million"). 1 million is chosen to prevent the resulting values from being very small decimals.

I wrote a short function that will do this step for us. When we perform a TPM normalization, we remove mitochondrial genes from the denominator. This is because they are highly expressed but variable, meaning they can skew the normalization.

[normalizeTPM.R](https://github.com/mdsutcliffe/rna-seq-rivanna/blob/master/normalizeTPM.R)

In R on your local computer, you can perform this normalization:

```R
rsem_counts <- read.csv(file = "rsem_tutorial.csv",stringsAsFactors = F)

source("./normalizeTPM.R")

rsem_counts_TPM <- normalizeTPM(rsem = rsem_counts,index_counts = 10:ncol(rsem_counts))
```