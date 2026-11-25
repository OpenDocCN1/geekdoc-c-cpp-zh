
percentages in terms of the number of randomized subjects. I'll show an example of how to do this in “3.4.1 New Discontinuation Variables and Risk Thresholds” on page 108. Be sure to choose Study Site Identifier as the Label. I'll perform the analysis using the default Ward method; see the JMP documentation on Hierarchical Clustering for descriptions of the other methods. Click OK.

### Figure 3.13 Clustering Dialog

![](img/18ac11667c06ef28be00500e68b70893_107_0.png)

The results of the hierarchical clustering are presented in Figure 3.14 on page 97. The diamonds above and below the dendrogram constitute the NCluster Handle (an option in red triangle menu), which can be dragged left or right to select a number of clusters for the sites (currently at 5 clusters). Choosing Color Clusters under the red triangle menu will color site markers according to the selected clustering. Clicking on lines in the dendrogram will highlight the sites from the selected cluster. The markers are currently colored according to the Overall Risk Indicator Adverse Events in the Risk Indicator drill down. In general, sites are clustered fairly well according to the color of this overall indicator; other variables can be chosen from the Risk Indicator drill down to change the color of the cluster markers. Numerous options are available from the red triangle menu for identifying the appropriate number of clusters, alternate plots, and ways to focus on various parts of the dendrogram. The user should review Help > Books > Multivariate Methods for more details on the various options available for hierarchical clustering.

### Figure 3.14 Hierarchical Clustering of Sites Using Safety Indicators

### Hierarchical Clustering

Method = Ward

### 4 Dendrogram

![](img/18ac11667c06ef28be00500e68b70893_108_0.png)

### Figure 3.15 Two Way Clustering of Sites and Safety Risk Indicators

### Hierarchical Clustering

Method = Ward

Dendrogram

| Percent Discontinued of Randomized Subjects |
| --- |
| 0 |
| 4.830 |
| 9.6709 |
| 14.506 |
| 19.342 |
| 24.177 |
| 35.342 |
| 46.506 |
| 57.671 |
| 68.843 |
| 80 |

| Deaths per PatientWeek |
| --- |
| 0 |
| 0.028 |
| 0.077 |
| 0.1155 |
| 0.154 |
| 0.1925 |
| 0.2345 |
| 0.3955 |
| 0.4955 |
| 0.5285 |
| 0.7 |

| AEs per PatientWeek |
| --- |
| 1.661 |
| 2.2596 |
| 2.836 |
| 3.4566 |
| 4.0552 |
| 4.6537 |
| 5.9319 |
| 7.21 |
| 8.4861 |
| 9.7663 |
| 11.044 |

| SAEs per PatientWeek |
| --- |
| 0.03 |
| 0.125 |
| 0.22 |
| 0.3149 |
| 0.4099 |
| 0.5049 |
| 0.6804 |
| 0.856 |
| 1.0316 |
| 1.2071 |
| 1.3827 |

One option that is particularly useful to identify differences among the covariates used within the analysis is available under the red triangle menu as **Two Way Clustering** (Figure 3.15 on page 98). This option provides not only a dendrogram clustering the four covariates used within the analysis, but also a heat map illustrating the magnitudes of the covariates for each site. The **Legend** is provided by selecting the appropriate option under the red triangle menu. The legend is not provided by default since many covariates would generate a very large legend; often the color patterns among the covariates are enough to distinguish how sites vary from one another. Alternatively, choosing not to standardize data will produce a single legend with a unified color scheme. This may be acceptable for risk indicators that are on a similar scale. Here, we obtain some insight as to why site 36 may not be grouped with the other severe centers. This site has only one SAE resulting in a very small **SAE per PatientWeek** value and no discontinuations. While our criteria for the **Overall Risk Indicator Adverse Events** may have considered this site severe, based on the clustering analysis we may choose to handle this site a bit differently if any intervention is to be applied to the clinical sites based on our analysis findings. Of course, similar cluster analyses can be performed at the country level to assess any similarities among countries. Since results may change based on the selected method, users may want to assess the sensitivity of findings to other clustering approaches. Users preferring to use k-means clustering should choose the option **KMeans** from the **Clustering** dialog.

### Figure 3.16 JMP Clinical Pattern Discovery Menu

![](img/18ac11667c06ef28be00500e68b70893_110_0.png)

Interested users may wish to take advantage of the **Pattern Discovery** menu from JMP Clinical (Figure 3.16 on page 99). Though some analyses such as **Hierarchical Clustering**, **K-Means** Clustering, and Principal Components Analysis are available in the Analyze menu, additional options and drill downs may be surfaced to the user. Details are available in Help > Books > JMP Life Sciences User Guide or users can run example settings by clicking Settings within the dialogs to display any available examples. Other analyses such as Multidimensional Scaling and Partial Correlation Diagram are available only from the Pattern Discovery menu. In order to use these dialogs, however, the appropriate SAS data sets must be supplied. To determine the SAS data set names of the RBM data sets currently open using Risk-Based Monitoring, select View > Window List. This window informs the user of all data tables currently available from open analyses. The RBM data tables are of the form rbm_site_sum_XXX, rbm_country_sum_XXX, and rbm_subjectsummary_XXX where XXX is a three-digit numeric value used to maintain every analysis performed within JMP Clinical (that is, until the user manually deleted or empties the study output folder using Studies > Manage Studies > Clear Study Output Folder). The data sets are available in the Output Folder, which can be accessed from the Output tab of any JMP Clinical dialog.

### 3.3.1.2 Identifying Extreme Sites Using Mahalanobis Distance

Risk thresholds are one way to assess site performance for safety and quality concerns. Though we may examine the risk associated with each individual indicator, I discussed in detail in Section 2.5.3 how it is possible to combine all variables or subsets of related variables into overall measures to assess the risk of clinical sites (or the countries in which these sites are located). Risk severity based on the colors green, yellow, and red are important to understand when meaningful boundaries are crossed, but it is difficult to understand just how different sites may be from one another based on the observed values presented in a data table. Therefore, in Section 2.4.1.2 I presented an alternate and complementary approach to compare the risk among sites by examining histograms and box plots to identify any outliers. Here, we are able to assess any large differences in magnitude for a given risk indicator from sites that may be classified within the same risk severity. For example, Figure 2.15 displays four of nine sites with a severe Overall Risk Indicator that can be considered numerically extreme when compared to the other sites.

While we can assess whether there are outliers for any of the overall risk indicators, this approach does not really consider whether sites (or countries) are extreme in the multivariate space based on the contributions of the individual covariates. Mahalanobis distance can be used to calculate the distance between each of k observations to the multivariate mean of p covariates while taking into account the correlation among the individual variables [2]. Though I’ll describe this statistic in more detail in Section 4.4.1, we’ll make use of it here to identify outlier sites based on the totality of their data. Again, let’s make use of the Site-Level Risk Indicator data table used in “3.3.1.1 Hierarchical Clustering of Sites” on page 95 and select Analyze > Multivariate Methods > Multivariate. For this analysis, we’ll limit the indicators to those metrics that were provided in Update Study Risk Data Set, including the Computed Eligibility Violations indicator created in Section 2.2.1.2 (Figure 3.17 on page 101). Click OK.

The output of the Multivariate and Correlations platform initially summarizes the pairwise correlations of the seven indicators supplied for analysis. The output presents a Scatterplot Matrix examining each pair of variables with a 95% bivariate normal density ellipse provided by default. In lieu of the density ellipses, we can fit regression lines by selecting Fit Line and deselecting Density Ellipse under the Scatterplot Matrix red triangle menu to assess correlation between pairs of variables (Figure 3.18 on page 102). Note that points are colored in Figure 3.18
