

现在可以通过在表 5.2 的方法标题中包含传递给每个方法的策略/对象的类型来完成它们。表 5.3 显示了这些更改。

| 标题 |
| --- |
| public static<E, R> Collection<R> map(MapStrategy<E, R> strategy, Collection<E> c) |
| public static<E> Collection<E> filter(FilterStrategy<E> strategy, Collection<E> c) |
| public static<E> E reduce(ReduceStrategy<E> strategy, Collection<E> c) |

使用这三个策略接口告诉迭代器的实现者，她可以期待一个能识别适当策略方法（transform、accept 或 combine）的对象。同样，它们告诉迭代器的使用者，他只需提供一个实现了这些接口之一的类的对象，即可正确使用它们。我们现在介绍迭代器的实现，随后是一个示例应用。

如前所述，三个迭代器方法的归宿是一个名为 Iterators 的新类。最简单的方法是 reduce，它将一组对象组合成一个单一对象。以下是代码：

```java
public static<E> E reduce(
    ReduceStrategy<E> strategy,
    Collection<E> c){
    for (E element : c)
        baseElement = strategy.combine(baseElement, element);
    return baseElement;
}
```

可以看出，实现者除了知道其目标对象（此处名为 strategy）实现了 ReduceStrategy 接口外，对用于组合结果的特定操作一无所知。在这方面，对 strategy.combine 的方法调用就像对高阶函数中形式策略参数的调用。

map 方法稍微复杂一些，因为它必须创建一个与输入集合相同类型的新集合。幸运的是，Java 方法 getClass() 和 newInstance() 来解救我们。第一个方法返回对象的类，第二个方法使用该类的默认构造函数返回该类的一个新实例。代码必须嵌入 Java 的 try/catch 异常处理语法中，以满足这些方法所需的错误检查。map 的代码如下。filter 的实现留作练习。

```java
public static<E, R> Collection<R> map(MapStrategy<E, R> strategy,
    Collection<E> c){
try{
    Collection<R> results = c.getClass().newInstance();
    for (E element : c)
        results.add(strategy.transform(element));
    return results;
} catch(Exception e) {
    System.out.println(e);
    return null;
}
}
```

如前所述，我们新迭代器的使用者负责提供一个集合和相应策略接口的实例。程序员可以定义一个实现 MapStrategy、FilterStrategy 或 ReduceStrategy 的新类，但无需费此周折。Java 允许程序员在使用点创建匿名类的实例，方式与函数式程序员创建 lambda 形式非常相似。其语法如下：

```
new <interface name>(){
<method implementations>
}
```

表 5.4 显示了 MapStrategy 接口及其实例化示例。该实例化通过对整数求平方根，将整数值转换为双精度浮点值。

| 接口 | 实例化 |
|---|---|
| public interface MapStrategy<E, R>{ public R transform(E element); } | new MapStrategy<Integer, Double>(){ public Double transform(Integer i){ return Math.sqrt(i); } } |

下一段代码展示了一个完整的应用程序，对我们的新迭代器进行了测试驱动。请注意，使用了两种不同的映射策略，然后是一个过滤策略和一个归约策略。相同的代码可用于一组整数或任何其他整数集合类（如在 5.3.2 节中探讨的 LinkedStack）。

```java
import iterators.*;
import java.util.*;
/*
Tests the map, filter, and reduce iterators with array lists.
Creates strategy objects as anonymous instances of the appropriate interfaces.
*/
public class TestIterators{
static public void main(String[] args){
    // The list contains [1 2 3 4 5 6 7 8]
    List<Integer> list = new ArrayList<Integer>();
    for (int i = 1; i <= 8; i++)
        list.add(i);

    // Compute the square roots
    Collection<Double> squareRoots =
        Iterators.map(new MapStrategy<Integer, Double>(){
        public Double transform(Integer i){
        return Math.sqrt(i);
        }
        }, list);
    System.out.println(squareRoots);

    // Convert to string representations
    Collection<String> stringReps =
        Iterators.map(new MapStrategy<Integer, String>(){
        public String transform(Integer i){
        return i + "";
        }
        }, list);
    System.out.println(stringReps);

    // Keep the even numbers
    Collection<Integer> evens =
        Iterators.filter(new FilterStrategy<Integer>(){
        public boolean accept(Integer i){
        return i % 2 == 0;
        }
        }, list);
    System.out.println(evens);

    // Sum the numbers
    int sum = Iterators.reduce(0, new ReduceStrategy<Integer>(){
    public Integer combine(Integer first, Integer second){
    return first + second;
    }
    }, list);
    System.out.println(sum);
}
}
```

我们的 Java 版 map、filter 和 reduce 与函数式语言和 Smalltalk 中的对应版本相比如何？函数式版本很简单，因为它们是接受其他函数作为参数的函数。这里没有什么新东西可学。然而，map、filter 和 reduce 仅限于列表集合。Smalltalk 版本更通用，因为它们对任何集合都具有多态性。Smalltalk 块的语法真的不比 lambda 形式更复杂。Java 版本的语法稍微复杂一些，但其中大部分复杂性可以被视为 lambda 形式或匿名代码块基本等价物的样板代码。与 Smalltalk 版本相比，Java 版本的真正好处在于静态类型检查。一如既往，类型错误（使用非集合对象或非策略对象）会在编译时尽早捕获，并且所有错误都会被捕获。这使得在 Java 中使用 map、filter 和 reduce 几乎是万无一失的，尽管有点繁琐。

## 5.4 C++

C++ 最初由 Bjarne Stroustrup 在 AT&T 贝尔实验室（C 语言诞生地）开发，作为带有类似 Simula 类的 C 语言扩展，但在 20 世纪 80 年代末和 90 年代，它远远超出了其起源，发展成为一门包含大量特性（有些面向对象，有些不是）的语言。它是一种折衷语言，因为它将大部分 C 语言作为子集包含在内，就像 Simula 包含 Algol60 作为子集一样。C++ 也被设计为一种高效、实用的语言，是根据其用户的需求发展而来的。因此，它成为 20 世纪 90 年代初的主要面向对象语言，并且在非 Web 应用中仍然极其流行。自 1986 年第一本参考手册出版以来，已添加了许多新特性，包括多重继承、模板、运算符重载和异常。该语言自 1998 年采用国际标准（C++98）及其 2003 年修订版（C++03）以来现已稳定。一项新标准（C++0x）的工作正在进行中，其出版预计将在本书印刷时左右进行。

### 5.4.1 C++ 的基本元素：类、数据成员和成员函数

C++ 包含与 Java 类似的类和对象声明。实例变量和方法都称为类的成员：实例变量称为 **数据成员**，方法称为 **成员函数**。子类称为 **派生类**，超类称为 **基类**。C++ 与大多数其他面向对象语言（包括 Java）之间的一个基本区别在于，对象并非自动为指针或引用。确实，除了继承和成员函数的动态绑定外，C++ 中的 **类** 数据类型本质上与 C 中的 **结构体**（或记录）数据类型相同。

与 Java 类似，C++ 为类成员提供三个保护级别：public、private 和 protected。**公共**成员是客户端代码以及派生类可访问的成员。**受保护**成员对客户端代码不可访问，但仍可被派生类访问。**私有**成员对客户端和派生类均不可访问。在 **类** 声明中，默认保护级别为私有，而在 **结构体** 声明中，默认值为公共。此外，关键字 **私有**、**公共** 和 **受保护** 在类声明中建立块，而不仅仅像在 Java 中那样应用于单个成员声明：

