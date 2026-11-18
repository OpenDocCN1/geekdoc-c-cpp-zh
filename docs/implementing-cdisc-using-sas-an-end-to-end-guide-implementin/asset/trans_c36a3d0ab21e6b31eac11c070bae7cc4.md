

## ADSL – 受试者层级数据集

ADaM IG 中描述的两种数据集结构之一是 ADSL，即受试者层级分析数据集。（ADSL 既是结构的名称，也是遵循该结构的数据集的预期名称。）ADSL 数据集的存在是 ADaM 提交的最低要求。它作为临床试验中每个随机受试或接受治疗受试者的关键信息来源，极其重要。它包含关键的人口统计学、治疗信息和人群标志。它通常还可以包含其他信息，例如最终研究结局、安全信息（例如，死亡标志），有时甚至包含关键结局数据（例如，受试者是否为应答者）。

如您所见，在创建 ADSL 时，会合并大量数据。如前一节所述，这些数据有时必须来自补充限定符。以下代码演示了 ADSL 创建程序中涉及的一些常见转换和变量声明。

```sas
*---------------------------------------------------------------*;
* ADSL.sas creates the ADaM ADSL data set                       *;
* as permanent SAS datasets to the ADaM libref.                 *;
*---------------------------------------------------------------*;

****   CREATE EMPTY ADSL DATASET CALLED EMPTY_ADSL;
%let metadatafile=&path/data/adam-metadata/adam_metadata.xlsx;
%make_empty_dataset(metadatafile=&metadatafile, dataset=ADSL)

**   make supplemental qualifiers into DM;
%mergsupp(sourcelib=sdtm, domains=DM);

**   find the change from baseline so that responders can be flagged;
**   (2-point improvement in pain at 6 months);
%cfb(indata=sdtm.xp, outdata=responders, dayvar=xpdy, avalvar=xpstrsn,
     keepvars=usubjid visitnum chg);

data ADSL;
   merge EMPTY_ADSL
         DM          (in = indm)
         responders  (in = inresp where=(visitnum=2))
   ;
   by usubjid;

   * convert RFSTDTC to a numeric SAS date named TRTSDT;
   %dtc2dt(RFSTDTC, prefix=TRTS );

   * create BRTHDT, RANDDT, TRTEDT;
   %dtc2dt(BRTHDTC, prefix=BRTH);
   %dtc2dt(RANDTC, prefix=RAND);
   %dtc2dt(RFENDTC, prefix=TRTE);
   * created flags for TTT and safety-evaluable;
   ittfl = put(randdt, popfl.);
   saffl = put(trtstdt, popfl.);

   trt01p = ARM;
   trt01a = trt01p;
   trt01pn = input(put(trt01p, $trt01pn.), best.);
   trt01an = trt01pn;

   agegrln = input(put(age, agegrl.), best.);
   agegrl = put(agegrln, agegrl_);

   RESPFL = put((.z <= chg <= -2), _Only_);
run;

**** SORT ADSL ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=&metadatafile, dataset=ADSL)
proc sort
data=adsl
(keep = &ADSLKEEPSTRING)
out=adam_adsl;
by &ADSL_SORTSTRING;
run;
```

- 与 SDTM 转换中所做的类似，%MAKE_EMPTY_DATASET 宏用于从元数据创建 0 观测值的数据集。

- 如前一节所示，%MERGSUPP 宏可用于从 SDTM 数据中合并补充限定符，这些限定符可能需要作为 ADaM 数据中的列，或用于推导 ADaM 数据中的列。在此示例中，随机化日期同时用于两者——作为 ADSL 中的列，以及用于计算 ADaM 中的相对日期，在此示例中，相对日期是使用随机化日期作为锚定日期，而不是首次给药日期来定义的。

- 有时有必要在 ADSL 中包含疗效结果，例如研究应答者标志。但是，如果推导疗效结果的代码首先依赖于 ADSL 的存在，这通常会产生循环引用。避免这种情况并避免重复代码的一种方法是创建一个执行推导的宏，并由多个程序调用——在此示例中，即 ADSL.SAS 和专门用于所有访视疗效结果的程序（ADEF.SAS，将在后面展示）。两个程序都调用 %CFB 宏（将在后面展示）来推导基线变化，以便轻松识别应答者。

- 如前一节所示，%DTC2DTC 宏用于将 SDTM –DTC 日期转换为数值（SAS）日期。在此特定部分中，该宏用于创建 TRTSDT，即首次治疗日期。

- 在此示例中，我们假设所有受试者都接受了其随机化分配的剂量，因此 TRT01A 设置为等于 TRT01P。但是，在许多实际情况中并非如此，因此此赋值并不总是有效。因为在开发数据集规范时试验开始时不知道实际治疗信息，因此此处采用的惯例是无论是否与计划分配不同，都包含 TRT01A 和 TRT01AN。

这还允许您在不需要知道实际治疗结果的情况下开始表格编程。

- 与 SDTM 转换程序所做的一样，%MAKE_SORT_ORDER 宏用于正确排序数据。由 %MAKE_EMPTY_DATASET 宏创建的 &ADSLKEEPSTRING 宏变量用于仅保留元数据中的那些变量。

以下代码显示了 %CFB 宏。如前所述，此宏也用于疗效分析数据集，并将在下一节中进一步讨论。其主要目的是计算基线变化（变量 CHG）。通过这样做，它还创建常见的分析变量 AVAL 和 PCHG（基线百分比变化）、基线值（BASE）以及基线记录标志（ABLFL）。对于 ADSL，需要 CHG 变量来推导应答者标志（RESPFL）。在下一节中，我们将看到它用于具有不同 ADaM 结构的分析数据集。

```sas
* Change From Baseline ;
* Macro for deriving ABLFL, BASE, CHG, and PCHG for a BDS
* formatted ADaM data set;
* Assumes baseline is the last non-missing value on or before
* study day 1 and that the INDDTM is an SDTM data set with
* variables USUBJID and VISITNUM
*
%macro cfb(indata= ,outdata= ,avalvar= ,dayvar= ,keepvars= );

proc sort
data = &indata
out = &outdata (rename = (&avalvar = aval));
by usubjid visitnum;
run;

* Baseline is defined as the last non-missing value prior to study
* day 1 first dose;
* (note: values on Day 1 are assumed to occur before the first dose);
data basel (keep = usubjid base);
set &outdata;
where &dayvar<=1 and aval > .z;
by usubjid visitnum;

rename aval = base;
if last.usubjid;

run;

* Do one merge to identify the baseline record;
data &outdata;
merge &outdata basel (in = inbase);
by usubjid visitnum;
if inbase then ablfl = 'Y';
* Do another merge to get the baseline value;
data &outdata;
merge &outdata basel;
by usubjid;
if &keepvars^= &then
keep &keepvars;
chg = aval - base;
pchg = chg/base*100;
run;
%mend cfb;
```

请注意，实际研究的典型需求可能比此处所示复杂得多。为简单起见，此处未处理缺失值和超出特定访视窗口的访视的处理方法。

## ADaM 基础数据结构（BDS）

ADaM 基础数据结构（BDS）是 ADaM IG 中详细介绍的另一种数据结构。与特定于单个预期数据集的 ADSL 不同，BDS 是一种通用结构，足够灵活，可用于多种不同的分析数据集。它可以大致描述为一种“高而瘦”的结构，例如，每行包含每个测试、每个分析访视、每个受试者的一个结果。

在本节中，我们将使用前几章中显示的 XP（疼痛）SDTM 数据，演示用于创建疗效数据集（ADEF）的 ADaM BDS 数据集。考虑表 7.2 中显示的此数据集结构。它每个受试者每个访视包含一条记录。在此简化情况下，每个访视只有一个测试或结果。在更复杂（且可能更典型）的安排中，每个访视将收集多个相关疗效结果。如果是这种情况，SDTM 数据将包含带有新测试和测试代码（即 XPTEST 和 XPTESTCD）的新行。

| USUBJID | XPSEQ | XPTESTCD | XPTEST | XPORRES | XPSTRESN | VISIT | XPDTC | XPDY |
|---|---|---|---|---|---|---|---|---|
| UNI101 | 1 | XPPAIN | 疼痛评分 | 重度 | 3 | 基线 | 4/2/2010 | 1 |
| UNI101 | 2 | XPPAIN | 疼痛评分 | 中度 | 2 | 3 个月 | 7/3/2010 | 93 |
| UNI101 | 3 | XPPAIN | 疼痛评分 | 轻度 | 1 | 6 个月 | 10/10/2010 | 192 |

