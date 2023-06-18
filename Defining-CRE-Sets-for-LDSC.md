For LDSC heritability analysis, we further process the open chromatin peak data as follows:

1. LiftOver from hg38 to hg19
1. Filter out Mito, sex & unconventional chromosomes
1. Extend +-1kb from the summit of the peaks
1. merge any overlapping extended peaks

Dependency:
 * liftOver
 * bedtools

Usage:

```sh ldsc_peak_prep.sh ${fn} ${expid}```

Notes:
 * ```${fn}``` is a narrowpeak file from MACS2 peak calling in hg38 (or HOTSPOT2)
 * outputs are:
   * ```${expid}```.hg19.bed - liftOver file from hg38 to hg19 
   * ```${expid}```.hg19.qc.bed - canonical nuclear chromosomes 
   * ```${expid}```.hg19.qc.fe1000.bed - peaks extended by +-1kb from the summits
   * ```${expid}```.hg19.qc.fe1000.merged.bed - overlapped peaks merged