## Overview
Whole-genome shotgun sequencing (WGS) data are being generated rapidly for all species. High coverage sequencing data for thousands to hundreds of thousands of individuals are flooding into science communities, posing a real challenge to process and utilize the large data set efficiently. FastCall 2 is a superfast variant calling and genotyping software for WGS data, which was designed to replace the combination of [FastCall](https://github.com/PlantGeneticsLab/TIGER/wiki/FastCall) and [HapScanner](https://github.com/PlantGeneticsLab/TIGER/wiki/HapScanner). FastCall 2 is optimized for easy data management and high speed. It works for species with disomic inheritance, e.g. diploid species or allopolyploid species, including both inbreds and outcrossers.

FastCall 2 has 3 steps,

1. Genetic variation discovery for individuals.
2. Building a genetic variation library derived from variations from all individuals.
3. Genotyping for all individuals. 

## Prerequisites

Java 8

http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html

Samtools

http://samtools.sourceforge.net/

## Usage
FastCall 2 has 3 steps, which is described in the overview.

For **step 1**, the options of are listed below.

-app &ensp;&nbsp; App name.

-step &ensp; Step of FastCall 2 (e.g. 1).

-a &ensp;&ensp;&ensp;&ensp; Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labled as numbers (1,2,3,4,5...). It is recommanded to use reference chromosome while perform variation discovery for each chromosome because loading reference genome would be much faster.

-b &ensp;&ensp;&ensp;&ensp; The taxaBamMap file contains information of taxon and its corresponding bam files. The bam file should have .bai file in the same folder. The template of the taxaBamMap file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/taxaBamMap.txt).

-c &ensp;&ensp;&ensp;&ensp; Minimum mapping quality (MQ) for an alignment to be used for variation calling. It is 30 by default.

-d &ensp;&ensp;&ensp;&ensp; Minimum base quality (BQ) for a base to be used for variation calling. It is 20 by default.

-e &ensp;&ensp;&ensp;&ensp; Minimum read depth count (MDC) for variation calling, meaning that sites with depth lower than the minimum will not be taken into account for variation discovery. It is 2 by default.

-f &ensp;&ensp;&ensp;&ensp;&nbsp; Minimum read depth ratio (MiDR) for variation calling, meaning that sites with depth lower than the MiDR of the individual sequencing coverage will not be considered for variation discovery. It is 0.2 by default.

-g &ensp;&ensp;&ensp;&ensp; Maximum read depth ratio (MaDR) for variation calling, meaning that sites with depth higher than the MaDR of the individual sequencing coverage will not be considered for variation discovery. It is 3 by default.

-h &ensp;&ensp;&ensp;&ensp; Homozygous ratio (HoR) for variation calling, meaning that the depth of alternative allele is greater than HoR are considered to homozygous. It is 0.8 by default.

-i &ensp;&ensp;&ensp;&ensp;&nbsp; Heterozygous ratio (HeR) for variation calling, meaning that the depth of alternative allele is greater than HeR and less than (1-HeR) are considered to be hets. It is 0.35 by default.

-j &ensp;&ensp;&ensp;&ensp;&nbsp; Third allele depth ratio (TDR) for variation calling. If the depth of the third allele is greater than TDR by the individual coverage, the site will be ignored. Otherwise, the third allele will be considered as sequencing error. It is 0.2 by default.

-k &ensp;&ensp;&ensp;&ensp; Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000).

-l &ensp;&ensp;&ensp;&ensp;&nbsp; Number of threads (taxa number to be processed at the same time). It is 32 by default.

-m &ensp;&ensp;&ensp;&nbsp; Individual genotype output directory.

-n &ensp;&ensp;&ensp;&ensp; The path of samtools.

<br/>

Here is an example of running step 1 of FastCall 2 from command line,

* java -Xmx100g -jar TIGER.jar -app FastCall2 -step 1 -a chr001.fa -b taxaBamMap.txt -c 30 -d 20 -e 2 -f 0.2 -g 3 -h 0.8 -i 0.35 -j 0.2 -k 1 -l 32 -m /ing -n /usr/local/bin/samtools > log.txt &

<br/>

For **step 2**, the options of are listed below.


-app &ensp;&nbsp; App name.

-step &ensp; Step of FastCall 2 (e.g. 2).

-a &ensp;&ensp;&ensp;&ensp; Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labelled as numbers (1,2,3,4,5...).

-b &ensp;&ensp;&ensp;&ensp; Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000).

-c &ensp;&ensp;&ensp;&ensp; Minor allele occurrence threshold, representing the minimum number of taxa where the minor allele exist. It is 2 by default.

-d &ensp;&ensp;&ensp;&ensp; Number of threads (taxa number to be processed at the same time). It is 32 by default.");

-e &ensp;&ensp;&ensp;&ensp; Individual genotype directory.

-f &ensp;&ensp;&ensp;&ensp;&nbsp; Variation library directory.

<br/>

Here is an example of running step 2 of FastCall 2 from command line,

* java -Xmx100g -jar TIGER.jar -app FastCall2 -step 2 -a chr001.fa -b 1 -c 2 -d 32 -e /ing -f /vLib > log.txt &

<br/>

For **step 3**, the options of are listed below.

-app &ensp;&nbsp; App name.

-step &ensp; Step of FastCall 2 (e.g. 3).

-a &ensp;&ensp;&ensp;&ensp; Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labelled as numbers (1,2,3,4,5...). It is recommended to use reference chromosome while perform genotyping for each chromosome because loading reference genome would be much faster.

-b &ensp;&ensp;&ensp;&ensp; The taxaBamMap file contains information of taxon and its corresponding bam files. The bam file should have .bai file in the same folder. The template of the taxaBamMap file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall2/taxaBamMap.txt).

-c &ensp;&ensp;&ensp;&ensp; The genetic variation library file, which is from step 2.

-d &ensp;&ensp;&ensp;&ensp; Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1, Region 1bp to 100000bp on chromosome 1 is 1:1,100000).

-e &ensp;&ensp;&ensp;&ensp; Combined error rate of sequencing and misalignment. Heterozygous read mapping are more likely to be genotyped as homozygote when the combined error rate is high.

-f &ensp;&ensp;&ensp;&ensp; The path of samtools.

-g &ensp;&ensp;&ensp;&ensp; Number of threads. It is 32 by default.

-h &ensp;&ensp;&ensp;&ensp; The directory of VCF output.

<br/>

Here is an example of running step 3 of FastCall 2 from command line,

* java -Xmx100g -jar TIGER.jar -app FastCall2 -step 3 -a chr001.fa -b taxaBamMap.txt -c /vLib/1.lib.gz -d 1 -e 0.05 -f /usr/local/bin/samtools -g 32 -h /gen > log.txt &

<br/>

## Author

Fei Lu

flu@genetics.ac.cn; dr.lufei@gmail.com

https://plantgeneticslab.github.io/home/

## Citation

Coming soon...

