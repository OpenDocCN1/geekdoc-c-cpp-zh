
## OpenCDISC Validator

As mentioned in Chapter 8, the OpenCDISC Validator can also be used to run ADaM validation checks. The process by which this is done is identical to that by which SDTM checks can be run. You open the tool, you select your standard, source data, configuration file; and simply click Start. Version 1.2 of the tool was the first to come pre-packaged with the ADaM configuration file.

![](img/0b98b043edf642004ee0a0c6df35e2b6_184_0.png)

Although it can be used to generate a define.xml file for ADaM data, we are not going to introduce that feature in this chapter. As we have suggested throughout this book, the define file is best derived from metadata rather than from data. Further, as shown in Chapter 6, there are some ADaM-specific metadata elements that are not represented in actual ADaM data. Therefore, they cannot be added to a define file that is generated solely by ADaM datasets.

Just as the process by which ADaM checks are run is identical to the process by which SDTM checks are run, the ADaM validation report is nearly identical to the SDTM validation report. The following screenshot displays the Dataset Summary from an ADaM validation that was run on the ADaM data created in Chapter 7. This was done using the original ADaM configuration file released by OpenCDISC, which was before the rules came in line with the validation rules outlined by the ADaM validation sub-team. As a result, there are a number of problems that are not true problems being reported.

An Issues Summary, shown in the following screenshot, provides an overview of the issues found. Additional information pertaining to each of these findings (errors, warnings, and information) can be found in the Details worksheet (not shown). The Issues Summary sheet shows the two errors relating to TRTSDT and TRTEDT not being present despite TRTxxP being present. This would be a good point if there were more than one treatment group assignment per subject in the study, but with only one, as is typically the case, the TRTSDT and TRTEDT variables are sufficient for identifying the treatment period. This approach is supported by the ADaM IG, which states that TRTSDT and TRTEDT are required only for study designs in which multiple treatments are given to the same subject (such as crossover designs).

![](img/0b98b043edf642004ee0a0c6df35e2b6_185_0.png)

As shown with the SDTM OpenCDISC validation in Chapter 8, you can deactivate certain rules by editing the XML configuration file. This would be a preferred approach for RuleID AD0078 and AD0079 (which, for the version of the configuration file used, pertain to the absence of TRTSDT and TRTEDT variables). To deactivate rules, you first simply find the rules in the configuration file, as shown here:

```
<val:ValidationRuleRef RuleID="AD0078" Target="Metadata" Active="Yes"/>
<val:ValidationRuleRef RuleID="AD0079" Target="Metadata" Active="Yes"/>
```

Then, you deactivate them, as shown here:

```
<val:ValidationRuleRef RuleID="AD0078" Target="Metadata" Active="No"/>
<val:ValidationRuleRef RuleID="AD0079" Target="Metadata" Active="No"/>
```

## Running the OpenCDISC Validator as a Macro

In Chapter 8, you learned how the OpenCDISC validator can be run from the command line. Here we introduce a macro that can simplify this feature even further.

```
** Run the OpenCDISC Validator in batch mode;
%macro run_opendisc(sources,
    opendiscpath=c:\software\opencdisc-validator\v1-3,
    validatorjar=lib\validator-cli-1.1.3.jar,
    files=*.xpt,
    config=config-adam-1.0.xml,
    define=Y
    );

** set the appropriate system options;
options symbolgen xsync noxwait ;
%let config=opendiscpath\config\config;

** specify the output report path;
%let reportpath=&sources;

** specify the name(s) of the validation report;
%if %index(%upcase(&config),SDTM)>0 %then
%let reportfile=sdtm-validation-report-&sysdate.T%sysfunc
(%sysfunc(%sysfunc(&systime,,))).xls;
%else %if %index(%upcase(&config),ADAM)>0 %then
%let reportfile=adam-validation-report-
&sysdate.T%sysfunc(tranwrd(&systime,:,-)).xls;
%else %let reportfile=opendisc-validation-report-
&sysdate.T%sysfunc(tranwrd(&systime,:,-)).xls;
;

%if %define=Y or %define=y or %define=1 %then
%let config_define=%str(-config:define="&sources\define.xml");
%else
%let config_define= ;
;

%put submitting command: ;
%put java -jar "opendiscpath\validatorjar" -
source="&sources\files" -config="&config"
config=define report="&reportpath\&reportfile"
report:overwrite="yes" ;

* run the report; 3
x java -jar "opendiscpath\validatorjar" -source="&sources\&files" -
config="&config" &config_define -report="&reportpath\&reportfile" -
report:overwrite="yes" ;

%mend run_opendisc;
```

- 1. The SOURCES parameter is the only one required to be specified. It should represent the path of the directory with the datasets to be evaluated. The OPENDISC PATH and VALIDATORJAR parameters should need to be specified only once to reflect the location of your specific installation. For typical calls to the macro, these parameters can remain untouched. The FILES parameter defaults to selecting all .xpt files in the directory (via the * wildcard) and the CONFIG parameter can be set to default to a specific config file for SDTM, ADaM, DEFINE, or SEND data. Here it defaults to the config file for version 1.0 of the ADaM IG. Lastly, the DEFINE parameter should specify whether the directory contains a define.xml file and, if so, whether it should be used for cross validation against the data. Values of Y, y, or 1 are all considered as affirmative. Anything else results in the define file (if it exists) not being considered for the validation.

- 2. The filenames of the validation reports are specified here. If the specified config file contains SDTM (when converted to all caps), then the resulting file has the prefix sdtm-validation-report. If it contains ADaM (when converting to all caps), then the resulting file has the prefix adam-validation-report. Otherwise, the prefix is opendisc-validation-report. In all cases, the file contains a suffix that consists of the date and time that the report was generated.

- 3. After some hard-to-read macro code, the X command is ready to run and submit the command-line commands necessary to run the OpenCDISC Validator.

With the proper settings in place, we can now easily run an OpenCDISC Validator report on our ADaM data directly from a SAS program. The following code is a sample call to the %run_opendisc macro:

```
%run_opendisc(sources=c:\projects\studyxyz123\data\adam-2012\xpt\, config = config-adam-1.0.xml, define=N);
```

## Traceability Checks

The previous section focused on compliance checks of ADaM data. With the traceability features built into ADaM, it is possible to do automated checks between the ADaM AVAL (or, in the case of ADAE, AEDECOD) and a corresponding value in a predecessor dataset (i.e., an SDTM dataset). Doing such checks helps ensure the accuracy of your derivations and of the information you provide for making those derivations traceable.

There are two primary ways you can reference specific source records in a predecessor dataset: 1) by using the SRCDOM, SRCVAR, and SRCSEQ variables or 2) by using an SDTM --SEQ variable. The %adamtrace macro below identifies when these methods have been used and, if they have, checks to see that AVAL in the given ADaM dataset matches the value in the predecessor dataset.

If Method 1 has been used (use of SRC-- variables), then the value of the variable identified by SRCVAR, in the domain or dataset identified by SRCDOM and for the row or record identified by SRCSEQ, is compared to the AVAL for the given dataset.

If Method 2 has been used, then the source domain is identified by the prefix of the --SEQ variable present in the dataset. The variable used for comparisons is the --STRESN variable. Therefore, if ADLB contains LBSEQ, then the value of AVAL is compared to LBSTRESN for the given subject and the specified LBSEQ value in the LB SDTM domain. (Note, however, that it is assumed that a dataset named with a matching prefix exists. If, for example, the lab data were broken down into separate datasets, one for chemistry data named LBC and one for hematology data named LBH, then the macro would not work because of the non-existence of a dataset named LB.)

If the ADaM dataset has ADAE in the name, then both the source variable and the analysis variable in the current dataset are both assumed to be AEDECOD, and the values of AEDECOD are compared to one another.

The full code to a macro to perform such checks can be found under the authors' pages on the SAS website (http://support.sas.com/publishing/authors/index.html). The macro has only three parameters: ADAMLIB, SRCLIB, and DATASETS. The ADAMLIB parameter should be a libref to a set of ADaM datasets (or, at least, one ADaM dataset). It works only on native SAS datasets as opposed to SAS transport files (suggestions on how to easily convert between the two formats can be found in Chapter 11). Similarly, the SRCLIB parameter should refer to a libref for a set of source datasets (typically SDTM datasets). These two parameters are required. The final parameter, DATASETS, is optional. If it is left blank, then every dataset in the ADAMLIB is checked to determine whether it contains the traceability variables and, if so, the traceability check is performed. Optionally, you can specify one or more datasets (separated by a pipe or ' character), and only those specified datasets will be evaluated.

An example macro call to test all applicable datasets and analysis variables (AVAL or AEDECOD) in a given ADaM library with a libref of ADAM and an SDTM source library called SDTM would be:

```
%adamtrace(adamlib=adam, srclib=sdtm);
```

It should be pointed out that the "immediate predecessor" dataset, to use the parlance of the ADaM IG, will not always be an SDTM dataset. As shown with our example data, where ADTTE was derived from ADAE, the immediate predecessor could be another ADaM dataset. If this is the case, then those specific datasets that have SRCDOM pointing to another ADaM dataset should be explicitly included in the DATASETS parameter, and the SRCLIB parameter should point to the same library as the ADAMLIB parameter. This is shown in the following example macro call:

```
%adamtrace(adamlib=adam, srclib=adam, datasets=ADTTE);
```

Similarly, you would then have to be careful not to do an additional run of the macro where the DATASETS parameter was left blank and the SRCLIB parameter pointed the SDTM library. This would cause all ADaM datasets to be checked, including those that reference another ADaM dataset via
