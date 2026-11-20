

### 常见编程错误 21.2
如果编译器无法将方法调用与非泛型或泛型方法声明匹配，则会发生编译错误。

### 常见编程错误 21.3
如果编译器找不到与方法调用完全匹配的方法声明，但找到两个或多个可以满足该方法调用的方法，则会发生编译错误。

除了设置方法调用之外，编译器还确定方法体中的操作是否可以应用于数组参数中存储的类型的元素。本示例中对数组元素执行的唯一操作是输出其字符串表示形式。第 26 行对每个元素执行隐式 `toString` 调用。要使用泛型，数组的每个元素必须是类或接口类型的对象。由于所有对象都有 `toString` 方法，编译器确信第 26 行对 `printArray` 的数组参数中的任何对象执行的是有效操作。类 `Integer`、`Double` 和 `Character` 的 `toString` 方法分别返回底层 `int`、`double` 或 `char` 值的 `String` 表示形式。

## 编译时擦除

当编译器将泛型方法 `printArray` 翻译成 Java 字节码时，它会删除类型参数部分，并用实际类型替换类型参数。此过程称为擦除。默认情况下，所有泛型类型都替换为类型 `Object`。因此，方法 `printArray` 的编译版本如图 21.4 所示——此代码只有一份副本，用于示例中所有 `printArray` 调用。这与其他类似机制（例如 C++ 的模板）有很大不同，后者会为每个作为参数传递给方法的类型生成并编译单独的源代码副本。如您将在第 21.4 节中看到，泛型的翻译和编译比本节讨论的内容要复杂一些。

通过在图 21.3 中将 `printArray` 声明为泛型方法，我们消除了对图 21.1 中重载方法的需求，节省了 19 行代码，并创建了一个可重用的方法，该方法可以输出包含对象的任何数组中元素的 `String` 表示形式。但是，这个特定示例本可以简单地像图 21.4 所示声明 `printArray` 方法，使用 `Object` 数组作为参数。这将产生相同的结果，因为任何 `Object` 都可以作为 `String` 输出。在泛型方法中，当方法还使用类型参数作为方法的返回类型时，其优势才会显现出来，我们将在下一节中演示。

```
public static void printArray( Object[] inputArray )
{ // display array elements
   for ( Object element : inputArray )
      System.out.printf( "%s ", element );
System.out.println();
} // end method printArray
```

图 21.4 | 编译器执行擦除后的泛型方法 printArray。

## 21.4 其他编译时翻译问题：将类型参数用作返回类型的方法

让我们考虑一个泛型方法示例，其中类型参数用于返回类型和参数列表（图 21.5）。该应用程序使用泛型方法 maximum 来确定并返回其三个相同类型参数中的最大值。不幸的是，关系运算符 > 不能与引用类型一起使用。但是，如果类实现了泛型接口 Comparable<T>（包 java.lang），则可以比较同一类的两个对象。所有原始类型的包装类都实现了此接口。与泛型类一样，泛型接口允许您使用单个接口声明指定一组相关类型。Comparable<T> 对象具有 compareTo 方法。例如，如果我们有两个 Integer 对象 integer1 和 integer2，则可以使用表达式进行比较：

```
integer1.compareTo( integer2 )
```

当您声明实现 Comparable<T> 的类时，您有责任声明 compareTo 方法，使其比较该类两个对象的内容并返回比较结果。如接口 Comparable<T> 的文档中所规定，如果对象相等，compareTo 必须返回 0；如果 object1 小于 object2，则返回负整数；如果 object1 大于 object2，则返回正整数。例如，类 Integer 的 compareTo 方法比较两个 Integer 对象中存储的 int 值。实现接口 Comparable<T> 的一个好处是，Comparable<T> 对象可以与类 Collections（包 java.util）的排序和搜索方法一起使用。我们在第 20 章中讨论了这些方法。在本示例中，我们将在方法 maximum 中使用 compareTo 方法来帮助确定最大值。

```
// Fig. 21.5: MaximumTest.java
// Generic method maximum returns the largest of three objects.

public class MaximumTest
{
   public static void main( String[] args )
   {
      System.out.printf( "maximum of %d, %d and %d is %d\n\n", 3, 4, 5,
         maximum( 3, 4, 5 ) );
      System.out.printf( "maximum of %.1f, %.1f and %.1f is %.1f\n\n",
         6.6, 8.8, 7.7, maximum( 6.6, 8.8, 7.7 ) );
      System.out.printf( "maximum of %s, %s and %s is %s\n", "pear",
         "apple", "orange", maximum( "pear", "apple", "orange" ) );
   } // end main

   // determines the largest of three Comparable objects
   public static < T extends Comparable< T > > T maximum( T x, T y, T z )
   {
      T max = x; // assume x is initially the largest

      if ( y.compareTo( max ) > 0 )
         max = y; // y is the largest so far
23
24 if ( z.compareTo( max ) > 0 )
25 max = z; // z is the largest
26
27 return max; // returns the largest object
28 } // end method maximum
29 } // end class MaximumTest
```

```
Maximum of 3, 4 and 5 is 5
Maximum of 6.6, 8.8 and 7.7 is 8.8
Maximum of pear, apple and orange is pear
```

图 21.5 将类型参数上界应用于泛型方法 maximum。（第 2 部分，共 2 部分。）

### 泛型方法 maximum

泛型方法 maximum（第 17–28 行）将类型参数 T 用作方法 maximum 的返回类型（第 17 行）、方法参数 x、y 和 z 的类型（第 17 行）以及局部变量 max 的类型（第 19 行）。类型参数部分指定 T extends Comparable<T>——只有实现接口 Comparable<T> 的类的对象才能与此方法一起使用。在此情况下，Comparable 被称为类型参数的 **上界**。默认情况下，Object 是上界。限制参数的类型参数声明始终使用关键字 extends，无论类型参数是扩展类还是实现接口。此类型参数比图 21.3 中为 printArray 指定的类型参数更具限制性，后者能够输出包含任何类型对象的数组。使用 Comparable<T> 对象的限制很重要，因为并非所有对象都可以比较。但是，Comparable<T> 对象保证具有 compareTo 方法。

方法 maximum 使用与第 6.4 节中相同的算法来确定其三个参数中的最大值。该方法假设其第一个参数（x）是最大的，并将其分配给局部变量 max（第 19 行）。接下来，第 21–22 行的 if 语句确定 y 是否大于 max。该条件使用表达式 y.compareTo(max) 调用 y 的 compareTo 方法，该方法返回负整数、0 或正整数，以确定 y 与 max 的关系。如果 compareTo 的返回值大于 0，则 y 更大，并将其分配给变量 max。同样，第 24–25 行的 if 语句确定 z 是否大于 max。如果是，第 25 行将 z 分配给 max。然后第 27 行将 max 返回给调用者。

### 调用方法 maximum

在 main（第 6–14 行）中，第 9 行使用整数 3、4 和 5 调用 maximum。当编译器遇到此调用时，它首先查找接受三个 int 类型参数的 maximum 方法。不存在这样的方法，因此编译器查找可使用的泛型方法并找到泛型方法 maximum。但是，请记住，泛型方法的参数必须是引用类型。因此，编译器将三个 int 值自动装箱为 Integer 对象，并指定将这三个 Integer 对象传递给 maximum。类 Integer（包 java.lang）实现 Comparable<Integer> 接口，使得 compareTo 方法比较两个 Integer 对象中的 int 值。因此，Integer 是方法 maximum 的有效参数。当表示最大值的 Integer 被重

