## STUDY DETAILS

Title: A eukaryotic horizontal gene transfer allows green algae to make a rare geochemical biomarker

Journal: Proceedings of the Royal Society B

DOI: 10.1098/rspb.2026.3114

## AUTHOR DETAILS

Brown, M.O., Liyanage, T.M., Welander, P.V. and Gold, D.A.

Brown M.O. and Gold D.A.: Department of Earth and Planetary Sciences. University of California, Davis, Davis CA 95615

Liyanage T.M. and Welander P.V.: Department of Earth System Science, Stanford University, Stanford, CA 94305

Contact David Gold: dgold@ucdavis.edu

## SUMMARY

High-throughput gene sequencing has rapidly expanded our knowledge of the organisms capable of producing geochemical biomarkers. As the number of known biomarker-producing species continues to grow, new questions arise about the evolutionary history of biomarker biosynthesis. In particular, it remains unclear whether horizontal gene transfer—the passing of genes between distantly related species—is commonplace among eukaryotes with respect to genes involved in biomarker production. Here, we show that the green alga Pyramimonas parkeae produces a rare biomarker with a 24-isopropyl group. This compound is sometimes referred to as a “sponge biomarker,” and its preservation in Precambrian rocks has been cited as some of the earliest evidence for animal life. We further show that P. parkeae produces 24-isopropyl sterols using an unusual sterol methyltransferase (smt) gene. Comparative genomic and phylogenetic evidence strongly suggests that it acquired this gene from another group of eukaryotes—pelagophyte algae—through horizontal gene transfer. Although this transfer occurred too late in geologic time to account for biomarkers recovered from Precambrian rocks, it represents the clearest example yet of biomarker biosynthesis capabilities being transferred between distantly related eukaryotic lineages. Given the reality of this phenomenon, additional care is needed when interpreting the biomarker record through the lens of genetic data.

## CODE VERSION

Code version 1.0.1

Most code was run on the UC Davis HIVE Cluster (https://hpc.ucdavis.edu/)
	Operating System: Ubuntu 22.04.5 LTS              
	          Kernel: Linux 7.0.14-hpccf1
	    Architecture: x86-64
	 Hardware Vendor: Supermicro
	  Hardware Model: AS -2123BT-HTR

Code performed in BASH and Python 3.10.12

## OVERVIEW OF FOLDERS

- 0-Genome_Annotation: Genome searches for SMT and reductase genes using Miniprot
- 1-Species_Selection: Collecting and vetting of additional SMT genes from UniProt
- 2-Round_1_Tree_Building: Phylogenetic tree building using all data
- 3-Round_2_Tree_Building: Phylogenetic tree building using additional sequences based on hypothesized donor/transfer lineages
- 4-Round_2_Tree_Reconciliation: Gene tree / species tree reconciliation using RangerDTL 2
- 5-Alignment: Alignment of select proteins for motif identification and visualization 
- Figures: Copies of all figures in this study (in PDF format)

## INSTRUCTIONS

To run the code used in this study, go to the relevant folder and find file *0_Code.txt*

All commands can be run in a Linux terminal; most commands should work on a Unix terminal as well.

Additional third-party software required is noted in the *0_Code.txt* files. Installation was preformed using Conda (https://anaconda.org/channels/anaconda/packages/conda/overview) or described in the *0_Code.txt* file.

