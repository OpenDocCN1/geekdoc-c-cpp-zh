
earliest, most severe (New) event for the report. To consider all events, change Include the following adverse events back to All. A similar effect to subset to New events could be obtained by writing aerflg = "New" in the Filter to Include Adverse Events. As another example presented in Figure 6.30 on page 237, type aerflg ne "New" (where ne means "not equal") or aerflg in ("Stable","Modified") to limit the analysis to AEs that were previously available.

### Figure 6.29 Using the Record-Level Flag to Subset to New Events

![](img/18ac11667c06ef28be00500e68b70893_248_0.png)

### Figure 6.30 Using the Where Statement to Subset to Previous Events

![](img/18ac11667c06ef28be00500e68b70893_248_1.png)

## 6.6 Final Thoughts

In this section, I summarized the snapshot comparison feature which can accelerate clinical reviews from one snapshot to the next. This feature is also useful for biostatisticians as they are preparing to lock the study database. Too frequently in every database lock, outstanding queries occur that must be tracked in the DBMS and confirmed within the study database. The snapshot comparison feature makes it straightforward for the study statistician to substantiate that the necessary changes have been implemented correctly, while at the same time provides reassurance that no other unexpected changes have occurred to the database.

Currently, record-level snapshot comparison features are surfaced in most Findings, AE, Event, and Intervention reports as well as DM Distribution, either by providing record-level review flags in the report Data Filters, or by having a Include the following... option on the Filter tab of report dialogs to easily subset analyses to New records. These record-level features are not available for Risk-Based Monitoring or Fraud Detection menus. However, as was done in "6.3.2 Patient-Level" on page 214, users can create subject-level filters "6.3.2 Patient-Level" on page 214 to subset Fraud Detection analyses to those patients with New or Modified data.

As I mentioned in the introduction, the current implementation of the snapshot comparison feature does not consider data from the Trial Design domains or Relationship datasets (i.e. SUPP domains or RELREC). For Trial Design domains, this is probably less of a concern since these data are supplied wholly by the trial sponsor; comparisons for data in SUPP domains and RELREC are certainly more important. From my experience, SUPPxx domains often only include leading questions or domain-specific investigator comments, so the careful tracking of these data from snapshot to snapshot may be less of a concern. However, should users want to utilize the snapshot comparisons for their SUPPxx data sets, they can include the appropriate SUPPxx variables within their SDTM domains for analysis within JMP Clinical. Snapshot comparisons for SUPPxx domains will be implemented in a future version.

## References

- 1 Haley EC, Kassell NF and Torner JC. (1993). A randomized controlled trial of high-dose intravenous nicardipine in aneurysmal subarachnoid hemorrhage. Journal of Neurosurgery 78: 537-547.
- 2 CDISC Submission Data Standards Team. (2013). Study data Tabulation Model Implementation Guide: Human Clinical Trials, Version 3.2. Round Rock, TX: Clinical Data Interchange Standards Consortium.

## Final Thoughts

- A Work in Progress ........................ 239
- Stay in Touch ........................ 240

## A Work in Progress

In this book, I summarized several methodologies to enable the centralized monitoring of clinical trials, using an example cardiovascular study to illustrate concepts. Methods include the risk-based monitoring (RBM) approaches as outlined by TransCelerate BioPharma Inc., numerous statistical and graphical techniques to identify quality issues or fraud, and comparisons between data snapshots to easily identify new or modified data as the trial progresses. Further, I describe the implementation of these tools in terms of the CDISC domains and variables that are required in order to perform the various analyses. This last point is particularly important. Though the terms “CDISC” or “data standards” do not appear anywhere in the title of this book, they are every bit as important as the statistics or visualizations presented for the effective review of clinical trials. I look forward to the day when these standards are required for regulatory submissions. Not only will these data standards streamline the regulatory review process and the interactions between various entities involved in pharmaceutical development, they will enable more straightforward meta-analyses of the safety and effectiveness of treatments across clinical trial sponsors and time.

I made notes describing the future development of potential new features within JMP Clinical at the conclusion of each chapter. Future developments are straightforward for completeness of presentation, such as including additional reports for the fraud detection techniques cited, though not yet implemented. Other enhancements will require user feedback on how best to build rich and informative reviews that anticipate the appropriate follow-up questions for completeness. Some features simply have to wait for all of the necessary pieces to be in place in order to make them available to users. Perhaps the best example of this last point involves the prediction of quality or safety problems so that sponsors can intervene before they worsen to unacceptable levels. JMP Clinical and JMP Genomics already have sophisticated predictive modeling capabilities specifically tailored to address the needs of life science applications; work remains to be done to integrate these models for straightforward implementation within the RBM reports.

In the meantime, there is sufficient functionality available to greatly improve upon how clinical reviews are currently being conducted. To take it a step further, JMP Clinical is software that can be used by and offers something for every member of the clinical trial team, representing a new paradigm for efficient drug development. Embracing modern drug development will take time; employees will need training, new standard operating procedures will need to be written and adopted, methods will need development and refinement, and new systems will need to be put in place. As the Chinese philosopher Lao-Tzu once said “a journey of a thousand miles begins with a single step”.

## Stay in Touch

While I rely heavily on my past experience within the pharmaceutical industry to guide how new methods are implemented within JMP Clinical, I need your feedback so that the answers you need from your data are within easy reach. In particular, please feel free to share your professional experiences. While there is some literature on methodologies to identify misconduct and quality issues in clinical trials, I suspect the literature is incomplete due to potential fears of admitting such problems exist, or the perceived risk that documenting the experience may pose to your company. If you are unable to publish a particular case study, consider getting in touch. Even a conversation held in the most general of terms may lead to something useful. After all, every new method for detecting problematic data made available within JMP Clinical will greatly serve patients and the clinical trial community.

Feel free to connect on LinkedIn, follow me on Twitter (@rczink), or send emails directly to SAS Publishing at saspress@sas.com.

## Recommended Reading

- JMP Essentials, Second Edition
- Implementing CDISC Using SAS: An End-to-End Guide
- Jump into JMP Scripting
- A Guide to Statistics and Data Analysis Using JMP, Fifth Edition

For a complete list of SAS books, go to support.sas.com/bookstore. If you have questions about which titles you need, please contact a SAS Book Sales Representative:

SAS Books
SAS Campus Drive
Cary, NC 27513-2414
Phone: 1-800-727-3228
Fax: 1-919-677-8166
E-mail: sasbook@sas.com
Web address: support.sas.com/bookstore
