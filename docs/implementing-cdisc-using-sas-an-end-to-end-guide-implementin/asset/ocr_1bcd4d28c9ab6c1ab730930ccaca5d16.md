```
%cstutil_processsetup();
%crtdds_sdtm311todefine10(
_cstOutlib=srctdata,
_cstSourceFiles=sampdata.source_tables,
_cstSourceColumns=sampdata.source_columns,
_cstSourceStudy=sampdata.source_study);
```

After that program has been run, it creates the source datasets needed for the SAS Clinical Standards Toolkit to create the define.xml file. Those datasets are stored at C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data_target_metadata. The datasets look like this:

![](bbox=[0.203, 0.36, 0.578, 0.613])

Now you need to run the SAS program that takes those SAS datasets and writes the actual define file. Copy create_crtdds_define.sas from C:\Program Files\SAS\SASClinicalStandardsToolkit\CRTDDSS\1.3\sample\crtdds_crtdds-1.0\programs to C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define. The primary edits that you need to make to the work.sasreferences sourcedata, results, and external.xml entries. Also, remove the sourcerootpath and studyoutputpath macro entries. Finally, add a call at the start for %cstutil_setcstgroot. The final program that writes the define file looks like this:

```
* define_cstgroot macro variable;
%let cstutil_setcstgroot;
%let workPath=%sysfunc(pathname(work));
%let _cstSetupSrc=SASREFERENCES;
%let _cstStandard=CSTD-CRTDDS;
%let _cstStandardVersion=1.0;
%cst_SetStandardProperties(cstStandard=CST-FRAMEWORK,_
```