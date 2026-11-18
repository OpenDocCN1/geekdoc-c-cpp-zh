

```
proc sort
data=xp(keep = &XPKEEPSTRING)
out=target.xp;
by &XPSORTSTRING;
run;
```

当 XP.sas 程序运行后，XP SDTM 领域数据集被保存到目标 libref。

- 1. 该程序的第一步基于领域元数据电子表格创建名为 EMPTY_XP 的空 SDTM XP 数据集。然后将其与源疼痛数据集设置，变量填充开始。
- 2. 由于此数据中只有一个疼痛评分测量，XPTTEST 和 XPTTESTCD 可以在此处使用简单的赋值语句。
- 3. DATA 步的这一部分转置数据，使得每次访问输出一条记录。
- 4. 此时，XP 文件大部分已构建。现在我们想创建 XPDY 变量。要创建 XPDY，必须比较变量 RFSTDTC 和 XPDTC。DM 和草稿 XP 数据集被合并，并调用 %make_sdm_dy 宏来定义 XPDY。
- 5. 此时创建 XPSEQ。
- 6. XP 程序通过从 %make_sort_order 宏获取指定的排序顺序并保存最终 XP 数据集来结束。最终数据集已排序且仅包含我们想要的 SDTM 变量。

## 构建 AE 事件领域

以下 SAS 代码从我们在“附录 A - 源数据程序”中找到的源临床试验数据构建 AE 不良事件领域数据集。以下程序假设源数据集可以在 libref source 下找到，且永久 SAS 格式可以在 libref library 下找到。

```
*---------------------------------------------------------------*;
* AE.sas creates the SDTM AE dataset and saves it               *;
* as permanent SAS datasets to the target libref.               *;
*---------------------------------------------------------------*;

**** CREATE EMPTY DM DATASET CALLED EMPTY_AE;
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=AE)

**** DERIVE THE MAJORITY OF SDTM AE VARIABLES;
options missing = ' ';
data ae;
  set EMPTY_AE;
  source.adverse (rename=(aerel =_aerel aesev =_aesev));

  studyid = 'XYZ123';
  domain = 'AE';
  usubjid = left(uniqueid);
  asetrm = left(asetxt);
  aedcod = left(prefarm);
  aebodsys = left(bodsys);
  aesev = put(aesev,asev_adverse_asev.);
  aeser = put(aescn,aescn_adverse_aeser.);
  aerel = put(aerel,aerel_adverse_aerel.);
  aeser = put(serious,$ny_yesno_serious.);
  aestdtc = put(aestart,yymmdd10.);
  aeendtc = put(aend,yymmdd10.);
run;
```

```
proc sort
data=ae;
by usubjid;
run;
```

```
**** CREATE SDTM STUDYDAY VARIABLES;
data ae;
merge ae (in=inae) target.dm(keep=usubjid rfstdtc)
by usubjid;
if inae;
%make_sdtm_dy(date=aestdtc);
%make_sdtm_dy(date=aeendtc);
run;
```

```
**** CREATE SEQ VARIABLE;
proc sort
data=ae;
by studyid usubjid aedcod aestdtc aeendtc;
run;
```

```
data ae;
retain aseq &keepstring;
set ae(drop=aseq);
by studyid usubjid aedcod aestdtc aeendtc;
if not (first.aedcod and last.aeendtc) then
put "WARN" "ING: key variables do not define a unique"
" record." usubjid=;
retain aseq;
if first.usubjid then
aseq = 1;
else
aseq = aseq + 1;
label aseq = "Sequence Number";
run;
```

```
**** SORT AE ACCORDING TO METADATA AND SAVE PERMANENT DATASET; 
%make_sort_order (metadatafile=TOC_METADATA.xlsx, dataset=AE)
proc sort
   data=ae(keep = &AEKEEPSTRING)
   out=target.ae;
   by &AESORTSTRING;
run;
```

当 AE.sas 程序运行后，AE SDTM 领域数据集被保存到目标 libref。

- 该程序的第一步基于领域元数据电子表格创建名为 EMPTY_AE 的空 SDTM AE 数据集。
- 请注意，这些 SAS 格式由 make_codelist_formats.sas 程序创建，并保存 AESEV、AEACN、AEREL 和 AESER 的受控术语。由于 AESEV 和 AEREL 是源不良事件数据集中已存在的变量，因此必须在 SET 语句中重命名。
- 此处调用 %make_sdtm_dy 宏两次以创建 AESTDY 和 AEENDY。
- 序列变量 AAESEQ 的创建方式与之前领域的做法类似。
- 程序在此处调用 %make_sort_order 并像之前一样保存永久领域数据集。

## 构建 EX 暴露干预领域

以下 SAS 代码从我们在“附录 A – 源数据程序”中找到的源临床试验数据构建 EX 暴露领域数据集。以下程序假设源数据集可以在 libref source 下找到，且永久 SAS 格式可以在 libref library 下找到。

```
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *;
* EX.sas creates the SDTM EX dataset and saves it
* as a permanent SAS datasets to the target libref.
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *;

**** CREATE EMPTY EX DATASET CALLED EMPTY_EX;
%make_empty_dataset (metadatafile=VARIABLE_METADATA.xlsx, dataset=EX)

**** DERIVE THE MAJORITY OF SDTM EX VARIABLES;
options missing = ' ';
data ex;
   set EMPTY_EX
       source.dosing;
   studyid = 'XYZ123';
   domain = 'EX';
   usubjid = left(uniqueid);
   exdose = dailydose;
   exstdos = dailydose;
   exdosu = "mg";
   exdosef = "TABLET, COATED";
   *make_dtc_date(date=exstdtc, year=startyy, month=startmm,
   day=startdd)
   *make_dtc_date(date=exendtc, year=endyy, month=endmm,
   day=enddd)
run;
```

```
proc sort
data=ex;
by usubjid;
run;
```

```
**** CREATE SDTM STUDYDAY VARIABLES AND INSERT EXTRT;
data ex;
merge ex(in=inex) target.dm(keep=usubjid rfstdtc arm);
by usubjid;
if inex;
*make_sdtm_dy(date=exstdtc);
*make_sdtm_dy(date=exendtc);
**** in this simplistic case all subjects received the
**** treatment they were randomized to;
extrt = arm;
run;
```

```
**** CREATE SEQ VARIABLE;
proc sort
data=ex;
by studyid usubjid extrt exstdtc;
run;
data ex;
retain exseq &EXKEEPSTRING;
set ex(drop=exseq);
by studyid usubjid extrt exstdtc;
if not (first.exstdtc and last.exstdtc) then
put "WARN" "ING: key variables do not define an unique"
" record. " usubjid=;
retain exseq;
if first.usubjid then
exseq = 1;
else
exseq = exseq + 1;
label exseq = "Sequence Number";
run;
```

```
**** SORT EX ACCORDING TO METADATA AND SAVE PERMANENT DATASET;
%make_sort_order(metadatafile=TOC_METADATA.xlsx,dataset=EX)
proc sort
data=ex(keep = &EXKEEPSTRING)
out=target.ex;
by &EXSORTSTRING;
run;
```

当 EX.sas 程序运行后，EX SDTM 领域数据集被保存到目标 libref。此处使用了类似于之前领域中看到的方法来创建 EX 领域。

- 1. 为了保持简单整洁，迄今为止我们的数据源都是完整日期。此时，我们使用 %make_dtc_date SAS 宏从部分日期创建 EXSTDTC 和 EXENDTC。如果查看 USUBJID="UNI712" 患者的第一条记录，该患者只有开始年份，因此 EXSTDTC="2010" 且 EXSTDY 缺失。对于他们的第二条记录，患者剂量停止日期同时包含年份和月份，因此 EXENDTC="2010-12" 且 EXENDY 缺失。
- 2. 此处 EXTRT 的推导方式可能过于简单化。EXTRT 应包含受试者实际接受的治疗名称。此处假设受试者接受了其随机分配的治疗，该信息存在于 DM ARM 变量中。

## 构建试验设计模型（TDM）领域

以下 SAS 代码构建 TA、TE、TI、TS 和 TV 数据集。这些 TDM 领域完全由试验元数据组成，不包含任何实际患者数据。因此，您通常不会在底层临床数据管理系统中找到这些数据。在本章中，这些元数据被手动输入到名为 trialdesign.xlsx 的 Excel 文件中。在临床试验数据系统显著成熟之前，您可能发现也必须手动创建此研究元数据。有关相关方案表示模型的讨论，请参见第 12 章。还有两个基于受试者临床数据的 TDM 数据集，称为 SE 和 SV，但此处未介绍。

> * TDM.sas 创建 SDTM TA、TE、TI、TS 和 TV 数据集，并
> * 将它们保存为永久 SAS 数据集到目标 libref...

```
**** CREATE EMPTY TA DATASET CALLED EMPTY_TA;
%make_empty_dataset(metadatafile=VARIABLE_METADATA.xlsx,dataset=TA)
```

