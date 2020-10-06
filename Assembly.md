# _De novo_ assembly of short reads
## Overview

Most sequencing machines are unable to produce long reads, and even when they do they don't produce a single read per chromosome. 
Moreover, the sequencers currently able to produce _long reads_ (Oxford Nanopore and PacBio) usually have a higher error-rate (Nanopore), a higher cost-per-base (PacBio) and a lower throughput if compared with the more commonly available Illumina sequencers.

The sequencing of small genomes usually involves the [whole genome shotgun](https://en.wikipedia.org/wiki/Shotgun_sequencing) approach, that will produce a stack of short reads from the genome. 

Programs able to perform a [_de novo_ genome assembly](https://en.wikipedia.org/wiki/De_novo_sequence_assemblers) are then used to create a consensus, usually becoming a set of _contiguous sequences_ (known as [**contigs**](https://en.wikipedia.org/wiki/Contig)).


## Gzip compression

A popular compression tool used in Linux servers is called `gzip`. Unlike other compression systems, it's only able to compress a single file at the time, but this has some advantages, as we'll see.

Go to the `phage` directory we found yesterday. If you don't remember where it is:
```
find ~ -name "phage" -type d
```

Now that you found it:
```
cd ~/learn_bash/phage/
```

let's check the size of some files:
```
ls -lh *f
```

now let's compress the very same files (they will get a `.gz` suffix):
```
gzip *f
ls -lh *f.gz
```

To decompress them:
```
gunzip *.gz
```

## Our input files

To start, create a directory called  _denovo_, placed inside your home directory:
```
mkdir ~/denovo
```

Now we want to locate input reads. Usual extensions from reads from a machine are .fastq or .fq, but being usually large files, they are compressed with `gzip`:

```
find ~/learn_bash -name "*.fastq.gz" | sort
``` 

You should find at least 6 files (3 pairs):
```txt
/home/ubuntu/learn_bash/phage/reads/sample1_R1.fastq.gz
/home/ubuntu/learn_bash/phage/reads/sample1_R2.fastq.gz
/home/ubuntu/learn_bash/phage/reads/sample2_R1.fastq.gz
/home/ubuntu/learn_bash/phage/reads/sample2_R2.fastq.gz
/home/ubuntu/learn_bash/phage/reads/sample3_R1.fastq.gz
/home/ubuntu/learn_bash/phage/reads/sample3_R2.fastq.gz
```
These are [paired reads](https://thesequencingcenter.com/knowledge-base/what-are-paired-end-reads/), meaning that R1 and R2 files are coming from the same library and contain the forward and reverse read, respectively.



Now try to:
* Decompress them
* Have a look at their structure (using `less -S`)
* Count the lines
* Re-compress them

## Seqkit to count the number of reads

We can use one of the many programs to calculate statistics about FASTQ files:

```
seqkit stats ~/learn_bash/phage/reads/*fastq.gz

seqfu count ~/learn_bash/phage/reads/*fastq.gz
```
## The "SPAdes" assembly program

In our server there is a version of SPAdes pre-installed. To learn more we can check the [online documentation](https://github.com/ablab/spades#spades-command-line-options), but also try to see if the program comes with some help (it is usually the case). Try typing `spades.py`, and hit enter, without any parameter. 

 * Is the help page printed in the _standard output_ or in the _standard error_?
 * Save the help screen in a file called "_spades.txt_" in your freshly created _denovo_ directory.

As you could see from the manual, to assemble paired ends the (minimal) syntax is:
```txt
spades.py -1 {first_pair_fastq} -2 {second_pair_fastq} -o {new_output_directory}
```

For example:
```txt
spades.py -t 4 -1 ~/learn_bash/phage/reads/sample2_R1.fastq.gz \
  -2 ~/learn_bash/phage/reads/sample2_R2.fastq.gz -o ~/assembly
```

* What file have been created in the output directory? Ar there _FASTA_ files?
* How many sequences are there in _contigs.fasta_?
* How long are they [the size is printed in the sequence header]?


All the samples have been preassembled in the `/data` directory, so we can run a program that will check the statistics for all the assemblies:
```
seqkit stats /data/assembly-*/contigs.fasta
```

