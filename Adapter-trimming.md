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

### Adapter trimming