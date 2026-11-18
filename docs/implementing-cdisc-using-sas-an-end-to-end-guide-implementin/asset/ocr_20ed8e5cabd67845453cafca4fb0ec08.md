# Table 6.2: Description of Metadata Captured in the ANALYSIS_RESULTS Worksheet

| Excel Column | Description |
| :--- | :--- |
| DISPLAYID | This is a unique identifier for the display (i.e., a table, figure, or listing) that contains the analysis result. It is often populated with values that correspond to the number of the output table in the CSR. If you want to provide links from the define file to the CSR table, the necessary details might be provided in the EXTERNAL_LINKS sheet and the DISPLAYID here must match the LEAF_ID in that sheet. |
| DISPLAYNAME | A title for the display of the analysis results. Often a table or figure title. |
| RESULTID | A text description of the analysis result. One analysis result can appear in multiple displays and one display can contain multiple analysis results. |
| REASON | The reason or purpose of the analysis. Often populated with something like “Pre-specified in the SAP” or, in the case of the primary efficacy analysis, “Primary efficacy analysis as pre-specified in the SAP” |
| PARAMLIST | A list of PARAMCD and PARAM pairs for parameters used in the analysis. PARAMCD and PARAM should be separated by a slash (/). Often multiple PARAM and PARAMCD pairs appear in a single analysis. These pairs should be separated by a vertical bar (|) |
| ANALYSISVARIABLES | The analysis variables. Often AVAL, CHG or both in BDS-structured datasets. Multiple analysis variables should be separated by a comma. |
| ANALYSISDATASET | The dataset from which the analysis variables come. |
| SELECTIONCRITERIA | Pseudo code or actual (SAS) code for selecting the appropriate records used for the analysis. A SAS WHERE statement is often appropriate. |
| DOCUMENTATION | This can be a reference to a specific section of the SAP or protocol that describes how the analysis should be carried out. A fully functional implementation for an actual NDA or BLA submission would ideally contain a link from the define file to the specific location in the document being referenced. If you intend to provide such a link, then surround the appropriate LEAFID (matching with the LEAFID in EXTERNAL_LINKS) with [r] in the front and [/r] after the leaf ID. Alternatively, a simple textual description can also be provided. |