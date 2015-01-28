Welcome to the BitSeqVB_benchmarking wiki!

This set of script files can be used in order to replicate the simulation analysis presented in Section 3.1 (inference accuracy on synthetic data) of the BitSeqVB manuscript [1]. 

The following software is required:
* [Anaconda Python Distribution](https://store.continuum.io/cshop/anaconda/)
* [BitSeq](https://github.com/BitSeq/BitSeq) (version 0.7.0 or higher)
* [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) (version 2.1.0 or higher).
* [Cufflinks](http://cole-trapnell-lab.github.io/cufflinks/) (version 2.1.1 or higher).
* [eXpress](http://bio.math.berkeley.edu/eXpress/overview.html) (version 1.5.1 or higher)
* [R](http://www.r-project.org/) with the following libraries: [Genomic features](http://www.bioconductor.org/packages/release/bioc/html/GenomicFeatures.html), [Rsamtools](http://www.bioconductor.org/packages/release/bioc/html/Rsamtools.html), [Casper](http://www.bioconductor.org/packages/release/bioc/html/casper.html), [parallel](http://stat.ethz.ch/R-manual/R-devel/library/parallel/doc/parallel.pdf).
* [RSEM](http://deweylab.biostat.wisc.edu/rsem/) (version 1.2.15 or higher)
* [Sailfish](http://www.cs.cmu.edu/~ckingsf/software/sailfish/) (version 0.6.3 or higher)
* [Samtools](http://samtools.sourceforge.net/) (version 0.1.18 or higher).
* [Spanki simulator](http://www.cbcb.umd.edu/software/spanki/)
* [Tigar 2](https://github.com/nariai/tigar2)
* [Tophat](http://ccb.jhu.edu/software/tophat/index.shtml) (version 2.0.9 or higher).



The [gcc compiler](https://gcc.gnu.org/) (4.8.2 release or higher) should be also available in your machine. This analysis is based on the UCSC/hg19 reference annotation ([download link ~ 21GB](ftp://igenome:G3nom3s4u@ussd-ftp.illumina.com/Homo_sapiens/UCSC/hg19/Homo_sapiens_UCSC_hg19.tar.gz)). After downloading the annotation, follow the instructions written in the `simulationScripts/README` file.  

### Workflow
The main jobscript is written in the commented file `commands.sh`, consisting of the following steps:

0. Choose dataset (4 simulation scenarios)
0. Generate RPK values
0. Simulate fastq files with spanki. 
0. Align reads with bowtie 
0. Align reads with tophat 
0. Run BitSeqMCMC 
0. Run BitSeqVB 
0. Run Casper 
0. Run Cufflinks 
0. Run RSEM 
0. Run Sailfish 
0. Run Tigar2 
0. Run eXpress 
0. Produce graphs 

For a reasonable computing time the user should split the jobscript into parallel ones according to the instructions given in file`commands.sh`.

### Warning: big data files will be generated
This downstream analysis was processed using the linux operating system on the High Performance Computing cluster (CSF) at the University of Manchester. The user has to make sure that at least 2.5T of free disk space is available. 

### References
1. J Hensman, P Papastamoulis, P Glaus, A Honkela, M Rattray (2014). [Fast and accurate approximate inference of transcript expression from RNA-seq data](http://arxiv.org/abs/1412.5995). arXiv preprint arXiv:1412.5995 
