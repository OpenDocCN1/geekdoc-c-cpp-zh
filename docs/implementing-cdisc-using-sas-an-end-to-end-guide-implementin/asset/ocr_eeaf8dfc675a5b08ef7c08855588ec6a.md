The CDISC metadata standard that we comply with is the Case Report Tabulation Data Definition Specification (CRT-DDS or define.xml) final version 1.0 from the http://www.cdisc.org/define-xml web site, published in 2005. The SDTM target metadata that we use is the SDTM version 1.2 and Implementation Guide 3.1.2. The CDISC-supplied metadata spreadsheet sdtmv1_2_sdtmig3_1_2_009_03_27_final.xls, found under Standards in Production at http://www.cdisc.org/sdtm and http://www.cdisc.org/extraction/index.php?a=120, provides a good source for populating some of the SDTM metadata mentioned later as well. Unfortunately, this metadata spreadsheet is currently available for download only for CDISC members.

# Table of Contents Metadata

The Table of Contents metadata is called that because it represents the metadata required to produce the table of Contents section of the define.xml file. The Table of Contents in the define.xml file is just what it sounds like, a list of the domain datasets, what they are for, and where they can be found. This metadata is used to populate the ItemGroupDef section of the define.xml file. It also has key variable sort order information found in the DomainKeys metadata element that you will need to sort your final SDTM dataset in your Base SAS program.

The metadata that we use in the Table of Contents metadata is described in the following table.

# Table 2.1: Table of Contents Metadata

| Excel Column | Description |
| :--- | :--- |
| OID | The unique identifier of the SDTM domain and a merge key with the variable level metadata. This can be the same as NAME but does not have to be. OIDs are unique ODM identifiers and do not have to match end-user NAMEs. OIDs enable define.xml elements to reference one another. |
| NAME | The name of the SDTM domain that will be placed in define.xml. |
| REPEATING | Set to No for domains that are one record per subject like DM. Set to Yes for domains that have more than one record per subject. |
| ISREFERENCEDATA | Set to No for subject-level data. Set to Yes for reference data such as the trial design model datasets. |
| PURPOSE | Purpose for SDTM datasets should be set to Tabulation. |
| LABEL | Descriptive label of the domain. You can find these defined for the standard domains in the CDISC SDTM documentation. |
| STRUCTURE | Put domain dataset structure here. You can find these defined for the standard domains in the CDISC SDTM documentation. |
| DOMAINKEYS | This should be a comma-separated list of variables that define a unique record in the SDTM domain if possible. |

(continued)