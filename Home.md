Welcome to the Comparison_FIle_Program wiki!
**Introduction**
To help ensure the accuracy and consistency of the new pipelines M2GEN deploys on different workflow managers and platforms, it is imperative we test the output files between them to see where if any inconsistencies exist.

[[_TOC_]]
#Platforms

##DNA Nexus
DNA Nexus is a scientific computing platform that help analyze raw fastq files from molecular sequencing known as "Next-Generation-Sequencing" or NGS. 

##Cromwell
Cromwell on Azure is a workflow manager that is capable of handling and organizing many applications on VM's to analyze NGS fastq files.

#Types of Files to Compare
##Trimmer Files
Trimmer Files: fastq files have adapter sequences attached to the ends of high quality assembled DNA. Trimming gets rid of the adapter sequences so that only the high quality reads are left. The amount of reads trimmed should be the same in both pipelines.

![Screen Shot 2022-10-06 at 12.23.50 PM.png](/.attachments/Screen%20Shot%202022-10-06%20at%2012.23.50%20PM-65ff0963-e87e-438b-b81d-6196747fcf49.png)


##BAM files
BAM files: "Binary Alignment Map". Are the binary version of a SAM file. These are rebate only by computer. These files store the NGS sequence fragments AFTER the mapping to a reference genome. The mapped reads and unmapped reads should be the same in both BAM files from DNA Nexus and CoA.

![Screen Shot 2022-10-06 at 12.27.11 PM.png](/.attachments/Screen%20Shot%202022-10-06%20at%2012.27.11%20PM-098c6372-f45a-4763-86d1-0f49e2a9d742.png)


##TPM counts
TPM counts: Transcripts Per Million is a form of standardized measurement of how much expression there is in a set of genes. The number represents how much of RNA is expressed in a particular gene.![Screen Shot 2022-10-06 at 1.39.58 PM.png](/.attachments/Screen%20Shot%202022-10-06%20at%201.39.58%20PM-8a0e0f77-0b70-4cb2-8e1a-3961ed832b2a.png) The STAR RNA-Seq aligner program helps to measure this.

##Isoform TPM
Isoform TPM: Different versions of protein from the same gene. Or mRNAs that are produced from the same locus but are different in their transcription start sites.
  - Expected Counts: The maximum likelihood estimate for the number of rnaseq fragments that are derived from a given transcript, taking into account read mapping uncertainty. It is the **estimated** number of reads mapping to that transcript from the complimentary DNA, or cDNA. 


  - Gene Fusion: They joining of two genes. Fused genes can be biomarkers of certain cancers. Gene fusions are hybrid genes formed when two previously independent genes become juxtaposed or fused together. 
  - Break Point: The fused spot in the gene fusion.
  - Spanning Read: The number of RNA-Seq fragments that encompass the fusion junction. How long the fusion is over the two genes fused.


.![Screen Shot 2022-10-06 at 2.05.20 PM.png](/.attachments/Screen%20Shot%202022-10-06%20at%202.05.20%20PM-0d685d1b-1145-4965-a1bf-f0a53ae3273e.png) 


  - Concordant Reads: Reads that belong to the fusion genes that are properly aligned to the reference genome, whereas split reads are not properly aligned to the reference and can have gaps 


![Screen Shot 2022-10-06 at 4.28.04 PM.png](/.attachments/Screen%20Shot%202022-10-06%20at%204.28.04%20PM-b4437598-db9f-4a46-9c07-1937c1f35013.png)

#Python Libraries

   In order to facilitate properly comparing the output files from DNA Nexus and CoA there are several modules and programming libraries that are needed to work with.

   - Pysam: Pysam is a python module for reading, manipulating and writing genomic data sets. https://pysam.readthedocs.io/en/latest/

   - Pyfastx: Provides simple APIs for users to extract seqeunces from FASTA and reads from FASTQ by identifier and index number.    https://github.com/lmdu/pyfastx#introduction

  - Pandas: Python library for data analysis and manipulation of data. It puts data into data frames to make it easier to work with.  https://pandas.pydata.org/docs/














