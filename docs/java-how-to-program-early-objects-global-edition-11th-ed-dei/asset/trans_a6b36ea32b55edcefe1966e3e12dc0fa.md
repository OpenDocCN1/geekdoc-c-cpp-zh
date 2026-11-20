

```java
// Fig. 20.3: GenericMethodTest.java
// Printing array elements using generic method printArray.

public class GenericMethodTest {
   public static void main(String[] args) {
      // create arrays of Integer, Double and Character
      Integer[] intArray = {1, 2, 3, 4, 5};
      Double[] doubleArray = {1.1, 2.2, 3.3, 4.4, 5.5, 6.6, 7.7};
      Character[] characterArray = {'H', 'E', 'L', 'L', 'O'};

      System.out.printf("%s%n", "Array intArray contains:");
      printArray(intArray); // pass an Integer array
      System.out.printf("%s%n", "Array doubleArray contains:");
      printArray(doubleArray); // pass a Double array
      System.out.printf("%s%n", "Array characterArray contains:");
      printArray(characterArray); // pass a Character array
   }

   // generic method printArray
   public static <T> void printArray(T[] inputArray) {
      // Display array elements
      for (T element : inputArray) {
         System.out.printf("%s ", element);
      }

      System.out.println();
   }
}
```

```
Array integerArray contains: 1 2 3 4 5
Array doubleArray contains: 1.1 2.2 3.3 4.4 5.5 6.6 7.7
Array characterArray contains: H E L L O
```

### 图 20.3 | 使用泛型方法 printArray 打印数组元素。

### 泛型方法的类型参数部分

所有泛型方法声明都有一个类型参数部分（第 20 行；本示例中的 <T>），它由尖括号界定，位于方法返回类型之前。每个类型参数部分包含一个或多个类型参数，用逗号分隔。类型参数（也称为类型变量）是指定泛型类型名称的标识符。类型参数可用于在泛型方法声明中声明返回类型、参数和局部变量，它们充当传递给泛型方法的参数类型的占位符，这些参数称为实际类型参数。泛型方法的主体声明方式与其他任何方法相同。类型参数只能表示引用类型——不能表示原始类型（如 int、double 和 char）。此外，方法声明中的类型参数名称必须与类型参数部分中声明的名称匹配。例如，第 22 行将 element 声明为类型 T，这与第 20 行声明的类型参数 (T) 匹配。类型参数在类型参数部分中只能声明一次，但可以在方法的参数列表中出现多次。例如，类型参数名称 T 在以下方法标题中出现了两次：

```
public static <T> T maximum(T value1, T value2)
```

不同泛型方法中的类型参数名称无需唯一。在方法 printArray 中，T 出现在与图 20.1 中重载的 printArray 方法将 Double 或 Character 指定为数组元素类型的同两个位置。printArray 的其余部分与图 20.1 中呈现的版本相同。

**良好编程实践 20.1**
字母 T（表示“type”）、E（表示“element”）、K（表示“key”）和 V（表示“value”）常用作类型参数。有关其他常用类型参数，请参阅 http://docs.oracle.com/javase/tutorial/java/generics/types.html。

*测试泛型 printArray 方法* 与图 20.1 类似，图 20.3 中的程序首先声明并初始化六个元素的 Integer 数组 integerArray（第 7 行）、七个元素的 Double 数组 doubleArray（第 8 行）和五个元素的 Character 数组 characterArray（第 9 行）。然后通过调用 printArray（第 12、14 和 16 行）输出每个数组——分别使用参数 integerArray、doubleArray 和 characterArray。当编译器遇到第 12 行时，它首先确定参数 integerArray 的类型（即 Integer[]），并尝试查找名为 printArray 且指定单个 Integer[] 参数的方法。本示例中不存在这样的方法。接下来，编译器确定是否存在名为 printArray 的泛型方法，该方法指定单个数组参数，并使用类型参数表示数组元素类型。编译器确定 printArray（第 20–27 行）匹配，并设置对该方法的调用。对第 14 行和第 16 行中 printArray 方法的调用重复相同的过程。

**常见编程错误 20.1**
如果编译器无法将方法调用与非泛型或泛型方法声明匹配，则会发生编译错误。

**常见编程错误 20.2**
如果编译器找不到与方法调用完全匹配的方法声明，但找到两个或多个可以满足方法调用的方法，则会发生编译错误。有关解析重载方法和泛型方法调用的完整详细信息，请参阅 http://docs.oracle.com/javase/tutorials/java/generics/genMethods.html。

除了设置方法调用之外，编译器还确定方法主体中的操作是否可以应用于数组参数中存储的类型的元素。本示例中对数组元素执行的唯一操作是输出其 String 表示形式。第 23 行对每个元素执行隐式 toString 调用。要使用泛型，数组的每个元素必须是类或接口类型的对象。由于所有对象都有 toString 方法，编译器确信第 23 行对 printArray 数组参数中的任何对象都执行了有效操作。类 Integer、Double 和 Character 的 toString 方法分别返回底层 int、double 或 char 值的 String 表示形式。

### *编译时的类型擦除*

当编译器将泛型方法 printArray 转换为 Java 字节码时，它会删除类型参数部分，并用实际类型替换类型参数。此过程称为类型擦除。默认情况下，所有泛型类型都替换为类型 Object。因此，方法 printArray 的编译版本如图 20.4 所示——此代码只有一份副本，用于示例中所有 printArray 调用。这与其他编程语言中的类似机制（例如 C++ 的模板）有很大不同，后者会为每个作为参数传递给方法的类型生成并编译单独的源代码副本。如您将在第 20.4 节中看到，泛型的转换和编译比我们在本节中讨论的内容要复杂一些。

通过在图 20.3 中将 printArray 声明为泛型方法，我们消除了对图 20.1 中重载方法的需求，并创建了一个可重用的方法，该方法可以输出包含对象的任何数组中元素的 String 表示形式。然而，这个特定示例本可以简单地声明如图 20.4 所示的 printArray 方法，使用 Object 数组作为参数。这将产生相同的结果，因为任何 Object 都可以作为 String 输出。在泛型方法中，当您对类型参数施加限制时，其优势会更加明显，如我们在下一节中所示。

```
public static void printArray(Object[] inputArray) {
   // display array elements
   for (Object element : inputArray) {
      System.out.printf("%s ", element);
   }

   System.out.println();
}
```

图 20.4 | 编译器执行类型擦除后的泛型方法 printArray。

## 20.4 其他编译时转换问题：将类型参数用作返回类型的方法

让我们考虑一个在返回类型和参数列表中都使用类型参数的泛型方法（图 20.5）。该应用程序使用泛型方法 maximum 来确定并返回其三个相同类型参数中的最大值。不幸的是，关系运算符 > 不能用于引用类型。但是，如果类实现了泛型接口 Comparable<T>（来自 java.lang 包），则可以比较同一类的两个对象。所有原始类型的包装类都实现此接口。泛型接口使您可以使用单个接口声明指定一组相关类型。Comparable<T> 对象具有 compareTo 方法。例如，两个 Integer 对象 integer1 和 integer2 可以使用表达式进行比较：

```
Integer.compareTo(1, 2)
```

当您声明实现 Comparable<T> 的类时，必须定义 compareTo 方法，使其比较该类两个对象的内容并返回比较结果。compareTo 方法必须返回：

- 0 如果对象相等，
- 如果 object1 小于 object2，则返回负整数，或
- 如果 object1 大于 object2，则返回正整数。

