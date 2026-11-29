

前三种情况与本章前面见过的情况类似。标签 \(\tau\) 表示由通信产生的 _内部_ 动作。\(\bar{a}x\) 表示输出动作，\(a(x)\) 表示输入动作。第四个标签 \(\bar{a}\nu x\) 是所谓的 _绑定输出_，它描述名称 \(x\) 是一个被发送到作用域之外的绑定名称。

我们可以按如下方式定义标签的绑定名称和自由名称：

```
bn(\(\tau\)) = \(\emptyset\)
bn(\(\bar{a}x\)) = \(\emptyset\)
bn(\(a(x)\)) = \(\{x\}\)
bn(\(\bar{a}\nu x\)) = \(\{x\}\)
```

and

```
fn(\(\tau\)) = \(\emptyset\)
fn(\(\bar{a}x\)) = \(\{a, x\}\)
fn(\(a(x)\)) = \(\{a\}\)
fn(\(\bar{a}\nu x\)) = \(\{a\}\)
```

定义标记过渡关系的规则如表 8.8 所示。有些规则需要进一步解释。规则 [STR_LAB] 在精神上与归约语义的对应规则相似；在这里，我们用它来说明结构相同的进程具有相同的能力。规则 [PREFIX_LAB] 告诉我们标签是如何产生的。

在规则 [PAR_LAB] 中，我们看到一个有趣的边界条件，即 \(\text{bn}(\alpha) \cap \text{fn}(Q) = \emptyset\)。这是必要的，因为否则我们可能会引入名称冲突。一个说明这一点的简单示例是

```
\(a(x).\bar{x}e.\mathbf{0} \mid x(z).\mathbf{0}\)。
```

我们有 \(a(x).\bar{x}e.\mathbf{0} \xrightarrow{a(x)} \bar{x}e.\mathbf{0}\)。如果我们允许标记过渡

```
\(a(x).\bar{x}e.\mathbf{0} \mid x(z).\mathbf{0} \xrightarrow{a(x)} \bar{x}e.\mathbf{0} \mid x(z).\mathbf{0}\)，
```

我们现在就可以在名称 \(x\) 上进行通信了 - 但是 \(a(x).\bar{x}e.\mathbf{0}\) 中的 \(x\) 是一个绑定名称，因此必须与 \(x(z).\mathbf{0}\) 中的自由名称 \(x\) 不同。

在规则 [RES_LAB] 中，我们看到受限名称 \(x\) 是局部的。每当我们想要描述作用域挤出时，诀窍是将此规则与 [COMM_LAB] 和 [STR_LAB] 一起使用。下面是一个小示例。考虑形式的进程

| 规则 | 推导 |
| :--- | :--- |
| [STR_LAB] | \( P_1 \equiv Q_1, Q_1 \xrightarrow{\alpha} Q'_1, Q'_1 \equiv P'_1 \)<br>\( P_1 \xrightarrow{\alpha} P'_1 \) |
| [PREFIX_LAB] | \( \alpha.P \xrightarrow{\alpha} P \) |
| [MATCH_LAB] | \( P \xrightarrow{\alpha} P' \)<br>如果 \( x=x \) 则 \( P \xrightarrow{\alpha} P' \) |
| [MISMATCH_LAB] | \( P \xrightarrow{\alpha} P' \)<br>如果 \( x \neq y \) 则 \( P \xrightarrow{\alpha} P' \) |
| [PAR_LAB] | \( P \xrightarrow{\alpha} P' \)<br>\( P \mid Q \xrightarrow{\alpha} P' \mid Q \)<br>如果 \( \text{bn}(\alpha) \cap \text{fn}(Q) = \emptyset \) |
| [COMM_LAB] | \( P \xrightarrow{\bar{u}\langle x \rangle} P', Q \xrightarrow{u(x)} Q' \)<br>\( P \mid Q \xrightarrow{\tau} P\{u/x\} \mid Q \) |
| [RES_LAB] | \( P \xrightarrow{\alpha} P', x \notin \alpha \)<br>\( (\nu x)P \xrightarrow{\alpha} (\nu x)P' \) |

表 8.8 \(\pi\)-演算的标记语义规则

\(a(x).P \mid (\nu u)\bar{u}u.Q,\)

其中 \(P\) 和 \(Q\) 是任意进程，并且我们假设 \(u \notin \text{fn}(P)\)。在此，根据 [COMM_LAB] 我们有

\(a(x).P \mid \bar{u}u.Q \xrightarrow{\tau} P\{u/x\} \mid Q,\)

并且根据 [RES_LAB] 我们看到

\((\nu u)(a(x).P \mid \bar{u}u.Q) \xrightarrow{\tau} (\nu u)(P\{u/x\} \mid Q).\)

根据 [STR_LAB] 我们现在得到，因为 \((\nu u)(a(x).P \mid \bar{u}u.Q) \equiv a(x).P \mid (\nu u)(\bar{u}u.Q)\)，即

\(a(x).P \mid (\nu u)(\bar{u}u.Q) \xrightarrow{\tau} (\nu u)(P\{u/x\} \mid Q),\)

其中 \(u\) 的作用域在 \(\tau\)-过渡后现已扩展。

### 将两种语义关联起来

在本文前面，我们已经见过等价语义的示例。在这里，我们期望归约语义描述与 τ-标记过渡相同的通信。确实，情况正是如此。可以证明以下定理。

**定理 8.16** *对于任意进程 P，P → P' 当且仅当 P \xrightarrow{\tau} P'.*

**问题 8.17** 证明这一等价性结果。证明涉及分别证明两个含义，并使用两种语义的过渡规则进行归纳。

关于 π-演算有大量研究，本节仅能浅尝辄止。我们将希望进一步阅读的读者引向两本关于 π-演算的优秀著作：Milner 关于进程演算（特别是 π-演算）的入门著作（Milner, 1999）；以及 Sangiorgi 和 Walker (2001)，该书详细介绍了 π-演算基本理论的许多方面，例如行为等价（包括双模拟等价的版本）和类型系统。

## 结构化声明

在本章中，我们对结构化声明进行了一般性处理。这使我们能够说明 C 类语言中的结构体和面向对象语言中的对象等语言构造。

在第 9.2 节中，我们描述了 Bur¹ 的大步语义。然后，在第 9.3 节中，我们考虑 Coat，一种带有类和动态生成对象的小型面向对象语言。

### 9.1 记录

在本章中，我们将使用术语 record 来表示结构化声明。我们将允许记录内部包含记录声明。此外，记录可以同时包含变量和过程；这与 C 和 Pascal 等语言形成对比，后者仅允许在结构化声明中声明变量。通过允许过程声明作为记录的一部分，我们现在可以将记录视为对象。变量则对应对象的局部变量，过程对应对象方法。后来，在第 9.3 节中，我们将扩展这种理解，以便我们可以谈论作为类的动态生成实例的对象。

在图 9.1 中，我们看到一个带有嵌套记录声明的程序示例。该程序由一个块组成，该块包含一个记录 r1，其中包含变量 x、过程 p 和记录 r2 的声明。记录 r2 包含两个变量 y 和 z 的声明。在执行声明后，调用 r1 中的过程 p，并执行一个变量赋值，修改 r1 中的 x，另一个赋值通过添加 r1 中 x 的值然后再添加 30 来修改 r2 中的变量 y。

¹ 使用记录的 Bip。

```
begin
  record r1 =
    var x := 4;
    proc p is x := x +4;
    record r2 =
      var y := 5;
      var z := 3
    end;
  end;
call r1.p;
r1.r2.y := r1.r2.y + r1.x + 30
end
```

图 9.1 带有嵌套记录声明的程序

### 9.2 语言 Bur

Bur 是带有记录声明和允许引用记录组件的构造的 Bip 扩展。

### 9.2.1 Bur 的抽象语法

Bur 的语法范畴包括 Bip 的语法范畴以及以下重要补充：

- 记录声明的 DecR 范畴
- 记录声明的 Rnames 范畴
- 广义变量的 Gvar 范畴
- 广义过程名称的 Gpnames 范畴。

我们令 $D_R$ 范围覆盖 DecR，并令 $r_1, r_2, ...$ 范围覆盖 Rnames。此外，我们令 $X$ 范围覆盖 Gvar。广义变量 $r_1.r_2 ... r_n.x$ 是由记录名称序列 $r_1.r_2 ... r_n$ 后跟变量名 $x$ 组成的序列。广义变量 $r_1.r_2 ... r_n.x$ 指的是在记录 $r_{n-2}$ 中出现的记录 $r_{n-1}$ 中出现的记录 $r_n$ 中找到的变量 $x$。同样，我们引入广义过程名称 $r_1.r_2 ... r_n.p$ 并令 $P$ 范围覆盖 Gpnames。

Bur 的构造规则如下所示；请注意，广义变量可以出现在算术表达式中。

```
X ::= r | r.X
P ::= p | r.P
a ::= n | X | a1 + a2 | a1 * a2 | a1 - a2 | (a1)
b ::= a1 = a2 | a1 > a2 | ¬b1 | b1 ∧ b2
S ::= X := a | skip | S1; S2 | if b then S1 else S2
    | while b do S | begin Dv Dp Dr S end | call P
Dv ::= var x := a; Dv | ε
Dp ::= proc p is S; Dp | ε
Dr ::= record r = Dv Dp Dr end; Dr | ε
```

### 9.2.2 环境

根据环境-存储模型，变量的值存储在与该变量关联的位置中。与以前一样，我们因此令

```
EnvV = Var ∪ {next} ↦ Loc
```

和

```
Sto = Loc ↦ Z.
```

由于我们现在还可以声明记录，因此还需要跟踪记录绑定。为此，我们使用记录环境。记录环境的集合称为 EnvR。

给定记录名称 r 时，记录环境必须保存记录 r 内绑定的变量、过程和记录的信息。因此，记录环境集合 EnvR 的适当定义是

```
EnvR = Rnames ↦ EnvV × EnvP × EnvR.
```

请注意，此定义是递归的（EnvP 的定义也将是如此）。

我们假设静态作用域规则，出于此原因，每个过程名称 p 必须能够检索在声明 p 时已知的变量、过程和记录。因此，EnvP 的适当定义是

```
EnvP = Pnames ↦ EnvV × EnvP × EnvR.
```

