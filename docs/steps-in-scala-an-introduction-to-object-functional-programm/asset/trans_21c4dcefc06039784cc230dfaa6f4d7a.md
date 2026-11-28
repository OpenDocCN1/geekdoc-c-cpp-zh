

### 表 C.3 scalac 的部分私有选项

| 选项 | 描述 |
| :--- | :--- |
| `-Ybrowse:<phase>` | 在 `<phase>` 之后浏览抽象语法树 |
| `-Ydebug` | 输出调试消息 |
| `-Ydead-code` | 执行死代码消除 |
| `-Yinline` | 尽可能执行内联 |
| `-Ylog:<phase>` | 记录 `<phase>` 中的操作 |
| `-Ylog:all` | 记录所有操作 |
| `-Yshow-trees` | 与 `-print: phase` 连用时显示详细树 |
| `-Yskip:<phase>` | 跳过编译器阶段 `<phase>` |
| `-Ystatistics` | 打印编译器统计信息 |
| `-Ystop:<phase>` | 在阶段 `<phase>` 之后停止 |

![](img/1d93a217ba0f7374acd433e22f6df501_481_0.png)

### 图 C.1 在文件 testprintphase 上使用 -Ybrowse 选项，在 typer 阶段之后。

有关涉及的符号的信息，在底部我们可以看到带有类型的相应源代码片段。

### C.2 Scala 解释器

Scala 解释器继承自 scalac 的所有命令行选项。这很容易理解，因为底层实现大量使用了编译器。运行解释器时，使用 scala 命令，我们要么指定要运行的脚本文件或对象及其参数，要么进入交互式 shell。有一些特定于解释器的选项可以传递。

选项 -howtorun 的值为 script、object 或 guess 之一。如果使用第一个，则提供的参数表示脚本文件。如果使用第二个，则提供的参数表示将从类路径中提取并随后运行的对象名称。第三个，guess，表示解释器将尽力猜测情况。

选项 -i 仅在调用 scala 以进入交互式 shell 时使用。它接受一个参数，即在进入交互式会话之前预加载的文件名。例如，如果我们有一堆标准代码，希望每次启动 scala 可执行文件时都对其求值，那么这是完成这项工作的好地方。

选项 -e 将下一个参数视为内联 Scala 代码，并立即对其求值。

当我们有一个经常执行的 Scala 脚本时，选项 -savecompiled 非常有用。它将所有内容编译并打包到 .jar 文件中，下次发出相同命令时会自动重用。上述规则的例外情况是，在原始脚本文件生成后源代码本身发生了更改。

在需要设置 Java 范围系统属性的情况下，存在 -Dproperty=value 表示法。最后，选项 -nocompdaemon 指示 Scala 不要使用更快版本的编译器（如果需要）。例如，在启动 Scala 脚本时，脚本通常需要先编译，因此此时会使用普通 scalac 或更快版本。这个名为 fsc（Fast Scala Compiler）的编译器驻留在内存中，因此不会产生与启动 scalac 相关的时间开销。

## 附录 D

### Scala 的语法

在本节中，我们以 EBNF 形式介绍 Scala 的语法。语法分为两部分。在第一部分中，我们介绍词法实体的语法，而在第二部分中，我们介绍语法的其余部分。除了少数小的排版调整外，该语法与 Scala 语言规范版本 2.7 中介绍的语法相同。

### D.1 词法实体

```
upper ::= "A" | ... | "Z" | "$" | "_" |
    Unicode category Lu
lower ::= "a" | ... | "z" |
    Unicode category Ll
letter ::= upper | lower |
    Unicode categories Lo, Lt, Nl
digit ::= "0" | ... | "9"
opchar ::= "all other characters in range \u0020-\u007F
    and Unicode categories Sm, So except
    parentheses ([]) and periods"
op ::= opchar {opchar}
varid ::= lower idrest
plainid ::= upper idrest
    | varid
    | op
id ::= plainid
    | "'" stringLit "'"
idrest ::= {letter | digit} ['_' op]
integerLiteral ::= (decimalNumeral | hexNumeral | octalNumeral)
decimalNumeral = ["L" | "l"]
hexNumeral = "0" | "0x" hexDigit {hexDigit}
octalNumeral = "0" octalDigit {octalDigit}
digit = "0" | nonZeroDigit
nonZeroDigit = "1" | ... | "9"
octalDigit = "0" | ... | "7"

floatingPointLiteral =
    digit {digit} "." {digit} [exponentPart] [floatType]
    | "." digit {digit} [exponentPart] [floatType]
    | digit {digit} exponentPart [floatType]
    | digit {digit} [exponentPart] floatType
exponentPart = ("E" | "e") [ "+" | "-" ] digit {digit}
floatType = "F" | "f" | "D" | "d"

booleanLiteral = "true" | "false"

characterLiteral = "'" printableChar "'"
| "'" charEscapeSeq "'"

stringLiteral = """ stringElement """
| """ multiLineChars """

stringElement = printableCharNoDoubleQuote
| charEscapeSeq

multiLineChars = ["'"] ["'"] charNoDoubleQuote

symbolLiteral = ''' idrest

comment = "/*" "any sequence of characters" "*/"
| "//" "any sequence of characters up to end of line"

nl = "new line character"
semi = ";" | nl {nl}
```

### D.2 语言的其余部分

```
Literal =
    [ "-" ] integerLiteral
    | [ "-" ] floatingPointLiteral
    | booleanLiteral
    | characterLiteral
    | stringLiteral
    | symbolLiteral
    | "null"

QualId
= id { "." id }
ids
= id { "," id }

Path
= StableId
| [id "."] "this"

StableId
= id
| Path "." id
| id "." "super" [ClassQualifier] "." id

ClassQualifier
= "[" id "]"

Type
= InfixType "=>" Type
| "(" [">"] Type ")" "=>" Type
| InfixType [ExistentialClause]

ExistentialClause
= "forSome" "[" ExistentialDcl
  {semi ExistentialDcl} "]"

ExistentialDcl
= "type" TypeDcl
| "val" ValDcl

InfixType
= CompoundType {id [nl] CompoundType}

CompoundType
= AnnotType {"with" AnnotType} [Refinement]
| Refinement

AnnotType
= SimpleType {Annotation}

SimpleType
= SimpleType TypeArgs
| SimpleType "#" id
| StableId
| Path "." "type"
| "(" Types [","] ")"

TypeArgs
= "[" Types "]"

Types
= Type {"," Type}

Refinement
= [nl] "(" RefineStat {semi RefineStat} ")"

RefineStat
= Dcl
| "type" TypeDef

TypePat
= Type

Ascription
= ":" InfixType
| ":" Annotation Annotation
| ":" _ "*"

Expr
= (Bindings | id | "_") "=>" Expr
| Expr1

Expr1   = "if" "(" Expr ")" {nl} Expr [semi] else Expr
        | "while" "(" Expr ")" {nl} Expr
        | "try" { "Block Expr" } "catch" { "(" CaseClauses ")" }
        ["finally" Expr]
        | "do" Expr [semi] "while" "(" Expr ")"
        | "for" "(" Enumerators ")" | "for" "{" Enumerators "}"
        {nl} ["yield"] Expr
        | "throw" Expr
        | "return" [Expr]
        | "SimpleExpr" "." id "=" Expr
        | SimpleExpr1 ArgumentExprs "=" Expr
        | PostfixExpr
        | PostfixExpr Ascription
        | PostfixExpr "match" "(" CaseClauses ")"
PostfixExpr = InfixExpr [id [nl]]
InfixExpr = PrefixExpr
        | InfixExpr id [nl] InfixExpr
PrefixExpr = [ "-" | "+" | "~" | "!" ] SimpleExpr
SimpleExpr = "new" (ClassTemplate | TemplateBody)
        | BlockExpr
        | SimpleExpr1 ["_"]
SimpleExpr1 = Literal
        | Path
        | "_"
        | "(" [Exprs ["," ] ] ")"
        | SimpleExpr "." id
        | SimpleExpr ["." id]
        | SimpleExpr TypeArgs
        | SimpleExpr1 ArgumentExprs
        | XmlExpr
Exprs = Expr { "," Expr }
ArgumentExprs = "(" [Exprs ["," ] ] ")"
        | [nl] BlockExpr
BlockExpr = "{" CaseClauses "}"
        | "{" Block "}"
Block = BlockStat semi { ResultExpr }
BlockStat = Import
        | "implicit" | "lazy" Def
        | {LocalModifier} TmplDef
        | Expr1
ResultExpr = Expr1
        | (Bindings | [id "_"] ":" CompoundType)
        "=>" Block

Enumerators   := Generator {semi Enumerator}
Enumerator    := Generator
              | Guard
              | "val" Pattern1 "=" Expr
Generator     := Pattern1 "<-" Expr [Guard]
CaseClauses   := CaseClause { CaseClause }
CaseClause    := "case" Pattern [Guard] "=>" Block
Guard         := "if" PostfixExpr
Pattern       := Pattern1 { "|" Pattern1 }
Pattern1      := varid ":" TypePat
              | "_" ":" TypePat
              | Pattern2
Pattern2      := varid ["@" Pattern3]
              | Pattern3
Pattern3      := SimplePattern
              | SimplePattern { id [nl] SimplePattern }
SimplePattern := "_"
              | varid
              | Literal
              | StableId
              | StableId "(" [Patterns {"," Pattern}] ")"
              | "(" [Patterns [","]] ")"
              | XmlPattern
Patterns      := Pattern {"," Pattern}
              | "_" "*"
TypeParamClause := "[" VariantTypeParam {"," VariantTypeParam} "]"
FunTypeParamClause := "[" TypeParam {"," TypeParam "]"
VariantTypeParam = ( ["+" | "-"] ) TypeParam
TypeParam     := id [":" TypeParamClause]
              [">:" Type] ["<:" Type] [<% Type]
ParamClauses  := {ParamClause} [nl] "(" [implicit] Params ")"
ParamClause   := [nl] "(" [Params] ")"
Params        := Param {"," Param}
Param         := (Annotation) id [":" ParamType]
ParamType     := Type
              | "=>" Type
              | Type "*"
ClassParamClauses := {ClassParamClause}
              [nl] "(" "implicit" ClassParams ")"
```

