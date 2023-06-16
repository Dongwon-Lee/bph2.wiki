# Calculate deltaSVM scores

* Dependency
   * lsgkm 

* Script

   ```
   gkmpredict -T 4 ${refseqf} ${modelf} ${refscoref}

   gkmpredict -T 4 ${altseqf} ${modelf} ${altscoref}

   paste ${positionf} ${refscoref} ${altscoref} | awk -v OFS="\t" '{print "chr"$2,$3-1,$3,$4,$5,$6,$7,$11-$9,$9,$11}' >${dsvmf}
   ```

* Note:
    * deltaSVM score calculation consists of two steps.  First, we calculate SVM scores of sequences with reference and alternative alleles separately using the trained model.  Second, the difference between the two scores is then calculated.  The first step is achieved by `gkmpredict` in lsgkm, and the second part is done by a simple `awk` script shown above.
    * `${refseqf}` and `${altseqf}`: FASTA files containing 21bp sequences with reference and alternative alleles to be scored by gkmpredict
    * `${modelf}`: a lsgkm model file
    * `${refscoref}` and `${altscoref}`: gkmpredict output files containing scores
    * `${positionf}`: a tab-delimited file containing information on the variants 
    * `${dsvmf}`: variant information with deltaSVM scores (8th column)
