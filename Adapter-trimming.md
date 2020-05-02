RNA-sequencing involves a PCR step where transcripts are universally amplified with a common adapter. These adapters are platform-specific sequences that are appended to the ends of the transcripts. We want to remove these adapter sequences from our reads before aligning to a reference genome. If we don't, it could negatively impact our alignment because we wouldn't expect to see these adapter sequences in our reference.

### Software download

To perform this adapter trimming step, we will use a piece of software called **ea-utils**. We will install this software in our home directory since we can use it for any project.

```bash
cd
mkdir software
cd software
mkdir ea-utils
cd ea-utils
wget https://github.com/ExpressionAnalysis/ea-utils/archive/master.zip
unzip master.zip
cd ea-utils-master
cd clipper
make
```
`wget` = a very useful program for retrieving files from the web

`make` = "compiles" the software. This is just an initialization step that allows us to actually use the software.

### Adapter sequence download

Now that we have the software, we also need to supply the adapter sequences the software will look for. We can find a list that Illumina uses on their website: https://support.illumina.com/downloads/illumina-adapter-sequences-document-1000000002694.html

Under the Nextera Adapters section, we should find the sequence: `CTGTCTCTTATACACATCT`

We need to create a simple **FASTA**-formatted file that can be read by the `fastq-mcf` function in the ea-utils package.

```bash
cd
mkdir adapters
cd adapters
echo -e ">NexteraAdapter\nCTGTCTCTTATACACATCT" > nextera_adapters.fa
```
`echo -e` = The `-e` flag will make sure the new line `\n` gets evaluated properly.

If you want, you can view this file we created using the `cat nextera_adapters.fa` command.

### \*\* Rivanna lesson \*\*

Before we move on, this is a good time to understand how Rivanna's system works. Nothing that we've done up to this point has been very computationally-intensive. Because of this, we could run our commands on Rivanna's "front-end", which is a small group of shared processors available to everyone. If we were to run the next set of commands on the front-end, it's very possible that the Rivanna staff will kill our jobs and get mad at us.

To avoid this (and avoid being banned from Rivanna), we have to reserve processing cores for our own use. An overwhelming amount of detail on the many ways we can do this can be found on the research computing website: https://www.rc.virginia.edu/userinfo/rivanna/slurm/ . However, to keep it simple, we will run an "interactive job" using the `ijob` command. 

```bash
ijob -A janeslab -p standard -c 1 -t 1:00:00
```

`-A janeslab` = account to bill. To see which accounts you have access to, run the `allocations` command.

`-p standard` = partition to use. Rivanna has some specialty processors that can be massively parallelized and others that supports a lot of memory usage. We will only be working with the "standard" partition.

`-c 1` = number of cores to request. The software we are using for this step cannot utilize more than one processing core, so 1 is sufficient.

`-t 1:00:00` = amount of time to request (1 hour, 0 min, 0 sec).

If you ran the `allocations` command as suggested above, you will see how many "service-units" we have remaining. These service-units are the number of "core-hours" we have available. 1 core for 1 hour (as in the above command) is 1 service-unit. 2 cores for 1 hour = 1 core for 2 hours = 2 service-units.

**Please don't arbitrarily request many cores or many hours. These should be informed decisions. If you are unsure of how many cores or hours you need to request, ask someone with more experience.**

After running the above `ijob` command, you should see a confirmation message: `salloc: Granted job allocation ########`. We can now move on to the actual adapter trimming step.

## Adapter trimming

Similar to how we did the concatenation step, we will loop through the samples, call the software function `fastq-mcf` and provide the adapter sequence file, our sample files, and output file names.

```bash
cd /scratch/computingID/tutorial/
mkdir 2-trim
# Also make a subfolder to save the log files
mkdir 2-trim/log

SAMPLES=$(find 1-cat -name "*.fastq.gz" | cut -f 2 -d "/" | cut -f 1 -d "_" | sort -u)
for ISAMPLE in $SAMPLES
do
  # Print the sample name to show progress
  echo $ISAMPLE
  # Adapter trimming
  ~/software/ea-utils/ea-utils-master/clipper/fastq-mcf -q 10 -t 0.01 -k 0 ~/adapters/nextera_adapters.fa "./1-cat/${ISAMPLE}_R1.fastq.gz" "./1-cat/${ISAMPLE}_R2.fastq.gz" -o "./2-trim/${ISAMPLE}_R1.trim.fastq.gz" -o "./2-trim/${ISAMPLE}_R2.trim.fastq.gz" > "./2-trim/log/${ISAMPLE}.trim.log"
done
```
`-q 10 -t 0.01 -k 0` = options for the trimming that Alex from the Bioinformatics core had previously suggested. You can see the entire list of options here: https://github.com/ExpressionAnalysis/ea-utils/blob/wiki/FastqMcf.md

`-o` = output file names (appears twice for the paired end reads)

This step should only take ~15 minutes to complete, but we reserved the processors for the full hour. We can return these cores early (think library books) with the following command:

```bash
scancel -u computingID
```

Lastly, we want to verify that the adapter trimming step had worked. Above, I mentioned that the software will trim off the adapter sequences. However, if a read is mostly just the adapter, it will end up too short to confidently align later. Knowing this, the software will remove these reads for us.

But how many reads did it remove? We can find this information in the log files. The command below will find those log files, look for specific strings in them, and get the number of reads.

```bash
cd /scratch/computingID/tutorial/

SAMPLES=$(find 2-trim/log -name *.log | cut -f 3 -d "/" | cut -f 1 -d "." | sort -u)
for ISAMPLE in $SAMPLES
do
  TOTALREADS=$(grep "Total reads" 2-trim/log/${ISAMPLE}.trim.log | cut -f 3 -d " ")
  TOOSHORT=$(grep "Too short" 2-trim/log/${ISAMPLE}.trim.log | cut -f 5 -d " ")
  REMAINING=$(( $TOTALREADS - $TOOSHORT )) # Double parentheses allows us to do math
echo -e "|"$ISAMPLE"|"$TOTALREADS"|"$TOOSHORT"|"$REMAINING"|"
done
```

This should print out a small table. Hopefully the variable names in the `echo` command above is clear enough to identify what each column represents. You should notice that ~40,000 reads are removed from each sample, retaining ~7 million reads per sample.

```
|MADM-bead1|7204230|40877|7163353|
|MADM-bead2|6917269|43976|6873293|
|MADM-bead3|7457415|43945|7413470|
|MADM-bead4|7547838|42096|7505742|
|MADM-bead5|6970308|37084|6933224|
|MADM-bead6|7138946|43154|7095792|
```