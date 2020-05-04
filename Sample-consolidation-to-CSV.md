After the RSEM quantification, all the results are in different files (one file per sample). It would be nice if we had one big table with all genes and all samples. We can do this with an R script on our local computer.

First, create a folder on your computer and download the `.isoforms.results` files:

```bash
scp mds5cg@rivanna.hpc.virginia.edu:/scratch/mds5cg/tutorial/3-rsem/\*.isoforms.results .
```

Now, you will need a few files for this:

