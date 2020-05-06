In the adapter trimming step, we manually created a FASTA-formatted file with the Nextera adapter sequence `nextera_adapters.fa`. Alex (Bioinformatics core) typically used a "master" adapter sequence file that contains all adapter sequences from Illumina. That file can be found below:

[all-illumina-adapters-with-pfos-from-alison.fa](https://github.com/mdsutcliffe/rna-seq-rivanna/blob/master/all-illumina-adapters-with-pfos-from-alison.fa)

You can copy this file into your adapters folder on Rivanna:

```bash
scp ./all-illumina-adapters-with-pfos-from-alison.fa mds5cg@rivanna.hpc.virginia.edu:/home/mds5cg/adapters/
```

Now, in order to do the adapter trimming using this file, simply change the command from `~/adapters/nextera_adapters.fa` to `~/adapters/all-illumina-adapters-with-pfos-from-alison.fa`
