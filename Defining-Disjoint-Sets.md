For each transcriptional machinery (Genes, Open chromatin, and deltaSVM variants), region categories are defined based on the overlaps across the four BP-relevant tissues.

# Genes
* Input Gene region files (top 10,000 genes with +-50kb regions from the gene body):
    * Adrenal: adrenal_top10k_50kb.bed
    * Artery Tibial: artery_top10k_50kb.bed
    * HeartLV: heart_top10k_50kb.bed 
    * Kidney: kidney_top10k_50kb.bed

* Bash Scripts:
```
multiIntersectBed -i adrenal_top10k_50kb.bed \
artery_top10k_50kb.bed \
heart_top10k_50kb.bed \
kidney_top10k_50kb.bed \
>bptissue_top10k_50kb_combined.multiinter.bed

awk '$4==1 && $6==1' bptissue_top10k_50kb_combined.multiinter.bed >adrenal_unique.bed
awk '$4==1 && $7==1' bptissue_top10k_50kb_combined.multiinter.bed >artery_unique.bed
awk '$4==1 && $8==1' bptissue_top10k_50kb_combined.multiinter.bed >heart_unique.bed
awk '$4==1 && $9==1' bptissue_top10k_50kb_combined.multiinter.bed >kidney_unique.bed
awk '$4==2 || $4==3' bptissue_top10k_50kb_combined.multiinter.bed >bptissue_mixed.bed
awk '$4==4' bptissue_top10k_50kb_combined.multiinter.bed >bptissue_ubiq.bed
```

* Output gene region files:
    * Ubiquitous gene regions: bptissue_ubiq.bed
    * Mixed gene regions: bptissue_mixed.bed (shared by two or three tissues)
    * Adrenal unique gene regions: adrenal_unique.bed
    * Artery unique gene regions: artery_unique.bed
    * Heart unique gene regions: heart_unique.bed
    * Kidney unique gene regions: kidney_unique.bed

# CREs
* Input Peak files:
    * Adrenal: adrenal_best2_100k.bed
    * Artery Tibial: artery_best2_100k.bed
    * HeartLV: heart_best2_100k.bed
    * Kidney: kidney_best2_100k.bed

* Bash Scripts:
```
multiIntersectBed -i adrenal_best2_100k.bed \
artery_best2_100k.bed \
heart_best2_100k.bed \
kidney_best2_100k.bed \
>bptissue_best2_100k_oc_combined.multiinter.bed

awk '$4==1 && $6==1' bptissue_best2_100k_oc_combined.multiinter.bed >adrenal_oc_unique.bed
awk '$4==1 && $7==1' bptissue_best2_100k_oc_combined.multiinter.bed >artery_oc_unique.bed
awk '$4==1 && $8==1' bptissue_best2_100k_oc_combined.multiinter.bed >heart_oc_unique.bed
awk '$4==1 && $9==1' bptissue_best2_100k_oc_combined.multiinter.bed >kidney_oc_unique.bed
awk '$4==2 || $4==3' bptissue_best2_100k_oc_combined.multiinter.bed >bptissue_oc_mixed.bed
awk '$4==4' bptissue_best2_100k_oc_combined.multiinter.bed >bptissue_oc_ubiq.bed
```
* Output peak files
    * Ubiquitous peaks: bptissue_oc_ubiq.bed
    * Mixed peaks: bptissue_oc_mixed.bed (shared by two or three tissues)
    * Adrenal unique peaks: adrenal_oc_unique.bed
    * Artery unique peaks: artery_oc_unique.bed
    * Heart unique peaks: heart_oc_unique.bed
    * Kidney unique peaks: kidney_oc_unique.bed

# deltaSVM variants
* Input deltaSVM files (top 15th-percentile within the 100K open chromatin regions):
    * Adrenal: dsvm.adrenal_top100k_spec30_h3k27ac_avg10.1kgp3.hg19.eur.maf1.adrenal_dsvm_best2_100k.pos.bed 
    * Artery Tibial: dsvm.arteryti_top100k_spec30_h3k27ac_avg10.1kgp3.hg19.eur.maf1.artery_dsvm_best2_100k.pos.bed 
    * HeartLV: dsvm.heartlv_top100k_spec30_h3k27ac_avg10.1kgp3.hg19.eur.maf1.heart_dsvm_best2_100k.pos.bed 
    * Kidney: dsvm.kidney_top100k_spec30_h3k27ac_avg10.1kgp3.hg19.eur.maf1.kidney_dsvm_best2_100k.pos.bed 

* Bash Scripts:
```
multiIntersectBed -i \
dsvm.adrenal_top100k_spec30_h3k27ac_avg10.1kgp3.hg19.eur.maf1.adrenal_dsvm_best2_100k.pos.bed \
dsvm.arteryti_top100k_spec30_h3k27ac_avg10.1kgp3.hg19.eur.maf1.artery_dsvm_best2_100k.pos.bed \
dsvm.heartlv_top100k_spec30_h3k27ac_avg10.1kgp3.hg19.eur.maf1.heart_dsvm_best2_100k.pos.bed \
dsvm.kidney_top100k_spec30_h3k27ac_avg10.1kgp3.hg19.eur.maf1.kidney_dsvm_best2_100k.pos.bed \
>bptissue_dsvm_best2_100k_combined.multiinter.bed

awk '$4==1 && $6==1' bptissue_dsvm_best2_100k_combined.multiinter.bed >adrenal_dsvm_best2_100k_uniq.bed
awk '$4==1 && $7==1' bptissue_dsvm_best2_100k_combined.multiinter.bed >artery_dsvm_best2_100k_uniq.bed
awk '$4==1 && $8==1' bptissue_dsvm_best2_100k_combined.multiinter.bed >heart_dsvm_best2_100k_uniq.bed
awk '$4==1 && $9==1' bptissue_dsvm_best2_100k_combined.multiinter.bed >kidney_dsvm_best2_100k_uniq.bed
awk '$4==2 || $4==3' bptissue_dsvm_best2_100k_combined.multiinter.bed >bptissue_dsvm_best2_100k_mixed.bed
awk '$4==4' bptissue_dsvm_best2_100k_combined.multiinter.bed >bptissue_dsvm_best2_100k_ubiq.bed
```

* Output deltaSVM files:
    * Ubiquitous deltaSVM variants: bptissue_dsvm_best2_100k_ubiq.bed
    * Mixed deltaSVM variants: bptissue_dsvm_best2_100k_mixed.bed (shared by two or three tissues)
    * Adrenal unique deltaSVM variants: adrenal_dsvm_best2_100k_uniq.bed
    * Artery unique deltaSVM variants: artery_dsvm_best2_100k_uniq.bed
    * Heart unique deltaSVM variants: heart_dsvm_best2_100k_uniq.bed
    * Kidney unique deltaSVM variants: kidney_dsvm_best2_100k_uniq.bed

# Calculate LD scores for each set
LD scores are calculated for each disjoint category obtained from the previous steps. Refer to Calculate LD score section for the details.