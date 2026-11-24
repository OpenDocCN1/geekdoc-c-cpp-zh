

![](img/ee1d222bab0953ae7d3b05a91d883d91_80_0.png)

图 4.3 演员模型中异步消息传递的图示表示。

要创建一个带有自身名称并启动的 ticker 演员，可以编写如下内容：

```
letrec t = new(ticker(t)(0)) in send(t, nil).
```

这个演员表达式创建一个新的 ticker，用其自身名称和时间 0 进行初始化，并通过向其发送表示为 nil 的 tick 消息来启动 ticker。

## 4.1.1 连接续体

考虑用于计算二叉树叶节点中数字乘积的函数式编程代码：

```
treeprod = rec \f.\tree.
               if(isnat?(tree),
               tree,
               f(left(tree)) x f(right(tree)))
```

我们可以编写演员代码来并发计算左分支和右分支。在 *斜体* 中，我们表示可以通过配对原语定义的辅助定义。发送给树乘积演员的消息是包含树和用于发送结果的客户演员的对。这些分别可通过 `tree(m)` 和 `cust(m)` 访问。同样，二叉树可以表示为数字值（叶节点）或包含左子树和右子树的对（非叶节点）。总之，`tree = left = 1st`，且 `cust = right = 2nd`。

```
tprod = rec (\b.\m.
  seq (if isnat?(tree(m)),
    send(cust(m), tree(m)),
    let newcust = newjoincont(cust(m))),
      lp = new(tprod),
      rp = new(tprod)
    in seq (send(lp, pr(left(tree(m)), newcust)),
      send(rp, pr(right(tree(m)), newcust)))),
  ready(b))))
```

```
joincont = \customer.firstnum.
  ready(\lambda.num.seq (send(customer, firstnum x num),
    ready(sink))))
```

在此示例中，树乘积演员接收一个请求，该请求是一个包含二叉树和用于接收计算树中数字乘积结果的客户演员的对。如果树是叶节点，则将数字返回给客户。否则，将创建两个新的树乘积演员，以及一个新客户，负责从左子树和右子树获取部分结果，并为原始客户组合最终结果。

新客户也称为连接续体，因为其行为是等待两个异步执行的并发计算，并在两者都完成时执行一个操作。连接续体演员的初始状态包含一个待通知完成的客户。在接收到包含第一个已完成计算结果的第一个数字后，它准备好接收第二个数字，并使用两个子计算的乘积通知客户。最后，它成为一个沉降器，因为其目标已达成。

请注意，你可以创建一个相对更高效的版本，它不为左子树和右子树创建两个新演员，而是使用同一个树乘积演员来处理两个子树中的一个，同时不牺牲并发性。新行为包含一个表示其自身名称（self）的额外状态变量。代码如下：

```
tprod_2 = rec (\b.\lambda.self.\m.
  seq (if isnat?(tree(m)),
    send(cust(m), tree(m)),
    letrec newcust = new(joincont(cust(m))),
      rp = new(tprod_2(rp))
    in seq (send(self, pr(left(tree(m)), newcust)),
      send(rp, pr(right(tree(m)), newcust)))),
  ready(b(self)))))
```

## 4.2 操作语义

我们的演员语言的操作语义定义为从演员配置到演员配置的一组带标签的转换规则，用于指定有效计算。可以通过以符合公平性的方式应用操作语义中指定的规则来跟踪并发系统随时间的演变。

### 4.2.1 演员配置

演员配置模拟由理想化观察者视角下在某一时刻冻结的并发系统组件。演员配置由以下部分组成：

- 一组单独命名的演员，以及
- 正在传输的消息。

一个演员配置 \(\kappa\)，表示为

```
\(\alpha \parallel \mu,\)
```

包含一个演员映射 \(\alpha\)，它是一个将演员名称映射到演员表达式的函数，以及一个消息多重集 \(\mu\)。发送给名为 \(a\) 的演员且内容为 \(v\) 的消息表示为 \(\langle a \Leftarrow v \rangle\)。

有效的演员配置必须符合两个语法限制：

- 1. 如果 \(a \in dom(\alpha)\)，则 \(fv(\alpha(a)) \subseteq dom(\alpha)\)。
- 2. 如果 \(\langle a \Leftarrow v \rangle \in \mu\)，则 \(\{a\} \cup fv(v) \subseteq dom(\alpha)\)。

第一个限制确保演员表达式中的自由变量（表示其状态）引用演员配置中的有效演员名称。第二个限制对消息中的自由变量也同样适用。演员表达式中仅有的两个变量绑定器是 \(\lambda x....\) 和 \(\text{letrec } x = ...\)（即，它们绑定表达式中变量 \(x\) 的出现）。所有其他变量出现都被称为自由变量。

### 4.2.2 约简上下文和 Lambda 约简规则

**引理 4.1** 一个演员表达式 \(e\) 要么是一个值 \(v\)，要么可以唯一地分解为一个填充了 *约简项* \(r\) 的 *约简上下文* \(\mathsf{R}\)，表示为 \(e = \mathsf{R} \triangleright r\)。

约简项 \(r\) 表示在标准的先左后右、按值调用求值策略中接下来要求值的子表达式。约简上下文 \(\mathsf{R}\) 表示为用 *空洞* 替换约简项后的周围表达式。图 4.4 显示了语法

- $\mathcal{E}_\tau ::=$ 约简项
- | $\mathcal{V}(\mathcal{V})$ Lambda 应用
- | $\mathcal{F}(\mathcal{V}, ..., \mathcal{V})$ 原语函数应用
- | $\text{br}(\mathcal{V}, \mathcal{E}, \mathcal{E})$ 条件执行
- | $\text{letrec } \mathcal{X} = \mathcal{V} \text{ in } \mathcal{E}$ 递归定义
- | $\text{send}(\mathcal{V}, \mathcal{V})$ 消息发送
- | $\text{new}(\mathcal{V})$ 演员创建
- | $\text{ready}(\mathcal{V})$ 行为变更

- $\mathcal{R} ::=$ 约简上下文
- | $\square$ 空洞
- | $\text{pr}(\mathcal{V}, \mathcal{R})$ 对构造器
- | $\text{pr}(\mathcal{R}, \mathcal{E})$ 对构造器
- | $\mathcal{V}(\mathcal{R})$ Lambda 应用
- | $\mathcal{R}(\mathcal{E})$ Lambda 应用
- | $\mathcal{F}(\mathcal{V}, ..., \mathcal{V}, \mathcal{R}, \mathcal{E}, ..., \mathcal{E})$ 原语函数应用
- | $\text{br}(\mathcal{R}, \mathcal{E}, \mathcal{E})$ 条件执行
- | $\text{letrec } \mathcal{X} = \mathcal{R} \text{ in } \mathcal{E}$ 递归定义
- | $\text{send}(\mathcal{V}, \mathcal{R})$ 消息发送
- | $\text{send}(\mathcal{R}, \mathcal{E})$ 消息发送
- | $\text{new}(\mathcal{R})$ 演员创建
- | $\text{ready}(\mathcal{R})$ 行为变更

图 4.4 约简项和约简上下文。

为演员语言的约简项和约简上下文。我们让 r 和 R 分别范围于 $\mathcal{E}_\tau$ 和 $\mathcal{R}$。例如，演员表达式 $\text{send}(\text{new}(b5), a)$ 可以分解为填充了约简项 $\text{new}(b5)$ 的约简上下文 $\text{send}([], a)$。我们将此分解表示为：

```
send(new(b5), a) = send([], a) ▶ new(b5) ◀
```

约简项有两种：纯函数式约简项和演员约简项。图 4.5 描绘了纯函数式约简项的标准 $\lambda$ 约简规则。这些包括来自 $\lambda$ 演算的标准 $\beta$ 约简，以及分支、对析构器、递归定义和原语操作。

### 4.2.3 演员配置转换规则

图 4.6 中描绘的转换规则形式为 $\kappa_1 \xrightarrow{l} \kappa_2$，其中 $\kappa_1$ 是初始配置，$\kappa_2$ 是最终配置，$l$ 是转换标签。3

```
\lambda x.v(e) \rightarrow_\lambda e[v/x]
f(v_1, \dots, v_n) \rightarrow_\lambda v \quad f \in \mathcal{F}, v = [[f]](v_1, \dots, v_n)
br(true, e, \_) \rightarrow_\lambda e
br(false, \_, e) \rightarrow_\lambda e
1^{st}(pr(\_, \_)) \rightarrow_\lambda v
2^{nd}(pr(\_, v)) \rightarrow_\lambda v
letrec x = v in e \rightarrow_\lambda e[v[(letrec x = v in v)/x]/x]
```

图 4.5 扩展的 $\lambda$ 演算约简规则。

```
\frac{e \rightarrow_\lambda e'}{\alpha, [\mathbf{R}] \triangleright e \Downarrow_a \mu \quad \mu \xrightarrow{\text{fun}[a]} \alpha, [\mathbf{R}] \triangleright e' \Downarrow_a \mu \parallel \mu}
\alpha, [\mathbf{R}] \triangleright \text{new}(b) \Downarrow_a \mu \quad \mu \xrightarrow{\text{new}[a, d']} \alpha, [\mathbf{R}] \triangleright a' \Downarrow_a [\text{ready}(b)]_{d'} \parallel \mu \quad a' \text{ fresh}
\alpha, [\mathbf{R}] \triangleright \text{send}(a', v) \Downarrow_a \mu \quad \mu \xrightarrow{\text{snd}[a]} \alpha, [\mathbf{R}] \triangleright \text{nil} \Downarrow_a \mu \parallel \mu \cup \{ \langle a' \Leftarrow v \rangle \}
\alpha, [\mathbf{R}] \triangleright \text{ready}(b) \Downarrow_a \mu \parallel \{ \langle a \Leftarrow v \rangle \} \uplus \mu \quad \mu \xrightarrow{\text{rcv}[a, v]} \alpha, [b(v)]_a \Downarrow_a \mu
```

图 4.6 演员语言操作语义。

有四条规则，它们都适用于我们称为 *焦点* 的演员 \(a\)：第一条标记为 **fun**，指定演员内的顺序进展。其他三条规则指定与其他演员的创建和通信，分别适用于演员约简项：\(\text{new}(b)\)、\(\text{send}(a', v)\) 和 \(\text{ready}(b)\)。

**fun** 规则涵盖了使用 4.2.2 节中介绍的扩展 \(\lambda\) 演算约简规则的函数计算。

标记为 **new** 的规则指定演员创建，当焦点演员 \(a\) 的约简项为 \(\text{new}(b)\) 时适用：演员 \(a\) 创建一个新演员 \(a'\)。\(a'\) 的行为被设置为值 \(\text{ready}(b)\)，演员 \(a\) 的约简项被新演员的名称 \(a'\) 替换。\(a'\) 必须是新鲜的，即 \(a' \notin \text{dom}(\mu) \cup \{a\}\)。

标记为 **snd** 的规则指定异步消息发送，当焦点演员 \(a\) 的约简项为 \(\text{send}(a', v)\) 时适用：演员 \(a\) 向其熟人 \(a'\) 发送包含值 \(v\) 的消息。演员 \(a\) 继续执行，网络 \(\mu\) 被扩展一个新消息 \(\langle a' \Leftarrow v \rangle\)。

标记为 **rcv** 的规则指定消息接收，当焦点演员 \(a\) 的约简项为 \(\text{ready}(b)\)，且 \(\mu\) 中存在指向 \(a\) 的消息（例如 \(\langle a \Leftarrow v \rangle\)）时适用。

