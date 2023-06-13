# Trim adapter sequences

Dependency: 
 * cutadapt
 
Usage:

```sh cutadapt_atacseq.sh ${file1} ${file2} ${outdir}```

Notes:
 * `${file1}` and `${file2}` are paired-end sequencing read1 and read2, respectively.
 * trimmed reads are saved in the `${outdir}`

# Align reads

Dependency:
 * bowtie2
 * samtools

Usage:

```sh bowtie2_atacseq.sh ${trimmed1} ${trimmed2} ${bowtieidx} ${bamfile}```

Notes:
 * `${trimmed1}` and `${trimmed2}` are trimmed paired-end sequencing read1 and read2 generated from the previous step.
 * `${bowtieidx}` is the bowtie2 index prefix (pass this parameter to -x option of bowtie2) 
 * `${bamfile}` is the output bam file

# Filtering and Sorting

Dependency:
 * samtools
 * picard

Usage:

```sh postproc1_atacseq.sh ${bamfile}```

Notes:
 * `${bamfile}` is the output of the previous step
 * It only retains properly mapped reads (`-f 0x2` option) with MAPQ score >= 20.
 * It performs picard MarkDuplicates
 * It also generates statistics of bam files using `samtools stats`
 * output is `${bamfile%.bam}.flt.rd.bam`

# Identifying Tn5 insertion positions

Dependency:
 * samtools
 * bedtools

Usage:

```sh postproc2_atacseq.sh ${fbamfile}```

Notes:
 * `${fbamfile}` is the output of the previous step
 * For the reads from primary chromosomes, it identifies cut positions from both ends and shifts +4/-5bp to find cut positions of tagmentation reactions
 * The output is `${fbamfile%.bam}.bed.gz`

# MACS2 Peak Calling

Dependency:
 * macs2

Usage:

```sh macs2.atac.sh ${genome} ${expname} ${cutfile}```

Notes:
 * `${cutfile}` is the output of the previous step
 * `${expname}` is the output prefix
