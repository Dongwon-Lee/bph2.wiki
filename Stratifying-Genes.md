There is one script that performs the following:

   * Identify top N genes (N=5,000~10,000) from each of the four BP-relevant tissues
   * Define gene regions 
   * Stratify gene regions based on gene annotations and CRE

Dependency:
   * bedtools

Script: 

```python create_annotation_files.py```

Notes:
   * GTEx median TPM file, Gencode annotation file, and CRE region files are used as inputs.
   * The output of this file will be analyzed 