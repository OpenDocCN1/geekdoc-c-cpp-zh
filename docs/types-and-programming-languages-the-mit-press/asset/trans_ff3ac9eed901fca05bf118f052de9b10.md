

Proving coherence, especially for more complex languages, can be a tricky business. See Reynolds (1980), Breazu-Tannen et al. (1991), Curien and Ghelli (1992), and Reynolds (1991).

证明一致性，尤其是对于更复杂的语言，可能是一件棘手的事情。参见 Reynolds (1980)、Breazu-Tannen 等人 (1991)、Curien 和 Ghelli (1992) 以及 Reynolds (1991)。

## 15.7 Intersection and Union Types

## 15.7 交叉类型和联合类型

A powerful refinement of the subtype relation can be obtained by adding an intersection operator to the language of types. Intersection types were invented by Coppo, Dezani, Sallé, and Pottinger (Coppo and Dezani-Ciancaglini, 1978; Coppo, Dezani-Ciancaglini, and Sallé, 1979; Pottinger, 1980). Accessible introductions can be found in Reynolds (1988, 1998b), Hindley (1992), and Pierce (1991b).

通过向类型语言添加交叉运算符，可以对子类型关系进行强有力的细化。交叉类型由 Coppo、Dezani、Sallé 和 Pottinger 发明（Coppo 和 Dezani-Ciancaglini, 1978；Coppo、Dezani-Ciancaglini 和 Sallé, 1979；Pottinger, 1980）。通俗的介绍可以在 Reynolds (1988, 1998b)、Hindley (1992) 和 Pierce (1991b) 中找到。

The inhabitants of the intersection type T1 /\ T2 are terms belonging to both S and T—that is, T1 /\ T2 is an order-theoretic meet (greatest lower bound) of T1 and T2. This intuition is captured by three new subtyping rules.

交叉类型 T1 /\ T2 的元素是同时属于 S 和 T 的项——也就是说，T1 /\ T2 是 T1 和 T2 的序理论交汇（最大下界）。这种直觉由三条新的子类型规则捕获。

```
T1 /\ T2 <: T1          (S-INTER1)
T1 /\ T2 <: T2          (S-INTER2)
S <: T1   S <: T2
-----------------       (S-INTER3)
   S <: T1 /\ T2
```

One additional rule allows a natural interaction between intersection and arrow types.

还有一条额外的规则允许交叉类型和箭头类型之间自然地交互。

```
S -> T1 /\ S -> T2 <: S -> (T1 /\ T2)   (S-INTER4)
```

The intuition behind this rule is that, if we know a term has the function types S -> T1 and S -> T2, then we can certainly pass it an S and expect to get back both a T1 and a T2.

这条规则背后的直觉是，如果我们知道一个项具有函数类型 S -> T1 和 S -> T2，那么我们当然可以将一个 S 传递给它，并期望同时得到一个 T1 和一个 T2。

The power of intersection types is illustrated by the fact that, in a call-by-name variant of the simply typed lambda-calculus with subtyping and intersections, the set of untyped lambda-terms that can be assigned types is exactly the set of normalizing terms—i.e., a term is typable iff its evaluation terminates. This immediately implies that the type reconstruction problem (see Chapter 22) for calculi with intersections is undecidable.

交叉类型的威力体现在这样一个事实：在带有子类型和交叉的简单类型 lambda 演算的按名称求值变体中，可以被赋予类型的无类型 lambda 项的集合恰好是归一化项的集合——也就是说，一个项可类型化当且仅当其求值终止。这立即意味着，带有交叉的演算的类型重建问题（参见第 22 章）是不可判定的。

More pragmatically, the interest of intersection types is that they support a form of finitary overloading. For example, we might assign the type (Nat -> Nat) /\ (Float -> Float) to an addition operator that can be used on both natural numbers and floats (using tag bits in the runtime representation of its arguments, for example, to select the correct instruction).

更实际地说，交叉类型的兴趣在于它们支持一种有限重载形式。例如，我们可以将类型 (Nat -> Nat) /\ (Float -> Float) 赋予一个加法运算符，该运算符可用于自然数和浮点数（例如，使用参数的运行时表示中的标记位来选择正确的指令）。

Unfortunately, the power of intersection types raises some difficult pragmatic issues for language designers. So far, only one full-scale language, Forsythe (Reynolds, 1988), has included intersections in their most general form. A restricted form known as refinement types may prove more manageable (Freeman and Pfenning, 1991; Pfenning, 1993b; Davies, 1997).

不幸的是，交叉类型的威力给语言设计者带来了一些棘手的实际问题。到目前为止，只有一种全功能语言 Forsythe (Reynolds, 1988) 以最一般的形式包含了交叉类型。一种称为细化类型的受限形式可能更易于管理 (Freeman 和 Pfenning, 1991；Pfenning, 1993b；Davies, 1997)。

The dual notion of union types T1 ∨ T2 also turns out to be quite useful. Unlike sum and variant types (which, confusingly, are sometimes also called “unions”), T1 ∨ T2 denotes the ordinary union of the set of values belonging to T1 and the set of values belonging to T2, with no added tag to identify the origin of a given element. Thus, Nat ∨ Nat is actually just another name for Nat.

联合类型 T1 ∨ T2 的对偶概念也证明非常有用。与和类型和变体类型（令人困惑的是，有时也被称为“联合”）不同，T1 ∨ T2 表示属于 T1 的值集合和属于 T2 的值集合的普通并集，没有添加标记来识别给定元素的来源。因此，Nat ∨ Nat 实际上只是 Nat 的另一个名称。

Non-disjoint union types have long played an important role in program analysis (Palsberg and Pavlopoulou, 1998), but have featured in few programming languages (notably Algol 68; cf. van Wijngaarden et al., 1975); recently, though, they are increasingly being applied in the context of type systems for processing of “semistructured” database formats such as XML (Buneman and Pierce, 1998; Hosoya, Vouillon, and Pierce, 2001).

非不相交联合类型长期以来在程序分析中发挥着重要作用 (Palsberg 和 Pavlopoulou, 1998)，但在少数编程语言中出现（尤其是 Algol 68；参见 van Wijngaarden 等人, 1975）；不过，最近它们越来越多地应用于处理“半结构化”数据库格式（如 XML）的类型系统中 (Buneman 和 Pierce, 1998；Hosoya、Vouillon 和 Pierce, 2001)。

The main formal difference between disjoint and non-disjoint union types is the latter lack any kind of case construct: if we know only that a value v has type T1 ∨ T2, then the only operations we can safely perform on v are ones that make sense for both T1 and T2. (For example, if T1 and T2 are records, it makes sense to project v on their common fields.) The untagged union type in C is a source of type safety violations precisely because it ignores this restriction, allowing any operation on an element of T1 ∨ T2 that makes sense for either T1 or T2.

不相交和非不相交联合类型之间的主要正式区别在于，后者缺乏任何类型的 case 构造：如果我们只知道值 v 具有类型 T1 ∨ T2，那么我们可以安全地对 v 执行的唯一操作是那些对 T1 和 T2 都有意义的操作。（例如，如果 T1 和 T2 是记录，那么将 v 投影到它们的公共字段上是有意义的。）C 中的无标记联合类型之所以成为类型安全违规的根源，正是因为它忽略了这一限制，允许对 T1 ∨ T2 的元素执行任何对 T1 或 T2 有意义的操作。

## 15.8 Notes

## 15.8 注释

The idea of subtyping in programming languages goes back to the 1960s, in Simula (Birtwistle, Dahl, Myhrhaug, and Nygaard, 1979) and its relatives. The first formal treatments are due to Reynolds (1980) and Cardelli (1984).

编程语言中子类型的概念可以追溯到 20 世纪 60 年代的 Simula (Birtwistle、Dahl、Myhrhaug 和 Nygaard, 1979) 及其相关语言。第一个正式处理由 Reynolds (1980) 和 Cardelli (1984) 提出。

The typing and—especially—subtyping rules dealing with records are somewhat heavier than most of the other rules we have seen, involving either variable numbers of premises (one for each field) or additional mechanisms like permutations on the indices of fields. There are many other ways of writing these rules, but all either suffer from similar complexity or else avoid it by introducing informal conventions (e.g., ellipsis: “τ1 : τ1 ... τn : τn”). Frustration with this state of affairs led Cardelli and Mitchell to develop their calculus of Operations on Records (1991), in which the macro operation of creating a multi-field record is broken down into a basic empty record value plus an operation for adding a single field at a time. Additional operations such as in-place field update and record concatenation (Harper and Pierce, 1991) can also be considered in this setting. The typing rules for these operations become rather subtle, especially in the presence of parametric polymorphism, so most language designers prefer to stick with ordinary records. Nevertheless, Cardelli and Mitchell's system remains an important conceptual landmark. An alternative treatment of records based on row-variable polymorphism has been developed by Wand (1987, 1988, 1989b), Rémy (1990, 1989, 1992), and others, and forms the basis for the object-oriented features of OCaml (Rémy and Vouillon, 1998; Vouillon, 2000).

处理记录的类型和——尤其是——子类型规则比我们看到的大多数其他规则要复杂一些，涉及可变数量的前提（每个字段一个）或额外的机制，例如对字段索引进行置换。编写这些规则有许多其他方法，但所有方法要么遭受类似的复杂性，要么通过引入非正式约定（例如，省略号：“τ1 : τ1 ... τn : τn”）来避免它。对这种状况的沮丧促使 Cardelli 和 Mitchell 开发了他们关于记录操作的演算 (1991)，其中创建多字段记录的宏操作被分解为一个基本空记录值加上一次添加单个字段的操作。在这个环境中，还可以考虑诸如原地字段更新和记录连接 (Harper 和 Pierce, 1991) 等附加操作。这些操作的类型规则变得相当微妙，尤其是在存在参数多态的情况下，因此大多数语言设计者更愿意坚持使用普通记录。尽管如此，Cardelli 和 Mitchell 的系统仍然是一个重要的概念里程碑。基于行变量多态的记录替代处理由 Wand (1987, 1988, 1989b)、Rémy (1990, 1989, 1992) 等人开发，并构成了 OCaml 面向对象特性的基础 (Rémy 和 Vouillon, 1998; Vouillon, 2000)。

> The fundamental problem addressed by a type theory is to insure that programs have meaning. The fundamental problem caused by a type theory is that meaningful programs may not have meanings ascribed to them. The quest for richer type systems results from this tension. —Mark Manasse

> 类型理论解决的根本问题是确保程序有意义。类型理论引起的根本问题是，有意义的程序可能没有被赋予意义。对更丰富类型系统的追求源于这种张力。——Mark Manasse

## 16 Metatheory of Subtyping

## 16 子类型的元理论

The definition in the previous chapter of the simply typed lambda-calculus with subtyping is not immediately suitable for implementation. Unlike the other calculi we have seen, the rules of this system are not syntax-directed—they cannot just be “read from bottom to top” to yield a typechecking algorithm. The main culprits are the rules of subsumption (T-Sub) in the typing relation and transitivity (S-TRANS) in the subtype relation.

上一章中带有子类型的简单类型 lambda 演算的定义不直接适合实现。与我们看到的其他演算不同，该系统的规则不是语法导向的——它们不能仅仅“从下往上读”来产生类型检查算法。主要的罪魁祸首是类型关系中的子sumption 规则（T-Sub）和子类型关系中的传递性（S-TRANS）。

The reason T-Sub is problematic is that the term in its conclusion is specified as a bare metavariable t:

T-Sub 之所以有问题是因为其结论中的项被指定为一个裸元变量 t：

![](img/98337557cb307c5c7d8819675d41a501_232_0.png)

Every other typing rule specifies a term of some specific form—T-App applies only to lambda-abstractions, T-Var only to variables, etc.—while T-Sub can be applied to *any* kind of term. This means that, if we are given a term t whose type we are trying to calculate, it will always be possible to apply either T-Sub or the other rule whose conclusion matches the shape of t.

其他每个类型规则都指定某种特定形式的项——T-App 仅适用于 lambda 抽象，T-Var 仅适用于变量，等等——而 T-Sub 可以应用于 *任何* 种类的项。这意味着，如果我们得到一个正在尝试计算其类型的项 t，那么总是可以应用 T-Sub 或其他结论与 t 的形状匹配的规则。

S-TRANS is problematic for the same reason—its conclusion overlaps with the conclusions of all the other rules.

S-TRANS 出现问题的原因相同——它的结论与所有其他规则的结论重叠。

![](img/98337557cb307c5c7d8819675d41a501_232_1.png)

Since S and T are bare metavariables, we can potentially use S-TRANS as the final rule in a derivation of any subtyping statement. Thus, a naive “bottom to top” implementation of the subtyping rules would never know whether to try using this rule or whether to try another rule whose more specific conclusion also matches the two types whose membership in the subtype relation we are trying to check.

由于 S 和 T 是裸元变量，我们可能将 S-TRANS 用作任何子类型语句推导中的最后一条规则。因此，子类型规则的天真“从下往上”实现永远不知道是应该尝试使用这条规则，还是应该尝试另一条其更具体的结论也与我们试图检查其是否属于子类型关系的两个类型匹配的规则。

The calculus studied in this chapter is the simply typed lambda-calculus with subtyping (Figure 15-1 and records (15-3). The corresponding OCaml implementation is rcdsub, §16.3 also deals with booleans and conditionals (8-1); the OCaml implementation for this section is joinsub. §16.4 extends the discussions to Bot; the corresponding implementation is bot.

本章研究的演算是带有子类型的简单类型 lambda 演算（图 15-1 和记录 (15-3)。相应的 OCaml 实现是 rcdsub，§16.3 还涉及布尔值和条件语句 (8-1)；本节的 OCaml 实现是 joinsub。§16.4 将讨论扩展到 Bot；相应的实现是 bot。

There is one other problem with S-TRANS. Both of its premises mention the metavariable U, which does not appear in the conclusion. If we read the rule naively from bottom to top, it says that we guess a type U and then attempt to show that S <: U and U <: T. Since there are an infinite number of Us that we could guess, this strategy has little hope of success.

S-TRANS 还有一个问题。它的两个前提都提到了元变量 U，而 U 不出现在结论中。如果我们天真地从下往上读这条规则，它说我们猜测一个类型 U，然后尝试证明 S <: U 和 U <: T。由于我们可以猜测无限多个 U，这种策略几乎没有成功的希望。

The S-REFL rule also overlaps the conclusions of the other subtyping rules. This is less severe than the problem with T-SUB and S-TRANS: the reflexivity rule has no premises, so if it matches a subtyping statement we are trying to prove, we can succeed immediately. Still, it is another reason why the rules are not syntax directed.

S-REFL 规则也与其他子类型规则的结论重叠。这比 T-SUB 和 S-TRANS 的问题要不那么严重：自反性规则没有前提，所以如果它与我们试图证明的子类型语句匹配，我们可以立即成功。尽管如此，这也是规则不是语法导向的另一个原因。

The solution to all of these problems is to replace the ordinary (or declarative) subtyping and typing relations by two new relations, called the algorithmic subtyping and algorithmic typing relations, whose sets of inference rules are syntax directed. We then justify this switch by showing that the original subtyping and typing relations actually coincide with the algorithmic presentations: the statement S <: T is derivable from the algorithmic subtyping rules iff it is derivable from the declarative rules, and a term is typable by the algorithmic typing rules iff it is typable under the declarative rules.

解决所有这些问题的方法是用两个新关系替换普通（或声明式）子类型和类型关系，称为算法子类型和算法类型关系，它们的推理规则集是语法导向的。然后我们通过证明原始子类型和类型关系实际上与算法表示重合来证明这种转换的合理性：语句 S <: T 可从算法子类型规则推导出来，当且仅当它可从声明式规则推导出来；一个项可由算法类型规则类型化，当且仅当它可在声明式规则下类型化。

We develop the algorithmic subtype relation in §16.1 and the algorithmic typing relation in §16.2. §16.3 addresses the special typechecking problems of multi-branch constructs like if ... then ... else, which require additional structure (the existence of least upper bounds, or joins, in the subtype relation). §16.4 considers the minimal upper bounds.

我们在 §16.1 中发展算法子类型关系，在 §16.2 中发展算法类型关系。§16.3 解决类似 if ... then ... else 的多分支构造的特殊类型检查问题，这需要额外的结构（子类型关系中最小上界或连接的存在）。§16.4 考虑极小上界。

### 16.1 Algorithmic Subtyping

### 16.1 算法子类型

A crucial element of any implementation of a language with subtyping is an algorithm for checking whether one type is a subtype of another. This subtype checker will be called by the typechecker when, for example, it encounters an application t1 t2 where t1 has type T -> U and t2 has type T. Its function is to decide whether the statement S <: T is derivable from the subtyping rules in Figures 15-1 and 15-3. It accomplishes this by checking whether (S,T) belongs to another relation, written -> S <: T ("T is algorithmically a subtype of T"), which is defined in such a way that membership can be decided simply by following the structure of the types, and which contains the same pairs of types as the ordinary subtype relation. The significant difference between the declarative and algorithmic relations is that the algorithmic relation drops the S-TRANS and S-REFL rules.

任何带有子类型的语言实现中一个关键的元素是检查一个类型是否是另一个子类型的算法。当类型检查器遇到例如应用 t1 t2（其中 t1 具有类型 T -> U，t2 具有类型 T）时，将调用这个子类型检查器。它的功能是决定语句 S <: T 是否可从图 15-1 和 15-3 中的子类型规则推导出来。它通过检查 (S,T) 是否属于另一个关系来完成这一点，该关系写作 -> S <: T（“T 是算法子类型的 T”），其定义方式使得成员资格可以仅通过遵循类型的结构来决定，并且它包含与普通子类型关系相同的类型对。声明式关系和算法关系之间的显著区别在于，算法关系删除了 S-TRANS 和 S-REFL 规则。

To begin with, we need to reorganize the declarative system a little. As we saw on page 184, we need to use transitivity to "paste together" subtyping

首先，我们需要稍微重新组织一下声明式系统。如我们在第 184 页所见，我们需要使用传递性来“粘合”子类型

