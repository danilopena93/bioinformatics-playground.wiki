Analyzing 16s microbiome data.

1. Download the files using SRA-tools from NCBI: https://github.com/ncbi/sra-tools

Use this command using bash shell:

`for i in {6857..7140}; do ./fastq-dump.2.9.2 --split-files ERR146$i;done`

This is based on the data found using this link 
https://www.ncbi.nlm.nih.gov/Traces/study/?acc=ERP016180

Look at the "Run" column. The numbers are serialized from ERR1466857 to ERR1467140 since they are 284 samples for this study. 
