## Adaptor trimming
Possible adapter contaminations at 3' ends can be removed using the tool [[cutadapt | https://github.com/marcelm/cutadapt]], while discarding reads shorter than 18bp: 

    ~/cutadapt -f fastq --match-read-wildcards --times 1 -e 0.1 -O 1 --quality-cutoff 6 -m 18 -a NNNNNAGATCGGAAGAGCACACGTCTGAACTCCAGTCAC -g CTTCCGATCTACAAGTT  -g CTTCCGATCTTGGTCCT -A AACTTGTAGATCGGA -A AGGACCAAGATCGGA -A ACTTGTAGATCGGAA -A GGACCAAGATCGGAA  -A CTTGTAGATCGGAAG  -A GACCAAGATCGGAAG -A TTGTAGATCGGAAGA -A ACCAAGATCGGAAGA -A TGTAGATCGGAAGAG -A CCAAGATCGGAAGAG -A GTAGATCGGAAGAGC -A CAAGATCGGAAGAGC -A TAGATCGGAAGAGCG  -A AAGATCGGAAGAGCG -A AGATCGGAAGAGCGT  -A GATCGGAAGAGCGTC -A ATCGGAAGAGCGTCG -A TCGGAAGAGCGTCGT -A CGGAAGAGCGTCGTG -A GGAAGAGCGTCGTGT -o output.r1 -p output.r2 input.r1 input.r2


For eCLIP data, it was suggested ([[Van Nostrand et. al, 2016| https://www.ncbi.nlm.nih.gov/pubmed/27018577]]) to use two rounds of adapter contamination to correct for possible double ligations events.

    ~/cutadapt -f fastq --match-read-wildcards --times 1 -e 0.1 -O 5 --quality-cutoff 6 -m 18 -A AACTTGTAGATCGGA -A AGGACCAAGATCGGA -A ACTTGTAGATCGGAA -A GGACCAAGATCGGAA -A CTTGTAGATCGGAAG -A GACCAAGATCGGAAG -A TTGTAGATCGGAAGA -A ACCAAGATCGGAAGA -A TGTAGATCGGAAGAG -A CCAAGATCGGAAGAG -A GTAGATCGGAAGAGC -A CAAGATCGGAAGAGC -A TAGATCGGAAGAGCG -A AAGATCGGAAGAGCG -A AGATCGGAAGAGCGT -A GATCGGAAGAGCGTC -A ATCGGAAGAGCGTCG -A TCGGAAGAGCGTCGT -A CGGAAGAGCGTCGTG -A GGAAGAGCGTCGTGT -o output.r1 -p output.r2 input.r1 input.r2



## Read mapping 
CLIP-seq reads can be mapped with the RNA-seq read aligner [[STAR | https://github.com/alexdobin/STAR]] ([[Dobin et. al, 2013 | https://www.ncbi.nlm.nih.gov/pubmed/23104886]]).
It allows to include genome annotations in order to enable the aligment against spliced transcripts.

    STAR --outSAMtype BAM SortedByCoordinate --runThreadN 10 --genomeDir genome_index_hg19/ --readFilesIn reads_r1 input.reads_r2 --readFilesCommand  zcat --outFilterType BySJout --outFilterMultimapNmax 1 --alignSJoverhangMin 8 --alignSJDBoverhangMin 1 --outFilterMismatchNmax 999 --outFilterMismatchNoverLmax 0.04 --scoreDelOpen -1 --alignIntronMin 20 --alignIntronMax 1000000 --alignMatesGapMax 1000000 --outFileNamePrefix STAR/ --alignEndsType EndToEnd 



## PCR duplicate removal

For CLIP-seq data it is crucial to remove PCR duplicates, to allow for an accurate crosslink site detection.
We use the tool [[UMI | https://github.com/CGATOxford/UMI-tools]] ([[ Smith et. al, 2017 | https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5340976/]]), which is able to handle errors within barcode sequences.

    umi_tools dedup -I pum2.aligned.bam --paired -S pum2.aligned.duplRm.bam
 

