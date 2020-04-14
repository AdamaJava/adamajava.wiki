qprofiler2 is a standalone Java application that produces summary metrics for common file types used in next-generation sequencing. It can process BAM, FASTQ, VCF files and the output in all cases is an XML file containing basic summary statistics. It is a newer version of qprofiler but with many more features including the VCF mode and a vastly expanded BAM mode.
 
## **System Requirements**
* Java 1.8 
* Multi-core machine (ideally) and 10GB of RAM

## **Usage**
~~~~~~~~
java -jar qprofiler2-all-2.0.jar -h

usage: qprofiler [option...] --log logfile --loglevel INFO --output outputfile --input inputfile [-ntP 4 -ntC 16] 

Option                  Description                           
-------------------------------------------------                          
--format                VCF mode only; group VCF records according to user specified format fields
--fullBamHeader         Output whole BAM header in XML report; default is to only output HD and SQ lines                       
--help                  Shows this help message.            
--index                 File containing index data relating to --input file               
--input                 File containing data to be profiled (currently limited to BAM/SAM,FASTQ, VCF)       
--log                   File where log output will be directed (must have write permissions)       
--loglevel              Logging level required, e.g. INFO,DEBUG. (Optional) If no parameter is specified, will default to INFO    
--maxRecords <Integer>  Only process the first <Integer> records in the BAM file.                       
--ntConsumer <Integer>  count of Consumer threads created to process the input file  (BAM files only)                    
--ntProducer <Integer>  count of Producer threads created to write the output file
--output                XML report file output by qprofiler2
--validation            How strict to be when reading a SAM or BAM. Possible values: {STRICT, LENIENT, SILENT}                    
--version               Print version info.    
~~~~~~~~

NOTE:
* BAM files mapped by BWA may need to be run with the optional parameter `-validation SILENT` otherwise Picard will throw an exception.
* If `--output` is not specified, output will be written to a default file (qprofiler2.xml) in the current directory.
* If `--ntConsumer` and `--ntProducer` are not specified, qprofiler2 will run in single-threaded mode.
* When running multi-threaded, we suggest more consumer than producer threads with a recommended ratio of 6:1. However, it is up to your machine system. for example, only one thread to read the input file but 12 threads are specified to process reads. 

~~~~~~~~
java -jar qprofiler2-all-2.0.jar  \
    --input  $somedir/$bam \
    --output $somedir/${bam}.qp2.xml \
    --log    $somedir/${bam}.qp2.log \
    --ntConsumer 12 
~~~~~~~~

* please specify the index file if requires multi-producer threads. eg. 
~~~~~~~~
java -jar qprofiler2-all-2.0.jar \
    --log    $somedir/${bam}.qp2.log
    --output $somedir/${bam}.qp2.xml 
    --input  $somedir/$bam 
    --index  $somedir/${bam}.bai
    --ntConsumer 12 -ntProducer 2
~~~~~~~~ 

## **Options**

**--format**

## **Usage**