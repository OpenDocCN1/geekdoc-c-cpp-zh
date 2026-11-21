| infarc | self_health | Estimate | StdErr |
| :--- | :--- | :--- | :--- |
| . | Excellent | 18.800000 | 2.848953 |
| . | Very Good | 19.400000 | 2.840208 |
| . | Neutral | 18.500000 | 2.832885 |
| . | Fair | 19.600000 | 2.902944 |
| . | Poor | 23.900000 | 3.033059 |
| No | . | 77.700000 | 3.113482 |
| Yes | . | 22.300000 | 3.113482 |

The PROC MI ANALYZE results in Output 6.5 show that an estimated 22.3% (se=3.1%) of individuals represented by this data set experienced a myocardial infarction. Regarding self-rated health, an estimated 18.6% (2.8%) would rate their health as Excellent, 19.4% (2.8%) Very Good, 18.5% (2.8%) as Good, 19.6% (2.9%) as Fair, and 23.9% (3.0%) as Poor.

# 6.3 Imputation of Classification Variables with an Arbitrary Missing Data Pattern and Mixed Covariates Using the FCS Discriminant Function and the FCS Logistic Regression Method

In the second example of this chapter, we demonstrate imputation of missing data for classification variables with an arbitrary missing data pattern. The FCS discriminant function is used to impute missing data for a nominal variable (WKSTATC3), and FCS logistic regression is employed to impute missing values for an ordinal variable (OBESE6CA). This example features use of complex sample design data from the National Comorbidity Survey-Replication (NCS-R; Kessler et al. 2004). As described in Chapter 4 and illustrated in previous NHANES data examples, the NCS-R’s complex sample design triggers the following special actions in the three-step MI process: incorporation of complex