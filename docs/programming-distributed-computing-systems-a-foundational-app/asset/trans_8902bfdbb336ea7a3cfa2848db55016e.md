

| 语法 | 描述 |
|------|------|
| Expr ::= OExpression \| spawn Process \| JoinDef in Expr | 表达式 |
| OExpression | Objective Caml 表达式 |
| spawn Process | 异步执行 |
| JoinDef in Expr | 局部通道定义 |

| 语法 | 描述 |
|------|------|
| Process ::= 0 \| Process & Process \| Expr1 ! Expr2 \| Expr; Process \| reply [Expr] to Id \| if Expr then Process [else Process] \| match Expr with ( OPattern [when Expr] -> Process)* \| let rec OBinding (and OBinding)* in Process \| for Id = Expr (to \| downto) Expr do Process done \| JoinDef in Process | 进程 |
| 0 | 空进程 |
| Process & Process | 并行组成 |
| Expr1 ! Expr2 | 异步发送 |
| Expr; Process | 顺序执行 |
| reply [Expr] to Id | 对同步发送进行回复 |
| if Expr then Process [else Process] | 条件 |
| match Expr with ( OPattern [when Expr] -> Process)* | 模式匹配 |
| let rec OBinding (and OBinding)* in Process | 局部定义 |
| for Id = Expr (to \| downto) Expr do Process done | 并发循环 |
| JoinDef in Process | 局部通道定义 |

| 语法 | 描述 |
|------|------|
| JoinDef ::= def ReactionSet (and ReactionSet)* | Join 定义 |
| ReactionSet ::= Reaction (or Reaction)* | |
| Reaction ::= JoinPattern = Process | |
| JoinPattern ::= Channel (, Channel)* | |
| Channel ::= Id ( OPattern) | |

**图 10.2**
JoCaml 编程语言语法。

表达式求值为 () 并异步执行作为参数给出的进程。进程执行时不产生结果。空进程和并行组成分别用 0 和 p & q 表示。表达式 e1 ! e2 将 e1 求值为异步通道，将 e2 求值为一个值，并将该值发送到通道。进程 e; p 先求值 e，然后执行 p。表达式 e 必须是单元类型。表达式 reply e to c 将 e 的值作为回复通过同步通道 c 发送。条件表达式允许用布尔表达式对进程进行保护。模式匹配和局部定义具有与 Objective Caml 对应物相同的名称-值绑定行为，但作用于进程而非表达式。循环表达式并发执行迭代。局部通道可以在表达式和进程内部定义。

```
begin Process end ≜ Process
( Process ) ≜ Process
Expr₁ {Expr₂} ≜ Expr₁ Expr₂
```

**图 10.3**
JoCaml 编程语言语法糖。

Join 定义指定通道的创建、其绑定到名称以及在反应启用时要执行的进程。一个 Join 定义可以指定一个或多个不相交的反应集（由 `or` 运算符分隔）。也就是说，每个反应集定义的通道名称集必须两两不相交。每个反应集由一组反应组成（由 `or` 关键字分隔），这些反应可以共享定义的名称，从而产生同步需求。但是，在单个反应的 Join 模式中，通道名称不能声明多次。一个反应由一个 Join 模式和一个进程组成。当定义通道上的传入消息匹配 Join 模式时，受保护的进程可以被执行。如果多个 Join 模式被匹配，则只有一个受保护的进程被非确定性地选择并执行。如果受保护的进程包含 `reply to c` 构造，则定义的通道 c 是同步的。Join 模式等同于 Join 演算中的分子模式，除了匹配过程中可以使用来自 Objective Caml 的任意模式。

OPattern 和 OBinding 非终结符继承自 Objective Caml，分别指模式和 let 绑定。有关这些定义，请参阅 Leroy et al. (2008)。JoCaml 还从 Objective Caml 继承语法糖，如图 10.3 所示。为清晰起见，进程可以用括号或 `begin` 和 `end` 分隔符括起来。此外，异步通信可以使用函数式编程中更熟悉的函数调用语法。

### 10.1.2 分布式和移动系统编程

JoCaml 并发程序可以直接用于分布式系统编程。由于该语言完全依赖异步通信（同步通信被建模为异步通信和一个隐式续体），JoCaml 程序可以在单台机器或多台机器上透明运行。通道名称可以作为本地和远程消息的一部分使用，且位置是透明的。

JoCaml 的分布模型由一个 *名称服务器* (`Join.Ns`) 和 *站点* (`Join.Site`) 组成。站点是由编译器生成并链接到分布式运行时的字节码可执行文件。JoCaml 值（包括通道名称）可以使用普通字符串在名称服务器中注册和查找。例如，可以创建并注册一个 *平方* 函数，如下所示：

```
spawn begin
  def f (x) = reply x*x to f in
  Join.Ns.register Join.Ns.here "square" (f : int -> int);
  Join.Site.listen (Unix.ADDR_INET
    (Join.Site.get_local_addr (),12345));
  def x () & y () = reply to x in x;
  0
end ;;
```

`Join.Site.listen` 函数创建一个 TCP/IP 套接字以等待传入连接。这里，我们假设程序在服务器 a.wcl.cs.rpi.edu 上执行。定义通道 x 和 y 的那一行是使程序无限期等待而永不停止的一种方法（因为没有其他进程可能写入 y，由于 y 的词法作用域）。

另一个进程（在不同的运行时中）可以查找并使用 *平方* 函数，如下所示：

```
spawn begin
  let server =
    let server_addr = Unix.gethostbyname
      "a.wcl.cs.rpi.edu" in
    Join.Site.there
      (Unix.ADDR_INET
        (server_addr.Unix.h_addr_list.(0),12345))
  in
  let ns = Join.Ns.of_site server in
  let sqr = (Join.Ns.lookup ns "square" : int -> int) in
  print_int (sqr 2);
  0
end ;;
```

程序首先使用函数 `Join.Site.there` 连接到 a.wcl.cs.rpi.edu:12345 以获取抽象值 `server`，它表示 a.wcl.cs.rpi.edu 上的运行时。然后使用库函数 `Join.Ns.of_site` 提取名称服务器，并使用 `Join.Ns.lookup` 进行查询。此操作后，`sqr` 是远程通道 f 的别名。

关于移动性，JoCaml 引入了 *位置* 的概念，它封装了一组定义和运行中的进程。¹ 位置有一个名称，可以在消息中传递，在名称服务器中注册，并用作原语的参数，以动态控制它们之间的关系。

例如，包含 *平方* 定义的位置可以写成如下形式：

```
let loc this_location
def square (x) = reply x*x
do
  print_int (square 2);
  0
```

该位置可以按如下方式在名称服务器中注册：

```
spawn begin
  Join.Ns.register "sq_location"
    (this_location: Join.location);
  Join.Site.listen (Unix.ADDR_INET
    (Join.Site.get_local_addr(), 12345));
  def x () & y () = reply to x in x;
  0
end;;
```

分布式计算被组织为嵌套位置的树。进程和分布附加到一个位置，一旦位置被创建，就不能从位置外部在该位置中进行新的绑定和进程。移动性被建模为位置从一个封闭位置移动到另一个封闭位置。类似于移动环境（参见第 6 章），位置移动是 *主观* 的，也就是说，由要移动的位置内部的进程触发。

例如，可以编写一个移动代理，它会前往 square 定义所在的站点，如下所示：

```
let loc mobile
do
  let sq_loc =
    (Join.Ns.lookup ns "sq_location" : Join.location) in
  go sq_loc;
  let sqr = (Join.Ns.lookup ns "square" : int -> int) in
  print_int (sqr 2);
  0
```

### 小程序服务器示例

小程序服务器可以用 JoCaml 编码如下：

```
def cell there =
    def log s = print_string ("cell "^s^"\n");
                flush stdout;
                reply to log
in
    let loc applet =
        def get () & some(x) = log ("is empty"); none() &
            reply x to get
        and put(x) & none() = log ("contains "^x); some(x) &
            reply to put
    do ( go there; none (); 0 ) in
    reply get, put ;;
```

```
spawn begin
    Join.Ns.register Join.Ns.here "cell"
        (cell: Join.location Join.chan);
    Join.Site.listen (Unix.ADDR_INET
        (Join.Site.get_local_addr(),12345));
    def x () & y () = reply to x in x;
    0
end;;
```

Cell 小程序有两种状态：要么是 none()，要么是 some(x)，并且有两个方法 get 和 put。对于每个请求，Cell 小程序服务器首先创建一个新的 Cell 小程序，将其迁移到给定的 there 客户端位置，然后返回对小程序方法的引用。请注意，小程序可以通过其词法作用域内的 log 通道从客户端向服务器进行通信。

小程序客户端可以写成如下形式：

```
let cell =
    (Join.Ns.lookup ns "cell" : Join.location Join.chan) in
let loc user
do {
    let get,put = cell user in
    put("world");
    put("hello, "^get());
    print_string (get());
    0
}
```

