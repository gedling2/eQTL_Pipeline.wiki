# Alignment of Filtered Quality Controlled Samples to Genome

All quality controlled samples were aligned to the reference genome "". PE (paired-end) and SE (single-end) samples were aligned separately. 

## Alignment of reads using CLCBio

Quality controlled samples were aligned to the reference genome using CLCBio. Parameters were set to

## Exporting BAM files from CLCBio

BAM files were exported from CLCBio. BAM files were filtered using Samtools into SE reads and PE reads. The output was used for FeatureCounts. 