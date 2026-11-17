
methods attempt to handle multireads more explicitly. For example, Sniper an alignment probability for each multiread using a Bayesian genotyping model that decomposes the likelihood of a read mapping to a given locus into its component likelihoods [124].

## Structural variant detection

is performed for discovery of multiple types of variants including deletions, insertions, inversions, translocations, and duplications. One particular challenge for this analysis lies in detecting variants in repetitive regions that are longer than the read length. VariationHunter [69] represents one algorithm that incorporates both read-depth and read-pair data for accurate CNV discovery. A similar method was designed to find CNVs in a repeat-rich region [64] and both methods used the information of all mappings of the multireads to improve the estimation of the true copy number of each repeat.

De novo genome assembly represents one of the major challenging issues in NGS data analysis, especially with the short read length and repetitive sequence. Many new de novo assemblers have emerged to tackle this problem, a selection of which have been reviewed in [133]. These assemblers basically fall into two classes: overlap-based and de Bruijn graph-based, both applying graph theory. One very important step is about how to handle the repeats, which cause branches in the graphs and require the assemblers to make a decision as to which branch to follow. Incorrect guesses create false joins (chimeric contigs) and erroneous copy numbers. Normally, for assemblers that are more conservative, it will break the assembly at the branch points, leading to an accurate but fragmented assembly with fairly small contigs. A combination of strategies has been proposed to resolve the problems caused by the repeats including sequencing strategies that use fragment libraries of varying sizes [139], postprocessing that is for detecting misassemblies [110], analyzing coverage statistics and detecting and resolving tangles in a de Bruijn graph. Although leading NGS assemblers such as Allpaths-LG shows promising performance [55], the ultimate solution to completely resolve all of these problems requires much longer read lengths.

Further information about methods and algorithms used for other types of sequencing data analysis such as RNA-seq, ChIP-seq, and Metagenomics can be found in the nature reviews website (http://www.nature.com/nrg/series/nextgeneration/index.html).

## 6.3.6 Public Tools for Genomic Data Analysis

A variety of computational analysis and data mining tools have been published and deployed on the Internet, which can be used to analyze the databases presented in the previous section. We list a few in the following as examples to illustrate the types of tools that one can find on the Internet to analyze the different types of omics data.

Genome analysis tools: A number of tools provided at the Broad Institute's site [19] may be useful for the initial analysis of sequenced genomes, including ABSOLUTE for computing absolute copy number and mutation multiplicities in the genomes, MuTect for identifying point mutations, Breakpoint [131] for pinpointing the breakpoints of genomic rearrangements, dRanger for identifying genomic rearrangements, and Oncotator for annotations of the point mutations and INDELs in the sequenced genome. CREST [137] is another tool developed at St. Jude Children's Research Hospital, for mapping somatic structural variation in diseased genomes with high resolution. Specifically, a few hubs offer clusters of analysis tools for a cancer genome study, such as the Cancer Genomics Hub at UCSC, the TCGA site, the ICGC site, and the Cancer Genome Analysis suite at the Broad Institute. The Cancer Genomics Hub [23] is a good place to visualize cancer genomes mostly from the TCGA project and to retrieve simple analysis results such as genomic mutations.

Compared with the large number of genome analysis tools on the Internet, only a few tools for epigenomic analysis are available in the public domain, possibly reflecting the reality that the current understanding about the human epigenome is far less than that about human genomes. This is clearly understandable, knowing the current definition of “epigenetics” was not settled until a Cold Spring Harbor meeting in 2008 [14]. A few tools have been published for identifying differentially methylated regions in a given gene in comparison with reference epigenomes. R packages such as CHARM [77] and MethylKit [4] are for making such identifications. The similar ones also include EpiExplorer [61] and CpGassoc [11] for methylation analysis.

Transcriptome analysis tools: Numerous tools for transcriptomic data analysis have been published and deployed on the Internet; ranging from

- 1. identification of differentially expressed genes in cancer versus matching control tissues such as edgeR [118] and baySeq [63];
- 2. identification of co-expressed genes or genes with correlated expression patterns such as WGCNA [82] and GeneCAT [98];
- 3. transcriptome-based protein identification [42];
- 4. inference of splicing variants from RNA-seq data such as CUFFLINK [117];
- 5. elucidation of human signaling networks from gene-expression data [16];
- 6. de-convolution of gene expression data collected on tissue samples with multiple cell types to contributions from individual cell types [3]; and
- 7. development of predictive metabolic fluxes through integration of gene-expression data with flux balance analysis [39], among numerous other tools. Table 6.4 lists a few of these tools.

Statistical analysis tools: In addition to the above data type-specific tools, there are large collections of other statistical analysis tools on the Internet for broader uses of analyzing different omic data types. The following sites provide a number of such tools. BioConductor is a community-wide effort for developing and deploying open source bioinformatics software packages. All the deployed tools are written in the statistical programming language R. Currently the website has about 750 software tools, covering a wide range of analysis and inference capabilities [53]. Galaxy is another web-based platform that hosts a large collection of genomic data analysis tools [56]. The popular Gene Ontology website also hosts a wide range of analysis tools [52].

Pathway mapping and reconstruction tools: Various tools are currently available for pathway construction, annotation, analysis, and comparison on the Internet. Table 6.4 also listed a few such tools.

Visualization tools: Visualization tools may prove to be highly useful when analyzing complex biological data and inferring biological relationships among biomolecules or pathways. A number of visualization tools have been developed in support of such needs and made publicly available. Among these tools are Cytoscape [122] for visualizing molecular interaction networks, PathView [93] for biological data integration and visualization, and iPATH [143] for visualization, analysis, and customization of pathway models.

## 6.4 Types of Computational Genomics Studies towards Personalized Medicine

After the introduction of computational methods and bioinformatics tools for genomic data analysis, we will discuss in this section about how to design a system biology approach or a genomic data-driven approach to tackle real biomedical problems through analyzing the genomic data one can generate, so that we can generate transformative knowledge that may bridge the gap between the basic research and clinical practice and derive novel insights in personalized medicine.

| Database | Content | URL |
|---|---|---|
| edgeR | A tool for detection of differentially expressed genes | http://www.genome.org/edge/ |
| WGCNA | A tool for co-expression analysis of genes | http://labs.genetics.ucla.edu/horvath/CoexpressionNetwork/ |
| CUFFLINK | A tool for transcript assembly and identification of splicing variants | http://cufflinks.cbcb.umd.edu/index.html |
| DAVID | A tool for pathways enriched with differentially expressed genes (or any specified set of genes) | http://david.abcc.ncifcrf.gov/ |
| CHARM | An early and widely used package for DNA methylation analysis. | http://www.bioconductor.org/packages/release/bioc/html/charm.html |
| EpiExplorer | A web-based tool for identification of comparable epigenetic markers in a specific genome to reference human epigenomes | http://epiexplorer.mpi-inf.mpg.de/ |
| Pathway tools | A website providing a wide ranges of pathway-related tools, including pathway construction, editing, prediction, and flux analysis. | http://bioinformatics.ai.sri.com/ptools/ |
| BioCyc and pathway tools | A database providing a list of reconstruction and analysis tools of metabolic pathways | http://biocyc.org/publications.shtml |
| PathoLogic pathway prediction | A tool for prediction of metabolic pathways based on BioCyc database | http://ggg-softwaredirectory.com/bio-cross-omics/pathway-dbs-kbs/20235SRIPathoLogicPathwPredict.php |
| Metabolic pathways | A website providing a large collection of pathway-related tools | http://www.hsls.pitt.edu/obrc/index.php?page=metabolic_pathway |

### 6.4.1 Discovery of Biomarker and Molecular Signatures

The availability of the large quantities of omics data provided unprecedented opportunities for developing molecular-level signatures for each known disease phenotype, which could potentially lead to more accurate classifications of the disease into subtype, stage, or grade for the purpose of improved treatment-plan development and prognosis evaluation. With the capability of measuring thousands to millions of parameters, such as gene expression, protein and metabolite abundance, or DNA copy numbers, on a biological sample, the questions of which such features to use for designing the predictive models are crucial. The **feature selection** is an important step due to the following reasons:

- (i) a predictive models with many parameters from a limited size of observed samples always lead to poor model in terms of ability to predict for future samples, often referred to as the curse of dimensionality [37];
