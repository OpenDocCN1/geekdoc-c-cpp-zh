

- ry: 日历年
- strdate: 字符串格式的日历年，例如 "1980", "80"
- ypattern: strdate 的模式，例如 "Y", "19Y"
- th: 从 1960h1 开始的半数
- strhdate: 字符串格式的 hdate，例如 "1982-1", "1982h2", "2 1982"
- hpattern: strhdate 的模式，例如 "YH", "19YH", "HY"
- tq: 从 1960q1 开始的季度数
- strqdate: 字符串格式的 qdate，例如 "1982-3", "1982q2", "3 1982"
- qpattern: strqdate 的模式，例如 "YQ", "19YQ", "QY"
- tm: 从 1960m1 开始的月数
- strmdate: 字符串格式的 mdate，例如 "1982-3", "1982m2", "3/1982"
- mpattern: strmdate 的模式，例如 "YM", "19YM", "MR"
- tw: 从 1960w1 开始的周数
- strwdate: 字符串格式的 wdate，例如 "1982-3", "1982w2", "1982-15"
- wpattern: strwdate 的模式，例如 "YW", "19YW", "WY"
- hours: 小时时间间隔（正或负，实数）
- minutes: 分钟时间间隔（正或负，实数）
- seconds: 秒时间间隔（正或负，实数）
- ms: 毫秒时间间隔（正或负，整数）

函数按元素逐个返回结果。函数通常与标量一起使用。

除 str* 和 *pattern 变量外，所有变量均为实数矩阵，后两者为字符串矩阵。

### 描述

### 一致性

```
clock(strdatetime, pattern, year), Clock(strdatetime, pattern, year):
    strdatetime: r1 × c1
    pattern: r2 × c2 (c-conformable with strdatetime)
    year: r3 × c3 (optional, c-conformable)
    result: max(r1,r2,r3) × max(c1,c2,c3)
```

```
mdyhms(month, day, year, hour, minute, second),
Cmdyhms(month, day, year, hour, minute, second):
month: r1 x c1
day: r2 x c2
year: r3 x c3
hour: r4 x c4
minute: r5 x c5
second: r6 x c6 (all variables c-conformable)
result: max(r1,r2,r3,r4,r5,r6) x max(c1,c2,c3,c4,c5,c6)
```

```
hms(hour, minute, second), Chms(hour, minute, second):
hour: r1 x c1
minute: r2 x c2
second: r3 x c3
result: max(r1,r2,r3) x max(c1,c2,c3)
```

```
dhms(td, hour, minute, second), Chdms(td, hour, minute, second):
td: r1 x c1
hour: r2 x c2
minute: r3 x c3
second: r4 x c4 (all variables c-conformable)
result: max(r1,r2,r3,r4) x max(c1,c2,c3,c4)
```

```
hh(x), mm(x), ss(x), hhC(x), mmC(x), ssC(x):
x: r x c
result: r x c
```

```
date(strdate, dpattern, year):
strdate: r1 x c1
dpattern: r2 x c2 (c-conformable with strdate)
year: r3 x c3 (optional, c-conformable)
result: max(r1,r2,r3) x max(c1,c2,c3)
```

```
mdy(month, day, year):
month: r1 x c1
day: r2 x c2
year: r3 x c3 (all variables c-conformable)
result: max(r1,r2,r3) x max(c1,c2,c3)
```

```
yw(year, detail), ym(year, detail), yq(year, detail), yh(year, detail):
year: r1 x c1
detail: r2 x c2 (c-conformable with year)
result: max(r1,r2) x max(c1,c2)
```

```
month(id), day(id), dow(id), week(id), quarter(id), halfyear(id), doy(id):
id: r x c
result: r x c
```

```
yearly(str, pat, year), halfyearly(str, pat, year), quarterly(str, pat, year),
monthly(str, pat, year), weekly(str, pat, year):
str: r1 x c1
pat: r2 x c2 (c-conformable with str)
year: r3 x c3 (optional, c-conformable)
result: max(r1,r2,r3) x max(c1,c2,c3)
```

```
Cofc(x), cofC(x), dofc(x), dofC(x), cofd(x), Cofd(x), yofd(x), dofy(x), hofd(x), dofh(x), qofd(x), dofq(x), mofd(x), dofm(x), wofd(x), dofw(x):
x: r x c
result: r x c
```

```
dofb(ib, "calendar")
ib: r x c
calendar: 1 x 1
result: r x c

dofb("calendar", id)
calendar: 1 x 1
id: r x c
result: r x c
```

```
hours(x), minutes(x), seconds(x), msofhours(x), msofminutes(x), msofseconds(x):
x: r x c
result: r x c
```

### 诊断

无。

### 另请参见

- [M-5] scalar — 标量数学函数

## [M-5] deriv() — 数值导数

### 语法

```
D = deriv_init()

(various)  deriv_init_evaluator(D [, ffunction() ])
(various)  deriv_init_evaluatortype(D [, evaluatortype])
(various)  deriv_init_params(D [, real rowvector parameters])
(various)  deriv_init_argument(D, real scalar k [, X])
(various)  deriv_init_narguments(D [, real scalar K])
(various)  deriv_init_weights(D [, real colvector weights])
(various)  deriv_init_h(D [, real rowvector h])
(various)  deriv_init_scale(D [, real matrix scale])
(various)  deriv_init_bounds(D [, real rowvector minmax])
(various)  deriv_init_search(D [, search])
(various)  deriv_init_verbose(D [, "on"|"off"])

(various)  deriv(D, {0|1|2})
real scalar  _deriv_D{0|1|2})

real scalar  deriv_result_value(D)
real vector  deriv_result_values(D)
void         _deriv_result_values(D, v)
real rowvector  deriv_result_gradient(D)
void         _deriv_result_gradient(D, g)
real matrix  deriv_result_scores(D)
void         _deriv_result_scores(D, S)
real matrix  deriv_result_Jacobian(D)
void         _deriv_result_Jacobian(D, J)
real matrix  deriv_result_Hessian(D)
void         _deriv_result_Hessian(D, H)
real rowvector deriv_result_h(D)
real matrix deriv_result_scale(D)
real matrix deriv_result_delta(D)
real scalar deriv_result_errorcode(D)
string scalar deriv_result_errortext(D)
real scalar deriv_result_returncode(D)
void deriv_query(D)
```

其中，如果声明了 D，则应声明为

transmorphic D

其中，在 deriv_init_evaluatortype() 中可选指定的 evaluatortype 为

| evaluatortype | 说明 |
| --- | --- |
| "d" | function() 返回标量值 |
| "v" | function() 返回列向量值 |
| "t" | function() 返回行向量值 |

如果未设置，默认值为 "d"。

其中，在 deriv_init_search() 中可选指定的 search 为

| search | 说明 |
| --- | --- |
| "interpolate" | 使用线性和二次插值搜索最优 delta |
| "bracket" | 使用带限二次公式搜索最优 delta |
| "off" | 不搜索最优 delta |

如果未设置，默认值为 "interpolate"。

### 描述

这些函数计算实参数值 p 处的实函数 f(p) 的导数。

deriv_init() 开始定义问题并返回 D，即包含默认值的问题描述句柄集。

然后，deriv_init.*(D, ...) 函数允许您修改这些默认值。使用这些函数来描述您的特定问题：设置函数 f() 的标识、设置参数值等。

然后 deriv(D, todo) 根据 todo 的值计算导数。

deriv(D, 0) 返回函数值而不计算导数。

deriv(D, 1) 返回一阶导数，对于标量值函数（类型 d 和 v）也称为梯度向量，对于向量值函数（类型 t）也称为雅可比矩阵。

deriv(D, 2) 返回二阶导数矩阵，也称为海森矩阵：同时也会计算梯度向量。此语法不允许用于类型 t 求值器。

然后可以使用 deriv_result*() 函数访问与解相关的其他值。

通常到此为止。在其他情况下，您可以在其他参数值处计算导数：

```
deriv_init_params(D, p_all)
deriv(D, todo)
```

旁注：deriv_init*=(D, ...) 函数有两种操作模式。每个都有一个可选参数，您指定它以设置值，省略它以查询值。例如，deriv_init_params() 的完整语法是

```
void deriv_init_params(D, real rowvector parameters)
real rowvector deriv_init_params(D)
```

第一种语法设置参数值且不返回任何内容。第二种语法返回先前设置的（或如果未设置则为默认）参数值。

所有 deriv_init*(D, ...) 函数的工作方式相同。

### 备注

备注按以下标题呈现：

- 第一个示例
- 符号和公式
- 类型 d 求值器
- 类型 d 求值器示例
- 类型 v 求值器
- 用户定义的参数
- 类型 v 求值器示例
- 类型 t 求值器
- 类型 t 求值器示例
- 类型 t 求值器的函数

```
deriv_init()
deriv_init_evaluator() and deriv_init_evaluatortype()
deriv_init_argument() and deriv_init_narguments()
deriv_init_query()
deriv_init_params()
deriv_init_bounds()
Advanced init functions
deriv_init_bounds(), deriv_init_scale(), ... and deriv_init_search()
deriv_init_verbose()
deriv()
deriv_result_values()
deriv_result_gradient()
deriv_result_scores()
deriv_result_Jacobian()
deriv_result_converged()
deriv_result_scale(), ... and deriv_result_delta()
deriv_result_errorcode(), ...errortext(), and ...returncode()
deriv_query()
```

