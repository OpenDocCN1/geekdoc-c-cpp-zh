

ClassParamClause = [nl] "(" [ClassParams] ")"
ClassParams = ClassParam {ClassParam}
ClassParam = (Annotation) [(Modifier) ("val" | "var")] id ":" ParamType
Bindings = "(" Binding {"," Binding} ")"
Binding = (id | "_") [":" Type]
Modifier = LocalModifier
| AccessModifier
| "override"
LocalModifier = "abstract"
| "final"
| "sealed"
| "implicit"
| "lazy"
AccessModifier = ("private" | "protected") [AccessQualifier]
AccessQualifier = "[" (id | "this") "]"
Annotation = "@" SimpleType {ArgumentExprs}
ConstrAnnotation = "@" SimpleType ArgumentExprs
NameValuePair = "val" id "=" PrefixExpr
TemplateBody = [nl] "{" [SelfType] TemplateStat {semi TemplateStat} "}"
TemplateStat = Import
| (Annotation [nl] {Modifier} Def)
| (Annotation [nl] {Modifier} Dcl)
| Expr
SelfType = id [":" Type] "=>"
| "this" ":" Type "=>"
Import = "import" ImportExpr {"," ImportExpr}
ImportExpr = StableId "." (id | "_" | ImportSelectors)
ImportSelectors = "{" (ImportSelector ",")*
(ImportSelector | "_") "}"
ImportSelector = id ["=>" id | "=>" "_"]
Dcl = "val" ValDcl | "var" VarDcl
| "def" FunDcl
| "type" [nl] TypeDcl
ValDcl = ids ":" Type
VarDcl = ids ":" Type
FunDcl = FunSig [":" Type]
FunSig = id [FunTypeParamClause] ParamClauses
TypeDcl = id [TypeParamClause] [">:" Type] ["<:" Type]
PatVarDef = "val" PatDef

Def =
| "var" VarDef
| "def" FunDef
| "type" [nl] TypeDef
| TmplDef
PatDef =
| Pattern2 {"," Pattern2} [":" Type] "=" Expr
VarDef =
| PatDef
| ids ":" Type ["=" "_" ]
FunDef =
| FunSig [":" Type] "=" Expr
| FunSig [nl] "{" Block "}"
| "this" ParamClause ParamClauses
| ("=" ConstrExpr | [nl] ConstrBlock)
TypeDef =
| id [TypeParamClause] "=" Type
TmplDef =
| ["case"] "class" ClassDef
| ["case"] "object" ObjectDef
| "trait" TraitDef
ClassDef =
| id [TypeParamClause] ConstrAnnotation [AccessModifier] ClassParamClauses ClassTemplateOpt
TraitDef =
| id [TypeParamClause] TraitTemplateOpt
ObjectDef =
| id ClassTemplateOpt
ClassTemplateOpt =
| Extends ClassTemplate
| [Extends] TemplateBody
TraitTemplateOpt =
| [Extends] TemplateBody
| [Extends] TemplateBody
Extends =
| "extends" ["<:"]
ClassTemplate =
| [EarlyDefs] ClassParents [TemplateBody]
TraitTemplate =
| [EarlyDefs] TraitParents [TemplateBody]
ClassParents =
| Constr {"with" AnnotType}
TraitParents =
| AnnotType {"with" AnnotType}
Constr =
| AnnotType {ArgumentExprs}
EarlyDefs =
| "{" [EarlyDef {semi EarlyDef}] "}" "with"
EarlyDef =
| [Annotation [nl]] {Modifier} PatVarDef
ConstrExpr =
| SelfInvocation
| ConstrBlock
ConstrBlock =
| "{" SelfInvocation {semi BlockStat} "}"
SelfInvocation =
| "this" ArgumentExprs {ArgumentExprs}
TopStatSeq =
| TopStat {semi TopStat}
TopStat =
| [Annotation [nl]] {Modifier} TmplDef
| Import
| Packaging
Packaging =
| "package" QualId [nl] "{" TopStatSeq "}"
CompilationUnit =
| ["package" QualId semi] TopStatSeq

## 参考文献

- [1] Abadi, M., 和 Cardelli, L. 对象理论. 计算机科学专著. 纽约: Springer, 1996.
- [2] Adobe Systems Incorporated. PostScript 语言参考手册, 第 3 版. 雷丁, 马萨诸塞州: Addison-Wesley, 1999.
- [3] Agha, G. 参与者: 分布式系统中并发计算模型. 剑桥, 马萨诸塞州: MIT Press, 1986.
- [4] Alagić, S., 和 Arbib, M. A. 设计结构良好且正确的程序. 纽约: Springer, 1978.
- [5] Armstrong, J. Erlang 编程: 并发世界的软件. 罗利, 北卡罗来纳州: Pragmatic Bookshelf, 2007.
- [6] Arnold, K., Gosling, J., 和 Holmes, D. Java 编程语言, 第 4 版. 雷丁, 马萨诸塞州: Addison-Wesley, 2006.
- [7] Barbe, A. 基于分形矩阵的艺术设计. 可视化计算机 9, 6 (1993), 233–238.
- [8] Barclay, K., 和 Savage, J. Groovy 编程: Java 开发者入门. 旧金山, 加利福尼亚州: Morgan Kaufmann, 2007.
- [9] Søndergaard, H. P. Lambda 演算: 其语法与语义. 阿姆斯特丹: Elsevier Science, 1985.
- [10] Bronstein, M. 符号积分 I: 超越函数, 第 2 版. 柏林: Springer, 2005.
- [11] Burge, W. H. 递归编程技术. 雷丁, 马萨诸塞州: Addison-Wesley, 1975.
- [12] Canning, P., Cook, W., Hill, W., Olthoff, W., 和 Mitchell, J. C. 面向对象编程的 F-界多态性. 在 FPCA '89: 第四届函数式编程语言与计算机架构国际会议论文集, 伦敦, 1989. 纽约: ACM, 1989, 第 273–280 页.
- [13] Cardelli, L., 和 Wegner, P. 关于理解类型、数据抽象和多态性. ACM 计算机调查 17, 4 (1985), 471–523.
- [14] Clinger, W. D. 参与者语义基础. 技术报告 AITR-633, 麻省理工学院计算机科学与人工智能实验室, 剑桥, 马萨诸塞州, 1981.
- [15] Cook, B., 和 Launchbury, J. 可丢弃的备忘录函数. 在 1997 年 6 月 Haskell 研讨会论文集, 阿姆斯特丹, 1997.
- [16] Cox, B. J., 和 Novobilsky, A. 面向对象编程: 演化方法, 第 2 版. 雷丁, 马萨诸塞州: Addison-Wesley, 1991.
- [17] Curry, G., Baer, L., Lipkie, D., 和 Lee, B. 特征: 多重继承子类化的一种方法. 在 *SIGOA 办公信息系统会议论文集*, 费城, 宾夕法尼亚州, 1982. 纽约: ACM, 1982. 第 1–9 页.
- [18] Dahl, O.-J., 和 Nygaard, K. SIMULA — 一种基于 ALGOL 的模拟语言. *ACM 通讯* 9, 9 (1966), 671–678.
- [19] Dijkstra, E. W. *计算机选集: 个人视角*. 纽约: Springer, 1982.
- [20] Elliot, C. 函数图像. 在 *编程的乐趣*, J. Gibbons 和 O. de Moor 编. 巴斯托克: Palgrave Macmillan, 2003. 第 131–150 页.
- [21] Field, A. J., 和 Harrison, P. G. *函数式编程*. 沃金厄姆: Addison-Wesley, 1988.
- [22] Flanagan, D., 和 Matsumoto, Y. *Ruby 编程语言*. 塞巴斯托波尔, 加利福尼亚州: O’Reilly Media, 2008.
- [23] Platt, M., Krishnamurthi, S., 和 Felleisen, M. 类和混入. 在 *POPL ’98: 第 25 届 ACM SIGPLAN-SIGACT 编程语言原理研讨会论文集*, 圣地亚哥, 加利福尼亚州, 1998. 纽约: ACM, 1998. 第 171–183 页.
- [24] Gamma, E., Helm, R., Johnson, R., 和 Vlissides, J. *设计模式: 可复用面向对象软件的基础*. 波士顿, 马萨诸塞州: Addison-Wesley Longman, 1995.
- [25] Gibbons, J. 折纸编程. 在 *编程的乐趣*, J. Gibbons 和 O. de Moor 编. 巴斯托克: Palgrave Macmillan, 2003. 第 41–60 页.
- [26] Gibbons, J., 和 de Moor, O., 编. *编程的乐趣*. 巴斯托克: Palgrave Macmillan, 2003.
- [27] Goldberg, A., 和 Robson, D. *Smalltalk-80: 语言及其实现*. 雷丁, 马萨诸塞州: Addison-Wesley, 1983.
- [28] Gosling, J., Joy, B., 和 Bracha, G. S. *Java 语言规范*, 第 3 版. 雷丁, 马萨诸塞州: Addison-Wesley, 2005.
- [29] Grabmeler, J. Kalliope, E., 和 Weisfenning, V., 编. *计算机代数手册*. 柏林: Springer, 2003.
- [30] Harrod, E. R., 和 Means, W. S. *XML 精要*. 塞巴斯托波尔, 加利福尼亚州: O’Reilly, 2004.
- [31] Lippert, A., Jørgensen, M., Wiltamuth, S., 和 Golde, P. *C# 编程语言*. 雷丁, 马萨诸塞州: Addison-Wesley, 2008.
- [32] Hewitt, C. 将控制结构视为消息传递模式. *人工智能* 8, 3 (1977), 323–364.
- [33] Hewitt, C., Bishop, P., 和 Steiger, R. 用于人工智能的通用模块化 ACTOR 形式主义. 在 *第三届国际人工智能联合会议论文集*. 旧金山, 加利福尼亚州: Morgan Kaufmann, 1973. 第 235–245 页.
- [34] Hutton, G., 和 Meijer, E. Haskell 中的单子解析. *函数式编程杂志* 8, 4 (1998), 437–444.
- [35] 国际标准化组织. *信息技术 — 编程语言 — Forth*, 第 1 版. 1997 年 3 月. ISO/IEC 15145:1997.
- [36] Jacobs, B. *范畴逻辑与类型理论*. 阿姆斯特丹: Elsevier Science, 1999.
- [37] Jones, N. D., Gomard, C. K., 和 Sestoft, P. *部分求值与自动程序生成*. 海梅尔亨普斯特德: Prentice Hall International, 1993.
- [38] Jones, S. P. *Haskell 98 语言与库: 修订报告*. 剑桥: 剑桥大学出版社, 2003.
- [39] Jones, S. P., Marlow, S., 和 Elliott, C. 扩展存储管理器: Haskell 中的弱指针和稳定名称. 在 *1999 年函数式语言实现*. P. Koopman 和 C. Clack 编, *计算机科学讲义*, 第 1868 卷. 柏林: Springer, 1999. 第 37–58 页.
- [40] Kaehler, T., 和 Patterson, D. *Smalltalk 浅尝辄止*. 纽约: W. W. Norton, 1986.

