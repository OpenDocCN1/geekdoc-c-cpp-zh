

9. 此处定义的宏变量的结果值是什么？

```
%let month1 = June;
%let month2 = July;
%let period1 = &month1&&month2;
%let period2 = &month&month1;
%let period3 = &month2.&Aug;
```

- a. month1 June month2 July period1 June July period2 May June period3 July Aug
- b. month1 June month2 July period1 JuneJuly period2 MayJune period3 July.Aug
- c. month1 June month2 July period1 JuneJuly period2 MayJune period3 JulyAug
- d. month1 june month2 july period1 junejuly period2 mayjune period3 julyaug

10. 以下哪项正确生成标题，使当前日期左对齐，以删除单词“for”后的多余空格？

- a. title "Report for %sysfunc(left(%sysfunc(today()), worddate.));";
- b. title "Report for %sysfunc(left(today(), worddate.));";
- c. title "Report for %sysfunc(left(%sysfunc(today()), worddate.));";
- d. title "Report for %left(today(), worddate.)";

## Chapter 10 执行时处理宏变量

- Overview ........................ 344
- Introduction .................... 344
- Objectives ...................... 345
- Prerequisites ................... 345
- Creating a Macro Variable During DATA Step Execution ..... 345
- Overview ........................ 345
- Example ......................... 347
- The SYMPUT Routine .............. 349
- Using SYMPUT with a Literal ..... 350
- Example ......................... 350
- Using SYMPUT with a DATA Step Variable ...... 351
- Example ......................... 352
- Using CALL SYMPUT with DATA Step Expressions .. 353
- Example ......................... 355
- PUT Function .................... 356
- Example ......................... 357
- The SYMPUTX Routine ............. 358
- Example ......................... 359
- Creating Multiple Macro Variables During DATA Step Execution .... 360
- Creating Multiple Macro Variables with CALL SYMPUT .... 360
- Example ......................... 361
- Referencing Macro Variables Indirectly ............ 363
- Introduction .................... 363
- The Forward Re-Scan Rule ........ 364
- Example ......................... 364
- Example ......................... 365
- Example ......................... 367
- Obtaining Macro Variable Values During DATA Step Execution .... 369
- The SYMGET Function ............. 369
- Example ......................... 370
- Creating Macro Variables During PROC SQL Step Execution .... 371
- The INTO Clause and the NOPRINT Option ..... 371
- Example ......................... 372
- Creating Variables with the INTO Clause ...... 373
- Example ......................... 374
- Example ......................... 375
- Creating a Delimited List of Values .......... 376
- Example ......................... 377
- Working with PROC SQL Views .................................... 378
- Using Macro Variables in SCL Programs .................... 379
- Overview ............................................................ 379
- The SYMPUTN Routine ........................................... 380
- Example ............................................................. 380
- The SYMGETN Function .......................................... 380
- Example ............................................................. 381
- Summary ............................................................. 381
- Contents ............................................................ 381
- Text Summary ...................................................... 381
- Syntax ................................................................ 382
- Sample Programs ................................................. 383
- Points to Remember .............................................. 384
- Quiz .................................................................... 385

### Overview

### Introduction

由于宏设施在SAS程序执行之前执行其任务，宏设施提供的信息不依赖于在SAS程序执行期间访问或计算的值。但是，有时有必要在SAS程序执行期间访问或创建宏变量。有几种方法使宏设施能够在执行时创建或访问宏变量。在本章中，您将学习在执行期间使用宏变量

- a DATA step
- a PROC SQL step
- an SCL program.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_359_0.png)

### Objectives

在本章中，您将学习如何

- create macro variables during DATA step execution
- describe the difference between the SYMPUT routine and the %LET statement
- reference macro variables indirectly, using multiple ampersands for delayed resolution
- obtain the value of a macro variable during DATA step execution
- describe the difference between the SYMGET function and macro variable references
- create macro variables during PROC SQL execution
- store several values in one macro variable, using the SQL procedure
- create, update, and obtain the values of macro variables during the execution of an SCL program.

### Prerequisites

在开始本章之前，您应该完成以下章节：

- “Performing Queries Using PROC SQL” on page 4
- “Creating and Managing Views Using PROC SQL” on page 260.
- “Introducing Macro Variables” on page 304

### Creating a Macro Variable During DATA Step Execution

### Overview

在许多应用程序中，您需要在DATA步骤执行期间创建宏变量。您可能需要根据以下内容创建宏变量并为其赋值：

- SAS数据集或外部文件中的数据值
- 编程逻辑
- 计算值。

例如，假设您想创建一份报告，列出根据Sasuser.All数据集中的数据注册了特定课程的学生。假设您想在报告中包含一个脚注，以指示是否有学生费用未付。

以下程序使用SAS编程逻辑来确定分配给宏变量foot的值。然后在程序后面的FOOTNOTE语句中引用foot。

```
options symbolgen pagesize=30;
%let crsnum=3;
data revenue;
set sasuser.all end=final;
where course_number=&crsnum;
total+i;
if paid='Y' then paidup+1;
if final then do;
   put total= paidup=; /* Write information
   to the log. */
   if paidup=total then do;
      let foot=Some Fees Are Unpaid;
   end;
   else do;
      let foot=All Students Have Paid;
   end;
end;
run;
```

```
proc print data=revenue;
   var student_name student_company paid;
   title "Payment Status for Course &crsnum";
   footnote "&foot";
run;
```

运行该程序会生成以下报告：

| Obs | Student_Name | Student_Company | Paid |
|---|---|---|---|
| 1 | Bills, Ms. Paulette | Reston Railway | Y |
| 2 | Chevarley, Ms. Arlene | Motor Communications | N |
| 3 | Clough, Ms. Patti | Reston Railway | N |
| 4 | Crace, Mr. Ron | Von Crump Seafood | Y |
| 5 | Davis, Mr. Bruce | SemiConductor | Y |
| 6 | Elms, Ms. Marisa F. | SSS Inc. | N |
| 7 | Gandy, Dr. David | Paralegal Assoc. | Y |
| 8 | Gash, Ms. Hetty | QA Information Systems Center | Y |
| 9 | Haubold, Ms. Ann | Reston Railway | Y |
| 10 | Hudock, Ms. Cathy | So. Cal. Medical Center | Y |
| 11 | Kimble, Mr. John | Alforone Chemical | N |
| 12 | Kochen, Mr. Dennis | Reston Railway | Y |
| 13 | Larocque, Mr. Bret | Physicians IPA | Y |
| 14 | Licht, Mr. Bryan | SBI | Y |
| 15 | McKnight, Ms. Maureen E. | Federated Bank | Y |
| 16 | Scannell, Ms. Robin | Amberry Corp. | N |
| 17 | Seitz, Mr. Adam | Lomax Services | Y |
| 18 | Smith, Ms. Jan | Reston Railway | N |
| 19 | Sulzbach, Mr. Bill | Sailbest Ships | Y |
| 20 | Williams, Mr. Gene | Snowing Petroleum | Y |

All Students Have Paid

虽然您可以看到几名学生仍有未付费用，但脚注显示所有学生都已付款。显然，脚注是错误的。也就是说，宏变量&foot解析为All Students Have Paid，而不应该如此。请看以下示例。

### Example

为了理解本示例中的问题，您应该考虑宏变量处理如何与SAS处理协同工作。请记住，当宏语言语句和SAS语言语句出现在同一步骤中时，宏处理器会在执行任何SAS语言语句之前执行宏语言语句。

请记住，您想创建一份报告，列出根据Sasuser.All数据集中的数据注册了特定课程的学生，并且您想包含一个脚注

