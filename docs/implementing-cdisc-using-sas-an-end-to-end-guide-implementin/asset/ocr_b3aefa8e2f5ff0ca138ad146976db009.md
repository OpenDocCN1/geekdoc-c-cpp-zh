# Creating an SDTM Codelist SAS Format Catalog

Controlled terminology is a critical component of the SDTM. SDTM-controlled terminology is used within the SDTM datasets, and it is also included in the define.xml file. In this chapter, we need that controlled terminology to be applied to the source datasets in order to map the data records properly to the SDTM records. The codelist metadata file listed in the previous chapter is used here to create a permanent SAS format library that can be used in the SDTM conversions as follows. Here is the SAS macro program that will create the SAS format library for you.

```
```
* make_codelist_formats.sas creates a permanent SAS format library
* stored to the libreft LIBRARY from the codelist metadata file
* CODELISTS.xls. The permanent format library that is created
* contains formats that are named like this:
* CODELISTNAME_SOURCEDATASET_SOURCEVARIABLE
* where CODELISTNAME is the name of the SDTM codelist,
* SOURCEDATASET is the name of the source SAS dataset and
* SOURCEVARIABLE is the name of the source SAS variable.
*******************************************************************;
proc import
    datafile="CODELISTS.xlsx"
    out=formatdata
    dbms=excelcs
    replace;
run;

** make a proc format control dataset out of the SDTM metadata;
data formatdata;
    set formatdata(drop=type);
    where sourcedataset ne "" and sourcevalue ne "";
    keep fmtname start end label type;
    length fmtname $ 32 start end $ 16 label $ 200 type $ 1;
    fmtname = compress(codelistname || "_" || sourcedataset
    start = left(sourcevalue);
    end = left(sourcevalue);
    label = left(codedvalue);
    if upcase(sourcetype) = "NUMBER" then
        type = "N";
    else if upcase(sourcetype) = "CHARACTER" then
        type = "C";
run;

** create a SAS format library to be used in SDTM conversions;
proc format
    library=library
    cntlin=formatdata
    fmtlib;
run;
```
```