
to create, and which iterations of the loop to perform in which thread. They can also specify which program variables should be shared by all threads, and which should be split into a separate copy for each thread. It is even possible to specify that a private variable should be *reduced* across all threads at the end of the loop, using a commutative operator. To sum the elements of a very large vector, for example, one might write

### 示例 13.11 OpenMP 中的归约

```
double A[N];
.
.
double sum = 0;
#pragma omp parallel for schedule(static) \
    default(shared) reduction(+:sum)
for (int i = 0; i < N; i++) {
    sum += A[i];
}
printf("parallel sum: %f\n", sum);
```

这里，schedule(static) 子句表示编译器应将迭代均匀地划分给各个线程，以连续的组进行。因此，如果有 t 个线程，第一个线程应获得前 N/t 个迭代，第二个线程应获得接下来的 N/t 个迭代，依此类推。default(shared) 子句表示除 i 之外的所有变量都应由所有线程共享，除非另有说明。reduction(+:sum) 子句使 sum 成为例外：每个线程应有自己的副本（初始化为循环前生效的值），并在最后将副本合并（使用 +）。如果 t 很大，编译器可能会使用深度为 log(t) 的树来对值求和。

## 启动时展开（Launch-at-Elaboration）

在几种语言中，Ada 也是其中之一，线程的代码可以用类似于无参数子程序的语法来声明。当声明被展开时，会创建一个线程来执行代码。在 Ada（它将其线程称为任务）中，我们可以写

### 示例 13.12 Ada 中的展开任务

```
procedure P is
task T is
...
end T;
begin -- P
...
end P;
```

任务 T 有自己的 begin... end 块，它在控制进入过程 P 时立即开始执行。如果 P 是递归的，可能同时存在许多 T 的实例，它们都彼此并发执行，并与正在执行（当前实例的）P 的任何任务并发执行。主程序表现得像一个初始默认任务。

![](img/9006e3c672726689767509b65c889202_674_0.png)

当控制到达过程 P 的末尾时，它将等待适当的 T 实例（即在该 P 实例开始时创建的那个）完成后再返回。此规则确保 P 的局部变量（在通常的静态作用域规则下对 T 可见）在 T 使用完它们之前永远不会被释放。

## Fork/join

### 示例 13.13 Co-begin 与 fork/join
Co-begin、并行循环和启动时展开都会导致一种并发控制流模式，其中线程执行被正确嵌套（参见图 13.5a）。fork 操作更通用：它使线程的创建成为一个显式的、可执行的操作。配套的 join 操作（如果提供）允许一个线程等待先前 fork 的线程完成。因为 fork 和 join 不与嵌套结构绑定，它们可以导致任意的并发控制流模式（图 13.5b）。

### 示例 13.14 Ada 中的任务类型
除了提供启动时展开的任务外，Ada 还允许程序员定义任务类型：

```
task type T is
...
begin
...
end T;
```

程序员随后可以声明 access T 类型的变量（指向 T 的指针），并通过动态分配创建新任务：

```
pt : access T := new T;
```

new 操作是一个 fork：它创建一个新线程并启动其执行。Ada 中没有显式的 join 操作，尽管父任务和子任务始终可以在需要时显式地相互同步（例如，在子任务完成执行之前立即）。与启动时展开一样，控制将在声明任务类型的任何作用域结束时自动等待所有使用该作用域的线程终止。

任何 Ada 任务完成其工作所需的信息都必须通过共享变量或在任务开始执行后发送的显式消息来传递。相比之下，大多数系统允许在启动时向线程传递参数。在 Java 中，可以通过构造一个派生自名为 Thread 的预定义类的某个类的对象来获得一个线程：

### 示例 13.15 Java 2 中的线程创建

```
class ImageRenderer extends Thread {
    ...
    ImageRenderer( args ) {
        // constructor
    }
    public void run() {
        // code to be run by the thread
    }
}
...
ImageRenderer rend = new ImageRenderer( constructor_args );
```

## 设计与实现

## 13.3 任务并行与数据并行计算

编写并行程序时，程序员必须做出的最基本的决定之一是如何在线程之间分配工作。一种常见的策略，在小型机器上效果良好，是为程序的每个主要任务或函数使用一个单独的线程，并对它们的执行进行流水线处理或以其他方式重叠。例如，在文字处理器中，一个线程可能专门用于将段落分解为行，另一个用于分页和图形放置，另一个用于拼写和语法检查，还有一个用于在屏幕上呈现图像。这种策略通常称为任务并行。其主要缺点是它不能自然地扩展到非常大量的处理器。为此，通常需要数据并行，即将多少相同的操作并发地应用于某个非常大的数据集的元素。例如，图像处理程序可能将屏幕分为 n 个小平铺，并为每个平铺使用一个单独的线程进行处理。游戏可能为每个移动的角色或对象使用一个单独的线程。

其功能专为数据并行设计的编程系统有时被称为数据并行语言或库。任务并行程序通常基于 co-begin、启动时展开或 fork/join：不同线程中的代码可以不同。数据并行程序通常基于并行循环：每个线程执行相同的代码，使用不同的数据。OpenCL 和 CUDA 毫不奇怪地属于数据并行阵营：可编程 GPU 针对数据并行程序进行了优化。

表面上看，new 的使用类似于 Ada 中动态任务的创建。然而，在 Java 中，新线程在首次创建时不会开始执行。要启动它，父线程（或其他线程）必须调用名为 start 的方法，该方法在 Thread 中定义：

```
rend.start();
```

Start 使线程可运行，安排其执行 run 方法，并返回给调用者。程序员必须在每个派生自 Thread 的类中定义适当的 run 方法。run 方法仅应由 start 调用；程序员不应直接调用它，也不应重新定义 start。还有一个 join 方法：

```
rend.join(); // wait for completion
```

Java 线程的构造函数通常将其参数保存在字段中，这些字段稍后由 run 访问。实际上，派生自 Thread 的类充当对象闭包，如第 3.6.3 节所述。几种语言，Modula-3 和 C# 就是其中之一，更显式地使用闭包。C# 不要求每个线程都派生自一个共同的 Thread 类，而是允许从任意 ThreadStart 委托创建一个线程：

### 示例 13.16 C# 中的线程创建

```
class ImageRenderer {
    ...
    public ImageRenderer( args ) {
        // constructor
    }
    public void Foo() { // Foo is compatible with ThreadStart;
        // its name is not significant
        // code to be run by the thread
    }
    ...
}
ImageRenderer rendObj = new ImageRenderer( constructor_args );
Thread rend = new Thread(new ThreadStart(rendObj.Foo));
```

如果线程参数可以从本地上下文中获取，这甚至可以写成

```
Thread rend = new Thread(delegate() {
    // code to be run by the thread
});
```

（请记住，C# 对匿名委托具有无限的生存期。）无论哪种方式，新线程的启动和等待方式与 Java 中相同：

```
rend.Start();
...
rend.Join();
```

### 示例 13.17 Java 5 中的线程池

从 Java 5（及其 java.util.concurrent 库）开始，不鼓励程序员显式创建线程。相反，要完成的任务由支持 Runnable 接口的对象表示，并将这些对象传递给 Executor 对象。Executor 随后将它们分配给托管的线程池：

```
class ImageRenderer implements Runnable {
    ...
    // constructor and run() method same as before
}
...
Executor pool = Executors.newFixedThreadPool(4);
...
pool.execute(new ImageRenderer( constructor.args ));
```

这里，newFixedThreadPool 的参数（是大量标准 Executor 工厂之一）表示 pool 应管理四个线程。对 pool.execute 的每个调用中指定的任务将由这些线程中的一个运行。通过分离任务和线程的概念，Java 允许程序员（或运行时代码）选择一个 Executor 类，其真正的并发级别和调度纪律适合于底层操作系统和硬件。（在此示例中，我们使用了一个特别简单的池，正好有四个线程。C# 具有类似的线程池设施。与 C# 线程一样，它们基于委托。

### 示例 13.18 Cilk 中的 spawn 与 sync

fork 和 join 的一种特别优雅的实现出现在 Cilk 编程语言中，该语言由 MIT 的研究人员开发，随后发展为一家被 Intel 收购的商业公司。要在 Cilk 中 fork 一个逻辑上并发的任务，只需在普通函数调用前加上关键字 spawn：

```
spawn foo(args);
```

在稍后的时间，调用内置操作 sync 将与调用任务先前 spawn 的所有任务进行 join。Cilk 的主要创新是任务调度机制。语言实现包括
