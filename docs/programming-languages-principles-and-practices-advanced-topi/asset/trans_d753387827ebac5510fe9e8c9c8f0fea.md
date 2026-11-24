

代码。我们可以重写类 Complex 以使用极坐标，而无需更改任何方法，除了 realPart、imaginaryPart 和一个构造函数，如下面的代码所示：

```
package numbers;

public class Complex extends Object{
    public Complex(){
        this(0, 0);
    }

    public Complex(double realPart, double imaginaryPart){
        radius = Math.sqrt(realPart * realPart + imaginaryPart * imaginaryPart);
        angle = Math.atan2(imaginaryPart, realPart);
    }

    public double realPart(){
        return radius * Math.cos(angle);
    }

    public double imaginaryPart(){
        return radius * Math.sin(angle);
    }

    public Complex add(Complex c){
        return new Complex(this.realPart() + c.realPart(),
                           this.imaginaryPart() + c.imaginaryPart());
    }

    public Complex multiply(Complex c){
        return new Complex(this.realPart() * c.realPart() -
                           this.imaginaryPart() * c.imaginaryPart(),
                           this.realPart() * c.imaginaryPart() +
                           this.imaginaryPart() * c.realPart());
    }

    public String toString(){
        return this.realPart() + "i" + this.imaginaryPart();
    }

    private double radius, angle;
}
```

与 Smalltalk 类似，Java 对命名对象的变量使用引用语义。因此，类也被称为引用类型。命名原始类型值的变量，例如 int、float 和 char，在 Java 中具有值语义。用于原始类型的相等运算符 == 也可用于引用类型，但在这种情况下，它表示对象标识，与 Smalltalk 中一样。Java 在 Object 类中包含一个 equals 方法，其默认行为与 == 运算符相同，但可以在子类中重写，以实现对两个不同对象的相同属性进行比较。

对象 z 和 w 的方法可以在实例化后使用通常的点表示法调用。例如，

```
z = z.add(w);
```

将 w 加到 z，在此过程中创建一个新的 Complex 对象，并将此新对象赋值给 z（丢弃 z 之前指向的对象）。还可以嵌套操作，例如，

```
z = z.add(w).multiply(z);
```

执行计算 z = (z + w) * z。在此过程中，先创建一个临时对象（我们将其称为 t）来保存 z + w 的值，然后创建一个新对象来保存 t * z 的值。此对象随后由 z 引用，而 z 的旧对象被丢弃。这基本上具有抽象的所有优点，并且通过重载，可以使类型 Complex 或多或少看起来像内置类型。不幸的是，Java 不允许运算符重载，但 C++ 允许，如本章后面所述。

这种机制的缺点有两方面。首先，如果没有自动垃圾回收，严重的空间泄漏就难以避免。出于这个原因，大多数面向对象语言都要求自动垃圾回收（例如 Smalltalk 和 Java，但 C++ 除外）。其次，这种对二元运算的观点不是对称的，因为左操作数被单独指定为方法调用的目标。在像 C++ 这样的多范式语言中，此类运算符可以改为实现为普通函数或方法定义中的重载运算符。或者，某些面向对象语言，例如 Common Lisp 对象系统（CLOS），允许多方法，其中多个对象可以是方法调用的目标。

## 5.3.2 Java 集合框架：接口、继承和多态

如前所述，Java 包含大量带有类的库或包，以支持多种应用程序。这些类集中的一些在所谓的框架中相互关联。这样一个框架（在许多方面与 Smalltalk 集合层次结构相似）就是 Java 集合框架，如包 java.util 中所定义。在本节中，我们将探讨 Java 在该框架中对继承、多态以及区分具体类和抽象类的支持。我们还将考察另外两个 Smalltalk 中没有的特性——参数化类型和接口——如何支持在像 Java 这样的静态类型面向对象语言中组织代码。

概念上，接口是对给定类型对象的一组操作。接口充当连接软件系统中组件的粘合剂。资源的接口应仅向其用户提供使用所需的信息，并仅向其实现者提供足够的实现信息。Java 使用特殊语法将接口概念编码，允许程序员列出类型名和一组公共方法头。Java 接口可以属于包，并可以在任何其他代码之前预先编译。然后，任何包含该接口中指定的所有方法的类都可以实现该接口。

Java 的集合框架在顶层由一组接口构建。图 5.6 显示了其中一些接口的图表。

![](img/85124354cf8e5cf8b578cdba2a298d9b_174_0.png)

接口以类似于类的树状层次结构出现。更通用的接口位于顶部。根下方的每个接口都扩展其上方的父接口。因此，例如，List 接口不仅包括特定于列表的方法，还隐式包括 Collection 和 Iterable 接口中的方法。Iterable 接口位于此树的根部，确保每个集合都必须包含 iterator 方法。我们稍后将详细介绍迭代器。Java 的设计者认为最好不要将 Map 接口包含在层次结构中（参见练习 5.8）。

下一段代码显示了 Collection 接口中指定的一些方法的代码：

```
public interface Collection<E> extends Iterable<E>{
 boolean add(E element);
 boolean addAll(Collection<? extends E> c);
 void clear();
 boolean contains(E element);
 boolean containsAll(Collection<? extends E> c);
 boolean equals(Object o);
 boolean isEmpty();
 boolean remove(Object o);
 boolean removeAll(Collection<? extends E> c);
 boolean retainAll(Collection<? extends E> c);
 int size();
}
```

您将回想起我们在讨论 Smalltalk 的 Collection 类时提到的一些类似方法。还要注意接口和方法头中出现的 <E> 和 E 等表示法。这些表示法代表类型参数。您在第 4 章中看到过在函数式语言 Haskell 中使用类型参数。Java 是静态类型的，所有数据类型（包括集合中元素的类型）都必须在编译时显式指定。带有类型参数的集合也称为泛型集合，以区别于早期 Java 版本中出现的非泛型原始集合。泛型集合利用参数多态性，允许不同元素类型的集合依赖于集合类型的单一定义。

Java 集合可以包含任何引用类型的元素。给定集合变量的完整类型（包括实际元素类型）必须在声明该变量时指定。例如，以下代码声明了两个变量，一个用于引用字符串列表，另一个用于引用整数集合：

```
List<String> listOfStrings;
Set<Integer> setOfInts;
```

请注意，List 和 Set 的元素类型的类型参数已分别替换为实际元素类型名称 String 和 Integer。这防止程序员向列表添加除字符串以外的任何内容，并向集合添加除整数以外的任何内容。（Java 在将 int 值添加到整数集合时会自动将其装箱为 Integer 对象，并在从集合返回时自动将其拆箱。）

实现集合接口的类也形成一个层次结构。图 5.7 显示了其中一些类。图中的虚线箭头表示类实现接口。实线箭头表示类扩展另一个类，接口扩展另一个接口。如果类实现接口，则其任何子类也（隐式）实现该接口。

![](img/85124354cf8e5cf8b578cdba2a298d9b_175_0.png)

图 5.7 一些 Java 集合类及其接口

