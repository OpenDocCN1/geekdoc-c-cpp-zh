| The publish time of the articles in travel blogs. | HTML Parser |
| The publish time of the news in NEWS websites. | HTML Parser |

# 3.2 Model Generation

Owing to the data source is multiple, the importance of each collected data is not equating. Moreover, the number of collected data from different sources had great disparity. It is improper to directly aggregate the number of collected data from different sources. Therefore, a data source importance analysis method is proposed to aggregate features which collected from multi-sources.

For each feature ( f ) and item ( item ), the Pearson Correlation Coefficient ( \( r'_{i}^{f} (item) \) ) between the most important source ( \( S_b \) ) and other sources ( s ) can be obtained. With the results of Pearson Correlation Coefficient, the data source importance weight of each item ( \( W'_{i}^{f} (item) \) ) for each feature ( f ) from data source ( s ) is calculated by equation (1).

\( W'_{i}^{f} = \frac{\sum_{item} W'_{i}^{f} (item)}{|I|} \) (1)

After data source importance analysis, heterogeneous data source feature integration is involved to combine data from different sources with weight. The amount of each features ( f ) of item ( item ) on i-th segmentation, \( N'_{item}^{f} (i) \), can be integrated by \( n'_{i}^{f} (i | item) \) from each data sources ( s ) with data source importance weight ( \( W'_{i}^{f} \) ). Finally, the results of feature integration are used in preference model generation. The probability of preference of item ( item ) for feature ( f ) on i-th segmentation, \( P'_{dom}^{f} (i) \), is calculated by equation (2)

\( P'_{dom}^{f} (i) = \frac{N'_{item}^{f} (i)}{\sum_{j=1}^{n'} N'_{dom}^{f} (j)} \) (2)

# 3.3 Social Relation Analysis

The first step to construct the SRG of target user is social relation collection. According to the Fig. 2, the nodes and edges of SRG should be found out in the first place. There are a lot of online social networks (OSN) provide their API for implementers to collect user information. OSN API always provides the function to