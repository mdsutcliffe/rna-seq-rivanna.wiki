To process our RNA-seq files on Rivanna, we need to upload them from our lab server. But first, we will make a folder in our scratch directory that we can use as a destination.

```bash
cd /scratch/computingID
mkdir tutorial
cd tutorial
mkdir 0-raw
```

Now, log out of Rivanna for these next few steps.

Connect to the value storage (sammas) server from Finder (⌘K). In Terminal, we will "secure copy" some FASTQ files to that `tutorial folder. The `-r` option means recursive, so it will copy all subfolders and files. Here, the asterisk is a "wildcard", meaning all files/folders beginning with "MADM_bead":

```bash
scp -r /Volumes/JanesLab/RNA-seq\ raw\ data/08142018-Janes_Pool6-24-90512422\ \(SCLC-OPC\ ±bead\ comparison\)/MADM_bead* computingID@rivanna.hpc.virginia.edu:/scratch/computingID/tutorial/0-raw/
```

Remember to replace both `computingID`s with your own. You will also have to enter your password. If successful, you should see a progress bar for the uploads.

Once completed, log back in to Rivanna and check that the files are there.

```bash
cd /scratch/computingID/tutorial/0-raw/
ls
```

Feel free to `cd` into the sub-directories and look at the contents with `ls`.

-----

You may have noticed that there are a lot of files here and that there is more than one file per sample. This is due to the way in which the samples were sequenced. The Illumina sequencing instrument will create one file for each individual "lane" of the flow cell. Rather than keeping track of all of these files, we will concatenate (merge) all the files belonging to each sample. Because we did paired-end sequencing, we should end up with two files for each sample: an "R1" file and an "R2" file. First, prepare a folder for the new files:

```bash
cd /scratch/computingID/tutorial/
mkdir 1-cat
```

Now, we will extract the sample names from the file names starting with the `find` command. We will then trim off any unnecessary information. We will do this by piping the output of one command into the next. I will show this on a step-by-step basis:

```bash
find 0-raw -name "*.fastq.gz"
# Output: 0-raw/MADM_bead2/MADM_bead2_L003-ds.79d8929384b4474d8182faef8ffcf171/MADM-bead2_S6_L003_R2_001.fastq.gz
# Output: 0-raw/MADM_bead2/MADM_bead2_L003-ds.79d8929384b4474d8182faef8ffcf171/MADM-bead2_S6_L003_R1_001.fastq.gz
# Output: 0-raw/MADM_bead2/MADM_bead2_L002-ds.e7d8c44ff59c40278c1f2718dfac8a75/MADM-bead2_S6_L002_R2_001.fastq.gz
# Output: 0-raw/MADM_bead2/MADM_bead2_L002-ds.e7d8c44ff59c40278c1f2718dfac8a75/MADM-bead2_S6_L002_R1_001.fastq.gz
# Output: ...

find 0-raw -name "*.fastq.gz" | cut -f 4 -d "/"
# Output: MADM-bead2_S6_L003_R2_001.fastq.gz
# Output: MADM-bead2_S6_L003_R1_001.fastq.gz
# Output: MADM-bead2_S6_L002_R2_001.fastq.gz
# Output: MADM-bead2_S6_L002_R1_001.fastq.gz
# Output: ...

find 0-raw -name "*.fastq.gz" | cut -f 4 -d "/" | cut -f 1 -d "_"
# Output: MADM-bead2
# Output: MADM-bead2
# Output: MADM-bead2
# Output: MADM-bead2
# Output: ...

find 0-raw -name "*.fastq.gz" | cut -f 4 -d "/" | cut -f 1 -d "_" | sort -u
# Output: MADM-bead1
# Output: MADM-bead2
# Output: MADM-bead3
# Output: MADM-bead4
# Output: MADM-bead5
# Output: MADM-bead6
```
`cut` = used to extract elements/"fields" `-f` based on a delimiter `-d`. Here, we first used it to get the fourth field using the forward slash as a delimiter.
`sort -u` = alphanumerically sort the results and remove duplicates using the "unique" `-u` flag

Now that we have our list of sample names, we will assign it to a variable. We will then loop through those samples, concatenate them, and save them to a new file in the `1-cat` folder.

```bash
SAMPLES=$(find 0-raw -name "*.fastq.gz" | cut -f 4 -d "/" | cut -f 1 -d "_" | sort -u)
for ISAMPLE in $SAMPLES
do
  # Print the sample name to show progress
  echo $ISAMPLE
  # Gather the R1 and R2 file names
  R1FILES=$(find 0-raw -name "$ISAMPLE*.fastq.gz" | sort | grep "R1")
  R2FILES=$(find 0-raw -name "$ISAMPLE*.fastq.gz" | sort | grep "R2")
  # Concatenate files and save to new file
  cat $R1FILES > ./1-cat/${ISAMPLE}_R1.fastq.gz
  cat $R2FILES > ./1-cat/${ISAMPLE}_R2.fastq.gz
done
```

After this is done, we can check the results.

```bash
cd 1-cat
ls -lh
```

`-l` option = list the files one per line
`-h` option = "human-readable" format. This will print out file sizes in giga/mega/kilo-bytes rather than total bytes. For example: 326M instead of 340797940

Note that when you want to use multiple one-letter options, you can combine them into one flag.

Because we are working with 6 paired-end samples, you should see 12 files. As a sanity check, you could manually compare these file sizes to the sizes of the individual files that were merged