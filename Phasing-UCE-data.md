# Phasing UCE data
First you access the result file from the UCE mapping from the phyluce pipeline. The file contains all UCE contigs for all samples and is usually called:  
`complete.fasta`  
This file has to be separated into the different samples:  
`grep “sample1” -A 1 complete.fasta > sample1.fasta`  
`grep “sample2” -A 1 complete.fasta > sample2.fasta`  
`etc…`  
_(but attention when samples are named like sample1 vs. sample10 to not extract sequences from two samples into one separate file)._  
These separate files are the new templates for the mapping of the raw reads. The raw read files (.fq) are mapped against the respective separate fasta file. The script for mapping and phasing is available on this github page.  
`sh mapping_phasing.sh folder_with_reads_for_X/ sampleX.fasta`  
After mapping and phasing the UCEs for all samples, extract the \*.allele.0.fasta and \*.allele.1.fasta files from the results folder of each sample and copy them all into one joined folder. Now join all these files into one fasta file:  
`cat \*.allele.\*.fasta > joined.fasta`  
The file joined.fasta containes the consensus sequences of both alleles for each sample/uce. This file needs to be edited before alignment:  
`[tobias@compute-0-7 alignment]$ sed -i -e 's/[ywrksmn]/?/g' joined.fasta`  
  
`[tobias@compute-0-7 alignment]$ sed -i -e 's/[YWRKSMN]/?/g' joined.fasta`  
  
`[tobias@compute-0-7 alignment]$ sed -i 's/a/A/g' joined.fasta`  
  
`[tobias@compute-0-7 alignment]$ sed -i 's/t/T/g' joined.fasta`  
  
`[tobias@compute-0-7 alignment]$ sed -i 's/c/C/g' joined.fasta`  
  
`[tobias@compute-0-7 alignment]$ sed -i 's/g/G/g' joined.fasta`  
  
`[tobias@compute-0-7 alignment]$ sed -i 's/uCe/uce/g' joined.fasta`  
  
`[tobias@compute-0-7 alignment]$ sed -i -e 's/\(uce-[0-9]*\).*/& |\1/' joined.fasta`  
  
Then start the alignment with:  
`[tobias@compute-0-7 alignment]$ seqcap_align_2.py --fasta joined.fasta --output alignment/fasta/ --taxa 20 --aligner mafft --output-format fasta --cores 8`  


