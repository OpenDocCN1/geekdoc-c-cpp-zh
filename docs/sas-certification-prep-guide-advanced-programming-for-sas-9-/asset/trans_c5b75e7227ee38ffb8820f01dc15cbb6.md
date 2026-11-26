

## 记录和删除完整性约束

您可以使用 DATASETS 过程中的 CONTENTS 语句查看数据集上完整性约束的信息。如果要从文件中删除完整性约束，请使用 IC DELETE 语句。

## 启动和终止审计跟踪

审计跟踪是可选的 SAS 文件，用于记录对 SAS 表的修改。您可以使用带有 AUDIT 和 INITIATE 语句的 DATASETS 过程来启动审计跟踪。您也可以使用 DATASETS 过程来挂起、恢复和终止审计跟踪。一旦审计跟踪文件中有数据，您就可以使用 TYPE= 数据集选项读取它。

## 控制审计跟踪中的数据

审计跟踪文件可以包含三种类型的变量：

- 数据集变量，用于存储已审计 SAS 数据文件中列的副本
- 审计跟踪变量，用于自动存储有关数据修改的信息
- 用户变量，用于存储用户输入的信息。

您可以使用 LOG 语句来控制将哪些类型的记录写入审计跟踪文件。

## 启动代数据集

代数据集的每一代都作为代组的一部分存储。每次替换文件时都会创建新一代。代组中的每一代都具有相同的根成员名称，但每一代都有不同的版本号。您可以使用 GENMAX= 选项来启动代数据集，以指定要保留的代数据集数量。

## 处理代数据集

要选择要处理的特定代，请使用 GENNUM= 选项。GENNUM= 是一个输入/更新数据集选项，用于标识要打开的代。GENNUM 可以是代组中代的相对引用或绝对引用。您可以在 PROC DATASETS 步骤中使用 CHANGE 和 DELETE 语句来重命名或删除代。

## 语法

## 修改 SAS 数据集中的所有观测值

```sas
DATA SAS-data-set;
   MODIFY SAS-data-set;
      existing-variable = expression;
RUN;
```

## 使用 BY 语句修改主数据集

```sas
MODIFY master-data-set transaction-data-set
   <UPDATEMODE=MISSINGCHECK | NOMISSINGCHECK>;
   BY key-variable;
```

## 使用事务数据集和索引修改主数据集

```sas
MODIFY master-data-set KEY=index <UNIQUE>;
```

## 控制更新过程

```sas
OUTPUT;
REPLACE;
REMOVE;
```

## 使用 PROC DATASETS 创建完整性约束、代数据集和审计跟踪

```sas
PROC DATASETS <LIB=libref> <NOLIST>;
IC CREATE <constraint-name>=<constraint-type
MESSAGE='Error Message'>;
IC DELETE constraint-name;
MODIFY SAS-data-set (GENMAX=n);
AUDIT SAS-data-file <password>;
INITIATE;
<LOG=<audit-settings>>;
<USER_VAR.VARIABLE-name=$<length><LABEL='variable-label'>;
SUSPEND | RESUME | TERMINATE;
CONTENTS data=SAS-data-set;
QUIT;
```

## 将 _IORC_ 与 %SYSRC 结合使用

```sas
IF _IORC_=%SYSRC(mnemonic) THEN...
```

## 指定审计跟踪文件

```sas
(TYPE=AUDIT)
```

## 使用 PROC DATASETS 重命名或删除代数据集

```sas
PROC DATASETS LIB=SAS-library <NOLIST>;
CHANGE SAS-data-set<(GENNUM=n)>=new-data-set-name;
DELETE SAS-data-set<(GENNUM=n| HIST | ALL)>;
QUIT;
```

## 示例程序

## 将带有 BY 语句和 KEY= 选项的 MODIFY 语句用于修改数据集

```sas
data capacity;
modify capacity sasuser.newrtnum;
by flightid;
run;
data cargo99;
set sasuser.newcgmn (rename =
capcargo = newCapCargo
cargowgt = newCargoWgt
cargorev = newCargoRev);
modify cargo99 key=flightdate;
capcargo = newcapcargo;
cargowgt = newcargowgt;
cargorev = newcargorev;
run;
```

## 在数据上放置完整性约束

```sas
proc datasets nolist;
modify capinfo;
ic create PKIDInfo=primary key(routeid)
message='You must supply a Route ID Number';
ic create Class1=check(where:(caplist<capbusiness or capbusiness))
message='Caplist must be less than CapBusiness';
quit;
```

## 启动审计跟踪

```sas
proc datasets nolist;
audit capinfo;
initiate;
quit;
```

## 启动代数据集

```sas
proc datasets nolist;
modify cargorev (genmax=4);
quit;
```

## 要点回顾

- DATA 步骤中的 MODIFY 语句用于就地更新 SAS 数据集。SAS 数据集的描述部分不能更改。
- 仅在对数据进行修改时才强制执行完整性约束。如果替换了数据集，则会丢失完整性约束。
- 审计跟踪文件跟踪对数据集进行的 *就地* 更改，使用
  - DATA 步骤中的 MODIFY 语句
  - PROC SQL 中的 UPDATE、INSERT 或 DELETE 语句。
- 代数据集用于跟踪替换数据集时所做的更改，方法是
  - 在 DATA 步骤中使用 SET、MERGE 或 UPDATE 语句
  - 使用 PROC SORT 对数据进行就地排序
  - 在 PROC SQL 中使用 CREATE TABLE 语句。

## 测验

为每个问题选择最佳答案。完成测验后，使用附录中的答案键检查您的答案。

1. 您将在变量 StoreID 上放置哪种类型的完整性约束，以确保没有缺失值且没有重复值？

- a. UNIQUE
- b. CHECK
- c. PRIMARY KEY
- d. NOT NULL

2. 哪段代码在 SAS 数据集 Reports.Quarter1 上创建审计跟踪？

- a. proc datasets nolist;
  audit quarter1;
  initiate;
  quit;
- b. proc datasets lib=reports nolist;
  audit initiate reports.quarter1;
  quit;
- c. proc datasets lib=reports nolist;
  initiate audit quarter1;
  quit;
- d. proc datasets lib=reports nolist;
  audit quarter1;
  initiate;
  quit;

3. 哪个 DATA 步骤使用事务数据集 Records.Overnight 按 AccumAmt 更新主数据集 Records.Snowfall？

- a. data records.snowfall;
  modify records.snowfall records.overnight
  key=accumamt;
  run;
- b. data records.snowfall;
  modify records.overnight records.snowfall;
  by accumamt;
  run;
- c. data records.snowfall;
  modify records.snowfall records.overnight;
  by accumamt;
  run;
- d. data records.snowfall;
  modify records.snowfall records.overnight;
  update accumamt;
  run;

4. 当您将 MODIFY 语句与 BY 语句或 KEY= 选项一起使用时，会创建自动变量 __IORC__。您如何使用 __IORC__ 的值？

- a. 确定 KEY= 选项中指定的索引是否为有效索引
- b. 确定在主数据集中更新了多少个观测值
- c. 确定 I/O 操作的状态
- d. 确定在主数据集中 *无法* 更新多少个观测值

5. 哪个 PROC DATASETS 步骤在数据集 Survey 上创建名为 val_age 的完整性约束，以确保变量 **年龄** 的值大于或等于 18？

- a. proc datasets nolist;
   modify age;
   ic create val_age=check(where(age>=18));
   quit;
- b. proc datasets nolist;
   modify Survey;
   ic create val_age=check(age>=18);
   quit;
- c. proc datasets nolist;
   modify survey;
   integrity constraint
     val_age=check(where(age>=18));
   quit;
- d. proc datasets nolist;
   modify survey;
   ic create val_age=check(where(age>=18));
   quit;

6. 关于在 DATA 步骤中使用 MODIFY 语句，以下哪项陈述正确？

- a. MODIFY 在使用 WHERE 子句将数据中的变量进行匹配时会创建数据的第二个副本，然后删除该副本。
- b. 不能使用 MODIFY 语句修改数据集的描述部分。
- c. 您可以使用 MODIFY 语句更改变量的名称。
- d. 如果在使用 WHERE 语句的 DATA 步骤处理过程中系统异常终止，SAS 会自动保存未更改数据集的副本。

7. 关于审计跟踪，以下哪项陈述正确？

- a. 它们创建数据的历史版本，以便在替换数据时每次都保存数据集的副本。
- b. 它们在替换数据集时每次都记录有关数据集中观测值更改的信息。
- c. 它们在就地修改数据时每次都记录有关数据集中观测值更改的信息。
- d. 审计跟踪文件与其监控的 SAS 数据文件具有相同的名称，但在数据集名称末尾带有 #AUDIT。

