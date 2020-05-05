The version of Bowtie2 on Rivanna is bowtie2/2.2.9

The Bioinformatics core used an updated version, bowtie2/2.3.4

We can download and use a newer version from http://bowtie-bio.sourceforge.net/bowtie2/index.shtml

#### Download Bowtie2 version

```bash
cd /home/mds5cg/software
mkdir bowtie2
cd bowtie2
wget https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.3.4.3/bowtie2-2.3.4.3-source.zip
unzip bowtie2-2.3.4.3-source.zip
cd bowtie2-2.3.4.3
make NO_TBB=1
```

#### Prepare reference genome using new Bowtie2

```bash
cd /home/mds5cg/ref
mkdir grcm38_newBowtie2
cd grcm38_newBowtie2
# Copy the transcriptome + ERCC file that we already concatenated (wherever it is)
cp ../grcm38_cDNA_ercc/Mus_musculus.GRCm.38.82.cdna.all_ERCC.fa .
module load rsem
rsem-prepare-reference --bowtie2 --bowtie2-path /home/mds5cg/software/bowtie2/bowtie2-2.3.4.3/ ./Mus_musculus.GRCm.38.82.cdna.all_ERCC.fa grcm38_ercc_rsem
```

#### RSEM alignments command using new Bowtie2

```bash
rsem-calculate-expression -p 24 -bowtie2 --bowtie2-path /home/mds5cg/software/bowtie2/bowtie2-2.3.4.3 --single-cell-prior --paired-end ../2-trim/${ISAMPLE}_R1.trim.fastq.gz ../2-trim/${ISAMPLE}_R2.trim.fastq.gz $REF $ISAMPLE
```