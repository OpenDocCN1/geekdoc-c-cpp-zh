
## Diversity Analysis

QIIME alpha diversity analysis function performs the rarefaction analysis by subsampling the OTUs biom table on the basis of a minimum rarefaction depth value that is chosen by the user depending on the minimum number of sequences/sample obtained. For our subset, this value was 4,000. Then, using different metrics, the alpha diversity was computed for each rarefied OTUs table. Two “non-phylogeny-based” metrics were used, namely the observed species and Chao 1 metric [22]. Finally, all the results obtained from each rarefied OTUs table are joined in two global alpha diversity measures, one for each metric used, and converted in HTML-formatted plots in order to visualize the result.

## 2.3 Cloud Platform

Because of the pipeline nature of QIIME [11], there are many external dependencies and installation can therefore be a challenge. The QIIME Virtual Box is provided to get around that problem, and is a fully functional environment for analyzing microbial community surveys and visualizing results. The QIIME Virtual Box, a virtual machine based on Ubuntu Linux which comes pre-packaged with QIIME’s dependencies and website was downloaded, and installed other open-source softwares, such as PEAR, UCHIME and UPARSE which are used for sequence preprocessing on it.

![](img/207b1156b3e1975e9436d1783250becc_2054_0.png)

Fig. 1. Taxonomy assignment and data collection on MapReduce framework.

Hadoop Map/Reduce framework was adopted to compute taxonomy assignment problem. Hadoop is a software framework for coordinating computing nodes to process distributed data in parallel.

Figure 1 illustrates the MapReduce framework for the taxonomy assignment scheme. Assuming that the number of map operations is n and the number of OTUs is ℓ, the input is split into ℓ/n chunks. By coordinating with different taxonomy assignment methods such as RDP, BLAST and Mothur, each map assigns the taxonomy of each OTU within the chunk where the map operation is responsible. Thus the output ⟨key, value⟩ pairs for each map are (OTU ID, Taxonomy) pairs. The map_i calculates the taxonomy of OTUs i × ℓ/n ... (i + 1) × ℓ/n. Reduce stage performs data collection of taxonomy assignment. In our design, only one reduce operation is needed in the reduce stage. The reduce operation integrates all taxonomy assignment data into a complete assignment description.

## 3 Experimental results

![](img/207b1156b3e1975e9436d1783250becc_2055_0.png)

Fig. 2. (a) Microbiome composition at phyla level in the studied dataset. (b) Comparison of the bacterial phyla composition between healthy and patient dataset.

The 16S rRNA next-generation sequencing run produced 864,224 raw paired-end sequences belonging to the five samples. After merging these raw Illumina paired-end reads by using open-source software, PEAR, it gets 788,965 (91.29%) assembled sequences and 75,259 (8.71%) unassembled reads. In filtering and trimming step, 788,965 assembled sequences have been parsed according to defined quality thresholds and 691,134 sequences have been assigned to appropriate sample ID. The minimum and maximum length of these sequences are 174 and 567, respectively, and the average length is 337. After removing chimeras by using software UCHIME, it obtained 679,182 post-filtering reads for OTU clustering process, 11,952 (1.7%) chimeras were found in this step. The freeware, UPARSE was used to perform clustering process which includes dereplication, abundance sort, OTU clustering, and mapping reads back to OTUs steps. Total of 1,123 OTUs were clustered in this process.

Taxonomy assigning was performed by using BLAST method within QIIME. It identified 7 main Phyla within the root Bacteria: Actinobacteria, Bacteroidetes, Firmicutes, Fusobacteria, Proteobacteria, Spirochaetes, and TM7. The number of 16S OTUs assigned to each Phylum is shown in Figure 2(a). The phyla composition between healthy and patient dataset was also analyzed,

![](img/207b1156b3e1975e9436d1783250becc_2056_0.png)

Fig. 3. Family level taxonomic composition correlated with the number of sequences identified by QIIME. Here, it considers only families with more than 1,000 sequences. Unclassified category denoted those sequences that belong to the Bacteria root but the tool was unable to identify precise taxonomy.

Figure 2(b) shows that the percentage of Firmicutes and Fusobacteria are obviously different between healthy and patient samples.

At deeply phylogenetic levels, 114 distinct bacteria Families were identified by QIIME, while when considering only Families with more than 100 sequences, 72 distinct bacteria Families were identified. Figure 3 shows the taxonomy composition of our dataset at family level according to the number of sequences identified by QIIME. In our dataset, Prevotellaceae, Porphyromonadaceae, Paraprevotellaceae, Fusobacteriaceae, and Veillonellaceae are obvious families; especially, 96,893 sequences belong to Prevotellaceae. “Unclassified” denoted the sequences assigned to the Bacteria root, but with no taxonomic assignment at family level; those sequences were 17,128 in our experiment. The family level taxonomy composition between healthy and patient is reported in Figure 4. Six Families were identified with a widely different score: Porphyromonadaceae, Paraprevotellaceae, Streptococcaceae, Veillonellaceae, Fusobacteriaceae, and Leptotrichiaceae; Leptotrichiaceae was the greatest difference found between healthy and patient samples (more than 11%).

Figure 5 shows the alpha diversity of each sample in our dataset. Alpha diversity indicates the mean species diversity in sites or habitats at a more local scale, and will determine the total species diversity in a landscape. In our experiment, both diversity measured as 16S rRNAs observed OTUs at family level (Figure 5(a)) and the single rarefaction curves, computed for each sample by Chao1 richness estimator (Figure 5(b)) showed that the patient samples have more richness and diversity in microbial community.

## 4 Discussion and Conclusions

In this paper, a cloud platform integrating open-source softwares and Hadoop Map/Reduce framework was proposed to provide analysis service of microbiome composition. As an example, the platform is used to analyze the microbiome diversity of human oral environment by utilizing functions provided by open-source softwares on the platform.

Although QIIME is completely installable for user to perform analysis after the installation is completed, however, the corresponding installation process requires some knowledge. Several dependencies must be installed separately to use the complete QIIME analysis pipeline. To overcome this limit, QIIME offers various options that can be downloaded free of charge. We download the QIIME Virtual Box from the QIIME website, and enhance its functionality by integrating other open source bioinformatic tools. In particular, the system is integrated with Hadoop cloud platform and thus obtains the high performance of taxonomy classification and assignment.

To examine the functionality of the metagenomic analysis platform, a workflow for performing microbiome composition analysis was designed. The steps include the assembly of pair-end reads, quality filtering, chimeras removing, OTUs clustering, and taxonomy assigning. For the pre-analysis filtering step, a meta mapping data is required, and the user is asked to provide the following information:

![](img/207b1156b3e1975e9436d1783250becc_2058_0.png)

Fig. 4. Family level taxonomic composition correlated with the percentage of sequences identified between healthy and patient samples.

![](img/207b1156b3e1975e9436d1783250becc_2059_0.png)

Fig. 5. Diversity analysis. Both diversity measured as 16S rRNAs observed OTUs at family level (a) and the single rarefaction curves computed by the Chao1 estimator (b), showed that the patient samples have more richness and diversity in microbial community.

(a) sample ID and barcode; (b) primer sequences used for the library construction; and (c) one or more description columns containing metadata information related to the sample.

Several algorithms are available in the QIIME pipeline for taxonomic assignment [26, 27]. By default, QIIME performs the taxonomy assignment against the Greengenes database, but users may supply a custom database which is made compatible with the assignment algorithm. In our dataset, the tool was able to detect 7 main Phyla, and the difference of microbiome composition can be distinguished between patient and healthy samples. Furthermore, the enhanced VM (virtual machine) image constructed by OpenStack hypervisor can be downloaded from our web service to provide services for interested biologists and metagenomics analysis researchers.

## 5 Acknowledgment

The 16S rRNA sequence dataset used in this paper was offered by the project which was sponsored by the Ministry of Science and Technology under the Grants MOST 103-2622-E-126-002-CC1.

## References

- 1. Brett J Baker, Cody S Sheik, Chris A Taylor, Sunil Jain, Ashwini Bhasi, James D Cavalcanti, and Gregory J Dick. Community transcriptomic assembly reveals microbes that contribute to deep-sea carbon and nitrogen cycling. The ISME Journal, 7(10):1962–1973, 2013.
