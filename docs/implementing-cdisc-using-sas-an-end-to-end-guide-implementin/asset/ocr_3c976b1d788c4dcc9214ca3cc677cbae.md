```
%macro make_sort_order(metadatafile,dataset=);

proc import ①
 datafile="&metadatafile"
 out=temp
 dbms=excelcs
 replace;
 sheet="TOC_METADATA";
run;

** create **SORTSTRING macro variable; ②
** global dataset.SORTSTRING;
data _null_;
 set temp;
 where name = "&dataset";
 call symputx("compress("&dataset" || "SORTSTRING") ,
 translate(domainkeys," ","."));
run;

%mend make_sort_order;
```

When the %make_sort_order macro is executed, the **SORTSTRING global macro variable is created.

+   1. The Excel metadata file used here is the Table of Contents metadata file described in the previous chapter.

+   2. The **SORTSTRING variable is created in this step, which is used in the final dataset sorting when the actual domain is created.

# Building SDTM Datasets

Now that you have your metadata store and your SAS macro library at hand, you can build the SDTM domains in Base SAS. In this section, we look at creating six different types of SDTM data. First, we create the special-purpose DM domain because it is needed to create the study day (--DY) variables in later domains. Then we create a supplemental qualifier, findings, events, and interventions, and finally some trial design model datasets.

# Building the Special-Purpose DM and SUPPPDM Domains

The following SAS code builds the DM and SUPPPDM datasets from our source clinical trial data found in Appendix A, "Source Data Programs." DM and SUPPPDM represent the demographics domain in the SDTM. The following program assumes that the source datasets can be found under the libref source and that the permanent SAS formats can be found under the libref library.