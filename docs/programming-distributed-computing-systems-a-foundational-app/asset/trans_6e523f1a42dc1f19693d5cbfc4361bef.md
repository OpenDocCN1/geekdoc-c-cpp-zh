

```
\xrightarrow{\text{snd}} \alpha_1[\text{Ticker}(0)]_a \parallel \{(a \leftarrow \text{tick}())\} \parallel \beta \quad (9.1)
\xrightarrow{\text{rcv}}
\alpha_1[\{\text{Ticker}(n+1): \text{self-tick}(); \text{return null};\}(0,a)/(n,\text{self})\}]_a \parallel \emptyset \parallel \beta
= \alpha_1[\text{Ticker}(0+1): \text{a-tick}(); \text{return null};]_a \parallel \emptyset \parallel \beta
\xrightarrow{\text{seq}} \alpha_1[\text{Ticker}(1): \text{a-tick}(); \text{return null};]_a \parallel \emptyset \parallel \beta
= \alpha_1[\text{R}_2 \triangleright \text{a-tick}(); \blacktriangleleft]_a \parallel \emptyset \parallel \beta
\xrightarrow{\text{snd}} \xrightarrow{\text{seq}} \xrightarrow{\text{rcv}} \alpha_1[\text{Ticker}(1)]_a \parallel \{(a \leftarrow \text{tick}())\} \parallel \beta
\vdots
```

最初，我们有一个包含actor \(a_0\)（行为为\(B_0\)）的配置，它将创建初始状态为0的ticker，并向其发送一条\(\text{tick}()\)消息。我们假设配置中没有更多的actor，网络中也没有消息。actor \(a_0\)的actor表达式可以分解为一个包含redex的归约上下文\(\text{R}_0$，如第9.2.3.2节所述。redex表示下一个可归约表达式，在此例中为\(\text{new Ticker}(0)\)，它将启用标记为\(\text{new}\)的转换，该转换创建一个新actor。\(\text{new}\)转换后的配置包含两个actor：\(a_0\)和\(a\)，其中\(a\)是一个新创建的、行为为\(\text{Ticker}(0)\)的actor。\(a_0\)的新actor表达式可以分解为一个包含redex \(\text{a} \leftarrow \text{tick}()\)的归约上下文\(\text{R}_1\)，它启用标记为\(\text{snd}\)的转换。\(\text{snd}\)转换后，我们得到一个配置，其网络组件包含消息\((a \leftarrow \text{tick}())\)。这个配置包含一个准备好接收消息、行为为\(\text{Ticker}(0)\)的actor \(a\)，以及网络中的一条消息\((a \leftarrow \text{tick}())\)，它们启用了标记为\(\text{rcv}\)的转换。\(\text{rcv}\)转换会查找行为表\(\beta\)，为\(\text{tick}()\)寻找消息处理程序，并使用消息处理程序体（我们可以在图9.7中看到它）作为消息接收后的actor表达式。此消息接收将对actor内部状态的引用替换为当前actor的状态，由替换\((0/n)\)表示；将形式参数替换为实际参数（在此例中，\(\text{tick}()\)消息没有参数）；并将关键字\(\text{self}\)替换为actor的名称，由替换\((a/\text{self})\)表示。\(\text{rcv}\)转换类似于\(\lambda\)演算中的\(\beta\)归约，其方式与第4章介绍的AMST actor语言相似。一个顺序计算步骤建模了从\((n+1)/0/n\)到1的状态变化。消息接收后，表示ticker actor \(a\)行为的actor表达式可以分解为一个包含redex \(\text{a} \leftarrow \text{tick}()\)的归约上下文\(\text{R}_2\)，它启用了\(\text{snd}\)转换规则。\(\text{snd}\)转换后的actor配置在经历一个顺序转换（\(\text{seq}\)）和一个消息结束转换（ret）后，可以演变为一个包含准备就绪、内部状态为1的ticker以及带有消息\((a \Leftarrow \text{tick}())\)的网络的配置。最终的actor配置与配置9.1形式相同，这允许计算无限期地进行下去。

## 9.2.1.3 令牌和部分消息

我们将扩展（完整）消息的语法以表示_部分_消息和同步令牌。部分消息语法

```
\( ((t_0, \dots, t_n) : a \Leftarrow m(v) \wedge t^i) \)
```

表示令牌\(t_0\)到\(t_n\)以及\(\bar{v}\)中的任何令牌必须在消息\(m(\bar{v})\)被视为完整并可由actor \(a\)处理之前被_解析_（即，转换为非令牌值）。此外，它表示在处理消息\(m\)时，令牌\(t\)应在网络中的任何其他部分消息中被消息处理程序\(m\)的返回值所替换。

让我们考虑以下FS代码，其中消息\(m_2\)在actor \(a_1\)处理消息\(m_1\)之前不能由actor \(a_2\)处理：

```
token t1 = a1 <- m1() ;
token t2 = a2 <- m2(t1) ;
```

及其计算：

```
\(\alpha, [\mathsf{R}_0] \triangleright \mathsf{token} \, t_1 = \mathsf{a}_1 \Leftarrow \mathsf{m}_1() ; \mathsf{token} \, t_2 = \mathsf{a}_2 \Leftarrow \mathsf{m}_2(\mathsf{t}_1) ; \triangleright \mathsf{L}_0 \| \emptyset\)
\( = \alpha, [\mathsf{R}_1] \triangleright \mathsf{token} \, t_1 = \mathsf{a}_1 \Leftarrow \mathsf{m}_1() ; \triangleright \mathsf{L}_0 \| \emptyset \)
\( \xrightarrow{[\mathsf{snd}]} \alpha, [\mathsf{R}_1] \triangleright \mathsf{null} \triangleright \mathsf{L}_0 \| \{ (() : \mathsf{a}_1 \Leftarrow \mathsf{m}_1() \wedge t^i) \} \)
\( \xrightarrow{[\mathsf{seq}]} \alpha, [\mathsf{R}_2] \triangleright \mathsf{token} \, t_2 = \mathsf{a}_2 \Leftarrow \mathsf{m}_2(\mathsf{t}_1) ; \triangleright \mathsf{L}_0 \| \{ (() : \mathsf{a}_1 \Leftarrow \mathsf{m}_1() \wedge t^i) \} \)
\( \xrightarrow{[\mathsf{snd}]} \alpha' \| \{ (() : \mathsf{a}_1 \Leftarrow \mathsf{m}_1() \wedge t^i), (() : \mathsf{a}_2 \Leftarrow \mathsf{m}_2(\mathsf{t}_1) \wedge t^i) \} \).
```

为了可读性，我们省略了行为\(\beta\)的行为表。此计算路径使用了两条消息发送转换（标记为[snd]）。请注意，最终的actor配置在其网络中有两条消息：\((() : \mathsf{a}_1 \Leftarrow \mathsf{m}_1() \wedge t^i)\)，这是一条_完整_消息，因为它不依赖任何令牌，并且可以在actor \(\mathsf{a}_1\)准备好时随时接收；以及\((() : \mathsf{a}_2 \Leftarrow \mathsf{m}_2(\mathsf{t}_1) \wedge t^i)\)，这是一条_部分_消息，因为\(\mathsf{m}_1\)的参数是一个令牌（\(\mathsf{t}_1\)），在该令牌被解析之前不能被\(\mathsf{a}_2\)接收。

我们还将扩展actor状态的表示法为\( B(e) : e \rightarrow_\downarrow \)，以表示在处理当前消息后，令牌\(t\)应被设置为消息处理程序的返回值。例如，假设\(a'\)有一个名为\(\mathsf{a}_1\)的准备就绪的actor，其行为为\(B_1\)，该行为具有一个消息处理程序\(\text{int } \mathsf{m}_1() \{ \text{return } 1; \}\)，则先前的计算可按如下方式继续：

```
a' \parallel \{((0 : a_1 \Leftarrow m_1(1) \wedge t_1), (0 : a_2 \Leftarrow m_2(t_1) \wedge t_2))\}
= a'' \parallel (B_1() )_1 \parallel \{((0 : a_1 \Leftarrow m_1(1) \wedge t_1), (0 : a_2 \Leftarrow m_2(t_1) \wedge t_2))\}
\xrightarrow{\text{rcv}} a'' \parallel (B_1() : \text{return } 1; t_1)_1 \parallel \{((0 : a_2 \Leftarrow m_2(t_1) \wedge t_2))\}
\xrightarrow{\text{ret}} a'' \parallel (B_1() )_1 \parallel \{((0 : a_2 \Leftarrow m_2(1) \wedge t_2))\}
```

请注意，在最终的actor配置中，消息`(0 : a2 \Leftarrow m2(1) \wedge t_2)`现在是完整的，可以被a2接收，因为a1已完成对m1的处理，将令牌t1解析为值1。

让我们现在考虑以下FS代码：

```
token t1 = a1 <- m1();
token t2 = a2 <- m2() : waitfor(t1);
```

在此例中，令牌t1未用作消息m2的参数。尽管如此，消息m2不应在a1完成m1之前被a2接收，如waitfor(t1)消息属性所规定。相应的部分消息表示为`(t1 : a2 \Leftarrow m2() \wedge t_2)`，在令牌解析后将变为完整消息`((1 : a2 \Leftarrow m2() \wedge t_2))`。

## 9.2.2 FS语法

在第9.2.1节介绍FeatherWeight SALSA之后，我们继续定义如图9.8所示的完整编程语言语法。主要抽象为值、表达式和程序。值包括原子、自然数、变量名（self作为特殊变量名，供actor用来引用自身）、actor名和令牌名。我们假设这些名称集是互不相交的。表达式可以是值、原生多元函数应用、表达式序列、分支、带可选同步令牌的消息发送、actor创建和令牌解析（return e）。程序由一个行为名、一个（可能为空的）类型化状态变量序列、一个构造函数和一个（可能为空的）消息处理程序集组成。构造函数仅限于初始化actor的状态。消息处理程序假设首先按定义顺序更新actor的所有状态变量，然后可选择异步发送消息，并以令牌解析表达式结束。

## 9.2.3 FS操作语义

为了指定FS编程语言的操作语义，我们将定义若干语义域，包括actor配置、可归约表达式（也称为redexes）和归约上下文，这些使我们能够定义正式指定我们语言中有效计算的归约规则。

