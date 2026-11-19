
## Financing

- H-C8: OSS commons will be more successful when they have financial backing.

- Initiation: Not supported

- Growth: Supported

In our conclusion to the OSGeo case study in chapter 6, we noted that most of the projects studied had some kind of financial support. Under H-C2 above and in the section on interest homogeneity, we examined the effect on project success of whether individuals had financial motivations, were paid to work on the project, or made money from the software’s use. We look here at whether projects that received cash donations, material donations, or any other form of financial support—in addition to having paid developers or developers who made money from the software—are more often successful. In other words, are projects that have any type of financial support at all more likely to succeed than projects that do not?

To address this hypothesis, we use I-Q38 for the initiation stage and G-Q43 for the growth stage. We described these two questions and their answers in detail under H-C2, but they simply ask whether the project had any type of financial support and provide answers that cover all possible types of financial support. We created a yes/no contingency table from the responses depending on whether the respondent indicated the project had some type of financial support (online appendix 10.A).

For the initiation stage, the chi-square test (p-value 0.201; table 10.6, row H-C8) shows that there is no statistically significant difference between the number of AI and SI projects with respect to having or not having financial support, although about 80 percent confidence the odds of an AI project having financing are only 75 percent as great as those of an SI project having it. In the initiation stage, we asked if the financing had been received before the first release and thus before the project became successful.

For the growth stage, the chi-square test (p-value 0.000; table 10.6, row H-C8) displays a highly significant difference, with the odds of an AG project having financing being only 33 percent of the odds of an SG project. Sixty-five out of 310 AG projects (21 percent) have financing, while 143 out of 322 SG projects (44 percent) have financing. Still, we need to be clear that our question merely asked if the financing had been received after the project's first release, so the project may have received financing before or after it became successful in the growth stage. Although financing seems to be associated with success, only 22 percent of initiation stage projects and 33 percent of growth stage ones have any type of financing. In addition, many projects that have received financing are abandoned, so we do not expect that financing will be a major factor in OSS success in general.

## Marketing

RQ-CS: What marketing approaches appear to be most readily used by successful OSS commons? What different approaches used in successful compared to abandoned projects?

In chapter 4, we briefly discussed marketing strategies in OSS and noted that little scholarly literature on this subject appears to be available. In our survey, we included two questions that addressed this concept directly—one on project advertising, and the second on assessing project Web site quality. We also asked a third question relevant to marketing about how project functionality plans were communicated—a concept that is related to both project marketing and leadership.

But these three concepts are also the same three questions we used above to investigate RQ-T1 (collaborative infrastructure" used). There we found significant differences between successful and abandoned projects in both stages. For one, successful projects in both stages advertise more than abandoned projects, and this is highly statistically significant. Web site quality also tends to be higher in successful projects in both stages, but more important in the growth stage. And all forms of communication for functionality plans were utilized more in SG projects compared to AG projects (this is not true for the initiation stage). For more details, we encourage the reader to return to the discussion about these three marketing-relevant questions under the heading collaborative infrastructure RQ-T1 above.

## Understanding OSS Institutions

As we noted in chapter 5, much less work has been done analyzing OSS institutions, and what has been done has mostly focused on large OSS projects like Debian Linux. One of the goals of this study is to get a better understanding of OSS institutions across all project sizes. Because of this lack of understanding, we first presented a number of research questions in table 5.5. The OSGeo study in chapter 6 investigated, in a fairly rich and detailed manner, the institutions found in a set of successful OSS geospatial technologies in much smaller team settings than the Debian situation. We found there that institutions as social norms were more prevalent than formalized (e.g., written) rules, significant variation exists in the institutional systems in place, and many of the operational rules in place are embedded within the collaborative technology used (e.g., version control systems). The programmers using these systems sometimes don't even recognize these as operational rules that govern how work is undertaken.

The OSGeo case is certainly helpful, but it represents only one case (or really a set of cases all falling under the OSGeo nonprofit foundation). In this section, we now are in a position to investigate a larger number of projects quantitatively to address the institutional questions posed in table 5.5. For readability, as in previous sections, we will address each question posed earlier in sequence, and in each case we conducted analysis for the initiation and growth stages. The results below are summarized in tables 10.7–10.14.

## RQ-11: How are OSS projects governed?

Related to this question in chapter 5 we proposed two hypotheses: H-I1 (large team hypothesis) and H-I2 (hybrid team hypothesis).

### H-I1 (The Large Team Hypothesis): OSS commons with larger teams will have more formalized and complicated institutional designs compared to ones with smaller teams.

- Initiation and growth: Supported

To investigate this hypothesis we asked the question, “How were the day-to-day operations of the project managed [prior to or after] the [project name]’s first release?” We provided three yes-or-no options:

- 1. Through unwritten but understood norms of behavior
- 2. Through controls within the versioning system (e.g., CVS, Subversion, etc.)
- 3. Through a formal document that outlines how the project is organized and will operate

We then created a six-value rule options (rule_ops) index based on these yes-or-no answers. The scoring for this index is as follows, and gets more formalized as the index value goes from 0 to 6:

- 0: Very informal rules; set if all three options above are “no”
- 1: Informal rules; set if only option 1 (unwritten norms) is set to “yes”
- 2: Informal with codified rules; set if options 1 (norms) and 2 (versioning system) are set to “yes”
- 3: Codified rules only; set if option 2 (versioning system) is set to “yes,” but the others are “no”
- 4: Informal and formal; set if options 1 (norms) and 3 (formal document) above are “yes”
- 5: Informal and formal; set if all three options are “yes”
- 6: Formal; set only if option 3 (formal document) is “yes”

With this index created for each survey, we analyzed these data in two ways. First, we looked at the average number of developers for projects associated with each of the rule options index values above (table 10.7). A review of these data presented in this table shows a general increasing trend with some slight fluctuations for rule options index scores of 3 and 5, where the average developer count goes down slightly for these categories. But the overall trend supports H-I1 for both the initiation and growth categories. Because of the fluctuations, but more important because we felt conceptually and theoretically that options 2 and 3 (informal with codified rules) as well as options 4 and 5 (informal and formal options) could be considered similar concepts, we also present table 10.8, which combines the results for these groupings. In this table the increasing formalization of rules with larger development teams becomes even more apparent, especially in the growth stage data.

Next, we ran a simple regression to explore this relationship further. Here, our formalized rule option index is the dependent variable and the project developer count is the independent variable. Results for the initiation and growth surveys are presented in table 10.9. For the initiation survey we find a positive coefficient for developer count with significance at the 99 percent level. But the coefficient value is small (0.112), suggesting that we need to have more than eight developers (1/0.112) to shift from one level or category of rule options to another. Residual plot analysis (not shown) reveals that the model fits well for developer counts higher than eight, but not as well for smaller developer count situations. We find similar findings with the growth survey data (table 10.9), where the developer count coefficient (0.077) is positive and highly statistically significant, but the coefficient value (0.077) is even smaller than that found in the initiation survey results. This suggests that we would need an increase of more than thirteen developers to shift to the next category or level of the rule options index. Similar to the initiation survey data, residual plot analysis of the growth survey data (not shown) reveals a relatively good fit for developer counts greater than eleven, but not as good for smaller team sizes.

This analysis, in short, provides clear support for H-I1. In both stages we find evidence that as team size increases, the institutional designs will become more formalized. While tables 10.7 and 10.8 show that teams with average sizes of three (initiation) and four to five (growth) offer evidence of formalization, it is likely that higher levels of institutional formalization will occur more often in “the extreme tail” of OSS projects where development teams are fairly large, as we expected. This is in line with the Debian Linux analysis conducted by O’Mahony and Ferraro (2007) that we described in chapter 5.

### H-I2 (The Hybrid Team Hypothesis): All-volunteer OSS commons will have less formalized institutional designs compared to hybrid (e.g., volunteer and paid) ones.

- Initiation and growth: Supported
