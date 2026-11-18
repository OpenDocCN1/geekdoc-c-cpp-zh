(OTU 1D, Taxonomy) pairs. The map<sub>i</sub> calculates the taxonomy of OTUs i / ell<sub>n</sub> ... i / ell<sub>n</sub> + i / ell<sub>n</sub>. Reduce stage performs data collection of taxonomy assignment. In our design, only one reduce operation is needed in the reduce stage. The reduce operation integrates all taxonomy assignment data into a complete assignment description.

# 3 Experimental results

![](bbox=[0.103, 0.283, 0.896, 0.453])

Fig. 2. (a) Microbiobe composition at phyla level in the studied dataset. (b) Comparison of the bacterial phyla composition between healthy and patient dataset.

The 16S rRNA next-generation sequencing run produced 864,224 raw paired-end sequences belonging to the five samples. After merging these raw Illumina paired-end reads by using open-source software, PEAR, it gotts 788,965(91.29%) assembled sequences and 75,259(8.71%) unassembled reads. In filtering and trimming step, 788,965 assembled sequences have been parsed according defined quality thresholds and 691,134 sequences have been assigned to appropriate sample ID. The minimum and maximum length of there sequences are 174 and 567, respectively, and the average length is 337. After removing chimeras by using software UCHIME, it obtained 679,182 post-filtering reads for OTU clustering process, 11,952(1.7%) chimeras were found in this step. The freeware, UPARSE was used to perform clustering process which includes dereplication, abundance sort, OTU clustering, and mapping reads back to OTUs steps. Total of 1,123 OTUs were clustered in this process.

Taxonomy assigning was performed by using BLAST method within QIIME. It identified 7 main Phyla within the root Bacteria: Actinobacteria, Bacteroidetes, Firmicutes, Fusobacteria, Proteobacteria, Spirochaetes, and TM7. The number of 16S OTUs assigned to each Phylum is shown in Figure 2(a). The phyla composition between healthy and patient dataset was also be analyzed,