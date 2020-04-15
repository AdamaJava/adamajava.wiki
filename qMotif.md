# Introduction

`qmotif` runs against a BAM file searching for user-specified motifs. It produces a detailed XML output file outlining the types and counts of matching motifs found and directs all matching reads to an output BAM file to allow for more detailed analysis. In regular mode it tests every read in the input BAM but it also has a mode where it only looks in selected genomic regions. In cases where the search space can be constrained, this "fast" mode can cut run-times for whole genome files from hours to seconds.

`qmotif`'s primary use to date has been to search for repeats commonly found within telomeres.

## Requirements
* Java 1.8

## Building qmotif

* **To do a build of qmotif, first clone the adamajava repository using "git clone":**
  ```
  git clone https://github.com/AdamaJava/adamajava
  ```

  Then move into the adamajava folder:
  ```
  cd adamajava
  ```
  Run gradle to build qmotif and its dependent jar files:
  ```
  ./gradlew :qmotif:build
  ```
  This creates the qmotif jar file along with dependent jars in the `qmotif/build/flat` folder

## Running qmotif

* **To run qsv, you need to supply an ini file:**
  ```
  java -jar qsv/build/flat/qmotif-1.2.jar \
            -n 8 \
            --bam /mydata/bamFile.bam \
            --bai /mydata/bamFile.bam.bai \
            --log /mydata/bamFile.bam.qmotif.log \
            --loglevel DEBUG \
            -ini /mydata/qmotif.ini \
            -o /mydata/bamFile.bam.qmotif.xml \
            -o /mydata/bamFile.telomere.bam
  ```
  Output is written to the directory specified in the ini file.


## Options
The following command line options are supported:
* ini (required) - Configuration file in INI format. This file is designed to contain parameters that are likely to be fixed for a given type of analysis. So the general idea is that you test parameters in the INI file until you are happy and then you use that single INI file with all of the BAM files that are part of this analysis.
* bam (required) - BAM file on which to operate.
* bai (required) - Index file for the BAM file being processed.
* log (required) - Log file.
* loglevel - Level of verbosity of logging. The default level is INFO and valid values are INFO, DEBUG.
* n - Number of threads to use when running qmotif. Defaults to 1.
* o (required) - Output XML file containing the motifs found and the regions they were found in.
* o (required) - Output BAM file containing the reads that matched the stage1 search regex/string

## Config (ini) file
The qmotif config file is in the standard INI-file format and has 3 sections, PARAMS, INCLUDES, and EXCLUDES. The PARAMS sections lists the search criteria along with other customisable parameters, the INCLUDES section contains a list of genomic regions that are to be targeted for analysis, and the EXCLUDES section contains a list of genomic regions that are to be excluded from analysis.

Lines can be commented out by prepending a ';' character as can be seen in the example below where a number of different stage1 and stage2 motif parameters appear but only one of each type is ''not'' commented out.

An example ini file follows:

```
[PARAMS]
stage1_motif_string=TTAGGGTTAGGGTTAGGG
;stage1_motif_string=TTAGGGTTAGGGTTAGGGTTAGGG
stage2_motif_regex=(...GGG){2,}|(CCC...){2,}
stage1_string_rev_comp=true
window_size=10000

[INCLUDES]
; name    regions (sequence:start-stop)
chr1p   chr1:10001-12464
chr1q   chr1:249237907-249240620
chr2p   chr2:10001-12592
chr2q   chr2:243187373-243189372
chr2xA  chr2:243150480-243154648
chr3p   chr3:60001-62000
chr3q   chr3:197960430-197962429
chr3xB  chr3:197897576-197903397
chr4p   chr4:10001-12193
chr4q   chr4:191041613-191044275
chr5p   chr5:10001-13806
chr5q   chr5:180903260-180905259
chr6p   chr6:60001-62000
chr6q   chr6:171053067-171055066

[EXCLUDES]
; regions (sequence:start-stop)
;chr1:143274114-143274336
```

This table shows the parameters that can be specified in [PARAMS] :

| Parameter    | Example       |Description  |
| ------------- |-------------| -----|
|stage1_motif_string	|TTAGGGTTAGGG	|String that reads are matched against in the stage 1 match. More than one string can be specified separated by commas.|
|stage1_motif_regex |(...GGG){2,}|(CCC...){2,}| Regular expression that reads are matched against in the stage 1 match.|
|stage2_motif_string	| TTAGGGTTAGGG	| As per stage1_motif_string but for the second stage matching.|
|stage2_motif_regex	| (...GGG){2,}|(CCC...){2,}	| As per stage1_motif_regex but for the second stage matching.|
|stage1_string_rev_comp	| true	| If this parameter is set to true then the reverse complement is also matched for any motifs specified in stage1_motif_string. It has no effect if the _regex parameters are used so any regex should include the reverse complement if you care about it.|
|stage2_string_rev_comp	| true	| If this parameter is set to true then the reverse complement is also matched for any motifs specified in stage2_motif_string. It has no effect if the _regex parameters are used so any regex should include the reverse complement if you care about it.|
|window_size	| 10000	| For GENOMIC regions (see below), this is the size of the windows that are considered for reporting. If window_size is not specified, the default value is 10000|

The `_string` and `_regex` parameters are mutually exclusive within a stage, i.e. you can set either `stage1_motif_string` or `stage1_motif_regex `but not both.

## How it works
Every single read in the bam is put through the stage1 match (string or regex). If the read passes the stage1 match, we decide which region of the BAM the read falls within and depending on the type of region (see table below for a discussion of region types), the read may or may not go on to stage2 matching. If the read passes the stage1 match, the stage1Cov tally for the region is incremented.

Stage2 involves another match against the read sequence. Again, the match could be against a string or a regex but this time, the actual matches are retrieved and a tally is kept for each region of how many of which motifs were seen in reads from that region. If the read passes the stage2 match, the stage2Cov tally for the region is incremented.

The 2-stage matching system was specifically designed to help us with speed so in practice, we always use quick string matching for stage1 and only reads that pass stage1 (potentially) go on to the much slower regex match in stage2. There is no reason why you must do it this way but this is how we designed the system. This is worth understanding because if you decide to use a stage1 regex on a large BAM, your runtimes could blow out significantly. And if you use string matching in stage2, your tally of motifs will of course be very simple.

The reference genome is split into regions of 4 different types: INCLUDES, EXCLUDES, UNMAPPED, and GENOMIC. Depending on the region, mapped reads or unmapped reads or both types may be considered for stage2 matching. All reads are always put through stage1 so region type only becomes a factor for stage2 matching.
