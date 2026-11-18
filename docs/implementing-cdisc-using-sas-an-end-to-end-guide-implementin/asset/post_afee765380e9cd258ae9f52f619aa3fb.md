
SRCDOM, which would, in turn, cause an error if the referenced ADaM data did not exist in the SDTM library. So for our example, a second macro call would look like:

```
%adamtrace(adamlib=adam, srclib=sdtm, datasets=ADAE|ADEF);
```

Because ADSL does not have the required traceability variables, it is not listed.

Using slightly modified versions of the ADaM data created in Chapter 7, results of the %adamtrace macro, from the SAS dataset it creates, appear in the following screenshot. An intentional error was added so that there would be a result to view (although, it should be pointed out that the macro turned out to be quite helpful in identifying unintentional errors when the datasets for this book were first being developed).

![](img/0b98b043edf642004ee0a0c6df35e2b6_189_0.png)

As you can see, results are fairly straightforward. There are columns for the following information:

- The unique subject ID (USUBJID)
- The applicable sequence variable (note that one column is added for each unique sequence variable)
- The analysis variables (AEDECOD and AVAL)
- The source variables
- The source domain (SRCDOM)
- Indicators as to whether a record exists in either the source or the ADaM data
- A code for the type of problem found (PROBTYPE)
- A description of the problem (PROBLEM)

Note that in the case of AE data, the analysis variable is also the source variable. In order to differentiate the two, AEDECOD in the source data (AE) is renamed to AAEDecod.

There are only two types of problems that are pointed out. The codelist for PROBTYPE and the corresponding values of PROBLEM are as follows:

- 1 = ADaM record not found in source data
- 2 = ADaM analysis variable does not match source data

Where the true problem lies tends to involve some detective work. Experience with the macro has shown that adding traceability to the data is not just an added burden. Used in conjunction with an automated tool such as the %adamtrace macro, checking source values can help with uncovering problems in your code.

### Chapter Summary

Compared to SDTM validation, fewer tools currently exist for ADaM validation. The OpenCDISC Validator, however, is as easy to use for ADaM validation as it is for SDTM validation. As with any tool, there is often a lag between when updates to the standard are released and when configuration files are updated to reflect these updated standards. Learning how to adapt and adjust to evolving standards is as important to the validation process as it is with other parts of the implementation process.

A part of the validation process that is unique to ADaM is checking the accuracy of the traceability provided in ADaM data. For this task, the %adamtrace macro was introduced and its use demonstrated.

## Chapter 10: CDISC Data Review and Analysis

| Section | Page |
|---------|------|
| Safety Evaluations with JMP Clinical | 172 |
| Getting Started with JMP Clinical | 172 |
| Safety Analyses | 176 |
| Patient Profiles | 180 |
| Customizing JMP Clinical | 181 |
| One PROC Away with ADaM Datasets | 183 |
| Chapter Summary | 185 |

As mentioned in the first chapter of this book, those who stand to gain the most from adapting to CDISC standards are the true users of clinical trial data—those who are most involved with evaluating the safety and efficacy of medical products and who are responsible for assessing the results of a trial. Up until now, this book has primarily been focused on the process of getting clinical trial data into a CDISC format. In this chapter, however, we will focus on the benefits you can reap when evaluating data that are already in a CDISC format.

There are three primary benefits that the users of CDISC data stand to gain:

- 1. Instant familiarity with the structure and format of the data with which they are working
- 2. Analysis data that is both “one PROC away” and traceable to the source
- 3. Ability to develop and use software tools built around the standards

With respect to the first benefit, this is especially true of regulatory reviewers who, until recently, have had to learn entirely new data formats from each new NDA or BLA submission to which they were assigned. The second benefit is specific to ADaM data. Sections of this chapter cover some examples of how ADaM data can be used to quickly produce analysis results.

The third benefit to users of CDISC data was, initially, a hypothetical benefit. From the early stages of development, the greatest promise of data standards was the ability to develop software that could automatically perform many of the routine tasks associated with clinical trial data analysis and review. JMP Clinical is one such tool that has been developed to fulfill this promise. The initial sections of this chapter provide a tutorial to JMP Clinical 3.1 (using JMP 9) and show many examples of the tasks that JMP Clinical can perform.

### Safety Evaluations with JMP Clinical

JMP has long been used as a data exploration tool either alongside SAS or completely independent of SAS. It is menu-driven, which makes it easy to learn and use for those who are not statistical programmers, and it has a scripting language, which enables advanced users to write code or scripts that can be reused for repetitive tasks. It has seamless integration with SAS, which obviates the need to convert SAS datasets to a different format, and it enables you to incorporate SAS procedures into a JMP analysis. Lastly, JMP has nice interactive graphics that can be both menu-driven (and, therefore, easy to generate) and customizable.

With these traits, JMP is well suited for leveraging the advantages of CDISC data for the purposes of data exploration. As such, JMP Clinical has been developed as an add-on package to JMP. With JMP Clinical installed, a new menu item, appropriately titled Clinical, is added to the JMP menu bar. From this menu item, users have at their disposal a wealth of built-in processes for evaluating patient demographics, producing patient profiles and patient narratives, running routine summaries of adverse events, and using cutting-edge techniques and graphical tools for conducting explorations into a medical product’s safety. Most of all, these tasks can be run automatically because they rely on the presence of SDTM data (and ADaM’s ADSL) and can therefore harness the knowledge of knowing how the data are organized and structured simply by virtue of the fact that JMP Clinical works only on CDISC data.

### Getting Started with JMP Clinical

By default, opening up JMP Clinical brings you to the Clinical Starter window. The following screenshot displays this window, along with the options available in the Clinical menu item. While the other menu items are standard to JMP, the Clinical menu item is unique to JMP Clinical. A common first step when using JMP Clinical is to register a new study. This can be done by clicking the Add Study from Local Folders button in the Clinical Starter window, and then entering the study name and information about the location of both the SDTM and ADaM datasets. After this information is entered, JMP will know where to find all of the necessary datasets relating to a study. A logical next step would be to select Check Required Variables, shown under Clinical → Studies. This is not a CDISC compliance check. Rather, it is primarily a check for the existence of certain variables that JMP Clinical requires for performing automated tasks.

![](img/0b98b043edf642004ee0a0c6df35e2b6_193_0.png)

JMP Clinical comes pre-installed with CDISC-compliant study data. These data are from a large clinical trial conducted in the 1980s for a cardiovascular drug called nicardipine, which was subsequently approved to treat hypertension. This pivotal trial randomized more than 900 subjects with subarachnoid hemorrhages, approximately half of whom were randomized to receive nicardipine, while the other half received a placebo. In this chapter, this study is used to demonstrate the tools that JMP Clinical can provide, including the required variable check.

Selecting Check Required Variables creates the window shown in the following screenshot. From here, you have the ability to load your own SAS dataset of required variables and to change the output directory from the process. For this exercise, we use the default values.
