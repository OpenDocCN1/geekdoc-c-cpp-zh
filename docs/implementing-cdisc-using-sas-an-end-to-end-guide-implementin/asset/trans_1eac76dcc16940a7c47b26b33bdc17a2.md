
向FDA或任何参与数据检查的人员提交数据时，最好指出某些未通过的检查及其无法更正的原因。这些问题可以记录在审核员指南或数据指南中。

## SAS临床标准工具包

我们在第4章中用于生成SDTM数据集的SAS临床标准工具包也可用于验证SDTM数据集。我们将基于第4章中介绍的元数据，使用SAS临床标准工具包验证在Base SAS中使用SAS临床标准工具包创建的那些SDTM数据集。本示例基于SAS临床标准工具包1.3：用户指南中提供的信息。

## SAS临床标准工具包设置

SAS临床标准工具包作业由各种元数据集、控制数据集、属性文件以及最终将所有内容整合在一起的SAS程序控制。要验证在第4章中创建的SDTM数据集，我们需要一个验证检查控制数据集、一个特定于研究的受控术语格式目录、一组研究和目标标准元数据集、一个配置验证属性文件，以及一个sasreferences数据集，以告知最终验证SAS程序作业中所有内容的位置。您应采取的第一步是创建一个用于执行SDTM验证的区域。对于此练习，该区域为 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate_sdtm。您可以将其替换为任何希望用作默认值的目录，只要在以下示例中也相应更改即可。

## 验证控制数据集

SAS临床标准工具包预加载了三组检查，包括PhaseForward的WebSDM、OpenCDISC（在后续章节中讨论）以及多个SDTM版本的SDTM验证检查。这些检查可在SAS工具包全局库中找到，该库在validation_master.sas7bdat数据集中提供。但是，您可能不想实施每个提供的检查。您应基于validation_master.sas7bdat数据集创建一个validation_control.sas7bdat控制数据集，其中仅包含您希望运行的SDTM检查。对于此练习，我们将仅针对SDTM版本3.1.2运行OpenCDISC和WebSDM检查。以下程序将创建该数据集：

```
libname master
"C:\sas_toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\validation\control";
libname control
"C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate_sdtm\metadata\control";
data control.validation_control;
set master.validation_master;
where standardversion in ("****", "3.1.2") and checksource in ("OpenCDISC", "WebSDM");
run;
```

该程序对名为validation_master.sas7bdat的核心XYZ123标准主验证数据集进行了副本，并将其子集化为仅包含我们想要的检查，生成名为validation_control.sas7bdat的数据集。

## 基于研究的自定义代码列表格式目录

在第4章中，我们将自定义格式存储在一个format.sas7bcat文件中，该文件包含了XYZ123研究的自定义受控术语。在此处，您也希望做同样的事情，并将该数据存储在 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate\sdm\metadata\source_metadata 下。以下是该格式目录的控制文件外观：

| # | 文件名 | 开始 | 结束 | 标签 | 类型 |
|---|---|---|---|---|---|
| 1 | ARM | Analytes HCL 30 | Analytes HCL 30 | Analytes HCL 30 | C |
| 2 | ARM | Placebo | Placebo | Placebo | C |
| 3 | ARMMCD | ALG123 | ALG123 | ALG123 | C |
| 4 | ARMD | PLACEBO | PLACEBO | PLACEBO | C |
| 5 | LBCAT | CHEMISTRY | CHEMISTRY | CHEMISTRY | C |
| 6 | LBCAT | HEMATOLOGY | HEMATOLOGY | HEMATOLOGY | C |
| 7 | LBORRESU | UNIT | UNIT | UNIT | C |
| 8 | LBNRIND | NORMAL | NORMAL | NORMAL | C |
| 9 | LBNRIND | HIGH | HIGH | HIGH | C |
| 10 | NY | NO | NO | N | C |
| 11 | NY | YES | YES | Y | C |
| 12 | VISIT | Baseline | Baseline | Baseline | C |
| 13 | VISIT | 3 Months | 3 Months | 3 Months | C |
| 14 | VISIT | 6 Months | 6 Months | 6 Months | C |
| 15 | XPTEST | Pain Score | Pain Score | Pain Score | C |
| 16 | XPTESTLO | Pain Score | Pain Score | XPTPAIN | C |

## 参考和源数据集元数据

您需要定义XYZ123核心标准中参考标准的元数据集，以及定义研究源变量的元数据。参考标准数据集已用于我们在第4章中的工作，可在 C:\sas\toolkit_global_library\standards\XYZ\program_cdisc-sdtm-3.1.2-1.3\metadata 中找到，文件为reference_columns.sas7bdat和reference_tables.sas7bdat。但是，您需要为特定研究创建source_columns.sas7bdat和source_tables.sas7bdat。这些数据集的结构与参考数据集版本相同。我们将它们创建在 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate\sdm\metadata\source_metadata 下，并命名为source_columns.sas7bdat和source_tables.sas7bdat。source_columns和source_tables数据集仅包含研究XYZ123中的项目。例如，TV域中的变量VISITDY未包含在source_columns数据集中，因为它是我们未使用的允许变量。该VISITDY变量确实存在于TV reference_columns数据集中。当我们运行验证程序时，将收到一条消息，指示它不存在于正在验证的数据中。

## 验证属性文件

您需要validation.properties文件的副本。您可以直接从 C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\programs 将其复制到 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate_sdtm。

## SAS临床标准工具包验证程序

现在元数据和文件已就绪，可以运行SAS临床标准工具包SDTM验证作业，您可以设置该程序。您可以从 C:\Program Files\SAS\SASClinicalStandardsToolkitSDTM312\1.3\sample\cdisc-sdtm-3.1.2\sasdemo\programs 复制一个模板程序到您的验证区域 C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate_sdtm。对该程序的主要修改涉及work.sasreferences数据集。以下是修订后的程序：

```
* define _ctsGroot macro variable;
%cstutil_setcstgroot;

%let workPath=%sysfunc(pathname(work));
%let _cstSetupSrc=SASREFERENCES;
%let _cstStandard=XYZ std CDISC-SDTM;
%let _cstStandardVersion=3.1.2;

%cst_setStandardProperties( _cstStandard=CST-
FRAMEWORK, _cstSubType=initialize );
%cst_create(_cstStandard=CST-FRAMEWORK,
_cstutil=control,_cstSubType=reference,
_cstOutputDS=work.sasreferences);

********************************************************************;
* column order: standard, standardversion, type, subtype, sasref, *;
* reftype, path, order, memname, comment *;
* note that _cstGRoot points to the Global Library root directory *;
* path and memname are not required for Global Library references - *;
* defaults will be used *;
********************************************************************;
proc sql;
Insert into work.sasreferences
values ("CST-FRAMEWORK" "1.2" "messages" ""
"messages" "libref"
"C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\messages"
1 "messages.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "autocall" ""
    "sdtmauto" "fileref"
    "C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\macros"
    ""
values ("XYZ std CDISC-SDTM" "3.1.2" "control" "reference"
    "cntl_std" "libref"
    "workpath"
    1 "sasreferences" ""
values ("XYZ std CDISC-SDTM" "3.1.2" "control" "validation"
    "cntl_std" "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate.sdtm\metadata\control"
values ("XYZ std CDISC-SDTM" "3.1.2" "fmtsearch" ""
    "ctfmt" "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate.sdtm\metadata\source_metadata"
1 "formats.sas7bcat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "messages" ""
    "stdtmmsg" "libref"
""
values ("XYZ std CDISC-SDTM" "3.1.2" "properties" "initialize"
    "inprop" "fileref"
    ""
    1 "initialize.properties" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "properties" "validation"
    "valprop" "fileref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate.sdtm"
    2 "validation.properties" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "referencecontrol" "validation"
    "refctrl_global_libref"
    "C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\validation\control"
    ".validation_master.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "referencecontrol" "standardref"
    "refcntl" "libref"
    "C:\sas\toolkit_global_library\standards\XYZ_program_cdisc-sdtm-3.1.2-1.3\validation\control"
    ".validation.sdf.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "referenceterm" ""
    "ctref" "libref"
    "C:\Documents and Settings\XPMUser\Desktop\CDISC_book\CST_validate.sdtm\metadata\source_metadata"
    ".std.validate.sdtm\metadata\source_metadata"
    ".meddra.sas7bdat" "")
values ("XYZ std CDISC-SDTM" "3.1.2" "referencemetadata" "column"
    "refmeta" "libref"
    "C:\sas\toolkit_global_library\standards\
```
