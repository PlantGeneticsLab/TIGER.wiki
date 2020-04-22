## Overview
PopDep performs read depth profiling of a population, based on whole-genome shotgun (WGS) sequencing data. It is useful to identify conserved/single-copy/well-assembled region from a reference genome. It outputs four statistics,
* Mean depth of all taxa at a specific site
* SD of depth of all taxa at a specific site
* Mean of standardized depth (relative to single copy regions) of all taxa at a specific site
* SD of standardized depth (relative to single copy regions) of all taxa at a specific site


## Prerequisites

Java 8

http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html

Samtools

http://samtools.sourceforge.net/

## Usage

PopDep has 2 steps, the first is to identify depth mode of each taxon, the second is to output depth statistics described above.

For **step 1**, the commandline example is

* java -Xmx100g -jar TIGER.jar -a PopDep -p parameter_popdep_1.txt > log.txt &  

The content of the parameter file is as follows.

```
@App:	PopDep
@Author:	Fei Lu
@Email:	flu@genetics.ac.cn; dr.lufei@gmail.com
@Homepage:	https://plantgeneticslab.weebly.com/
@Step:	1

#PopDep is used to perform perform depth profiling in a population, based on media/high depth (e.g. >5X) whole genome sequencing data. They are useful to identify conserved regions of a genome.
#It outputs 4 statistics, 
#Mean depth of all taxa at a specific site
#SD of depth of all taxa
#Mean of standardized depth (relative to single copy regions)
#SD of standardized depth across taxa.
#To run and pipeline, the machine should have both Java 8 and samtools installed. The lib directory should stay with TIGER.jar in the same folder.
#It has 2 steps, the first is to identify depth mode of all taxa, the second is to output depth statistics described above.
#Command line example for step 1,
#java -Xmx100g -jar TIGER.jar -a PopDep -p parameter_popdep_1.txt > log.txt &
#Command line example for step 2,
#java -Xmx100g -jar TIGER.jar -a PopDep -p parameter_popdep_2.txt > log.txt &
#This file is the parameter file of step 1.
#To specify options, please edit the the parameters below. Also, please keep the order of parameters.

#Parameter 1: The taxaRefBam file containing information of taxon and its corresponding bam files. The bam file should have .bai file in the same folder
/Users/feilu/Documents/analysisL/softwareTest/pgl/popdep/inputfile/taxaRefBam.txt

#Parameter 2: The taxaDepthMode file containing information of taxon and its corresponding depth mode across bam files.
#Make sure this file is writable
/Users/feilu/Documents/analysisL/softwareTest/pgl/popdep/inputfile/taxaDepthMode.txt

#Parameter 3: The chromosome length file
/Users/feilu/Documents/analysisL/softwareTest/pgl/popdep/inputfile/chromosomeLength.txt

#Parameter 4: The path of samtools
/usr/local/bin/samtools

#Parameter 5: Number of threads
16
```
Two additional files are referenced in the parameter file. They are

* taxaRefBam.txt  
This file contains taxa names, their corresponding reference genomes, and bam files. The format is as follows.
```
Taxa	Reference	Bams(A list of bams of the taxon, seperated by the delimiter of Tab)
TW0060	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/bams/TW0060.sub.bam
TW0061	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/bams/TW0061.sub.bam
TW0062	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/bams/TW0062.sub.bam
TW0063	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/bams/TW0063.sub.bam
TW0064	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/bams/TW0064.sub.bam
TW0065	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/bams/TW0065.sub.bam
TW0066	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/ref/chr001_1Mb.fa	/Users/feilu/Documents/analysisL/softwareTest/pgl/fastCall/bams/TW0066.sub.bam`
```
The parameter file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/popdep/taxaRefBam.txt).  

* chromosomeLength.txt  
PopDep sample 10,000 sites evenly from the whole genome to estimate the mode of read depth for each taxon. The format is as follows.
```
Chromosome(Should be all choromosomes)	Length
1	1000000
```
The parameter file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/popdep/chromosomeLength.txt).   

The output file of step 1 is /Users/feilu/Documents/analysisL/softwareTest/pgl/popdep/inputfile/taxaDepthMode.txt. The format is as follows.
```
Taxa	Mode
TW0060	11
TW0061	12
TW0062	11
TW0063	12
TW0064	1
TW0065	9
TW0066	1
TW0067	1
TW0068	1
TW0069	10
TW0070	11
TW0071	8
```
The sample file is available from [here](https://github.com/PlantGeneticsLab/TIGER/blob/master/src/pgl/app/popdep/taxaDepthMode.txt).
      
For **step 2**, the commandline example is

* java -Xmx100g -jar TIGER.jar -a PopDep -p parameter_popdep_2.txt > log.txt &  

The content of the parameter file is as follows.
```
@App:	PopDep
@Author:	Fei Lu
@Email:	flu@genetics.ac.cn; dr.lufei@gmail.com
@Homepage:	https://plantgeneticslab.weebly.com/
@Step:	2

#PopDep is used to perform perform depth profiling in a population, based on media/high depth (e.g. >5X) whole genome sequencing data. They are useful to identify conserved regions of a genome.
#It outputs 4 statistics, 
#Mean depth of all taxa at a specific site
#SD of depth of all taxa
#Mean of standardized depth (relative to single copy regions)
#SD of standardized depth across taxa.
#To run and pipeline, the machine should have both Java 8 and samtools installed. The lib directory should stay with TIGER.jar in the same folder.
#It has 2 steps, the first is to identify depth mode of all taxa, the second is to output depth statistics described above.
#Command line example for step 1,
#java -Xmx100g -jar TIGER.jar -a PopDep -p parameter_popdep_1.txt > log.txt &
#Command line example for step 2,
#java -Xmx100g -jar TIGER.jar -a PopDep -p parameter_popdep_2.txt > log.txt &
#This file is the parameter file of step 2.
#To specify options, please edit the the parameters below. Also, please keep the order of parameters.

#Parameter 1: The taxaRefBamMap file containing information of taxon and its corresponding bam files. The bam file should have .bai file in the same folder
#If one taxon has n bam files, please list them in n rows.
/Users/feilu/Documents/analysisL/softwareTest/pgl/popdep/inputfile/taxaRefBam.txt

#Parameter 2: The taxaDepthMode file containing information of taxon and its corresponding depth mode across bam files.
#Make sure this file is writable
/Users/feilu/Documents/analysisL/softwareTest/pgl/popdep/inputfile/taxaDepthMode.txt

#Parameter 3: The chromosome which will be scanned.
1

#Parameter 4: The length of the chromosome
1000000

#Parameter 5: The minimum depth mode requried to calculate the standardized depth. By default, 5
5

#Parameter 6: The path of samtools
/usr/local/bin/samtools

#Parameter 7: Number of threads
16

#Parameter 8: The output file in gz format
/Users/feilu/Documents/analysisL/softwareTest/pgl/popdep/out/chr001_popdep.txt.gz
```
Several addtional files of step 2 are in similar formats with those in step 1. The result is in the following format.
```
Position	Depth_Mean	Depth_SD	Depth_Mean_Standardized	Depth_SD_Standardized
1	3.75	2.941742	0.36956343	0.28918308
2	3.85	2.9660473	0.37865433	0.2903088
3	4.65	3.4085112	0.4998024	0.4058317
4	5.0	3.559026	0.5324846	0.41161376
```

## Author

Fei Lu

flu@genetics.ac.cn; dr.lufei@gmail.com

http://plantgeneticslab.weebly.com/

## Citation

Coming soon.
