

- 由逗号分隔的唯一值列表，例如 90,180,270 或 'B', 'D', 'F'。这些值可以是字符值或数值，但不能是字符值和数值的组合（因为格式本身要么是字符型，要么是数值型）。

当指定的值为字符值时，必须用引号括起来，并且必须与变量值的大小写匹配。格式名称也必须以美元符号 ($) 开头。例如，下面的 VALUE 语句定义了 $COL 格式，用于将字符值显示为文本标签。

```
proc format lib=formlib;
   value $col
      'W' = 'Moon White'
      'B' = 'Sky Blue'
      'Y' = 'Sunburst Yellow'
      'G' = 'Rain Cloud Gray';
run;
```

当指定的值为数值时，不需要用引号括起来，且格式名称不应以美元符号 ($) 开头。

## 指定值范围

可以使用小于号 (<) 指定数值的非包含范围，以避免任何重叠。在此示例中，0 到小于 13 的值范围标记为 Child。下一个范围从 13 开始，因此标签 Teenager 将分配给 13 到 19 的值。

```
proc format lib=formlib;
   value agefmt
      0-<13='child'
      13-<20='teenager'
      20-<65='adult'
      65-100='senior citizen';
run;
```

还可以使用关键字 LOW 和 HIGH 来指定变量值范围的下限和上限。关键字 LOW 不包括缺失的数值。关键字 OTHER 可用于标记缺失值以及范围中未具体说明的任何值。

```
proc format lib=formlib;
   value agefmt
      low-<13='child'
      13-<20='teenager'
      20-<65='adult'
      65-high='senior citizen'
      other='unknown';
run;
```

如果应用于字符格式，关键字 LOW 包括缺失的字符值。

在为显示每个范围指定标签时，请记住执行以下操作：

- 将标签用引号括起来。
- 将标签限制在 32,767 个字符以内。
- 如果希望标签中出现撇号，请使用两个单引号：

```
000='employee''s jobtitle unknown';
```

要定义多个格式，可以在单个 PROC FORMAT 步骤中使用多个 VALUE 语句。在此示例中，每个 VALUE 语句定义一个不同的格式。

```
proc format;
   value gender
      1 = 'Male'
      2 = 'Female';
   value agegroup
      13 - < 20 = 'Teen'
      20 - < 65 = 'Adult'
      65 - HIGH = 'Senior';
   value $col
      'W' = 'Moon White'
      'B' = 'Sky Blue'
      'Y' = 'Sunburst Yellow'
      'G' = 'Rain Cloud Gray';
run;
```

SAS 日志会打印信息，通知您格式已创建。

## 日志 12.1 SAS 日志

```
146  proc format lib=fmtlib;
147      value gender   1 = 'Male'
148                      2 = 'Female';
NOTE: Format GENDER is already on the library FMTLIB.FORMATS.
NOTE: Format GENDER has been output.
149
150      value agegroup 13 - < 20 = 'Teen'
151                      20 - < 65 = 'Adult'
152                      65 - HIGH = 'Senior';
NOTE: Format AGEGROUP is already on the library FMTLIB.FORMATS.
NOTE: Format AGEGROUP has been output.
153      value $col     'W' = 'Moon White'
154                  'B' = 'Sky Blue'
155                  'Y' = 'Sunburst Yellow'
156                  'G' = 'Rain Cloud Gray';
NOTE: Format $COL has been output.
NOTE: Format $COL has been output.
```

## 将用户定义的格式与变量关联

## SAS 查找格式目录的方式

要在后续 SAS 会话中使用 GENDER、AGEGROUP 和 $COL 格式，必须再次分配库引用 Fmtlib。

```
libname fmtlib 'C:\Users\Student1\formats\lib';
```

SAS 按以下顺序在两个库中查找格式 GENDER、AGEGROUP 和 $COL：

- 由库引用 Work 引用的临时库
- 由库引用 Fmtlib 引用的永久库

SAS 使用找到的第一个指定格式实例。

提示 您可以使用 PROC CATALOG 删除格式。

## 将格式分配给变量

与 SAS 格式一样，您在 FORMAT 语句中将用户定义的格式与变量关联。

```
data work.carsurvey;
set cert.cars;
format Sex gender. Age agegroup. Color $col. Income Dollar8.;
run;
```

请记住，可以将 FORMAT 语句放在 DATA 步骤或 PROC 步骤中。通过将 FORMAT 语句放在 DATA 步骤中，可以将格式永久关联到变量。请注意，使用用户定义的格式时不需要指定宽度值。

当提交 PRINT 过程时，Work.CarSurvey 的输出现在会显示描述性标签，而不是 Age、Sex、Income 和 Color 的值。

```
proc print data=work.carsurvey;
run;
```

## 输出 12.1 带格式化值的 Work.CarSurvey 数据集

| 观察数 | 年龄 | 性别 | 收入 | 颜色 |
|---|---|---|---|---|
| 1 | 青少年 | 男性 | $14,000 | 日出黄 |
| 2 | 成年人 | 男性 | $65,000 | 雨云灰 |
| 3 | 成年人 | 女性 | $35,000 | 月光白 |
| 4 | 成年人 | 男性 | $44,000 | 日出黄 |
| 5 | 成年人 | 女性 | $83,000 | 月光白 |
| 6 | 老年人 | 男性 | $44,000 | 天空蓝 |
| 7 | 青少年 | 女性 | $15,000 | 雨云灰 |
| 8 | 老年人 | 女性 | $33,000 | 天空蓝 |

在将格式与变量关联时，请记住执行以下操作：

- 在 FORMAT 语句中使用与 VALUE 语句中指定的相同的格式名称。
- 在 FORMAT 语句中使用格式名称时，在名称末尾加上句点。

如果未格式化变量的所有值，则 VALUE 语句中未列出的值将按其在 SAS 数据集中出现的方式打印。在以下示例中，值 2 未在 GENDER 的 VALUE 语句中定义，如观察数 3、5、7 和 8 所示。

```
libname formlib 'C:\Users\Student1\formats\lib';
proc format lib=formlib;
value gender
    1 = 'Male';
value agegroup
    13 <= 20 = 'Teen'
    20 <= 65 = 'Adult'
    65 - HIGH = 'Senior';
value $col
'W' = 'Moon White'
'B' = 'Sky Blue'
'Y' = 'Sunburst Yellow'
'G' = 'Rain Cloud Gray';
run;
data work.carsurvey;
set cert.cars;
format sex gender. Age agegroup. Color $col. Income Dollar8.;
run;
proc print data=work.carsurvey;
run;
```

## 输出 12.2 带缺失格式化值的 Work.Carsurvey 数据集

| 观察数 | 年龄 | 性别 | 收入 | 颜色 |
|---|---|---|---|---|
| 1 | 青少年 | 男性 | $14,000 | 日出黄 |
| 2 | 成年人 | 男性 | $65,000 | 雨云灰 |
| 3 | 成年人 | 2 | $35,000 | 月光白 |
| 4 | 成年人 | 男性 | $44,000 | 日出黄 |
| 5 | 成年人 | 2 | $83,000 | 月光白 |
| 6 | 老年人 | 男性 | $44,000 | 天空蓝 |
| 7 | 青少年 | 2 | $15,000 | 雨云灰 |
| 8 | 老年人 | 2 | $33,000 | 天空蓝 |

## 显示用户定义的格式

当构建大量永久格式目录时，很容易忘记特定格式名称的准确拼写或其值范围。向 PROC FORMAT 语句添加关键字 FMTLIB 会显示目录中所有格式的列表，以及它们值的描述。

```
libname fmtlib 'c:\sas\formats\lib';
proc format library=fmtlib fmtlib;
run;
```

当提交此 PROC 步骤时，将作为输出显示永久目录中每个格式的描述。

## 输出 12.3 Fmtlib 目录的输出

| 格式名称 | 长度 | 值的数量 | 最小长度 | 最大长度 | 默认长度 | 模糊因子 |
|-------------|--------|------------------|------------|------------|----------------|------|
| AGEGROUP | 6 | 3 | 1 | 40 | 6 | STD |

| 开始值 | 结束值 | 标签 |
|-------|-----|-------|
| 13 | 20< | 青少年 |
| 20 | 65< | 成年人 |
| 65 | HIGH | 老年人 |

