

使用这些设置，解析 `"first second "third fourth" fifth"` 将产生 `("first", "second", ""third fourth"", "fifth")`。

此结果与 Stata 的结果略有不同，因为第三个标记包含引号绑定字符。假设解析后的字符串是通过以下代码获得的

```
res = tokengetall(r)
```

如果需要，以下代码将删除开头和结尾的引号。

```
for (i=1; i<=cols(res); i++) {
    if (res[i]=="""') {
        res[i] = substr(res[i], 2, strlen(res[i])-2)
    }
    else if (substr(res[i], 1, 2)=="' + """") {
        res[i] = substr(res[i], 3, strlen(res[i])-4)
    }
}
```

## 设置环境以解析完整的 Stata 语法

要解析完整的 Stata 语法，设置如下

```
wchars = " "
pchars = ( "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "@n", "n", "==n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n",
    "n", "n", "n", "n", "n", "n", "n", "n" )
qchars = ( """"""', """"""", char(96)+char(39))
allownum = 1
allowhex = 1
```

以上内容略有简化。Stata 是一种解释型语言，Stata 不要求用户在引号中输入文件名，尽管 Stata 允许这样做。因此，"\n" 有时是解析字符，有时不是，"/" 也是如此。当 Stata 从左到右解析一行时，当下一个标记可能是或已知是文件名时，它会在 `tokenget()` 调用之间更改 `pchars`。有时 Stata 会向前查看以决定如何解析。您可以通过使用 `tokenpchars()` 和 `tokenpeek()` 函数来做同样的事情。

要获得上述环境，请编写

```
r = tokeninitstata()
```

## 设置环境以解析制表符分隔的文件

可以使用 `token*()` 函数来解析制表符分隔文件中的行。制表符分隔文件包含以下形式的行

```
(field1)(\tab)(field2)(\tab)(field3)
```

解析环境变量为

```
wchars = ""
pchars = ( char(9) ) (i.e., tab)
qchars = ( "" )
allownum = 0
allowhex = 0
```

要设置此环境，请编写

```
r = tokeninit("", char(9), "", 0, 0)
```

假设您随后解析以下行

```
Farber, William(tab) 2201.00(tab)12
```

结果将是

```
("Farber, William", char(9), " 2201.00", char(9), "12")
```

如果行是

```
Farber, William(tab)(tab)12
```

结果将是

```
("Farber, William", char(9), char(9), "12")
```

当缺失字段出现在行末时，制表符分隔格式定义不明确。记录最后一个字段缺失的行可能如下

```
Farber, William(tab) 2201.00(tab)
```

或

```
Farber, William(tab) 2201.00
```

记录最后两个字段缺失的行可能如下

```
Farber, William(tab)(tab)
```

或

```
Farber, William(tab)
```

或

```
Farber, William
```

以下程序可以正确解析带有缺失字段的行，无论它们如何记录：

```
real rowvector readtabbed(transmorphic t, real scalar n)
{
    real scalar      i
    string rowvector res
    string scalar    token
    res = J(1, n, "")
    i = 1
    while ((token = tokenget(t)) != "") {
        if (token==char(9)) i++
        else res[i] = token
    }
    return(res)
}
```

## 函数概览

基本做法是初始化解析环境并将其存储在变量中，

```
t = tokeninit(...)
```

然后设置要解析的字符串 s，

```
tokenset(t, s)
```

最后，使用 tokenget() 一次获取一个标记（当到达行尾时，tokenget() 返回 ""），或使用 tokengetall(t) 一次性获取所有标记。也就是说，要么

```
while((token = tokenget(t)) != "") {
    ... process token ...
}
```

或

```
tokens = tokengetall(t)
for (i=1; i<=cols(tokens); i++) {
    ... process tokens[i] ...
}
```

之后，设置下一个要解析的字符串，

```
tokenset(t, nextstring)
```

然后重复。

## tokeninit() 和 tokeninitstata()

tokeninit() 和 tokeninitstata() 是两种替代方案。除非您正在编写相当复杂的函数，否则通常不需要 tokeninitstata()。

无论使用哪个函数，请编写

```
r = tokeninit(...)
```

或

```
r = tokeninitstata()
```

如果声明 `r`，请将其声明为 transmorphic。`r` 实际上是一个包含解析环境所有详细信息的结构，但这被故意对您隐藏，以免您意外修改环境。

tokeninit() 最多允许五个参数：

```
r = tokeninit(wchars, pchars, qchars, allownum, allowhex)
```

您可以省略末尾的参数。如果省略，参数的默认值为

- allowhex = 0
- allownum = 0
- qchars = ( "" , "" )
- pchars = ( "" )
- wchars = " "

## 注意

- 1. 关于 wchars：
  - a. `wchars` 是一个字符串标量。空白字符在字符串中一个接一个出现。字符出现的顺序无关紧要。
  - b. 将 `wchars` 指定为 " " 以将空格视为空白。
  - c. 将 `wchars` 指定为 ""+char(9) 以将空格和 `tab` 视为空白。仅当要解析的字符串从文件中获取时，包含 `tab` 是必要的；从 Stata 获得的字符串已删除 `tab` 字符。
  - d. 任何字符都可以被视为空白字符，包括字母。
  - e. 将 `wchars` 指定为 "" 以指定没有空白字符。
- 2. 关于 pchars：
  - a. `pchars` 是一个字符串行向量。向量的每个元素都是一个单独的解析字符。指定解析字符的顺序无关紧要。
  - b. 将 `pchars` 指定为 ("+", "-") 以使 + 和 - 成为解析字符。
  - c. 解析字符可以是字符组合，例如 ++ 或 >=。字符组合长度可达四个字符。
  - d. 将 `pchars` 指定为 "" 或 J(1,0,"") 以指定没有解析字符。您指定哪个都无区别，但如果您仔细考虑，会发现 J(1,0,"") 在逻辑上更一致。
- 3. 关于 qchars：
  - a. qchars 是一个字符串行向量。向量的每个元素包含先出现的开字符，后出现的闭字符。指定引号字符集的顺序无关紧要。
  - b. 将 qchars 指定为 ("""") 以使 " 成为开闭字符。
  - c. 将 qchars 指定为 ("""", "(")") 以使 "" 和 "()" 成为引号字符。
  - d. 单个引号字符长度可达两个字符。
  - e. 将 qchars 指定为 "" 或 J(1,0,"") 以指定没有引号字符。

## tokenget()

在 tokeninit() 或 tokeninitstata() 之后，初始化尚未完成。您必须使用 tokenset(s) 来指定要解析的字符串标量。您对一行使用 tokenset()，对其进行解析，如果还有更多行，则再次使用 tokenset() 并重复该过程。通常您只需要解析一行。也许您希望编写一个程序来解析 Stata ado 文件中复杂选项的参数。结构如下

```
program ...
    ...
    syntax ..., [ ... Myoption(string) ...]
    mata: parseoption(""myoption"")
    ...
end

mata:
void parseoption(string scalar option)
{
    transmorphic t
    t = tokeninit(...)
    tokenset(t, option)
    ...
}
end
```

## 注意

- 1. 当您使用 tokenset(s) 时，s 的内容不会被存储。相反，会存储对 s 的指针。这种方法节省了内存和时间，但这意味着如果您在设置后更改 s，将更改 token*() 函数的后续行为。
- 2. 仅更改 s 不足以重新开始解析。如果您更改 s，必须再次使用 tokenset(s)。

## tokengetall()

处理标记有两种替代方案。您可以使用 tokengetall() 将整行解析为包含所有单独标记的行向量。

```
tokens = tokengetall(r)
```

或者，您可以使用 tokenget() 一次处理一个标记，这将在下一节中讨论。

使用 tokengetall() 时，tokens[1] 将是第一个标记，tokens[2] 是第二个标记，依此类推。总共有 cols(tokens) 个标记。如果行为空或仅包含空白字符，则 cols(tokens) 将为 0。

## tokenget()、tokenpeek() 和 tokenrest()

tokenget() 一次返回一个标记，并在到达行尾时返回 ""。

处理行中所有标记的基本循环是

```
while((token = tokenget()) != "") {
    ...
}
```

tokenpeek() 允许您在不实际获取的情况下向前查看下一个标记，因此返回的内容将在下一次调用 tokenget() 时再次返回。tokenpeek() 仅适用于在 tokenget() 之后获取下一个标记。连续两次调用 tokenpeek() 不会返回接下来的两个标记；它会返回两次相同的下一个标记。要获取接下来的两个标记，请编写

```
...
current = tokenget()    // get the current token
i2 = i                  // copy parse environment
next_1 = tokenget(2)    // peek at next token
next_1 = tokenget(2)    // peek at token after that
...
current = tokenget()    // get next token
```

如果声明 i2，请将其声明为 transmorphic。

tokenrest() 返回 tokenset() 字符串的未解析部分。假设您刚刚使用 tokenget() 获取了第一个标记。tokenrest() 将返回第一个标记之后的原始字符串的其余部分，未解析。tokenrest(r) 返回 substr(original_string, tokenoffset(r), .)。

## tokenoffset()

tokenoffset() 仅在使用 tokenget() 而非 tokengetall() 编程风格时才有用。假设您要 tokenget() 的原始字符串是 "this is an example"。在对该字符串使用 tokenget() 后，tokenoffset() 为 1：

```
this is an example
|
tokenoffset() = 1
```

获取第一个标记（假设为 "this"）后，tokenoffset() 为 5：

```
this is an example
|
tokenoffset() = 5
```

