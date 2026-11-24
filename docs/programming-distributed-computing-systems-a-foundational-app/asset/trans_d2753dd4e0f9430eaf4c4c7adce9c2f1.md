

方法实际上被执行。创建一个新的 actor 需要其行为，并返回新创建的 actor 的名称。在 AMST 中，行为是 \(\lambda\) 演算抽象，而在 SALSA 中，行为是静态定义的类的名称。最后，在 AMST 中，一个 actor 通过执行 \(ready(e)\) 变得准备好以新行为 \(e\) 接收新消息。在 SALSA 中，内部状态直接建模为内部变量，这些变量可以被重新赋予新值，并在消息接收之间持续存在。从方法返回隐式地使 actor 准备好接收新消息。

图 9.4 指定了原子、行为名称、变量及其他辅助域的部分语法：原语运算符、actor 名称、令牌、通用 actor 名称和位置、消息名称以及消息属性名称。SALSA 使用与 Java 相同的原语名称：布尔值、字符，以及不同的数值类型（byte、short、int、long、float、double）和数组。SALSA 还支持 Java 对原语类型的操作及其标准类库。对于标准 I/O 流交互，SALSA 提供名为 standardOutput、standardInput 和 standardError 的特殊 actor。SALSA actor 可以接收 migrate 消息以在位置之间移动。消息还可以具有用于同步和协调的属性。

| 语法 | 描述 |
|---|---|
| \(\mathcal{A}_v = \{ \text{null} \}\) | 空 |
| \(\mathcal{A}_b = \{ \text{true, false} \}\) | 布尔值 |
| \(\mathcal{A}_i = \{ ..., -2, -1, 0, 1, 2, ... \}\) | 整数 |
| \(\mathcal{A} ::= \mathcal{A}_v \mid \mathcal{A}_b \mid \mathcal{A}_i \mid ...\) | 原子 |
| \(\mathcal{B}_p = \{ \text{void, boolean, int, char, ...} \}\) | 原语类型 |
| \(\mathcal{B}_j = \{ \text{Object, Integer, String, ...} \}\) | Java 类名 |
| \(\mathcal{B}_u = \{ A, B, C, ... \}\) | 用户定义的行为 |
| \(\mathcal{B} ::= \mathcal{B}_p \mid \mathcal{B}_j \mid \mathcal{B}_u\) | 行为名称 |
| \(\mathcal{X}_k = \{ \text{self, token, this, super, standardOutput, ...} \}\) | 关键字 |
| \(\mathcal{X}_u = \{ x, y, z, ... \}\) | 用户定义的变量 |
| \(\mathcal{X} ::= \mathcal{X}_k \mid \mathcal{X}_u\) | 变量 |
| \(\mathcal{F} = \{ +, -, *, ==, >, ... \}\) | 原语运算符 |
| \(\mathcal{D} = \{ a, b, c, ... \}\) | Actor 名称 |
| \(\mathcal{T} = \{ t, f_0, f_1, ... \}\) | 令牌 |
| \(\mathcal{U} = \{ u, u_0, u_1, ... \}\) | 通用 actor 名称 |
| \(\mathcal{L} = \{ s, s_0, s_1, ... \}\) | 通用 actor 位置 |
| \(\mathcal{M} = \{ \text{migrate, m, n, o, ...} \}\) | 消息名称 |
| \(\mathcal{M}_p = \{ \text{waitfor, priority, ...} \}\) | 消息属性 |

图 9.4 SALSA 编程语言语法（1/2）：原子、行为名称、变量和辅助域。

图 9.5 指定了 SALSA 的核心语言语法。值包括原子、变量、actor 名称、令牌、通用 actor 名称和位置。假设这些集合两两不相交；即，

\(\forall S_1, S_2 \in \{A, X, D, T, U, L\} : S_1 \neq S_2 \implies S_1 \cap S_2 = 0\)

表达式可以是值、函数应用（包括前缀、中缀和优先级运算符）、内部对象字段或方法访问、actor 创建或名称解引用。语句包括带有可选初始化的局部变量声明（\(S_d\)）、语句块、赋值、消息发送语句、条件语句、循环和返回语句。程序由一个行为名称（用于创建新实例）和一个主体组成，主体包括状态变量声明、构造函数和消息处理程序。

消息发送语句是带有可选延续的注解纯消息发送语句（\(S_m[S_c]\)）。注解包括在消息处理后发送同步令牌，以及消息属性。纯消息发送语句（\(S_p\)）是单个异步消息发送或 join 块。延续（\(S_c\)）可以是一等延续或令牌传递延续。例如，token t = a <- m(); 表示消息 m 异步发送到 actor a，当消息被传递且处理器 m 实际执行时，返回值将作为令牌 t 可用。join 块指定任何关联的延续应等待 join 块中的所有消息都已执行。例如，join { a1 <- m1(); a2 <- m2(); } @ a <- m(); 将消息 m1 和 m2 并发发送到 actor a1 和 a2，但消息 m 到 actor a 仅在 m1 和 m2 都已接收和处理后才会被接收。这个 join 语句是异步的：在 join 块内部发送消息后，执行立即继续到下一条语句。令牌传递延续是因果连接的异步消息发送语句的链式序列；例如，a1 <- m1() @ a2 <- m2(token); 表示消息 m2 仅在消息 m1 由 actor a1 处理后才会发送到 actor a2；实际上，传递给 m2 的参数是证明 m1 已完成执行的令牌；它被设置为 m1 的返回值。最后，一等延续允许 actor 的消息处理程序将返回值的责任委托给另一个 actor。例如，b <- m2() @ currentContinuation; 在 actor a 的 m1 消息处理程序中执行，意味着 m1 的返回值将由 b 的 m2 消息处理程序生成，该处理程序应与 m1 具有兼容的返回类型。

```
V ::= A | X | D | T | U | L
Values
```

```
E ::= V
| F(E,...,E) Function application
| E F E Infix
| (E) Precedence
| E.X Object field access
| E.M(E,...,E) Object method access
| new B(E,...,E) at ( U, L ) Actor creation
| reference U Reference from UAN
Expressions
```

```
Sd ::= B X [= E ]
Variable declaration
```

```
Sp ::= E <- M(E,...,E) Single msg send
| join ( S1;...;S ) Join block
```

```
Sm ::= [token T =] Setting token
Sp [:Mp(E,...,E) :...:Mp(E,...,E)] Msg properties
Message Send
```

```
Sc ::= @ currentContinuation 1st-class continuation
| @ Sm[Sc] Token-passing continuation
Continuation
```

```
S ::= Sd Statements
| ( S1;...;S ) Sequencing
| [E,X = E] Variable assignment
| Sm[Sc] Message sending
| if ( E ) S else S Conditional execution
| while ( E ) S While loop
| for ( [Si][Ei][Si] ) S For loop
| return [E]; Message end
```

```
H ::= B M(B X,...,B X) { S1;...;S }
Message handlers
```

```
C ::= B(B X ...B X) { S1;...;S }
Constructors
```

```
P ::= behavior B{Sgi;...;Sgi; C ...C H ...H }
Programs
```

图 9.5 SALSA 编程语言语法（2/2）：值、表达式、语句、消息处理程序、构造函数和程序。

考虑第 4.1 节中的 AMST 计时器示例：

```
ticker = rec(λb.λt.λm.seq(send(t,nil),ready(b(t)(n + 1)))).
```

我们可以用 SALSA 这样编写：

```
behavior Ticker{
  int n;
  Ticker(int n){
    this.n = n;
  }
  void tick(){
    n++;
    self<-tick();
  }
}
```

Ticker 行为具有一个状态变量 n；一个构造函数，遵循 Java 约定，使用与行为相同的名称；以及一个消息处理程序 tick，它更改 actor 的内部状态并向自身发送消息以继续计时。请注意，我们不需要显式保留 actor 的自身名称，因为关键字 self 表示它。实际上，当消息没有显式接收者时，它会发送到 self。因此，self<-tick(); 和简单的 tick(); 是等价的。还请注意，我们可以使用 this 关键字来引用 actor 的状态变量，而不是可能具有相同名称的构造函数/方法形式参数。

在 AMST 中，它的创建和启动如下：

```
letrec t = new(ticker(0)) in send(t,nil).
```

SALSA 中的等效代码如下：

```
Ticker ticker = new Ticker(0);
ticker <- tick();
```

## 9.1.2 分布式和移动系统编程

SALSA 并发程序可以直接用于分布式和移动系统编程。SALSA 的运行时系统由名称服务和剧院组成，剧院是扩展了 actor 创建、迁移和通信服务的 Java 虚拟机。SALSA 的 actor 可以被分配通用 actor 名称（UAN）。UAN 是用作唯一标识符的字符串，以便通过命名服务实现与通用 actor 的位置独立通信。例如，日历 actor 可以编写如下：

