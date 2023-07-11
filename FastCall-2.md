## Overview
Whole-genome shotgun sequencing (WGS) data are being generated rapidly for all species. High coverage sequencing data for thousands to hundreds of thousands of individuals are flooding into science communities, posing a real challenge to process and utilize the large data set efficiently. FastCall 2 is a superfast variant calling and genotyping software for WGS data, which was designed to replace the combination of [FastCall](https://github.com/PlantGeneticsLab/TIGER/wiki/FastCall) and [HapScanner](https://github.com/PlantGeneticsLab/TIGER/wiki/HapScanner). FastCall2 is optimized for easy data management and high speed. It works for species with disomic inheritance, e.g. diploid species or allopolyploid species, including both inbreds and outcrossers.

FastCall2 has 3 steps,

1. Genetic variation discovery for individuals.
2. Building a genetic variation library derived from variations from all individuals.
3. Genotyping for all individuals. 

## Prerequisites

Java 8

http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html

Samtools

http://samtools.sourceforge.net/

## Usage
FastCall2 has 3 steps, which is described in the overview.

For **step 1**, the commandline example is

* java -Xmx100g -jar TIGER.jar -a FastCall2 -p ./parameter_fastcall2_1.txt > log.txt &

The content of the parameter file is as follows.

```
#App:	FastCall2
#Author:	Fei Lu
#Email:	flu@genetics.ac.cn; dr.lufei@gmail.com
#Homepage:	https://plantgeneticslab.github.io/home/
@Step:	1

#FastCall2 is designed to perform SNP calling and genotyping of diploid ourcrossing/incrossing species, based on whole-genome sequencing data.
#Different form FastCall, FastCall2 performs individual genetic variation discovery first (step 1), then build a genetic variation library of all individuals (step 2), then do genotyping by combining all the individual genotype file into a final VCF (step 3).
#To run and pipeline, the machine should have both Java 8 and samtools installed. The lib directory should stay with TIGER.jar in the same folder.
#Command line example. java -Xmx100g -jar TIGER.jar -a FastCall2 -p parameter_fastcall2_1.txt > log.txt &
#To specify options, please edit the the parameters below. Also, please keep the order of parameters. 

#Parameter 1:	Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labled as 1-based numbers (1,2,3,4,5...). It is recommanded to use reference chromosome while perform variation discovery for each chromosome because loading reference genome would be much faster.
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa

#Parameter 2:	Taxa bam information file, including the info about what bams are included for each taxon
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/inputfile/taxaBamMap.txt

#Parameter 3:	Minimum mapping quality (MQ) for an alignment to be used for variation calling. It is 30 by default.
30

#Parameter 4:	Minimum base quality (BQ) for a base to be used for variation calling. It is 20 by default.
20

#Parameter 5:	Minimum read depth count (MDC) for variation calling, meaning that sites with depth lower than the minimum will not be taken into account for variation discovery. It is 2 by default.
2

#Parameter 6:	Minimum read depth ratio (MiDR) for variation calling, meaning that sites with depth lower than the MiDR by the individual coverage will not be considered for variation discovery. It is 0.2 by default.
0.2

#Parameter 7:	Maximum read depth ratio (MaDR) for variation calling, meaning that sites with depth higher than the MaDR by the individual coverage will not be considered for variation discovery. It is 3 by default.
3

#Parameter 8:	Homozygous ratio (HoR) for variation calling, meaning that the depth of alternative allele is greater than HoR are considered to homozygous. It is 0.8 by default.
0.8

#Parameter 9:	Heterozygous ratio (HeR) for variation calling, meaning that the depth of alternative allele is greater than HeR and less than (1-HeR) are considered to be hets. It is 0.4 by default.
0.4

#Parameter 10:	Third allele depth ratio (TDR) for variation calling. If the depth of the third allele is greater than TDR by the individual coverage, the site will be ignored. Otherwise, the third allele will be considered as sequencing error. It is 0.2 by default.
0.2

#Parameter 11:	Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000)
1:1,200000

#Parameter 12:	Number of threads (taxa number to be processed at the same time). It is 32 by default.
32

#Parameter 13:	VCF output directory
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall2/ing

#Parameter 14: The path of samtools
/usr/local/bin/samtools
```
The parameter file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/parameters_fastcall2_1.txt).

The parameter file will invoke a taxaBamMap file as its input. The taxaBamMap file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/taxaBamMap.txt).

For **step 2**, the commandline example is

* java -Xmx100g -jar TIGER.jar -a FastCall2 -p ./parameter_fastcall2_2.txt > log.txt &

The content of the parameter file is as follows.
```
#App:	FastCall2
#Author:	Fei Lu
#Email:	flu@genetics.ac.cn; dr.lufei@gmail.com
#Homepage:	https://plantgeneticslab.github.io/home/
@Step:	2

#FastCall2 is designed to perform SNP calling and genotyping of diploid ourcrossing/incrossing species, based on whole-genome sequencing data.
#Different form FastCall, FastCall2 performs individual genetic variation discovery first (step 1), then build a genetic variation library of all individuals (step 2), then do genotyping by combining all the individual genotype file into a final VCF (step 3).
#To run and pipeline, the machine should have both Java 8 and samtools installed. The lib directory should stay with TIGER.jar in the same folder.
#Command line example. java -Xmx100g -jar TIGER.jar -a FastCall2 -p parameter_fastcall2_1.txt > log.txt &
#To specify options, please edit the the parameters below. Also, please keep the order of parameters. 

#Parameter 1:	Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labled as 1-based numbers (1,2,3,4,5...).
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa

#Parameter 2:	Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000)
1:1,200000

#Parameter 3:	Minor allele occurance threshhold, representing the minimum number of taxa where the minor allele exist. It is 2 by default.
2

#Parameter 4:	Number of threads (taxa number to be processed at the same time). It is 32 by default.
32

#Parameter 5:	Individual genotype directory
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall2/ing

#Parameter 6:	Variation library directory
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall2/vLib

```
The parameter file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/parameters_fastcall2_2.txt).

For **step 3**, the commandline example is

* java -Xmx100g -jar TIGER.jar -a FastCall2 -p ./parameter_fastcall2_3.txt > log.txt &

The content of the parameter file is as follows.
```
#App:	FastCall2
#Author:	Fei Lu
#Email:	flu@genetics.ac.cn; dr.lufei@gmail.com
#Homepage:	https://plantgeneticslab.github.io/home/
@Step:	3

#FastCall2 is designed to perform SNP calling and genotyping of diploid ourcrossing/incrossing species, based on whole-genome sequencing data.
#Different form FastCall, FastCall2 performs individual genetic variation discovery first (step 1), then build a genetic variation library of all individuals (step 2), then do genotyping by combining all the individual genotype file into a final VCF (step 3).
#To run and pipeline, the machine should have both Java 8 and samtools installed. The lib directory should stay with TIGER.jar in the same folder.
#Command line example. java -Xmx100g -jar TIGER.jar -a FastCall2 -p parameter_fastcall2_1.txt > log.txt &
#To specify options, please edit the the parameters below. Also, please keep the order of parameters. 

#Parameter 1:	Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labled as 1-based numbers (1,2,3,4,5...). It is recommanded to use reference chromosome while perform genotyping for each chromosome because loading reference genome would be much faster.
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa

#Parameter 2:	Taxa bam information file, including the info about what bams are included for each taxon
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/inputfile/taxaBamMap.txt

#Parameter 3:	The genetic variation library file, which is from step 2.
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall2/vLib/1_1_200001.lib.gz

#Parameter 4: Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000)
1:1,200000

#Parameter 5: Combined error rate of sequencing and misalignment. Heterozygous read mapping are more likely to be genotyped as homozygote when the combined error rate is high.
0.05

#Parameter 6: The path of samtools
/usr/local/bin/samtools

#Parameter 7: Number of threads
32

#Parameter 8: The directory of output
/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall2/gen/

```
The parameter file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/parameters_fastcall2_3.txt).

The parameter file will invoke a taxaBamMap file as its input. The taxaBamMap file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/taxaBamMap.txt).

## Author

Fei Lu

flu@genetics.ac.cn; dr.lufei@gmail.com

https://plantgeneticslab.github.io/home/

## Citation

Coming soon...

