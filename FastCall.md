## Overview
Superfast variant calling and genotyping for whole-genome shotgun (WGS) sequencing data. It works for species with disomic inheritance, e.g. diploid species or allopolyploid species, including both inbreds and outcrossers.

## Prerequisites

Java 8

http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html

Samtools

http://samtools.sourceforge.net/

## Usage

The options of FastCall are listed below.

-app &ensp;&nbsp; App name.

-a &ensp;&ensp;&ensp;&ensp; Reference genome file with an index file (.fai). The reference should be in Fasta format. Chromosomes are labelled as numbers (1,2,3,4,5...).

-b &ensp;&ensp;&ensp;&ensp;  Taxa bam information file, including the info about what bams are included for each taxon. The template of the file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/fastCall/taxaBamMap.txt).

-c &ensp;&ensp;&ensp;&ensp;  Combined error rate from sequencing and alignment. When the error rate is low, heterogeneous sites are more likely to be called as heterozygous, and vice versa. It is 0.05 by default.

-d &ensp;&ensp;&ensp;&ensp; Individual depth ratio. This is the depth of the  lower-depth allele vs. total depth. When the threshold is low, heterogeneous sites are more likely to be called as heterozygous, and vice versa. It is 0.4 by default.

-e &ensp;&ensp;&ensp;&ensp; P-value threshold of Mendelian segregation test. Lower threshold (e.g. 1, the test will be removed) is recommended if rare alleles are the major interest. It is 1 by default.

-f &ensp;&ensp;&ensp;&ensp;&nbsp; Minor allele occurrence threshold, representing the minimum number of taxa where the minor allele exist. It is 2 by default.

-g &ensp;&ensp;&ensp;&ensp; Chromosome or region on which genotyping will be performed (e.g. chromosome 1 is designated as 1. Region 1bp to 100000bp on chromosome 1 is 1:1,100000).

-h &ensp;&ensp;&ensp;&ensp; VCF output directory.

-i &ensp;&ensp;&ensp;&ensp;&nbsp; Number of threads for pileup.

-j &ensp;&ensp;&ensp;&ensp;&nbsp; The path of samtools.

<br/>

Here is an example of running FastCall from command line,

* java -Xmx100g -jar TIGER.jar -app FastCall -a chr001.fa -b taxaBamMap.txt -c 30 -d 20 -e 2 -f 0.2 -g 3 -h 0.8 -i 0.4 -j 0.2 -k 1 -l 32 -m /ing -n /usr/local/bin/samtools > log.txt &


## Author

Fei Lu

flu@genetics.ac.cn; dr.lufei@gmail.com

https://plantgeneticslab.github.io/home/

## Citation

[Punna Ramu, Williams Esuma, Robert Kawuki, Ismail Y Rabbi, Chiedozie Egesi, Jessen V Bredeson, Rebecca S Bart, Janu Verma, Edward S Buckler, Fei Lu. (2017). Cassava haplotype map highlights fixation of deleterious mutations during clonal propagation. Nature Genetics. doi: 10.1038/ng.3845!](https://www.nature.com/articles/ng.3845)

