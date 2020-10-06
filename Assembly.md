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

---

For the roadrunners:
## Short reads mapping with BWA

### The "SAM" format
The advent of NGS made it necessary to have a standard format (the ["SAM" format](https://en.wikipedia.org/wiki/SAM_(file_format))), to store sequence mappings. It's a highly structured TSV file (tab-delimited) with a mandatory header section (lines starting with '@').

### Indexing the genome

This is a one-step procedure: when you download a new FASTA file to be used as a reference for the alignment, you have to index it first.
```
bwa index  ~/learn_bash/phage/vir_genomic.fna
```

Check with _ls_ what happened inside the "phage" directory, are there new files?

### Create a dummy query file

The ideal way to test a mapper, is to create a synthetic file with sequences coming from the reference. You can copy and paste some bits of the genome in a new document, or use this example to be called `~/reads.fa` (use nano, of course).
```txt
>0-Lambda:980-1040
GCCTACTTTATAGAGCATAAGCAGCGCAACACCCTTATCTGGTTGCCGACGGATGGTGATG
>1-Lambda:100-200
CTCTGAAAAGAAAGGAAACGACAGGTGCTGAAAGCGAGGCTTTTTGGCCTCTGTCGTTTCCTTTCT
CTGTTTTTGTCCGTGGAATGAACAATGGAAGTCAA
>2a-Lambda:100-200_INS
CTCTGAAAAGAAAGGAAACGACAGGTGCTGAAAGCGAGGCTTTTTGGCCTCTcagataGTCGTTTC
CTTTCTCTGTTTTTGTCCGTGGAATGAACAATGGAAGTCAA
>2b-Lambda:100-200_DEL
CTCTGAAAAGAAAGGAAACGACAGGTGCTGAAAGCGAGGCTTTTTGGCCTCTTTCCTTTCTCTGTT
TTTGTCCGTGGAATGAACAATGGAAGTCAA
>3-Lambda:100-200_RC
TTGACTTCCATTGTTCATTCCACGGACAAAAACAGAGAAAGGAAACGACAGAGGCCAAAAAGCCTC
GCTTTCAGCACCTGTCGTTTCCTTTCTTTTCAGAG
>4-Lambda:500-540
ACTCCGCTGAAGTGGTGGAAACCGCATTCTGTACTTTCGTG
>5-Lambda:500-540_RC
CACGAAAGTACAGAATGCGGTTTCCACCACTTCAGCGGAGT
>6-Lambda:900-940_980-1040_Errors
TGGGCAGCGACTACATaCGTGAGGTGAATGTGGTGAAGTCTGCCTACaaaaATAGAGCATAAGCAG
CGCAACACCCTTATCTGGTTGCCGtcttcgGGTcAaG
>7-Lambda:1900-1940_1980-2040
CGCCGGTATCGACTCCCAGCTGGACCGCTACGAAATGCGCGnACCGGCAGATTATTATGGGCCGCC
ACGACGATGAACAGACGCTGCTGCGTGTGGATGAGGC
```

### Alignment: first test!

The program that we will try today is a popular *mapper* called [bwa](https://github.com/lh3/bwa) and developed by [Heng Li](https://en.wikipedia.org/wiki/Heng_Li).

To thest the mapper, we'll use the small dataset that we should have created in  `~/reads.fa`.

The general syntax is `bwa mem REFERENCE QUERY > OUTPUT`:
```
bwa mem ~/learn_bash/phage/vir_genomic.fna ~/reads.fa > ~/first_alignment.sam
```
Time to inspect your first SAM file, using `less -S`.

### Alignment: a "real" dataset

Our first test used single query sequences. Illumina machines often produce paired-end files, and BWA can accept both pairs (in the correct order):
```
cd ~/learn_bash/phage/
bwa mem vir_genomic.fna reads/sample1_R1.fastq.gz reads/sample1_R2.fastq.gz > ~/course/phage.sam
```

## Samtools primer

[**samtools**](http://quinlanlab.org/tutorials/samtools/samtools.html) is the swiss-army knife for manipulating SAM files. 
We will see only the minimal pipeline to convert a SAM file to its binary version (BAM), sorting it by coordinate and finally indexing it.

This is a mock workflow, where I did put  `{placeholders}` inside curly brackets. Try to adapt it for your needs (your final goal is to have a sorted BAM file called `~/course/test.bam`):

```
# Convert SAM to BAM
samtools view -b {sam_file} > {bam_output}
 
# Sort a BAM file 
samtools sort -o {sorted_bam} {unsorted_bam} 
 
# Indexing a _sorted_ BAM file
samtools index {sorted_bam}
# see with an 'ls' that a new file has been created
```

Now that you have a (sorted) BAM file, you can have a look using samtools view:
```
samtools view {bam_file} | less -S 
```

### Pipe master

Let's check this:
```
bwa mem vir_genomic.fna reads/sample1_R1.fastq.gz reads/sample1_R2.fastq.gz > ~/course/phage.sam

samtools view -b phage.sam > phage_unsorted.bam

samtools sort -o phage.bam phage_unsorted.bam


```

and compare with this:
```
bwa mem vir_genomic.fna reads/sample1_R1.fastq.gz reads/sample1_R2.fastq.gz  | samtools view -b | samtools sort -o phage.bam
```