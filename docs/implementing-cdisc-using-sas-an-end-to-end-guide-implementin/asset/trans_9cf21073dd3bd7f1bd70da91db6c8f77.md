

| define:documentname | :define | :studyname | :protocolname | :studydescription |
|---|---|---|---|---|
| define | REFDATA | XYZ123 | Protocol\XYZ123 | IIIb期、双盲、多中心、安慰剂对照、平行组试验，用于Anagela HCL治疗慢性疼痛。 |

下一步是创建一个SAS格式目录，用于存放定义SDTM数据集受控术语所用的所有自定义SAS格式。在 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define\data\source_metadata\formats.sas7bcat 创建一个自定义格式目录。该格式目录的控制数据集如下：

| # | fname | start | end | label | type |
|---|---|---|---|---|---|
| 1 | ARM | Anageia HCL 30 | Anageia HCL 30 | Anageia HCL 30 | C |
| 2 | ARM | Placebo | Placebo | Placebo | C |
| 3 | ARMCD | ALG123 | ALG123 | ALG123 | C |
| 4 | ARMCD | PLACEBO | PLACEBO | PLACEBO | C |
| 5 | LBCAT | CHEMISTRY | CHEMISTRY | CHEMISTRY | C |
| 6 | LBCAT | HEMATOLOGY | HEMATOLOGY | HEMATOLOGY | C |
| 7 | LBNRIND | LOW | LOW | LOW | C |
| 8 | LBNRIND | NORMAL | NORMAL | NORMAL | C |
| 9 | LBNRIND | HIGH | HIGH | HIGH | C |
| 10 | LBNRIND | ND | ND | ND | C |
| 11 | NY | YES | YES | YES | C |
| 12 | VISIT | Baseline | Baseline | Baseline | C |
| 13 | VISIT | 3 Months | 3 Months | 3 Months | C |
| 14 | VISIT | 6 Months | 6 Months | 6 Months | C |
| 15 | XPTEST | Pain Score | Pain Score | Pain Score | C |
| 16 | XPTESTCD | Pain Score | Pain Score | XPPAIN | C |

## 创建定义文件生成程序

既然SAS临床标准工具包定义文件元数据已创建，您可以创建定义文件生成程序。生成定义文件有两个步骤。首先，必须运行一个创建馈送定义文件的源数据集的程序。然后，必须运行一个使用这些数据集来创建define.xml文件本身的程序。

要创建用于写入定义文件的数据集的程序，请将 create_crtdds10_from_sdm311.sas 从 C:\Program Files\SAS\SASClinicalStandardsToolkit\CRTDDDS101.3\sample\cdisc-crtdds-1.0\programs 复制到 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define。

对 create_crtdds10_from_sdm311.sas 程序的主要编辑是对 work.sasreferences 中 sourcedata 和 sourcemetadata 条目的编辑。已移除 sourcerootpath 和 studyoutputpath 宏。要插入自定义受控术语代码列表SAS格式目录，请通过 work.sasreferences 中使用数据 formats.sas7bdat 的 XYZ123F 条目，为研究受控术语添加自定义引用。最后，在开头添加对 %cstutil_setcstgroot 的调用以初始化 &cstgroot 宏变量。最终的 create_crtdds10_from_sdm311.sas 程序如下：

```
* define_cstgroot macro variable;
%cstutil_setcstgroot;
%let workPath=%sysfunc(pathname(work));

%let _cstSetupSrc=SASREFERENCES;
%let _cstStandard=CDISC-CRTDDS;
%let _cstStandardVersion=1.0.0;

%cstSetStandardProperties(_cstStandard=CST-FRAMEWORK,_
cstSubType=initialize);
%cst_createds(_cstStandard=CST-FRAMEWORK,
_cstControl=control,_cstSubType=reference,_cstOutputDS=work.sasreferences);
proc sql;
   insert into work.sasreferences
   values ("CST-FRAMEWORK"    "1.2"    "messages"    ""
   "messages"    "libref"    ""    "1"    ""    "")
   values ("CDISC-CRTDDS"    "1.0"    "messages"    ""
   "messages"    "libref"    ""    "2"    ""    "")
   values ("CDISC-CRTDDS"    "1.0"    "autocall"    ""
   "autocall"    "fileref"    ""    "1"    ""    "")
   values ("CDISC-CRTDDS"    "1.0"    "properties"    ""
   "inpro"    "fileref"    ""    "initialize"    ""
   "initialize_properties"    "")
   values ("CDISC-CRTDDS"    "1.0"    "sourcedata"    ""
   "srcdata"    "libref"    ""
   "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\target_metadata"
   values ("CDISC-SDTM"    "3.1.2"    "sourcemetadata"    "table"
   "sampdata"    "libref"    ""
   "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\source_metadata"
   .    "source_tables"    "")
   values ("CDISC-SDTM"    "3.1.2"    "sourcemetadata"    "column"
   "sampdata"    "libref"    ""
   "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\source_metadata"
   .    "source_columns"    "")
   values ("CDISC-TERMINOLOGY"    "201003"    "fmtsearch"    ""
   "ctfmt"    "libref"    ""    "1"    ""    "")
   values ("CUSTOM"    "XYZ123FMT"    "fmtsearch"    ""
   "ctfmt"    "libref"    ""
   "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\source_metadata"
   2    "formats.sas7bcat"    "");
quit;

%cstutil_processsetup();
%crtdds_sdtm311todefine10(
_cstOutlib=srctdata,
_cstSourceFiles=sampdata.source_tables,
_cstSourceColumns=sampdata.source_columns,
_cstSourceStudy=sampdata.source_study);
```

运行该程序后，它会创建SAS临床标准工具包用于创建define.xml文件所需的源数据集。这些数据集存储在 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\target_metadata。数据集如下：

![](img/0b98b043edf642004ee0a0c6df35e2b6_89_0.png)

现在，您需要运行获取这些SAS数据集并写入实际定义文件的SAS程序。将 create_crtdds_define.sas 从 C:\Program Files\SAS\SASClinicalStandardsToolkit\CRTDDDS\1.3\sample\crtdds_crtdds-1.0\programs 复制到 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define。您需要对 work.sasreferences 中的 sourcedata、results 和 external.xml 条目进行主要编辑。另外，移除 sourcerootpath 和 studyoutputpath 宏条目。最后，在开头添加对 %cstutil_setcstgroot 的调用。写入定义文件的最终程序如下：

```
* define_cstgroot macro variable;
%cstutil_setcstgroot;
%let workPath=%sysfunc(pathname(work));
%let _cstSetupSrc=SASREFERENCES;
%let _cstStandard=CDISC-CRTDDS;
%let _cstStandardVersion=1.0;
%cstSetStandardProperties(cstStandard=CST-FRAMEWORK,_
cstSubType=Initialize);
%cst_createds(_cstStandard=CST-FRAMEWORK,
    _cstControl=control,_cstSubType=reference,_cstOutputDS=work.sasreferences);
proc sql;
    insert into work.sasreferences
    values ("CST-FRAMEWORK","1.2","messages"      ""
    values ("messages"      "libref"      ""
    values ("CDISC-CRTDDS"  "1.0" "messages"      ""      "crtmsg"
    values ("libref"        ""
    values ("CDISC-CRTDDS"  "1.0" "autocall"      ""      "autocall"
    values ("fileref"      ""
    values ("CDISC-CRTDDS"  "1.0" "control"       "reference"   "control"
    values ("libref"        "workpath"    ""        ".sasreferences"   ""
    values ("CDISC-CRTDDS"  "1.0" "results"       "results"   "results"
    "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define"
    .    "write_results.sas7bdat"   "")
    values ("CDISC-CRTDDS"  "1.0" "sourcedata"    ""
    "srcdata"   "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define\define_data\target_metadata"
    values ("CDISC-CRTDDS"  "1.0" "externalxml"   "xml"     "extxml"
    "fileref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_make_define"
    .    "define.xml"   "")
    values ("CDISC-CRTDDS"  "1.0" "referencexml"  "stylesheet"   "xsl01"
    "fileref"      ""
    values ("CDISC-CRTDDS"  "1.0" "properties"    "Initialize"   "inprop"
    "fileref"      ""     1 "initialize.properties"   "");
quit;
%cstutil_processsetup();
%crtdds_write(_cstCreateDisplayStyleSheet=1);
%crtdds_xmlvalidate();
```

%crtdds_write 宏实际写入 define.xml 文件，其中 cstCreateDisplayStyleSheet=1 选项创建默认的CDISC提供样式表。%crtdds_xmlvalidate 宏确保 define.xml 文件是有效的XML文件。该验证的任何发现都将写入 write_results.sas7bdat SAS数据集。此定义文件生成的目录页如下：

