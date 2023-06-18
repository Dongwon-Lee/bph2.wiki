# Stratifying CREs by their ubiquitousness and their target genes' ubiquitousness

Dependency:
 * bedtools

Scripts:

* split genes based on their ubiquitousness
```
multiIntersectBed -i \
    Adrenal_genes_top10k_50kb_nsrt.m.bed \
    ArteryTi_genes_top10k_50kb_nsrt.m.bed \
    HeartLV_genes_top10k_50kb_nsrt.m.bed \
    KidneyCo_genes_top10k_50kb_nsrt.m.bed >bptissues_genes_top10k_50kb_multiinter.bed

awk '$4==4' bptissues_genes_top10k_50kb_multiinter.bed >bptissues_genes_top10k_50kb_multiinter.ubiq.bed
awk '$4!=4 && $6==1' bptissues_genes_top10k_50kb_multiinter.bed >bptissues_genes_top10k_50kb_multiinter.adrenal_pos.bed
awk '$4!=4 && $7==1' bptissues_genes_top10k_50kb_multiinter.bed >bptissues_genes_top10k_50kb_multiinter.artery_pos.bed
awk '$4!=4 && $8==1' bptissues_genes_top10k_50kb_multiinter.bed >bptissues_genes_top10k_50kb_multiinter.heart_pos.bed
awk '$4!=4 && $9==1' bptissues_genes_top10k_50kb_multiinter.bed >bptissues_genes_top10k_50kb_multiinter.kidney_pos.bed
```

* split CREs based on the ubiquitousness of gene expression
```
for tis in adrenal artery heart kidney; do
    intersectBed -a ${tis}_best2_100k.bed -b bptissues_genes_top10k_50kb_multiinter.ubiq.bed \
    >${tis}_best2_100k.gene_ubiq.bed

    intersectBed -a ${tis}_best2_100k.gene_ubiq.bed -b bptissue_oc_ubiq.bed \
    >${tis}_best2_100k.gene_ubiq.cre_ubiq.bed

    subtractBed -a ${tis}_best2_100k.gene_ubiq.bed -b bptissue_oc_ubiq.bed \
    >${tis}_best2_100k.gene_ubiq.cre_nonubiq.bed

    intersectBed -a ${tis}_best2_100k.bed -b bptissues_genes_top10k_50kb_multiinter.${tis}_pos.bed \
    >${tis}_best2_100k.gene_${tis}_nonubiq.bed

    intersectBed -a ${tis}_best2_100k.gene_${tis}_nonubiq.bed -b bptissue_oc_ubiq.bed \
    >${tis}_best2_100k.gene_${tis}_nonubiq.cre_ubiq.bed

    subtractBed -a ${tis}_best2_100k.gene_${tis}_nonubiq.bed -b bptissue_oc_ubiq.bed \
    >${tis}_best2_100k.gene_${tis}_nonubiq.cre_nonubiq.bed
done
```