We are done with our six samples for now. We've done everything we can to prepare them for the RNA-seq alignments. Our goal in this analysis is to find out where on the mouse genome these RNA-seq reads align in order to quantify gene expression. For example, if sample A has many more reads aligning to _Gapdh_ compared to sample B, we can say that _Gapdh_ is more highly expressed in sample A (accounting for sequencing depth, etc. but we will address this point later). To do this, we are required to know the _Gapdh_ sequence. Of course, we also want to do this for all genes in the genome. That means we need to get a "reference genome". In this case, we will actually get a reference transcriptome, which only has pre-spliced mRNAs and removes all introns, intergenic regions, etc.

First, let's make a folder in our `home` directory to keep this reference. We will save it to our `home` directory because we can reuse it as long as we're aligning mouse samples.

```bash
cd /home/computingID
mkdir ref
cd ref
# Make a subfolder in case we want to download other references in the future
mkdir grcm38_cDNA_ERCC
cd grcm38_cDNA_ERCC
```

In case you're wondering why we're naming the folder in this complicated way:

`grcm38` = Genome Reference Consortium - Mouse version 38. Human would be `grch##`

`cDNA` = transcriptome. If we were aligning to a reference genome, it would just be `DNA`

`ERCC` = ERCC exogenous spike-ins. We'll cover this in a minute.

We will download our reference from Ensembl. You can find a table of available species/versions here: https://useast.ensembl.org/info/data/ftp/index.html

To download the reference, we will use `wget`:

```bash
wget ftp://ftp.ensembl.org/pub/release-95/fasta/mus_musculus/cdna/Mus_musculus.GRCm38.cdna.all.fa.gz
```

### ERCC spike-ins

These samples that we're aligning had exogenous transcripts added to them. In other words, we added additional RNA molecules to our samples in order to compare absolute quantities of transcripts later on. Because of this, we want to align our reads to these ERCC sequences as well. This requires combining the reference transcriptome we just downloaded with this ERCC reference.

```bash
wget https://tools.thermofisher.com/content/sfs/manuals/ERCC92.zip
unzip ERCC92.zip
```

To be safe, we have to de-compress the reference transcriptome before concatenating (merging) with the ERCC file.

```bash
gunzip Mus_musculus.GRCm38.cdna.all.fa.gz
cat Mus_musculus.GRCm38.cdna.all.fa ERCC92.fa > Mus_musculus.GRCm.38.cdna.all_ERCC.fa
```

### RSEM indexing

This reference transcriptome is a large file. To speed up the alignments, many software packages will "index" the reference. The details are beyond the scope of this tutorial, but essentially it organizes the reference and splits it into multiple files.