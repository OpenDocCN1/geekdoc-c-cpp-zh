

%macro dtc2dt(dtcvar , prefix=a, refdt= );

if length(&dtcvar)=10 and index(&dtcvar,'---')=0 then
    &prefix.dt = input(&dtcvar, yymmdd10.);
else if length(&dtcvar)=16 and index(&dtcvar,'---')=0 and
    index(&dtcvar, '--')=0 then
    do;
    &prefix.dtm = input(tranwrd(&dtcvar) ||'|"00"', e8601dt19.);
    &prefix.dt = datepart(&prefix.dtm);
    end;

%if &refdt ne %then
%do;
    if &prefix.dt < &refdt then
        &prefix.dy = &prefix.dt - &refdt;
    else if &prefix.dt>=&refdt then
        &prefix.dy = &prefix.dt - &refdt + 1;
%end;

%mend dtc2dt;

首先，该宏会检查 SDTM DTC 变量的长度，并在字段长度足够时将日期或日期时间转换为 SAS 日期或日期时间。默认情况下，它假设 SAS 日期或日期时间用于 ADaM BDS 数据集，并创建 ADT、ADTM 和 ADY 中的一个或组合（注意，只有在分配了 REFDT 参数时才会创建 –DY 变量）。由于 ADaM 约定规定所有数值型日期变量以 DT 结尾，所有分析研究日变量名以 DY 结尾，因此这些后缀不可更改。但是，可以通过 PREFIX 参数将前缀从“A”更改为其他内容。

假设你在 LB SDTM 数据集中有一个实验室日期，想要将其转换为分析数据集 ADLB 中的 ADT。此类转换在 DATA 步中调用宏的示例可能如下：

```
Data ADAM.ADLB;
   Merge SDTM.LB ADAM.ADSL (keep=usubjid trtsdt);
   By usubjid;
   .
   .
   .
   ** convert the lab date to a SAS date for variable ADT;
   ** and calculate the study day for variable ADY;
   %dtc2dt(LBDTC, refdt=TRTSDT );
Run;
```

由于分配了 REFDT 参数，ADY 变量将在 ADT 之外创建。

为不完整的日期插补值是常见做法。不常见的是这种实现方式在不同组织或不同研究之间如何差异。插补约定可以从简单（例如，始终将缺失天数插补为 1，即当月的第一天）到复杂（例如，为发生在首次给药当月的事件插补一个值，为已知发生在首次给药之前的事件插补另一个值，为已知发生在首次给药之后的事件插补又一个值，然后根据日期是与疗效结果还是安全结果相关，采用完全不同的一组规则）。无论你的插补方法是什么，都可以考虑将其纳入 DTC2DT 宏。

## 合并补充限定符

你通常需要将 SUPP-- SDTM 数据集中的补充限定符合并到 ADaM 数据集中。例如，SUPPPDM 中可能存储着创建 ADSL 所需的重要日期，或者 SUPPAE 中可能存储着创建 ADAE 所需的治疗 emergent 标志或 MedDRA 层次结构级别。

请参考第 3 章中 SUPPPDM 数据集的示例数据。前四个受试者的数据如表 7.1 所示。所有受试者的随机日期均保存为补充限定符，种族为 `Other` 的受试者的种族规格也保存为补充限定符。构建 ADSL 数据集时可能需要这两项信息。为此，你需要先转置 SUPPPDM，将 QNAM="RACEOTH" 和 QNAM="RANDDTC" 的记录转换为以 RACEOTH 和 RANDDTC 为变量的横向结构，然后将这些变量合并到 ADSL 数据集中。

### 表 7.1: 补充限定符（DM）

| STUDYID | RDOMAIN | USUBJID | QNAM | QLABEL | QVAL | QORIG |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| XYZ123 | DM | UNI101 | RACEOTH | 种族，其他 | 巴西人 | CRF |
| XYZ123 | DM | UNI101 | RANDDTC | 随机日期 | 2010-10-10 | CRF |
| XYZ123 | DM | UNI102 | RANDDTC | 随机日期 | 2010-08-10 | CRF |
| XYZ123 | DM | UNI103 | RANDDTC | 随机日期 | 2010-11-14 | CRF |
| XYZ123 | DM | UNI104 | RANDDTC | 随机日期 | 2010-07-04 | CRF |

%MERGSUPP 宏是为此任务设计的。它可以用于合并指定域列表中的补充限定符，或者，如果 DOMAINS 参数留空，则合并给定源库中所有父域的所有补充限定符。下面是该宏，随后是对过程中的某些要点的解释。

```
* --------------------------------------------------;
* Merge supplemental qualifiers into the parent SDTM domain;
* This can either be for an entire library or for specified
* domains;
* --------------------------------------------------;
%macro mergsupp(sourcelib=library, outlib=WORK, domains= , suppqual=0);
%local domain;
%** de-normalize suppqual and merge into the given domain;
%macro domainx(domain= , suppqual=0);
%local suppdata idvar varlist nvars;
%if &suppqual %then
%let suppdata=&suppqual;
%else
%let suppdata=supp&domain;
;
%* count the number of supplemental qualifiers for the given
domain;
proc sort
data = &sourcelib..&suppdata
out = nvars
nodupkey
where rdomain=upcase("&domain");
by qnam idvar;
run;
data _null_;
set nvars end=eof;
by qnam idvar;
length varlist $200;
retain varlist;
if not first.qnam then
put 'PROBLEM: More than one IDVAR for the domain-- ' rdomain= qnam= idvar= ;
else
do;
nvars + 1;
varlist = trim(varlist) || " " || trim(qnam);
end;

if eof then
   do;
      call symput("nvars", put(nvars, 2.));
      call symput("varlist", trim(left(varlist)));
      call symput("idvar", trim(left(idvar)));
   end;
run;
%put domain=&domain idvar=&idvar nvars=&nvars varlist=&varlist;
proc sort
   data = &sourcelib..&suppdata
   out = supp&domain;
   where rdomain=upcase("&domain");
   by usubjid idvar idvarval;
run;
/* determine whether IDVAR in the parent domain is character or
   numeric; */
%if &idtype= %then
%do;
   %let dsetnum=%sysfunc(open(&sourcelib..&domain));
   %let varnum=%sysfunc(varnum(&dsetnum,&idvar));
   %let idtype=%sysfunc(vartype(&dsetnum,&varnum));
   %let rc=%sysfunc(close(&dsetnum));
%end;
%else
%let idtype = ;
data supp&domain;
   set supp&domain;
   by usubjid idvar idvarval;
   drop qnam qval idvarval id rdomain;
   length &varlist $200.;
   retain &varlist;
   array vars(*) &varlist;
   if first.idvar then
      do i = 1 to dim(vars);
         vars(i) = '';
      end;
   do i = 1 to dim(vars);
      if upcase(qnam)=upcase(vname(vars(i))) then
         vars(i) = qval;
   end;
   ** convert to numeric if numeric in the parent domain;
%if &idvar ne %then %if &idtype=N %then
   &idvar = input(&idvar, best.);
%else %if &idvar ne %then
   idvar = idvarval;
   if last.idvarval;

run;

proc sort
   data = supp&domain;
   by usubjid &idvar;

proc sort
   data = &sourcelib..&domain
   out = _tmp;
   by usubjid &idvar;

data &outlib..&domain;
   merge _tmp supp&domain ;
   by usubjid &idvar;

run;

%mend domainx;
```

/*-----------------------------------*/
/**
 * if DOMAINS parameter specified, then loop through those
 * domains;
 * otherwise, dynamically identify the SUPPxx data sets and
 * go through them all;
*/
/*-----------------------------------*/

```
%let wrd=1;
%if &DOMAINS= %then %do
   %do %while(%scan(&domains,&wrd) ^= );
      %let domain = %scan(&domains,&wrd);
      %domainx(domain=&domain,suppqual=0);
      %let wrd = %eval(&wrd+1);
   %end;
%else
%do;
   ** find all of the SUPPxx datasets and loop through each one;
   ods output members=members;
   proc contents
      data = &sourcelib.._all_memtype=data nods ;
   run;

   data members;
      set members;

      if upcase(name)=: 'SUPP' and upcase(name) ^= 'SUPPQUAL' then
         do;
            rdomain = substr(name,5,2);
            put name= rdomain= ;
         end;

output;
end;
else if upcase(name)=: 'SUPPQUAL' then
call symput("suppqual","1");
run;

/* loop through each domain;
proc sql noprint;
select count(distinct rdomain)
into :domn
from %if &suppqual %then &sourcelib..suppqual %else members;
select distinct rdomain
into :domain1 - :domain&domn
from %if &suppqual %then &sourcelib..suppqual %else members;
;
%do i_1 = 1 to &domn;
%domainx(domain=&&domain&i_1,suppqual=&suppqual);
%end;
%end; /* if domains not specified explicitly... */
%mend mergsupp;
```

- 1. 在宏调用中，SOURCELIB 参数用于指定存在所有 SDTM 数据集的 LIBNAME。OUTLIB 参数默认为 WORK，以便将带有补充限定符的生成域或域创建为 WORK 数据集。DOMAINS 参数可用于显式定义要合并任何补充限定符的域。

- 2. 对于每个域，将确定将变成变量的唯一补充限定符的数量。

- 3. 将域、域的 ID 变量（用作数据集唯一键的一部分）、补充限定符数量和唯一 QNAM 值列表输出到 SAS 日志。

- 4. 在与父域合并时，由 IDVAR 定义的变量必须与父域的类型匹配。否则，将发生错误。因为 IDVAR 的值在 SUPP 数据集中只能作为字符存储，所以如果 IDVAR 在父域中是数值型，则在转置数据时必须将其转换为数值型。

- 5. 在此步骤中，补充限定符最终与父域合并。

- 6. 如果 DOMAINS 参数不为空，则对 DOMAINS 列表中的每个域执行此例程。如果 DOMAINS 参数为空，则检查以下条件：如果 SUPPQUAL=1，则对 SUPPQUAL 数据集中找到的每个域运行此例程。否则，将在源库中查找以 "SUPP" 开头的数据集。

以下各部分演示了如何使用这些工具来创建 ADaM 数据集。

