To process our RNA-seq files on Rivanna, we need to upload them from our lab server. But first, we will make a folder in our scratch directory that we can use as a destination.

```bash
cd /scratch/computingID
mkdir tutorial
cd tutorial
mkdir 0-raw
```

Now, log out of Rivanna for these next few steps.

Connect to the value storage (sammas) server from Finder (⌘K). In Terminal, we will "secure copy" some FASTQ files to that `tutorial folder. The `-r` option means recursive, so it will copy all subfolders and files. Here, the asterisk means all files/folders beginning with "MADM_bead":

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

```bash
cd /scratch/computingID/tutorial/
mkdir 1-cat
```