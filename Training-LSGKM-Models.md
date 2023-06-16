# Preparing open chromatin data for training

1. select the top 100,000 regions from each sample
   
   `sh ../scripts/combine_top100k.sh ${srcdir} ${expid}`

   * Note:
       * gkmQC subset files are used to create the top 100,000 regions
       * ```${srcdir}```: gkmqc result directory
       * ```${expid}```: prefix of the file 
 
1. select tissue-specific regions that overlap with H3K27ac in the same tissue.

   `subtractBed -A -a ${posfile} -b ${ubiqfile} | intersectBed -c -a - -b ${h3k27acf} |awk '$6>0' >${posfile1}`
  
   * Note:
       * `${posfile}`: the top 100k regions, an output of the previous step
       * `${ubiqfile}`: common regions to exclude (encode_dhs.ubiq30.hg38.sorted.bed)
       * `${h3k27acf}`: h3k27ac peak regions `${tissue}_h3k27ac.qc.ve500.merged.bed`
       * `${posfile1}`: output bed file that goes into the training


# Training LS-GKM Models

1. generate random genomic regions as a negative set

   `python nullseq_generate.py -r ${rseed} -o ${negf} ${posfile1} ${genome} ${index_file_dir}`

   * Note:
       * `${rseed}`: specify random number seed for reproducibility.  We generate 10 different negative sets and average the models.
       * `${negf}`: output bed file for the negative sequences
       * `${posfile1}`: input bed file containing positive regions
       * `${genome}`: genome build name of the index files
       * `${index_file_dir}`: directory containing index files
       * Use `nullseq_build_indices.py` to create index files
 
1. extract genomic sequences from positive and negative training set files using the bed files obtained from the previous steps

   `python fetchseqs.py -d ${genome_dir} ${bedfn} ${bedfn_fasta}`
   
   * Note:
       * `${bedfn}`: input bed file
       * `${genome_dir}`: directory containing reference genome fasta files
       * `%{bedfn_fastsa`: ouptput fasta file 
   
1. lsgkm cross-validation

   `gkmtrain -T 16 -m 40000 -t 4 -l 11 -k 7 -d 3 -x 5 -i 1 ${posfasta} ${negfasta} ${expid}`
   
   * Note:
       * We run gkmtrain with the above specific parameter set.
           * -T: number of threads
           * -m: cache memory, 40G
           * -t: kernel type (4=wgkm)
           * -l: the total word length
           * -k: the number of informative positions within the word
           * -d: the number of maximum mismatches allowed
           * -x: cross-validation 
           * -i: a specific test set index for the cross-validation 
       * `${posfasta}`: a positive training sequence file in fasta format
       * `${posfasta}`: a negative training sequence file in fasta format
       * `${expid}`: output prefix for the results. `${expid}.cvpred.1.txt` will be saved

1. train lsgkm using all data

   `gkmtrain -T 16 -m 40000 -t 4 -l 11 -k 7 -d 3 ${posfasta} ${negfasta} ${expid}`

   * Note: 
       * We separately run gkmtrain using all data to train a model.

1. averaging models

   `python merge_lsgkm_models.py ${model1} ${model2} ... >${meged_models}`

   * Note:
       * This script is available in the lsgkm software package
       * We use this script to merge linear gkmsvm models trained on different negative sets and across different samples from the same tissue.