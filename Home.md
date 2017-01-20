# How to prepare and analyze UCE data - from raw data to phylogenetic inference
Author: Tobias Hofmann

_The following steps are a documentation of the workflow for the processing and analysis of a UCE dataset, using the phyluce software package for data preparation and MPEST or mrbayes for species tree inference. The examples of the commands/outputs/config-files are case specific and have to be altered accordingly if used for a different dataset. Some of the example commands and explanations are specific for the Gothenburg University cluster "Albiorix" but work of course with few path-alterations as well on other clusters or personal machines._  
  
_Ultraconserved elements (UCEs) are very conserved, short regions (100-200 bps), which are distributed across the genome. There are selected UCE-probe-sets for sequence capture available, specific for different, broadly defined organism groups (e.g. amniotes, fish, etc.), which contain several thousands of selected ultraconserved loci. Due to the very conserved nature of these short loci, they are very suitable candidates for sequence capture across a wide range of taxa. The phylogenetic information lies in the flanking regions of the ultraconserved core-regions, which can be amplified by sequence capture together with the core sequence. For more information about UCEs see [http://ultraconserved.org/](http://ultraconserved.org/)._  
  
_This manual is to be seen as a documented workflow, which is largely based on the information given on the github page of the phyluce developers (see [https://github.com/faircloth-lab/phyluce](https://github.com/faircloth-lab/phyluce))._
***  
_After successfully installing the phyluce software package on your local machine or server, it is crucial to set /usr/local/anaconda/bin as your working directory. You do this by replacing the "export PATH="...." line in your local ~/.bashrc file with the following:_  

`export PATH="/usr/local/anaconda/bin:/usr/local/anaconda/jar:$PATH:/usr/local/bin"`

## 1. Read count
This command counts the lines in each fastq file:  
  
`$ for i in *.gz; do echo $i; gunzip -c $i | grep -c '^+$'; done`  
  
To save the readcount outcome, you can print the results into a textfile (append `> textfile.txt` to the above command).

## 2. Adapter and quality trimming
The following steps are based on the instructions from https://github.com/faircloth-lab/phyluce/blob/master/docs/quality-control.rst and modified to work on the Albiorix cluster (local cluster in Gothenburg, Sweden). If you are using this software on a different cluster or your own computer the workflow will be the same, you might just have to alter the installation-paths of specific programs in some of the commands.

First create a config file (your-illumiprocessor.conf):  
  
`$ touch your-illumiprocessor.conf`  
  
Below you find an example of how the content of the config file should look like (example from a specific dataset). The zipped raw fastq files that were used in this example were named  
2_S1_L001_R1_001.fastq.gz  
2_S1_L001_R2_001.fastq.gz  
3_S2_L001_R1_001.fastq.gz  
etc...  
First you give the sequences of the two adapters (section "adapters"), then the sequences of the barcodes that were used in the library preparation (section "tag sequences") and which sample they belong to (in this case the samples were given ID numbers 2, 3, 4, etc...). The next section "tag-map" is simply to tell the program how to translate from the file-names of the raw fastq files to the sample IDs used in the previous section "tag sequences". The "names" section at the end of the file is used to define how the output files shall be named, in this example the sample ID's were chosen as the new names, but you could put your species names here or anything you want:  
***
[adapters]  
i7:GATCGGAAGAGCACACGTCTGAACTCCAGTCAC*ATCTCGTATGCCGTCTTCTGCTTG  
i5:AATGATACGGCGACCACCGAGATCTACACTCTTTCCCTACACGACGCTCTTCCGATCT  
  
[tag sequences]  
2:AACGTGAT  
3:AAACATCG  
4:ATGCCTAA  
5:ACATTGGC  
6:CAGATCTG  
9:CATCAAGT  
17:ATTGAGGA  
19:GCCACATA  
34:GGAGAACA  
43:GTCTGTCA  
  
[tag map]  
2_S1:2  
3_S2:3  
4_S3:4  
5_S4:5  
6_S5:6  
9_S6:9  
17_S7:17  
19_S8:19  
34_S9:34  
43_S10:43  
  
[names]  
2_S1:2  
3_S2:3  
4_S3:4  
5_S4:5  
6_S5:6  
9_S6:9  
17_S7:17  
19_S8:19  
34_S9:34  
43_S10:43  
***
  
From the folder containing the .conf file and a folder (demultiplexed) with all the zipped demultiplexed reads run the following command (check which location trimmomatic is installed in):

`$ illumiprocessor --trimmomatic /usr/local/anaconda/jar/trimmomatic.jar --input demultiplexed/ --output uce-clean/ --config your-illumiprocessor.conf --cores 12 --verbosity INFO`  
  
Note: It might happen that this command will work just fine and you see no errors or warnings but trimmomatic might still produce corrupt zip files at the end of trimming (unexpected ending of file). To ensure if the resulting trimmed zipped files are valid and will work for the further steps, control each zip file in the folder split-adapter-quality-trimmed with the command:  

`$ gunzip –t yourtrimmedread1.fastq.gz`
  
If you find that some of the files return the error message "unexpected end of file" or have other problems with the gunzip command, try to run these files separately through the illumiprocessor (instead of the complete dataset at once), this usually solves the problem.  
  
## 3. Assembly

The mapping can be done with different programs (documentation: https://github.com/faircloth-lab/phyluce/blob/master/docs/assembly.rst), which are all part of the phyluce package (assemblo_velvet, assemblo_abyss and assemblo_trinity). All three programs work very similarly. You need to create a configuration file first (assembly.conf) which is the same for all three programs and contains the information of the sample ID and the path to the respective file-folder (see example below), which is containing the trimmed files resulting from the above steps.  
***  
[samples]  
2:/home/tobias/NGS_data/data/uce-clean/2  
3:/home/tobias/NGS_data/data/uce-clean/3  
4:/home/tobias/NGS_data/data/uce-clean/4  
5:/home/tobias/NGS_data/data/uce-clean/5  
6:/home/tobias/NGS_data/data/uce-clean/6  
9:/home/tobias/NGS_data/data/uce-clean/9  
17:/home/tobias/NGS_data/data/uce-clean/17  
19:/home/tobias/NGS_data/data/uce-clean/19  
34:/home/tobias/NGS_data/data/uce-clean/34  
43:/home/tobias/NGS_data/data/uce-clean/43  
***
  
After creating the .conf file you want to run one of the three above mentioned programs to assemble your reads. You can only do this from node0 and you should reserve 12 cores with the following login command:  
  
`$ qlogin -pe mpich 12 -q node0`
  
Then, from node0, run the following command (in this case we are using assemblo_abyss):  

`$ python /usr/local/anaconda/bin/assemblo_abyss.py --config assembly.conf --output assembly --kmer 35 --subfolder split-adapter-quality-trimmed/ --cores 12 --clean --log-path log`  
  
Note: If the command doesn't work you should check if you are running the program from the correct location. assemblo_abyss.py and its dependencies work on Albiorix best from node0. If the error message says something like "unexpected ending of file", a problem might have occurred in the previous trimming step (see note at end of previous chapter "2. Adapter and quality trimming").  
Assemblo_abyss replaces degenerate bases in the reads (symbols like N etc. which can stand for multiple alternative bases) with random nucleotides, since these symbols cause problems in further steps. The resulting final file is saved as contigs.fasta. The unmodified file, containing the original degenerate symbols is stored as out_k35-contigs-velvet.fa.  
  
## 4. Mapping contigs against UCE set  
  
Download the reference fasta (probe order file). The correctly modified version of this file should be downloaded with the following command (check which probe set was used, in this example we download the 2,5k amniotes set):  
  
`$ wget https://raw.githubusercontent.com/faircloth-lab/uce-probe-sets/master/uce-2.5k-probe-set/uce-2.5k-probes.fasta --no-check-certificate`  
  
All the contigs.fasta files should be in the directory contigs/ which assemblo_abyss produced in the previous step. From within the folder containing the contigs/ folder and the uce-2.5k-probes.fasta reference file (and an empty log/ folder) run the following command (on node0):  
  
`$ match_contigs_to_probes.py --contigs contigs/ --probes uce-2.5k-probes.fasta --output mapped_uce/ --log-path log`  
  
It is VERY IMPORTANT in this step that the names of the .fasta files are in the following format:  
genus_species1.fasta  
When trying to run the command below with the fasta files being named by e.g. their ID no. (i.e. 2.contigs.fasta, 3.contigs.fasta, etc.), the following error occurrs:  

> 2015-01-27 10:40:05,710 - match_contigs_to_probes - CRITICAL - Database already exists  
> 2015-01-27 10:40:05,710 - match_contigs_to_probes - CRITICAL - Cannot create database  
> Traceback (most recent call last):  
>   File "/usr/local/anaconda/bin/match_contigs_to_probes.py", line 340, in <module> main()  
>   File "/usr/local/anaconda/bin/match_contigs_to_probes.py", line 254, in main uces  
>   File "/usr/local/anaconda/bin/match_contigs_to_probes.py", line 129, in create_probe_database  
>     raise sqlite3.OperationalError("Cannot create database")  
> sqlite3.OperationalError: Cannot create database  
  
Match_contigs_to_probes creates a .lastz file for each sample, but for now what is interesting is the probe.matches.sqlite file which can be opened with sqlite3:  
  
`$ sqlite3 probe.matches.sqlite`  
  
In sqlite3 you can view the tables contained in this file and filter them by custom settings. First turn on the following settings:  
  
`sqlite> .mode columns`  
`sqlite> .headers on`  
`sqlite> .nullvalue .`  
  
Then view the tables contained in the file with this command:  
  
`sqlite> .tables`  
  
The file contains the tables "match_map" and "matches". One can choose different options of what sqlite shall display. The following command prints all those uce loci that were found in all samples. The result can be printed into an excel file (in this case "complete.csv").  
  
`sqlite> .mode csv`  
`sqlite> .output /home/tobias/complete.csv`  
`sqlite> SELECT * FROM matches WHERE a_a9 = 1`  
   `...> AND a_a5 = 1`  
   `...> AND a_a6 = 1`  
   `...> AND a_a4 = 1`  
   `...> AND a_a34 = 1`  
   `...> AND a_a19 = 1`  
   `...> AND a_a3 = 1`  
   `...> AND a_a43 = 1`  
   `...> AND a_a2 = 1`  
   `...> AND a_a17 = 1;`  
  
You might also want to generate another excel file "incomplete.csv", containing the whole dataset (all loci enriched from all taxa), which you do with this command:  
  
`sqlite> .headers on`  
`sqlite> .mode csv`  
`sqlite> .output /home/tobias/incomplete.csv`  
`sqlite> SELECT * FROM matches LIMIT 3000;`  
  
In the next step we are extracting the loci that we want (either complete or incomplete dataset, we are using the program get_match_counts.py) and write them into a .conf config file for the program get_fastas_from_match_counts.py to extract the desired sequences from the assembled UCE fasta files. Therefore we first need to create a .conf file for get_match_counts.py listing the taxa we want to include. The .conf file (datasets.conf) should look like in this example:  
***  
[complete]  
a_a2  
a_a3  
a_a4  
a_a5  
a_a6  
a_a9  
a_a17  
a_a19  
a_a34  
a_a43  
***  
Create an empty directory ("dataset") and run the following command from node0 to create a .conf file (complete.conf) for the complete dataset. A different command can be used to create a config file for the incomplete dataset (see https://github.com/faircloth-lab/phyluce/blob/master/docs/uce-processing.rst#id8). At this step one can also download additional UCE data (outgroups etc. and include them into the above dataset.conf file (see link above):  
  
`$ get_match_counts.py --locus-db probe.matches.sqlite --taxon-list-config datasets.conf --taxon-group 'complete' --output dataset/complete.conf`  
  
Now, after creating the complete.conf file we can run get_fastas_from_match_counts.py to create a fasta file with all the desired UCE loci (in this case those loci that could be assembled for all taxa). Run the following command from the folder containing the config file (.conf) and a folder with the contig-sequences ("contig"):  
  
`$ get_fastas_from_match_counts.py --contigs contigs/ --locus-db mapped_uce/probe.matches.sqlite --match-count-output mapped_uce/dataset/complete.conf --output mapped_uce/dataset/complete.fasta`  
  
This will create a fasta file (complete.fasta) containing all those UCE contigs from all sample-files that could be assembled for all samples.  
  
## 5. Alignment  
  
To align the loci for each taxon run the following command:  
  
`$ seqcap_align_2.py --fasta complete.fasta --output mafft_alignment/ --taxa 10 --aligner mafft --cores 8`  
(Note: you can add the --output-format flag and choose between {fasta, nexus, phylip, clustal, emboss, stockholm}, default is "nexus")  
  
Once you have alignments, it might be of interest to get a general sense of their length and composition:  
  
`$ get_align_summary_data.py --alignments mafft_alignment --cores 12`  
  
Each sequence line in the alignments contains beside the genus_species designator the name of the locus. Since we have separate alignments now, each containing the locus information in its name (locus1.nexus etc.) we want to remove the locus name from each sequence line within these alignments, to reserve the option to later concatenate some or all of the loci. To remove the locus information from each sequence line, run the following command:  
  
`$ remove_locus_name_from_nexus_lines.py --alignments mafft_alignment/ --output mafft_clean/ --taxa 10`  
  
The following command simply converts your alignments into phylip format which is required for the next step:  
  
`$ convert_one_align_to_another.py --alignments mafft_clean --output phylip/ --input-format nexus --output-format phylip --cores 8 --log-path log`  
  
## 6. Generating Gene Trees   
  
The following command will produce genetrees for each locus and further estimate the substitution model for each locus. This requires the alignments to be in strict phylip format (convert with the previously mentioned command "convert_one_align_to_another.py into phylip). Run from the cloudforest directory  (/usr/local/git/CloudForest/cloudforest) the following command (change path destinations accordingly to your file structure):  
  
`$ python cloudforest_mpi.py /home/tobias/NGS_data/data/uce-clean/assembly/mapped_uce/dataset/phylip/ /home/tobias/NGS_data/data/uce-clean/assembly/mapped_uce/dataset/cloudforest genetrees binaries/PhyML3linux64 --parallelism multiprocessing --cores 8`  
  
In the output folder (cloudforest/) you'll find the file "genetrees.tre" which contains all your genetrees and the estimated substitution model for each genetree. The following command extracts the substitution model information from each locus into a separate document.  
  
`$ split_models_from_genetrees.py --genetrees genetrees.tre --output output_models.txt`  
  
You can also create bootstrap replicates using cloudforest. The following command creates 1000 bootstrap replicates for each UCE locus:  
  
`$ python cloudforest_mpi.py /home/tobias/NGS_data/data/uce-clean/assembly/mapped_uce/dataset/phylip/ /home/tobias/NGS_data/data/uce-clean/assembly/mapped_uce/dataset/cloudforest/cloudforest_bootstrap bootstraps binaries/PhyML3linux64 --parallelism multiprocessing --cores 8 --bootreps 1000 --genetrees /home/tobias/NGS_data/data/uce-clean/assembly/mapped_uce/dataset/cloudforest/genetrees.tre `  
  
## 7. MPEST  
  
You can download MPEST [here](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/mp-est/mpest_1.4.zip)  
  
### Running the simple dataset in MPEST (no bootstrap)  
  
The genetrees in the genetrees.tre file from cloudforest need to be formatted before using the data for MPEST. This is done by removing all the information around the actual tree (e.g. tree 'chrm=uce-6496,model=HKY' = [&U]) and the branchlength information, as branchlengths are not considered by mpest anyway and can cause complications. These changes can be done easily with the replace function in a texteditor or the sed or perl command.
These commands should work in most cases:  
  
`sed -i -e 's/tree '.*' \= \[\&U\] //g' genetrees.tre`  
`sed -i -e 's/:\?[0-9]\.[0-9]*//g' genetrees.tre`  
  
Now the trees have to be rooted (required by MPEST).  
You can rather easily root your tree-files by using an R-script that is deposited on this Github page [root_trees.r](https://github.com/tobiashofmann88/UCE-data-management/blob/master/root_trees.r).  
  
You run this script by using the following command structure:  
  
`Rscript ./root_trees.r -o Florisuga ../data/topaza_trees/genetrees.tre`  
  
with "Florisuga" being the outgroup in this example and the last argument is simply the path to your genetrees file.  
  
If for some reason this script is not working for you, you can also root your trees on the following webpage:  
http://bioinformatics.publichealth.uga.edu/SpeciesTreeAnalysis/RerootTree/unrooted2rooted.php  
  
The next step is to create a control file ("control") for MPEST in order to run the program. The control file contains information about which sequences are assigned to which taxon and how many gene trees you put in and how many iterations you want the program to run etc. For more information see the [MPEST](http://www.google.se/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&ved=0CCcQFjAB&url=http%3A%2F%2Fmp-est.googlecode.com%2Ffiles%2Fmanual_mpest_1.1.pdf&ei=TI7_VLvkMoTgyQPtooHAAg&usg=AFQjCNEpsMiQy8jK0m0NnfBgJ7ct_S8zJA&sig2=sIsMg93nkoO-pN-VQHWtKA&bvm=bv.87611401,d.bGQ&cad=rjt) manual. The control file should look e.g. like this:  
***
genetrees_rooted.tree  
0  
6950387  	
100  
824 10  
topaza_2 1 a_a2  
topaza_3 1 a_a3  
topaza_4 1 a_a4  
topaza_5 1 a_a5  
topaza_6 1 a_a6  
florisuga 1 a_a9  
topaza_17 1 a_a17  
topaza_19 1 a_a19  
topaza_34 1 a_a34  
topaza_43 1 a_a43  
0  
***
Now, run mpest:  
  
`$ mpest control`  
  
### Running the bootstrap dataset in MPEST  
  
First you need to split the bootstrap file, which in this example contains all the 824 UCE loci that could be assembled for all samples and the 1000 bootstrap replicates for each locus (in total 824,000 trees!). Make sure to remove the branchlength from all of your trees (as MPEST isn't using this information anyways and for some reason it can cause troubles sometimes). Do this just as in the instructions above for the simple dataset and don't forget to then root your trees.  
Rooting the genetrees can be done as written above by using the [R-script](https://github.com/tobiashofmann88/UCE-data-management/blob/master/root_trees.r) or through the [webpage](http://bioinformatics.publichealth.uga.edu/SpeciesTreeAnalysis/RerootTree/unrooted2rooted.php) mentioned above. If you decide to use the webpage, be aware that the output, which is printed to the webpage terminal may be too big to copy it into the working memory and then paste into an text-editor. Therefore you should not copy it but directly download the webpage output to a text file using the terminal with this command:  
  
`$ curl http://www.link.com > rooted_bootstrap_genetree.tree`  
  
Next, use the split command below to chop the file up to the single bootstraps (in this case 824 lines at a time):  
  
`$ split -a 3 -d -l 824 rooted_bootstrap_genetree.tree bootstrap`  
  
The output will be 1000 files named bootstrap000 bootstrap001 … bootstrap999.  
Rename them all into .tree files by running this command:  
  
`$ for i in bootstrap*; do mv $i $i.tree; done`  
  
Now we must create an individual control file for each .tree file. Therefore print the list of the 1000 .tree files into a textdocument and insert the information required for the control file after each tree-file name, resulting into something like this:  
  
(Note: You probably want to set the amount of independent runs (4th line in control file) to "1" when running all 1000 bootstrap files).  
***
bootstrap000.tree  
0  
6950387  
1  
824 10  
topaza_2 1 a_a2  
topaza_3 1 a_a3  
topaza_4 1 a_a4  
topaza_5 1 a_a5  
topaza_6 1 a_a6  
florisuga 1 a_a9  
topaza_17 1 a_a17  
topaza_19 1 a_a19  
topaza_34 1 a_a34  
topaza_43 1 a_a43  
0
bootstrap001.tree  
0  
6950387  
1  
824 10  
topaza_2 1 a_a2  
topaza_3 1 a_a3  
topaza_4 1 a_a4  
topaza_5 1 a_a5  
topaza_6 1 a_a6  
florisuga 1 a_a9  
topaza_17 1 a_a17  
topaza_19 1 a_a19  
topaza_34 1 a_a34  
topaza_43 1 a_a43  
0
bootstrap002.tree  
0  
6950387  
1  
824 10  
topaza_2 1 a_a2  
topaza_3 1 a_a3  
topaza_4 1 a_a4  
topaza_5 1 a_a5  
topaza_6 1 a_a6  
florisuga 1 a_a9  
topaza_17 1 a_a17  
topaza_19 1 a_a19  
topaza_34 1 a_a34  
topaza_43 1 a_a43  
0  
etc...  
***  
And ready is your control-file block. Now split the block with the split command (split after 16 lines):  
  
`$ split -a 3 -d -l 15 control_file_block.txt control`  
  
We can now use a for loop to run each control file separately in mpest:  
  
`$ for i in control*; do mpest $i; done`  
  
The resulting 1000 trees can be loaded in treeannotator and joined into one consensus tree, with the bootstrap support as node-labels.

## 8.Analysing UCE data with MrBayes
  
In order to run your UCE data set in a Bayesian framework (in this case with MrBayes) you will need to format your UCE-alignments specifically for MrBayes. For this you need to use the program format_nexus_files_for_mrbayes.py which is part of the phyluce package. Unfortunately this script has an error in it's current version (I contacted the developers about it, it will soon be fixed). To still get it to run you need to edit the script yourself (no worries it is not too difficult, just follow the instructions).  
First you need to copy the script "format_nexus_files_for_mrbayes.py" to your home directory to be able to edit it. You'll find the script in  
`/usr/local/anaconda/bin/format_nexus_files_for_mrbayes.py`  
otherwise search for it with  
`$ which format_nexus_files_for_mrbayes.py`  
In the beginning of the script find in the "def get_args" block the first line saying "parser.add_argument". In the line underneath (that is line 28) change "--alignment" with "--aligns". Then save the edited script in your local folder, containing your output_models.txt file from the cloudforest output (see above) and a folder containing your nexus alignments. Make sure your nexus files end with .nex instead of .nexus (in case you need to change the file ending use the replace function ($ replace .nexus .nex *.nexus). Then launch the command below:  
`$ ./format_nexus_files_for_mrbayes.py --aligns ./nexus_alignments/ --models ./output_models.txt --output ./mrbayes.nexus --interleave --unlink`  
The output file mrbayes.nex can now be used in MrBayes.

## 9. Summary Statistics
  
To get a graphic overview of how much of the flanking regions could be recovered and how big the variability of the bases is across the different UCE loci and flanking regions you need to run your alignments through get_smilogram_from_alignments.py (in the phyluce package).  
  
The command syntax has to look like this:  
  
`$ get_smilogram_from_alignments.py path/to/your/alignments/folder output_prefix --input-format nexus --smilogram`
  
The results are printed into a sql file but all necessary information is also printed into a .csv documents.
To visualize the results load the .csv document into R and download the package "ggplot2" in order to plot the data. This can be archived with the code below (in R).  

`setwd("C:\\path\\to\\your\working\\directory\\cotaining\\csv_file")`  
`install.packages(ggplot2)`  
`library(ggplot2)`  
`data<-read.csv(dir())`  
`pdf("uce_variability_by_distance_from_center.pdf")`  
`qplot(distance_from_center,freq, data=data)`  
`dev.off(which=dev.cur())`  
