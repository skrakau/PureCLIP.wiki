Welcome to the PureCLIP wiki!

PureCLIP is a tool to detect protein-RNA interaction footprints from single-nucleotide CLIP-seq data, such as iCLIP and eCLIP.

Before you start, please check 

* [[Requirements  | https://github.com/skrakau/PureCLIP/wiki/Requirements]]

* [[Preprocess iCLIP/eCLIP-seq reads | https://github.com/skrakau/PureCLIP/wiki/Preprocessing/]]

We use the [[PUM2 eCLIP data | https://www.encodeproject.org/experiments/ENCSR661ICQ/]] from ENCODE ([[Van Nostrand et. al, 2016| https://www.ncbi.nlm.nih.gov/pubmed/27018577]]), preprocessed as described in the previous step.
Alternatively for testing you can download the preprocessed [[ENCODE data | https://www.encodeproject.org/files/ENCFF280ONP/@@download/ENCFF280ONP.bam]] (would need extract R2 !).

 ## PureCLIP 
PureCLIP starts with mapped reads, to be precise it assumes only reads containing information about potential truncation events: R1 for iCLIP data and R2 for eCLIP data.

    ~/pureclip -i pum2.aligned.pooled.R2.bam -bai pum2.aligned.pooled.R2.bam.bai -g ref.fasta -o PureCLIP.crosslink_sites.bed -nt 10 -iv '1;2;3;'

With --iv the chromosomes (or transcripts) can be specified that are used to learn the parameters of PureCLIPs HMM.
This reduces the memory consumption and runtime.
Usually, learning on a small subset of the chromosomes, e.g. Chr1-3, does not impair the results noticeable.
However, in the case of very sparse data this can be adjusted.



 ## PureCLIP incorporating input control experiments


    ~/pureclip -i pum2.aligned.pooled.R2.bam -bai pum2.aligned.pooled.R2.bam.bai -g hg19_ref.fasta -o PureCLIP.crosslink_sites.cov_inputSignal.bed -nt 10 -iv '1;2;3;' -g1g2k -ibam input_pum2.aligned.pooled.R2.bam -ibai input_pum2.aligned.pooled.R2.bam.bai





 ## PureCLIP incorporating CL-motif scores

In order to incorporate CL-motifs into the model of PureCLIP, first we need to compute position-wise CL-motif scores, indicating the positions CL-affinity.
You can skip the first two points and use the provided precompiled list of [common_CL-motifs](https://github.com/skrakau/PureCLIP_data/blob/master/common_CL-motifs/dreme.w10.k4.xml).
However, it might be more accurate to use the CL-motifs specific to the used eCLIP experiment.

1. Detect crosslink sites within an input control experiment:

2. Learn CL-motifs on these sites using [DREME](http://meme-suite.org/doc/dreme.html) ([[ Bailey et. al, 2011| https://www.ncbi.nlm.nih.gov/pubmed/21543442]])
3. Use [FIMO](http://meme-suite.org/doc/fimo.html) ([[Grant et. al, 2011| https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3065696/]]) to compute motif occurrences associated with a score within your reference.

    ~/compute_CLmotif_scores.sh 

The computed scores are then handed over to PureCLIP, together with the parameter -nim 4, indicating that scores with associated motif IDs 1-4 will be used (Default: only scores with motif ID 1 will be used). 

    ~/pureclip -i pum2.aligned.pooled.R2.bam -bai pum2.aligned.pooled.R2.bam.bai -g hg19_ref.fasta -o PureCLIP.crosslink_sites.cov_CLmotifs.bed -nt 10 -iv '1;2;3;' -nim 4 -fis fimo_occurences.w10.m4.bed




## PureCLIPs output

The main output of PureCLIP is a BED6 file, containing individual crosslink sites together with a score:

chromosome, start, start+1, state=3, score, strand

Optionally, if an output file for binding regions is specified with --or, individual crosslink sites with a distance <= d (specified with --dm) are merged and given out in a separate BED7 file:

chromosome, start, end, ., score, strand, score1;score2;score3;

where the 5th column is the sum of the crosslink site scores, while the 7th column contains the individiual crosslink scores.     