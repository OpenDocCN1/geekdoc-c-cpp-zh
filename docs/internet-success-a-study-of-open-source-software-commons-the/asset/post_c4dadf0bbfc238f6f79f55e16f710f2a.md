
![](img/bb771cee6e60207846964857d4cb6f05_189_0.png)

![](img/bb771cee6e60207846964857d4cb6f05_189_1.png)

Figure 9.1 Comparison of the proportion of project classes in our survey responses and the May 2009 SourceForge population

of proportions in the SF population. We received fewer responses from one-person AG projects (36 percent) than exist in the SF population (48 percent), but at the same time, we received more responses from one-person SG projects (22 percent) than exist in the SF population (15 percent). The proportions for the remaining developer counts are within a few percentage points of each other.

Figure 9.2 compares the number of downloads for our growth survey responses along with the SF population for the AG and SG classes. We can see that some of the extreme outliers from the SF population are missing from our responses, but the medians and ranges of the quartiles are quite similar. This graph shows that projects in our growth survey responses have a similar distribution of numbers of downloads as do projects in the SF population in general. Overall, the evaluation findings described in this section gave us confidence that our response was reasonably representative, and hence we proceeded with our data analysis.

## Table 9.5 Developer counts for the growth stage survey responses versus the May 2009 SourceForge population (percent of Total in parentheses)

| Developer count | Survey: Class AG | SF population: Class AG | Survey: Class SG | SF population: class SG |
|---|---|---|---|---|
| 1 | 257 (36) | 37,259 (48) | 161 (22) | 11,765 (15) |
| 2 | 49 (7) | 8,329 (11) | 66 (9) | 4,420 (6) |
| 3 | 26 (4) | 3,236 (4) | 35 (5) | 2,380 (3) |
| 4 | 8 (1) | 1,573 (2) | 27 (4) | 1,515 (2) |
| 5 | 4 (1) | 921 (1) | 19 (3) | 1,076 (1) |
| 6 | 3 (0) | 525 (1) | 13 (2) | 731 (1) |
| 7 | 1 (0) | 316 (0) | 6 (1) | 514 (1) |
| 8 | 1 (0) | 198 (0) | 7 (1) | 424 (0) |
| 9 | 0 (0) | 141 (0) | 4 (1) | 309 (0) |
| 10 | 0 (0) | 90 (0) | 2 (0) | 234 (0) |
| 11-20 | 1 (0) | 305 (0) | 19 (3) | 990 (1) |
| > 20 | 0 (0) | 53 (0) | 11 (2) | 457 (0) |
| Totals | 350 (49) | 52,946 (68) | 370 (51) | 24,815 (32) |

Note: The totals equal AG + SG for the survey (720 responses) and AG+SG for the SF population (77,761 projects). The totals for the “SF population: Class AG” and “SF population: Class SG” columns differ slightly from totals found elsewhere in this chapter, because some projects in the AG and SG classes have a “0” developer count.

## How We Constructed Our New Variables and Indexes

Table 9.6 depicts the new variables that we created from the initiation and growth survey results. By new, we mean variables or indexes that capture various theoretical concepts built on one or more survey questions. Table 9.6 also includes the old SF project metadata variables that we found to be most important in our chapter 8 results (i.e., downloads, developers, tracker reports, forum posts, and the PII). We will incorporate these old variables into the more complete model of OSS success explained in chapter 11 in order to verify our chapter 8 results.

We updated our database from these old variables with May 2009 data taken from the Notre Dame repository mentioned above, so that the data for these variables would be from the same period as the survey results. The Notre Dame repository does not have page visit statistics, so that variable is missing. Since page visits is highly correlated with Downloads, however, we do not feel that this is an important omission. The Notre Dame repository does have the data necessary to construct the PII, and table 9.6 shows that we created two variables, PII consolidated and PII unconsolidated, using that data. In chapter 8, we discussed how it was necessary to consolidate some

![](img/bb771cee6e60207846964857d4cb6f05_191_0.png)

Figure 9.2 Comparison of the proportion of downloads in our growth survey responses and the May 2009 SourceForge population

of the variables that comprise the PII in order to reduce the number of variables for our earlier analysis, so PII_consolidated was constructed in the same way as the PII described in chapter 8. For comparison, we have included an unconsolidated PII that uses the Notre Dame data with the SF categories unaltered.

Table 9.6 includes the five old variables plus the thirty-nine new ones for a total of forty-four variables. The initiation survey did not include the conflict variable, so there are only thirty-eight new initiation variables. The variables numbered 1A, 18A, and 19A are alternative measures of the variables directly above each of them in the table, and are used in our initiation stage analysis for reasons explained in chapter 11. Because there are so many variables, it is not possible to look at each in detail here. Many readers will undoubtedly not need precise definitions of every variable, and the variables that turn out to be most significant are more carefully described in chapters 10 and 11. For those who do want a better definition, a more complete portrait can be found in the “new variable” documents found on our book’s Web site.5 The precise description of these variables resides in the “R” statistical software code used to construct the variables, also located on our Web site. For those who are interested, the next three paragraphs focus on how to use table 9.6 to get a fairly good idea of what each variable represents.

The variable construction column in this table briefly lays out the variable that may be used along with the question(s) and values columns as well as the survey form to get a reasonable idea of what the variable represents. For example, the continuity

## Table 9.6 New variables based on survey questions and important variables from chapter 8

| ID | Variables* | Type | Variable construction | Percent missing | Values | Question(s) | P-value |
|---|---|---|---|---|---|---|---|
| 1 | Community | Continuous | Sum (each scaled to 1) | 6.0 | 0-1.8 | Q28, Q29 | 9.620E-12 |
| 1A | Community_Q29_only (community29) | Continuous | Number of nonmember contributions | 7.0 | 0-100 | Q29 | 8.387E-1 |
| 2 | Competition | Ordinal | None to more than a few (0-2) | 20.5 | 0-2 | Q22 | 3.980E-01 |
| 3 | Complexity | Ordinal | Not complex to very complex (1-5) | 14.1 | 0-4 | Q19 | 1.490E-01 |
| 4 | Conflict | Ordinal | Poor to excellent (0-4) | Not used | Not used | Not used | Not used |
| 5 | Continuity | Binary | No/yes (0, 1) | 1.5 | 0, 1 | Q7, Q7b | 1.371E-05 |
| 6 | Developers | Continuous | Notre Dame 05/15/09 | 0.0 | 1-21 | None | 2.510E-01 |
| 7 | Downloads | Continuous | Notre Dame 05/15/09 | Not used | Not used | Not used | Not used |
| 8 | Education | Ordinal | Low to high (0-3) | 9.7 | 1-3 | Q43, Q48 | 9.640E-11 |
| 9 | Financial_Index (f_index) | Ordinal | Number of answers | 7.5 | 0-11 | Q39 | 1.661E-01 |
| 10 | Financial_motive (fin_motive) | Ordinal | Number of yes answers | 29.0 | 0-2 | Q40_6, Q45_6 | 4.140E-02 |
| 11 | Finance | Binary | No/yes (0, 1) | 12.7 | 0, 1 | Q38 | 2.038E-01 |
| 12 | Forum posts | Continuous | Notre Dame 05/15/09 | Not used | Not used | Not used | Not used |
| 13 | Governance_evolution (gov_evolution) | Categorical | None to firm (0-3) | 15.8 | 0-3 | Q34, Q34A | 3.210E-01 |
| 14 | Government (govn) | Ordinal | None to formal (0-3) | 10.5 | 0-3 | Q33 | 3.420E-01 |
| 15 | Heterogeneity_education (homo_ed) | Binary | Low/high (0, 1) | 15.8 | 0, 1 | Q48 | 3.028E-01 |
| 16 | Homogeneity_geographic (homo_geog) | Binary | Low/high (0, 1) | 5.1 | 0, 1 | Q14 (Q23) | 3.186E-01 |

| ID | Variables* | Type | Variable construction | Percent missing | Values | Question(s) | P-value |
|---|---|---|---|---|---|---|---|
| 1 | Community | Continuous | Sum (each scaled to 1) | 1.0 | 0-1.8 | Q16, Q17, Q26, Q27 | 0.0000 |
| 1A | Community_Q29_only (community29) | Continuous | Number of nonmember contributions | Not used | Not used | Not used | Not used |
| 2 | Competition | Ordinal | None to more than a few (0-2) | 27.8 | 0-2 | Q22 | 0.3550 |
| 3 | Complexity | Ordinal | Not complex to very complex (1-5) | 10.8 | 0-4 | Q12 | 0.0000 |
| 4 | Conflict | Ordinal | Poor to excellent (0-4) | 15.5 | 0-4 | Q31 | 3.160E-14 |
| 5 | Continuity | Binary | No/yes (0, 1) | 1.3 | 0, 1 | Q6, Q6b | 2.947E-01 |
| 6 | Developers | Continuous | Notre Dame 05/15/09 | 0.0 | 1-51 | None | 3.870E-12 |
| 7 | Downloads | Continuous | Notre Dame 05/15/09 | 0.0 | 0-4,417,126 | None | 1.450E-12 |
| 8 | Education | Ordinal | Low to high (0-3) | 9.1 | 1-3 | Q48, Q53 | 6.280E-01 |
| 9 | Financial_Index (f_index) | Ordinal | Number of answers | 6.7 | 0-10 | Q44 | 4.090E-05 |
| 10 | Financial_motive (fin_motive) | Ordinal | Number yes answers | 6.9 | 0-2 | Q45_6, Q50_6 | 1.090E-03 |
| 11 | Finance | Binary | No/yes (0, 1) | 6.7 | 0, 1 | Q43 | 8.562E-10 |
| 12 | Forum posts | Continuous | Notre Dame 05/15/09 | 0.0 | 0-37,931 | None | 2.690E-04 |
| 13 | Governance_evolution (gov_evolution) | Categorical | None to firm (0-3) | 14.9 | 0-2 | Q38, Q38A | 5.336E-02 |
| 14 | Government (govn) | Ordinal | None to formal (0-3) | 8.8 | 0-3 | Q37 | 3.723E-15 |
| 15 | Heterogeneity_education (homo_ed) | Binary | Low/high (0, 1) | 21.8 | 0, 1 | Q53 | 1.350E-03 |
| 16 | Heterogeneity_geographic (homo_geog) | Binary | Low/high (0, 1) | 5.6 | 0, 1 | Q18 (Q28) | 9.861E-03 |
