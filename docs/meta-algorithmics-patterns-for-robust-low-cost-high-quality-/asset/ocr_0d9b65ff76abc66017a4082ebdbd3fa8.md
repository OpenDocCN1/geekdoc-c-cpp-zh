| Cluster Size | 1 x 1 | 2 x 2 | 4 x 4 | 8 x 8 |
| :--- | :--- | :--- | :--- | :--- |
| 1 x 1 | 1.000 | 0.345 | 0.284 | 0.247 |
| 2 x 2 | 0.345 | 1.000 | 0.997 | 0.995 |
| 4 x 4 | 0.284 | 0.997 | 1.000 | 1.000 |
| 8 x 8 | 0.247 | 0.995 | 1.000 | 1.000 |

However, the correct sequence for the color barcode may not be known at the time of decoding; that is, until it is successfully decoded. In this case, an *agreement matrix* as depicted in Table 7.6 should be computed. This matrix contains the agreement percentages when comparing the output for successively larger clusters to the encoded data of the smaller clusters in coordination with their CETs. Since six colors are used—red, green, blue, cyan, magenta, and yellow—a minimum agreement of 0.167 is expected due to randomness alone. The data for Table 7.6 show 100% agreement between the 4 x 4 and 8 x 8 clusters. The 4 x 4 clusters contain three times the data density as the 8 x 8 clusters, accounting for the fact they are one-fourth the size but require 25% of their area for CETs. Thus, the 4 x 4 clusters will be used for authentication, since they provide higher security than the 8 x 8 clusters.

The decoded 4 x 4 and 8 x 8 clusters are 99.5% and 99.7% in agreement with the decoded 2 x 2 clusters in Table 7.6. If a relatively small error rate, such as 0.5% or 0.3%, can be tolerated or even compensated for using error-correcting code, then the 2 x 2 clusters can be used for authentication, since their density is three times that of the 4 x 4 clusters and nine times that of the 8 x 8 clusters. However, no amount of error-correcting code will allow the 1 x 1 clusters to be used for authentication. Their agreement with the 2 x 2, 4 x 4, and 8 x 8 clusters is only 34.5%, 28.4%, and 24.7%, respectively. This indicates that most of the 1 x 1 clusters will be decoded incorrectly.

Table 7.6, therefore, provides the means to maximize the amount of data that can be encoded into a color barcode implementing CETs and the scaled decoding associated with them. Figure 7.6 illustrates how the Try first-order meta-algorithmic pattern is deployed for this security printing application.

In addition to this example, there are a number of other security printing applications that can use the Sequential Try or Try pattern. One reason these patterns are a good match for security printing is the dependency of security printing on the use of variable data printing technology. For example, the Try pattern can be used to simultaneously decode multiple variable printed features when they are encoded independently. If, instead, the variable printed features are hybridized, or chained, then the output of one variable feature may be used to determine how or where to extract the information encoded in another security mark. The Sequential Try pattern is well suited to this hybridized approach.

# ## 7.4 Secondary Domains

The secondary domains chosen for this chapter are intended to provide an example implementation for the last remaining first-order meta-algorithmic pattern (Voting and Weighted Voting).