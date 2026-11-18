

## Building define.xml

![](img/0b98b043edf642004ee0a0c6df35e2b6_133_0.png)

With all of the metadata groups working together, including ones not shown here but covered in Chapter 2 for the SDTM data, our define.xml file will provide useful links within the file and external links to other documents and files such as data guides, SAS datasets, output results in the CSR, and original documentation in the SAP or protocol.

The code used to create the SDTM define file using Base SAS is also used for the ADaM define file. You can again refer to Appendix D for the code and annotations that describe the details of what is being done. Here is an example call of the %MAKE_DEFINE macro:

```
%make_define(path=C:\Projects\StudyXYZ123\data\ADAM-
metadata,metadata=ADAM_METADATA.xlsx);
```

As with the SDTM metadata, all that is needed is to provide the path where the metadata spreadsheet exists and the name of the spreadsheet file itself. The macro will then build the define.xml file in the same directory.

## Define.xml Navigation and Rendering

The style sheet provided by the ADaM MSG controls the display of the ADaM metadata. This particular style sheet has a navigation or bookmark pane on the left hand side and uses JavaScript to collapse and expand the primary sections into subsections. Such style sheets make navigation of the define file much easier compared to one that does not provide the bookmark pane. Be aware that some browsers or operating system security settings might initially block the JavaScript from running. Even if the JavaScript content is blocked, the style sheet still displays all metadata content, but without the interactive functionality such as folding and unfolding of bookmark pane menu items.

The following screen shows how the define file should look with our metadata and a draft version of the ADaM define.xml style sheet.

![](img/0b98b043edf642004ee0a0c6df35e2b6_134_0.png)

At the top of the define file, you see a table of contents of the analysis results metadata discussed in the previous section. Below that are the details of the analysis results metadata organized by the display ID, and then the analysis result ID within each display. Further down are the data definition tables that display details about each variable from each analysis dataset. The following screen displays these details for ADEF.

![](img/0b98b043edf642004ee0a0c6df35e2b6_135_0.png)

You can see that the variables AVAL, CRIT1, and CRIT1FL are in blue and underlined, indicating that they have hyperlinks. These hyperlinks bring you to the analysis parameter value-level metadata. The following screen shows these details. Also shown are the computational methods, including the one used for CRIT1FL

![](img/0b98b043edf642004ee0a0c6df35e2b6_135_1.png)

### Analysis Datasets:

| Method | Definition |
|---|---|
| CMADAMFISH/ADNM.E | ADSL, MASE ... |

Go to the top of the define.xml
Date of document generation (2012-08-05T22:29:56)

When trying to render or view the define.xml, remember that the style sheet file must exist in the same directory as the define file and the datasets in order for everything to function properly.

Unfortunately, there are many factors that can create rendering problems when you try to view your define file in a browser. Certain combinations of the browser software, browser version, operating system, and security settings can all result in a blank or unreadable display. If you experience such problems in your computing environment, consider using a style sheet that does not use JavaScript, although even this is not guaranteed to resolve all issues.

## Chapter Summary

Thanks to the many similarities between SDTM and ADaM metadata, many of the spreadsheets used to capture SDTM metadata can also be used to capture ADaM metadata. Likewise, much of the same code used to create the SDTM define file can also be used for the ADaM define file. However, there is one notable piece of metadata that is unique to ADaM: analysis results metadata. In this chapter, we looked closely at the analysis results metadata and also discussed aspects of value-level metadata that are more specific to ADaM.

As mentioned in Chapter 2, having your metadata in place before implementing a CDISC standard will help drive your process and ensure consistency. The same holds true for ADaM metadata, including analysis results metadata. Although certain features, such as links to CSR tables, will not be ready when you are first starting your implementation, certain things will (or can) be ready. Table numbers and titles, documentation, and programming code can be useful metadata components that serve as specifications that your ADaM data might eventually be QC’ed against.

## Chapter 7: Implementing ADaM

- **ADaM Tools**....................................................................118
- ISO 8601 Date and DateTime Conversions............................118
- Merging In Supplemental Qualifiers ................................120
- **ADSL – The Subject-Level Dataset** ....................................125
- **The ADaM Basic Data Structure (BDS)** ...............................128
- **ADAE – Adverse Event Analysis Datasets** ............................131
- **ADTTE – The Time-to-Event Analysis Dataset** ........................133
- **Chapter Summary** ............................................................136

When your SDTM implementation has been mapped out, your SDTM datasets constructed, and your ADaM metadata is in place, you are ready to start producing your ADaM datasets. In this chapter, we demonstrate an ADaM implementation using an approach similar to the one we used to demonstrate the SDTM conversions in Chapter 3. We produce four ADaM datasets: ADSL, the subject-level dataset; ADEF, a BDS-structured dataset of the pain efficacy data; ADAE, an analysis dataset of the adverse event data; and ADTTE, an analysis dataset for time-to-event data. Keep in mind the two fundamental principles of ADaM, which were also discussed in Chapter 1, as we create these datasets:

- 1. Keep the data “readily usable by commonly available software tools” (also known as being “one statistical procedure away” or, in SAS parlance, “one PROC away”).
- 2. Make sure that the data provide “traceability between the analysis data and its source data” (ultimately SDTM).

Before diving into this, however, some tools that can be used for common SDTM-to-ADaM conversions will be introduced.

### ADaM Tools

As you work on creating ADaM datasets, you will find the need to develop a few tools or macros to assist with automating repetitive tasks such as converting SDTM DTC dates to numeric dates and merging in supplemental qualifier information. These topics are discussed in the following sections.

#### ISO 8601 Date and DateTime Conversions

Numeric dates in ADaM are typically stored as SAS dates, which represent the number of days since January 1, 1960. Similarly, date/time combination variables are typically stored as SAS date/times, which represent the number of seconds since January 1, 1960. SAS 9.2 has a new class of formats and informats devoted to reading in and creating ISO 8601 dates, times, datetimes, and durations. The informat e8601DAw. can be used for converting SDTM DTC date values to SAS dates. The informat i8601DTw. is convenient for converting SDTM DTC date/time values to SAS datetimes. The log from the following code demonstrates how these informats can be used.

##### Log 7.1: Use of ISO 8601 Informats

```
data a;
   adtc = '2008-09-15';
   adt = input(adtc, e8601da10.); ①
   bdtc = adtc || 'T15:53:00';
   bdtm = input(bdtc, e8601dt19.); ②
   put adt=date9. bdtm=datetime16.;
run;
adt=15SEP2008 bdtm=15SEP08:15:53:00
NOTE: The data set WORK.A has 1 observations and 4 variables.
```

- 1. The date width is specified at a length of 10. To prevent errors during execution of your SAS code, you must ensure that the date is complete before trying to convert it to a SAS date. Note that for dates of this length, this informat is no different from YYMMDD10.

- 2. As shown, note that the width of the datetime field needs to be 19. Because seconds usually are not captured in clinical trial databases, an SDTM DTC variable with hours and minutes collected would need :00 appended to the field in order to convert the value to a SAS datetime.

Because SDTM DTC values might contain incomplete dates and times, every conversion from a DTC value to a SAS date or datetime must first involve a check of the field's length in order to determine what parts of the value can be converted. A repetitive test such as this, applied to a number of data values used for analysis, would be best handled by a macro. The DTC2DT macro can be used to convert a DTC variable to a SAS date or date/time for an ADaM dataset. The macro can also calculate relative day variables if a reference date is provided as a parameter. This macro is shown below:

