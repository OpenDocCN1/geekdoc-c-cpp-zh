# Chapter 11: Integrated Data and Regulatory Submissions

+   - **Regulatory Guidance** .................................................................... 188
+   - **Data Integration Challenges** ........................................................ 188
+   - **Data Integration Strategies** ........................................................ 189
+     - Representing Subjects Who Appear in Multiple Studies in Subject-Level Datasets .................................... 190
+     - Deciding on Which Data to Integrate ............................................ 193
+     - Coding Dictionary Issues ........................................................ 194
+     - Summary of Data Integration Strategies ....................................... 195
+   - **Data Integration and Submission Tools** ........................................ 195
+     - Setting Variable Lengths Based on the Longest Observed Value ................ 196
+     - Converting from Native SAS to Version 5.0 Transport Files .................... 199
+     - Converting from Version 5.0 Transport Files to Native SAS .................... 200
+   - **Getting Submission Ready** ........................................................ 200
+   - **Chapter Summary** .................................................................... 201

The term *integration* in clinical trial parlance has its roots in the Code of Federal Regulations that outlines the content and format of a new drug application. These state that applicants shall submit an “integrated summary of the data demonstrating substantial evidence of effectiveness for the claimed indication” and “an integrated summary of all available information about the safety of the drug product.” The terms *integrated summary of safety* and *integrated summary of efficacy* came about in subsequent guidance documents to describe these two cornerstones of the NDA submission. In order to meet the needs of SAS programmers responsible for placing key study results side-by-side in pages of output, or to present adverse event rates with patients pooled and accounted for in one denominator, the patient-level data also had to be combined, or integrated, into one database.

On the surface, the concept of integrating CDISC data seems straightforward. In fact, one of the primary motivations behind data standards has been to facilitate data integration. In concept, with similar (or identical) formats across studies, like data could be stacked on top of one another using a study identifier to distinguish between studies and unique subject IDs to differentiate data. For example, Subject 101 in