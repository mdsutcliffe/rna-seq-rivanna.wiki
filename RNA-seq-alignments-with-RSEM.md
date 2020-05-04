This is the **big** step. We have pre-processed our sample files and we have prepared our reference. Now, we will perform the actual alignments.

First, let's make a folder to save the output.

```bash
cd /scratch/computingID/tutorial/
mkdir 3-rsem

# Log out for the next step
logout
```

Remember how we used `ijob` to reserve processors for the adapter trimming and reference preparation steps? Those each took 15-20 minutes. This step will take longer, on the order of hours. It would be annoying to have to stay connected to Rivanna for hours. Fortunately, there is a way around this. We can submit our commands to Rivanna as a script, and have Rivanna run it in the background. In this way, we can log out of Rivanna, shut our computer down, or do anything else while the alignments are running.

To further speed things up, we will run all six samples _at the same time_. This requires two scripts: one to loop through all the samples and submit six individual jobs, and the other to perform the alignment on the provided sample.

On your computer, open a plain text editor (e.g. TextEdit on Mac or Notepad on Windows) and create two files:

### File 1: submit.sh

```bash
#!/bin/bash

SAMPLES=$(find 2-trim -name *.fastq.gz | cut -f 2 -d "/" | cut -f 1 -d "_" | sort -u)
for ISAMPLE in $SAMPLES
do
  # Print the sample name to connect job ID
  echo $ISAMPLE
  # Submit job
  sbatch align.sh $ISAMPLE
done
```

`sbatch` = SLURM command to submit a job. See https://www.rc.virginia.edu/userinfo/rivanna/slurm/ for details

`align.sh` = the next file we will create that calls the RSEM software

`$ISAMPLE` = sample name that is an INPUT to our `align.sh` script

### File 2: align.sh

```bash
#!/bin/bash
#SBATCH -A janeslab
#SBATCH -p standard
#SBATCH -c 1
#SBATCH -t 8:00:00

# Rename the first INPUT from our submit.sh script
ISAMPLE=$1

# Save the reference directory as a variable
REF="/home/computingID/ref/grcm38_cDNA_ERCC/grcm38_ercc_rsem"

module load gcc bowtie2 samtools rsem

rsem-calculate-expression -p 1 --bowtie2 --single-cell-prior --paired-end ./2-trim/${ISAMPLE}_R1.trim.fastq.gz ./2-trim/${ISAMPLE}_R2.trim.fastq.gz $REF ./3-rsem/${ISAMPLE}

```