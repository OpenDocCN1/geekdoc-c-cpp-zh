

## ADTTE – 时间至事件分析数据集

现在我们已创建 ADEF 和 ADAE 数据集，可以说明时间至事件分析的 ADaM 数据集的创建。假设 SAP 包含一个终点，即无疼痛加重的首次疼痛缓解时间。事件由 ADEF 中疼痛变化为负值的记录定义。疼痛在好转前加重的受试者，在疼痛加重时被删失。因此，删失记录将来自 ADEF 中疼痛变化为正值的记录。假设 SAP 说明不良事件数据也用于识别疼痛在好转前加重的受试者。这时我们的自定义查询就派上用场了。在首次疼痛缓解或首次疼痛加重之前出现非缺失 CQ01NAM 的受试者，将在疼痛相关不良事件发生时被删失。

《时间至事件分析的 ADaM 基础数据结构》文档（www.cdisc.org/adam）精确地演示了如何通过在数据中反映此类分析的推导是如何实现的，来遵守 ADaM 的可追溯性原则。EVNTDESC 变量用于描述发生了什么事件。在本示例中，我们将定义三个可能值，一个用于实际的疼痛缓解事件，三个用于删失事件。每个事件将分配一个唯一的 CNSR 值，如表 7.3 所示。

| EVNTDESC | CNSR | Comment |
| :--- | :--- | :--- |
| 疼痛缓解 | 0 | 疼痛加重前发生的实际疼痛缓解事件 |
| 缓解前疼痛加重 | 1 | 来自 ADEF 的疼痛加重 |
| 缓解前疼痛不良事件 | 2 | 疼痛缓解前的疼痛不良事件 |
| 缓解前研究完成 | 3 | 研究结束时的标准删失 |

牢记此计划，可以使用以下代码从 ADEF、ADAE 和 ADSL 创建 ADTTE。

```sas
*---------------;
* ADTTE.sas creates the ADaM BDS-structured data set
* for a time-to-event analysis (ADTTE), saved to the ADaM libref.
*---------------;

**** CREATE EMPTY ADTTE DATASET CALLED EMPTY_ADTTE;
options mprint ;
%let metadatafile=&path/data/adam-metadata/adam_metadata.xlsx;
%make_empty_dataset(metadatafile=&metadatafile,dataset=ADTTE)
```

```sas
proc sort
    data = adam.adsl
    (keep = studyid usubjid siteid country age agegr1 agegrln sex race
    randdt trt01p trt01pn iftfl trtedt)
    out = adtte
    by usubjid;
run;
```

```sas
proc sort
    data = adam.adef
    (keep = usubjid paramcd chg adt visitnum xpseq)
    out = adef;
    where paramcd='XPPAIN' and visitnum>0 and (chg<0 or chg>0);
    by usubjid adt;
run;
```

```sas
data adef;
    set adef;
    by usubjid adt;

    drop paramcd visitnum;
    if first.usubjid;
run;
```

```sas
proc sort
    data = adam.adae
    (keep = usubjid CQ01NAM astdt trtemfl aeseq)
    out = aadae;
    where CQ01NAM ne '' and trtemfl='Y';
    by usubjid astdt;
run;
```

```sas
** keep only the first occurence of a pain event;
data aadae;
    set aadae;
    by usubjid astdt;

    if first.usubjid;
run;
```

```sas
data adtte;
    merge adtte (in = indatte rename=(randdt=startdt))
        adef   (in = inadef)
        aadae  (in = inadae)
        ;
    by usubjid ;

    retain param "Time to First Pain Relief (Days)" paramcd "TTPNRFLF";
    rename trt01p  = trtp
        trt01pn  = trtpn
    ;
run;
```

```sas
length srcvar $10. srcdom $4.;

if (chg<0) and (adt<astdt or not inadae) then
do;
   * ACTUAL PAIN RELIEF BEFORE WORSENING;
   censr = 0;
   adt = adt;
   evntdesc = put(cnsr, evntdesc.) ;
   srcdom = 'ADEF';
   srcvar = 'ADY';
   srcseq = xpseq;
end;
else if chg>0 and (adt<astdt or not inadae) then
do;
   * CENSOR: PAIN WORSENING BEFORE RELIEF;
   censr = 1;
   adt = adt;
   evntdesc = put(cnsr, evntdesc.) ;
   srcdom = 'ADEF';
   srcvar = 'ADY';
   srcseq = xpseq;
end;
else if (astdt<adt) then
do;
   * CENSOR: PAIN AE BEFORE RELIEF;
   censr = 2;
   adt = astdt;
   evntdesc = put(cnsr, evntdesc.) ;
   srcdom = 'ADAE';
   srcvar = 'ASTDY';
   srcseq = aeseq;
end;
else do;
   * CENSOR: COMPLETED STUDY BEFORE PAIN RELIEF OR WORSENING;
   censr = 3;
   adt = trtedt;
   evntdesc = put(cnsr, evntdesc.) ;
   srcdom = 'ADSL';
   srcvar = 'TRTEDT';
   srcseq = .;
end;

aval = adt - startdt + 1;

format adt yymmdd10.;

run;
```

```sas
** assign variable order and labels;
data adtte;
   retain adtteKEEPSTRING;
   set EMPTY_adtte adtte;
run;

**** SORT adtte ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=&metadatafile, dataset=ADTTE)

proc sort
   data=adtte(keep = &adtteKEEPSTRING)
   out=adm.adtte;
   by &adtteSORTSTRING;
run;
```

- 从 ADEF 中，保存首次加重或疼痛改善事件，并与 ADSL 和 ADAE 合并。

- 从 ADAE 中，保留首次治疗相关的疼痛相关不良事件，并与 ADSL 和 ADAE 合并。

- 每种删失原因都存在基于条件的代码。请注意使用 SRC-- 变量以便回溯到其他 ADaM 数据集。ADaM IG 提到，“可追溯性是通过明确建立元素与其直接前驱之间的路径来构建的。” 因此，尽管 SRCDOM 是保留名称，暗示源为 SDTM 域，但引用的源实际上是另一个 ADaM 数据集。不过，还要注意，SRCSEQ 变量仍来自被带入 ADaM 数据集的原始 SDTM 源。在本示例中，这是可以接受的，因为 SRCSEQ 变量仍然唯一标识受试者的数据记录。情况并非总是如此，因为 SDTM 源文件中的一条记录有时可用于多个 ADaM 记录（例如，实现最后观察值携前算法时）。在 SDTM --SEQ 变量无法唯一标识 ADaM 记录的情况下，可以将变量 ASEQ 添加到 ADaM 数据中，以用于可追溯性目的。

## 章节摘要

分析数据集是 SDTM 的完美补充。虽然 SDTM 的目的是提供所有收集的数据（至少是那些最终可用于以某种方式评估产品安全性或有效性的数据），但 ADaM 提供可直接用于分析的数据，可快速用于生成（或再现）重要的研究结果。

在本章中，我们使用相当直接，尽管有些常见的示例，说明了 ADaM 的实现。对于一些常见的 ADaM 创建任务，例如将 SDTM --DTC 日期转换为 SAS 日期以及将补充限定符合并到父域中，已提供宏以标准化该过程。第 3 章 Base SAS SDTM 实现中引入的许多其他宏也在此应用，从而说明提前设置规范和元数据的优势同样适用于 ADaM 创建过程。

创建 ADaM 数据的真正复杂性往往在于研究特定的推导本身。跨研究有些常见的推导，例如用于缺失值插补的最后观察值携前（尽管饱受批评，但仍被广泛应用），或基于窗口算法分配分析访视值，可以添加到您的 ADaM 实现工具箱中，应用您组织中此类算法通常使用的规则。

## 第 8 章：SDTM 验证

- SAS 临床标准工具包....................................140
- SAS 临床标准工具包设置....................................140
- SAS 临床标准工具包验证程序 ...................142
- SAS 临床数据集成 ............................................146
- OpenCDISC 验证器 ........................................................150
- 安装 OpenCDISC 验证器 ...........................................151
- 运行 OpenCDISC 验证器（图形用户界面）...............151
- 评估报告文件和报告结果 .........................152
- 修改配置文件 .......................................156
- 在命令行模式下运行 OpenCDISC 验证器 ...................158
- 章节摘要 ............................................................162

由于本章标题为“SDTM 验证”，首先澄清 *验证* 一词的含义可能有意义。在此背景下，两种检查很重要：1) 确保数据值确实应当是什么，以及 2) 确保数据集结构应当是什么。后者是本章和本书其他部分的重点，尽管与此处也涵盖的受控术语适当使用相关的检查可以被视为前一种类型。

人工干预最主要用于确保收集的数据值已正确转换或映射到 SDTM，因为此转换过程在大部分情况下对每个试验都是独特的。另一方面，标准化数据结构在不同项目之间差异很小。我们也将此类检查称为合规性检查，它们非常适合使用自动化工具。在撰写本文时，可供 CDISC 实施者用于检查 CDISC 合规性的工具寥寥无几。SAS 临床标准工具包、SAS 临床数据集成和 OpenCDISC Validator™ 是本章中涵盖的三种此类 SDTM 合规性工具。在另一章中，我们将讨论 ADaM 合规性检查。

在首次尝试 SDTM 验证之前，有一个重要的事情需要考虑：实现 100% 合规性（根据所使用的工具）往往是一个无法实现的目标。太常见的是，收集的数据、研究设计、实施策略或合规性检查本身存在问题，阻止您消除所有错误和警告。因此，当

