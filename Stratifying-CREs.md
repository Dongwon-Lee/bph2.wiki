# CRE classification based on their potential target genes' tissue specificity

The objective is to classify CREs (open chromatin regions) based on two different criteria, i.e., tissue specificity of the CREs and tissue specificity of their target genes. This method involves the classification of genes based on their expression profiles across four BP tissues. Following the gene classification, CREs within regions of genes in each category are identified. It is important to note that some of the CREs may be considered in more than one gene category because gene regions are not mutually exclusive.

## Classifying genes based on their expression profile
Usage: 

   ```
   Rscript classify_genes_four_bp_tissues.R \
       Adrenal_genes_top10k_50kb.bed \
       ArteryTi_genes_top10k_50kb.bed \
       HeartLV_genes_top10k_50kb.bed \
       KidneyCo_genes_top10k_50kb.bed
   ```
   
Note:
   * This script will generate the following outputs:
      * bptissues_genes_combined_top10k_50kb.bed
      * bptissues_genes_artery_spec_top10k_50kb.bed
      * bptissues_genes_adrenal_spec_top10k_50kb.bed
      * bptissues_genes_heart_spec_top10k_50kb.bed
      * bptissues_genes_kidney_spec_top10k_50kb.bed
      * bptissues_genes_ad_he_top10k_50kb.bed
      * bptissues_genes_ad_ar_top10k_50kb.bed
      * bptissues_genes_ad_ki_top10k_50kb.bed
      * bptissues_genes_he_ar_top10k_50kb.bed
      * bptissues_genes_he_ki_top10k_50kb.bed
      * bptissues_genes_ar_ki_top10k_50kb.bed
      * bptissues_genes_ad_he_ar_top10k_50kb.bed
      * bptissues_genes_ad_he_ki_top10k_50kb.bed
      * bptissues_genes_ad_ar_ki_top10k_50kb.bed
      * bptissues_genes_he_ar_ki_top10k_50kb.bed
      * bptissues_genes_ubiq_top10k_50kb.bed

Any overlapping regions were further merged

```
for tissue in adrenal artery heart kidney; do
    mergeBed -i bptissues_genes_${tissue}_spec_top10k_50kb.bed >bptissues_genes_${tissue}_spec_top10k_50kb.merged.bed
done

mergeBed -i bptissues_genes_ad_he_top10k_50kb.bed >bptissues_genes_ad_he_top10k_50kb.merged.bed
mergeBed -i bptissues_genes_ad_ar_top10k_50kb.bed >bptissues_genes_ad_ar_top10k_50kb.merged.bed
mergeBed -i bptissues_genes_ad_ki_top10k_50kb.bed >bptissues_genes_ad_ki_top10k_50kb.merged.bed
mergeBed -i bptissues_genes_he_ar_top10k_50kb.bed >bptissues_genes_he_ar_top10k_50kb.merged.bed
mergeBed -i bptissues_genes_he_ki_top10k_50kb.bed >bptissues_genes_he_ki_top10k_50kb.merged.bed
mergeBed -i bptissues_genes_ar_ki_top10k_50kb.bed >bptissues_genes_ar_ki_top10k_50kb.merged.bed

mergeBed -i bptissues_genes_ad_he_ar_top10k_50kb.bed >bptissues_genes_ad_he_ar_top10k_50kb.merged.bed
mergeBed -i bptissues_genes_ad_he_ki_top10k_50kb.bed >bptissues_genes_ad_he_ki_top10k_50kb.merged.bed
mergeBed -i bptissues_genes_ad_ar_ki_top10k_50kb.bed >bptissues_genes_ad_ar_ki_top10k_50kb.merged.bed
mergeBed -i bptissues_genes_he_ar_ki_top10k_50kb.bed >bptissues_genes_he_ar_ki_top10k_50kb.merged.bed
```

## Identifying CREs in each gene category
Next, we identify CREs in each category

```
intersectBed -wo -a bptissues_genes_ubiq_top10k_50kb.merged.bed \
    -b ../../bp_tissues_best2_100k_ldsc/bptissue_best2_100k_oc_combined.multiinter.bed \
    >bptissues_genes_ubiq_top10k_50kb.merged.best2_100k_oc_multinter.bed

for tissue in adrenal artery heart kidney; do
    intersectBed -wo -a bptissues_genes_${tissue}_spec_top10k_50kb.merged.bed \
    -b ../../bp_tissues_best2_100k_ldsc/bptissue_best2_100k_oc_combined.multiinter.bed \
    >bptissues_genes_${tissue}_spec_top10k_50kb.merged.best2_100k_oc_multinter.bed
done

for tissue in ad_he ad_ar ad_ki he_ar he_ki ar_ki; do
    intersectBed -wo -a bptissues_genes_${tissue}_top10k_50kb.merged.bed \
    -b ../../bp_tissues_best2_100k_ldsc/bptissue_best2_100k_oc_combined.multiinter.bed \
    >bptissues_genes_${tissue}_top10k_50kb.merged.best2_100k_oc_multinter.bed
done

for tissue in ad_he_ar ad_he_ki ad_ar_ki he_ar_ki; do
    intersectBed -wo -a bptissues_genes_${tissue}_top10k_50kb.merged.bed \
    -b ../../bp_tissues_best2_100k_ldsc/bptissue_best2_100k_oc_combined.multiinter.bed \
    >bptissues_genes_${tissue}_top10k_50kb.merged.best2_100k_oc_multinter.bed
done
```

## Calculating proportions and making a heatmap

Dependency:
 * tidyverse R Package

Script:
```
Rscript CRE_by_genes_heatmap.R
```