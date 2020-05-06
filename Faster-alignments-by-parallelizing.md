Using a single core, every 1M reads takes approximately 1 hour (e.g. 8M reads should take 8 hours). We can speed this up.

In your `align.sh` script, modify two lines:
```bash
#SBATCH -c 16

rsem-calculate-expression -p 16 --bowtie2 --single-cell-prior --paired-end ${ISAMPLE}_R1.trim.fastq.gz ${ISAMPLE}_R2.trim.fastq.gz $REF $ISAMPLE
```

This changes the number of cores we request from Rivanna (`#SBATCH -c 16`). But it also tells RSEM that we have 16 cores available for it to use (`-p 16`).

This should complete the alignments much faster. For reference, I aligned a 7M read sample using 16 cores in about 30 minutes.