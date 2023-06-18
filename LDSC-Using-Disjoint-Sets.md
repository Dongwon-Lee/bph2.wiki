The disjoint annotation sets are jointly evaluated in one model using LDSC

Dependency:

 * ldsc
 
Usage:

```sh ldsc_h2_multiannot.sh ${SUMSTATFN} ${EXPIDS} ${WLD} ${BASELINE} ${FREQ} ${OUTID}```

Notes:
 * ```${SUMSTATFN}```: summary statistics prepared by ldsc's ```munge_sumstats.py```
 * ```${EXPIDS}```: a list of comma(,) separated annotation IDs for LD scores
 * ```${WLD}```: weights of the SNPs, provided by LDSC
     * example: ```weights_hm3_no_hla/weights.```
 * ```${BASELINE}```: LD scores for baseline annotations, provided by LDSC. We use version 2.2.
     * example: ```1000G_Phase3_baselineLD_v2.2/baselineLD.```
 * ```${FREQ}```: frequency information, provided by LDSC
     * example: ```1000G_Phase3_frq/1000G.EUR.QC.```

example runs:

```
sh ldsc_h2_multiannot.sh \
    ukbb.sbp.sumstats.gz \
    bptissue_oc_ubiq,bptissue_oc_mixed,adrenal_oc_unique,artery_oc_unique,heart_oc_unique,kidney_oc_unique \
    weights_hm3_no_hla/weights. \
    1000G_Phase3_baselineLD_v2.2/baselineLD. \
    1000G_Phase3_frq/1000G.EUR.QC. \
    ukbbsbp_oc6ways
    
sh ldsc_h2_multiannot.sh \
    ukbb.dbp.sumstats.gz \
    bptissue_oc_ubiq,bptissue_oc_mixed,adrenal_oc_unique,artery_oc_unique,heart_oc_unique,kidney_oc_unique \
    weights_hm3_no_hla/weights. \
    1000G_Phase3_baselineLD_v2.2/baselineLD. \
    1000G_Phase3_frq/1000G.EUR.QC. \
    ukbbdbp_oc6ways
```