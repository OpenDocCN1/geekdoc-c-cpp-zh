

```sas
filename codes "&path\codelist.txt";

proc sort
data=codelists
nodupkey;
by codelistname codedvalue translated;
run;

**** MAKE SURE CODELIST IS UNIQUE;
data _null_;
set codelists;
by codelistname codedvalue;

if not (first.codedvalue and last.codedvalue) then
put "ERROR: multiple versions of the same coded value ";

run;
```

```sas
proc sort
data=codelists;
by codelistname rank;
run;

data codelists;
set codelists end=eof;
by codelistname rank;

file codes notitles;
```

```sas
if _n_ = 1 then
put @5 '<--********************************************************************** -->" /
@5 "<-- Codelists are presented below" /
@5 "<-- ********************************************************************** -->" ;

if first.codelistname then
put @5 '<CodeList OID="CodeList.' codelistname +(-1) '"' /
@7 "Name=" codelistname +(-1) '"' /
@7 "DataType=" type +(-1) '">";

**** output codelists that are not external dictionaries;
if codelistdictionary = '' then
do;
put @7 '<CodeListItem CodedValue="' codedvalue +(-1) '"' @;
if rank ne . then
put ' def:Rank="' rank +(-1) '">';
else
put '>';
put @9 '<Decode>' /
@11 '<TranslatedText>' translated +(-1) '</TranslatedText>' /
@9 '</Decode>' /
end;
put @5 '</CodeListItem>';
***
** output codelists that are pointers to external codelists;
if codelistdictionary ne '' then
put @7 '</ExternalCodeList dictionary="' codelistdictionary +(-1) '" Version="' codelistversion +(-1) '"/>';
if last.codelistname then
put @5 '</CodeList>';
if eof then
put @3 '</MetaDataVersion>' /
@1 '</Study>' /
@1 '</ODM>';
run;
** create the .BAT file that will put all of the files together to
create the define;
filename dotbat "make_define.bat";
data _null_;
file dotbat notes;
drive = substr("&path",1,2);
put @1 drive;
put @1 "cd &path";
if "&standard" = "ADAM" then
put @1 'type define_header.txt leaves.txt compmethod.txt
valuelist.txt itemgroupdef.txt itemdef.txt itemdef_value.txt
analyses.txt codelists.xml define.xml';
else if "&standard" = "SDTM" then
put @1 'type define_header.txt leaves.txt compmethod.txt
valuelist.txt itemgroupdef.txt itemdef.txt itemdef_value.txt
codelist.txt > define.xml';
put @1 'end';
run;
x "make_define";
%mend make_define;
```

## 其他 SAS 代码注释

本程序的第一步是一系列八个 PROC IMPORT 步骤，将元数据信息拉入 SASWORK 区。本程序假设您的元数据存储在由宏参数 &metadata 引用并存储在 &path 的 Microsoft Excel 电子表格中，但此 SAS 代码可以修改为从其他数据源导入数据。存在一组 HTML ENCODE 语句，以确保特殊字符在 Web 浏览器查看的 XML 标记中正确呈现。请注意，此 PROC IMPORT 代码因操作系统和软件版本而异。

- 2 此 DATA _NULL_ 步骤定义宏变量 &standard，该变量在其余宏中构建 define.xml 时驱动 SDTM 或 ADaM 标准特定行为。
- 3 分析结果行的计数器保存在 ARROW 变量中。稍后使用此计数器以确保电子表格中的顺序在 Define 文件中保持一致。
- 4 如果 DOCUMENTATION 以 '[r]' 开头，则它包含对外部文档的引用。[r] 和 [/r] 之间的值用于将行与 EXTERNAL_LINKS 表中的相应行链接。此值捕获在名为 DOCLEAFID 的新字段中。
- 5 分析结果在显示中不一定唯一。显示可能包含多个分析结果。RESULTNUM 是一个计数器，用于计算显示中的每个分析结果。此 DATA 步骤将显示 ID 与此计数器相结合，创建由 ARID 捕获的唯一标识符。请注意，要求显示中的多个结果在工作表的连续行中分组。如果不是，BY DISPLAYID NOTSORTED 语句将导致错误。
- 6 此处将 LEAFID 重命名为 DOCLEAFID，并使用 DOCLEAFID 与分析结果元数据创建合并。此合并中仅保留匹配的分析结果记录。LEAFRELPATH 和 TITLE（重命名为 DOCTITLE）将在 XML 和样式表中用于从 Define 文件创建到引用文档的链接。
- 7 此 DATA 步骤获取标题级元数据并在名为 define_header.txt 的文件中创建 define.xml 文件的标题部分。在以下各部分中，您可以修改此程序以满足您的需求。如果要添加其他指南，也可以在此 DATA 步骤的底部执行此操作。
- 8 此 DATA 步骤定义 ITEMOID 标识符变量，该变量对于跨域重复的 SDTM 变量有所不同。存在于多个域中的 SDTM 变量不带有其所属特定域的前缀。
- 9 对于具有计算方法的 SDTM 变量，此 DATA 步骤创建文件 "compmethod.txt" 以保存该信息。计算方法不是特定于域和变量的，这就是本节独立存在的原因。
- 10 此 DATA 步骤将值级元数据放入文件 valuelist.txt 中。
- 11 此 DATA 步骤创建 itemgroupdef.txt 文件，该文件在 "数据集" 级别定义 SDTM 或 ADaM 文件，并定义每个域包含哪些变量。
- 12 此 DATA 步骤创建 itemdef.txt 文件，该文件定义每个 SDTM 域变量的变量属性。
- 13 此 DATA 步骤创建 itemdef_value.txt 文件，该文件保存值级定义的元数据组件。
- 14 请记住，多个分析结果可以出现在单个显示中。因此，分析结果的 XML 嵌套在分析显示中。此处的代码用于输出该嵌套。
- 15 如前所述，必须遵守元数据电子表格中 PARAM LIST 列的约定。第一个约定是 PARAMCD 和 PARAM 对在 PARAM LIST 列中由正斜杠 ('/') 分隔，PARAMCD 出现在 '/' 之前，相应的 PARAM 出现在 '/' 之后。第二个约定是每个 PARAMCD/PARAM 对由管道符 ('|') 分隔。此 DO-WHILE 循环解析此文本字符串，并将每个 PARAMCD/PARAM 对输出到单独的 XML 标记中。
- 涉及多个分析变量的结果应将这些分析变量用逗号分隔。此 DO-WHILE 代码将分析变量列表解析为单独的 XML 标记。
- 本节首先验证代码列表元数据是否具有唯一的代码列表条目。然后使用所有代码列表级元数据创建 codelist.txt 文件。
- 最后一步是将所有单独的文本文件串联为 SDTM 或 ADaM 的集成 define.xml。此程序编写用于在 Microsoft Windows 上运行，因此这些 X 命令可能需要修改才能在不同操作系统上运行。

## 索引

- **A**
- ABLFL 变量 130
- ADAE（不良事件分析数据集）131–132
- ADaM（分析数据模型）关于 3, 4, 117
- ADAE（不良事件分析数据集）131–132
- ADSL（受试者层级分析数据集）125–128, 176, 190–192
- ADTTE（时间至事件分析数据集）133–136
- 分析结果元数据 110–113, 233
- 基础数据结构 (BDS) 10, 128–130
- 代码列表元数据 232
- 计算方法元数据 231 注意事项 8–11 数据集 183–185
- 定义标题元数据 229
- define.xml 107–108
- 外部链接元数据 233 元数据 107–108
- OpenCDISC 验证器 150–167
- 参数级元数据 231 发布的验证检查 163 电子表格 108–113
- 目录元数据 229 表格 118–124
- 可追溯性检查 167–170
- 可变长度元数据 108–109, 230–231
- ADAMLIB 参数 168
- ADEF（疗效数据集），创建 128–130
- &ADEFKEEPSTRING 宏 130
- ADSL（受试者层级数据集）125–128, 176, 190–192
- &ADSLKEEPSTRING 宏 127
- ADTTE（时间至事件分析数据集）133–136
- 不良事件数据集源数据程序 210
- 不良事件分析数据集 (ADAE) 131–132
- 不良事件事件域 (AE)，创建 47–49, 97–98
- ADY 变量 119
- AE（不良事件事件域），创建 47–49, 97–98
- AEBODS 变量 181
- AEDECOD 变量 181
- ALT（丙氨酸氨基转移酶）176
- 研究数据汇总模型 (SDTM) v 1.2 第 1 号修正案和 SDTM 实施指南：人体临床试验 V3.1.2 207
- 分析数据模型 参见 ADaM（分析数据模型）
- 分析参数值级元数据 109–110
- 分析结果元数据 110–113, 233
- ANALYSISDATASET 元数据 111
- ANALYSISVARIABLES 元数据 111
- ARCHIVELOCATIONID 元数据 16
- ARM 变量 66
- ARMCD 变量 66
- ARM DEMOGRAPHIC_TRT 格式 32
- ARROW 变量 250
- AST（天门冬氨酸氨基转移酶）176
- AVAL 变量 115, 130
- AVALCAT 变量 130
- **B**
- Base SAS 关于 14, 30 不良事件数据集 210 背景 57–58 构建 SDTM 数据集 61–66 研究 XYZ123 的临床标准设置 58–61 创建空 SDTM 域数据集 32–35

