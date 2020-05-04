This is the **big** step. We have pre-processed our sample files and we have prepared our reference. Now, we will perform the actual alignments.

First, let's make a folder to save the output.

```bash
cd /scratch/mds5cg/tutorial/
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
REF="/home/mds5cg/ref/grcm38_cDNA_ERCC/grcm38_ercc_rsem"

module load gcc bowtie2 samtools rsem

rsem-calculate-expression -p 1 --bowtie2 --single-cell-prior --paired-end ./2-trim/${ISAMPLE}_R1.trim.fastq.gz ./2-trim/${ISAMPLE}_R2.trim.fastq.gz $REF ./3-rsem/${ISAMPLE}
```

`#SBATCH` = header information that is read by Rivanna to allocate processing cores

`-p 1` = use 1 core. This should match the header information.

`--bowtie2` = aligner that we will use

`--single-cell-prior` = a parameter that we use for our 10cRNA-seq samples. We expect to have fewer genes expressed compared to bulk samples.

-----

Now that you've saved these two files, we will upload them to Rivanna. Open up Terminal and run:

```bash
scp submit.sh computingID@rivanna.hpc.virginia.edu:/scratch/mds5cg/tutorial
scp align.sh computingID@rivanna.hpc.virginia.edu:/scratch/mds5cg/tutorial
```

Log back in to Rivanna, and you should now see those files. Before we run these scripts, we need to make it an "executable" file.

```bash
cd /scratch/mds5cg/tutorial
chmod u+x *.sh
```

Now, let's run the `submit.sh` script, which will loop through the six samples, and submit jobs for each.

```bash
./submit.sh
```

To check the status of these jobs, run:

```bash
squeue -u mds5cg
```

Again, this will take a few hours, so feel free to log out.

-----

Once this has completed, we should see a bunch of files in our `3-rsem` folder. The files we're interested in at the moment are the `.isoforms.results` files. Let's take a look at one of them:

```bash
cd /scratch/mds5cg/tutorial/3-rsem

head MADM-bead1.isoforms.results
# Output:
# transcript_id	gene_id	length	effective_length	expected_count	TPM	FPKM	IsoPct
# ENSMUST00000000001.4	ENSMUST00000000001.4	3262	3125.68	0.00	0.00	0.00	0.00
# ENSMUST00000000003.13	ENSMUST00000000003.13	902	765.68	0.00	0.00	0.00	0.00
# ENSMUST00000000010.8	ENSMUST00000000010.8	2574	2437.68	0.00	0.00	0.00	0.00
# ENSMUST00000000028.13	ENSMUST00000000028.13	2143	2006.68	0.00	0.00	0.00	0.00
```

You should see something like this. This has the Ensembl transcript IDs (`transcript_id`) along with the raw counts (`expected_count`) and the normalized counts (`TPM`).