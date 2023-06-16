Here, we make the top 100k region sets for each tissue using the best two samples.

## Top two peak sets for each tissue
  * Adrenal
      * ENCFF429WIJ (DNase)
      * ENCFF711SUI (ATAC)
  * Artery
      * ENCFF817DBS (DNase)
      * ENCFF168OTV (ATAC)
  * Heart
      * ENCFF837QAV (DNase.UW)
      * ENCFF442IPX (DNase.Duke)
  * Kidney
      * T1-Unsort_S14 (ATAC)
      * ADC9010_2B (ATAC)

## Making a CRE set

Dependency:
 * bedtools
 
Usage:

```sh make_oc_best2_top100k.sh ${expid1} ${expid2} ${outfile}```

Notes:
 * This script should be executed after the previous step was done
 * ```${expid1}``` and ```${expid2}``` are the output prefix for the two best samples, used in the [peak calling step](https://github.com/Dongwon-Lee/bph2/wiki/Peak-Calling-and-QC) 
 * ```${outfile}``` contains the top 100k peaks after merging the two best peak files
