Welcome to the PureCLIP wiki!

* [[Requirements  | https://github.com/skrakau/PureCLIP/wiki/Requirements]]

* [[Preprocess iCLIP/eCLIP data | https://github.com/skrakau/PureCLIP/wiki/Preprocessing/]]



 # PureCLIP 

    ~/pureclip -i {input.bam} -bai {input.bai} -g {input.ref} -o {output.states} -nt 10 -iv '1;2;3;'


 # PureCLIP incorporating input control experiments


    ~/pureclip -i {input.bam} -bai {input.bai} -g {input.ref} -o {output.states} -nt 10 -iv '1;2;3;' -g1g2k -ibam '/project/lincRNA_seq/eCLIP/PUM2_new/input_reads/STAR/Aligned.f.duplRm.so.R2.bam' -ibai '/project/lincRNA_seq/eCLIP/PUM2_new/input_reads/STAR/Aligned.f.duplRm.so.R2.bam.bai'



 # PureCLIP incorporating CL-motif scores

In order to incorporate CL-motifs into the model of PureCLIP, first we need to:
1. Detect crosslink sites within an input control experiment:

2. Learn CL-motifs on these sites using [DREME](http://meme-suite.org/doc/dreme.html) [cite]
3.  



    ~/pureclip -i {input.bam} -bai {input.bai} -g {input.ref} -o {output.states} -nt 10 -iv '1;2;3;' -nim 4 -fis '/project/lincRNA_seq/eCLIP/PUM2_new/FIMO_CL_MOTIFS/hmm_1_HMM_SET0.top5000_matches_thresh0.01/fimo.final.w10.m4.bed'






# PureCLIPs output
