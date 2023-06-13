# Preprocessing of DNase-seq

Dependency: 
 * samtools
 * bedtools 2.27.1
 
Usage:

```sh preproc_dnase_bam.sh ${input_bam_file} ${output_prefix}```

Notes:

 * This step will generate bed.gz file that will be used as an input for macs2 peak calling below
 * ENCFF837QAV, ENCFF021QCV, ENCFF442IPX, ENCFF105UBR, and ENCFF074OHR are single-end DNase-seq and does not need preprocessing.

# Preprocessing of ATAC-seq

Dependency: 
 * samtools
 * bedtools 2.27.1
 
Usage:

```sh preproc_atac_bam.sh ${input_bam_file} ${output_prefix}```

Note:
 * similar to ```preproc_dnase_bam.sh```, it will generate bed.gz file that will be used as an input for macs2 peak calling