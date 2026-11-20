

图 20.3 中的 printArray 可重载为专门针对 Strings 的版本，该版本以整齐的表格形式输出 Strings（参见练习 20.6）。

## 20.6 泛型类

一种数据结构（例如栈）可以 _独立于_ 其操作的元素类型来理解。泛型类提供了一种以类型独立的方式描述栈（或任何其他类）概念的手段。然后我们可以实例化泛型类的 _类型特定_ 对象。泛型为软件重用提供了绝佳的机会。

有了泛型类后，你可以使用简洁的表示法来指示应替换类类型参数的类型。在编译时，编译器确保你的代码的 _类型安全_，并使用第 20.3–20.4 节中描述的 _类型擦除_ 技术，使你的客户端代码能够与泛型类交互。

例如，一个泛型 Stack 类可以作为创建许多逻辑 Stack 类的基础（如，“Stack of Double”、“Stack of Integer”、“Stack of Character”、“Stack of Employee”）。这些类被称为参数化类或参数化类型，因为它们接受一个或多个类型参数。请回顾，类型参数仅表示 _引用类型_，这意味着 Stack 泛型类不能使用基本类型进行实例化。但是，我们可以实例化一个存储 Java 类型包装类对象的 Stack，并允许 Java 使用 _自动装箱_ 将基本类型值转换为对象。请回顾，当将基本类型值（例如 int）压入包含包装类对象（例如 Integer）的 Stack 时，会发生自动装箱。_自动拆箱_ 发生在从 Stack 弹出包装类对象并将其赋给基本类型变量时。

### 实现泛型 Stack 类

图 20.7 为演示目的声明了一个泛型 Stack 类——java.util 包中已包含一个泛型 Stack 类。泛型类声明与非泛型类声明类似，但类名后跟一个 _类型参数部分_（第 6 行）。在此示例中，类型参数 E 表示 Stack 将操作的 _元素类型_。与泛型方法一样，泛型类的类型参数部分可以有一个或多个由逗号分隔的类型参数。（你将在练习 20.8 中创建一个具有两个类型参数的泛型类。）在 Stack 类声明中，类型参数 E 贯穿始终，用于表示元素类型。此示例将 Stack 实现为 ArrayList。

```java
// Fig. 20.7: Stack.java
// Stack generic class declaration.
import java.util.ArrayList;
import java.util.NoSuchElementException;

public class Stack<E> {
   private final ArrayList<E> elements; // ArrayList stores stack elements

   // no-argument constructor creates a stack of the default size
   public Stack() {
      this(10); // default stack size
   }

   // constructor creates a stack of the specified number of elements
   public Stack(int capacity) {
      int initCapacity = capacity > 0 ? capacity : 10; // validate
      elements = new ArrayList<E>(initCapacity); // create ArrayList
   }

   // push element onto stack
   public void push(E pushValue) {
      elements.add(pushValue); // place pushValue on Stack
   }

   // return the top element if not empty; else throw exception
   public E pop() {
      if (elements.isEmpty()) // if stack is empty
         throw new NoSuchElementException("Stack is empty, cannot pop");
      // remove and return top element of Stack
      return elements.remove(elements.size() - 1);
   }
}
```

Stack 类将变量 elements 声明为 ArrayList<E>（第 7 行）。此 ArrayList 将存储 Stack 的元素。如你所知，ArrayList 可以动态增长，因此我们的 Stack 类的对象也可以动态增长。Stack 类的无参构造函数（第 10–12 行）调用单参数构造函数（第 15–18 行）来创建一个底层 ArrayList 容量为 10 个元素的 Stack。单参数构造函数也可以直接调用，以创建具有指定初始容量的 Stack。第 16 行验证构造函数的参数。第 17 行创建指定容量的 ArrayList（如果容量无效，则为 10）。

push 方法（第 21–23 行）使用 ArrayList 的 add 方法将压入的项追加到 ArrayList elements 的末尾。ArrayList 中的最后一个元素表示栈顶。

pop 方法（第 26–33 行）首先确定是否正在尝试从空 Stack 中弹出元素。如果是，第 28 行抛出 NoSuchElementException（java.util 包）。否则，第 32 行通过移除底层 ArrayList 的最后一个元素来移除 Stack 的顶部元素。

与泛型方法一样，在编译泛型类时，编译器会对类的类型参数进行擦除，并将其替换为其上界。对于 Stack 类（图 20.7），未指定上界，因此使用默认上界 Object。泛型类类型参数的作用域是整个类。但是，类型参数不能用于类的静态变量声明中。

### 测试泛型 Stack 类

现在，让我们考虑使用泛型 Stack 类（图 20.7）的应用程序（图 20.8）。图 20.8 中的第 11–12 行创建并初始化类型为 Stack<Double>（读作“Stack of Double”）和 Stack<Integer>（读作“Stack of Integer”）的变量。类型 Double 和 Integer 称为 Stack 的类型实参。编译器使用它们来替换类型参数，以便执行类型检查并在必要时插入强制转换操作。我们将稍后详细讨论强制转换操作。第 11–12 行以容量 5 实例化 doubleStack，并以容量 10（默认值）实例化 integerStack。第 15–16 行和第 19–20 行分别调用方法 testPushDouble（第 24–33 行）、testPopDouble（第 36–52 行）、testPushInteger（第 55–64 行）和 testPopInteger（第 67–83 行），以演示本示例中的两个 Stack。

```java
// Fig. 20.8: StackTest.java
// Stack generic class test program.
import java.util.NoSuchElementException;

public class StackTest {
   public static void main(String[] args) {
      double[] doubleElements = {1.1, 2.2, 3.3, 4.4, 5.5};
      int[] integerElements = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

      // Create a Stack<Double> and a Stack<Integer>
      Stack<Double> doubleStack = new Stack<>(5);
      Stack<Integer> integerStack = new Stack<>();

      // push elements of doubleElements onto doubleStack
      testPushDouble(doubleStack, doubleElements);
      testPopDouble(doubleStack); // pop from doubleStack

      // push elements of integerElements onto integerStack
      testPushInteger(integerStack, integerElements);
      testPopInteger(integerStack); // pop from integerStack
   }

   // test push method with double stack
   private static void testPushDouble(
      Stack<Double> stack, double[] values) {
      System.out.printf("%nPushing elements onto doubleStack%n");

      // push double to Stack
      for (double value : values) {
         System.out.printf("%.1f ", value);
         stack.push(value); // push onto doubleStack
      }
   }

   // test pop method with double stack
   private static void testPopDouble(Stack<Double> stack) {
      // pop elements from stack
      try {
         System.out.printf("%nPopping elements from doubleStack%n");
         double popValue; // store element removed from stack

         // remove all elements from Stack
         while (true) {
            popValue = stack.pop(); // pop from doubleStack
            System.out.printf("%.1f ", popValue);
         }
      }
      catch (NoSuchElementException noSuchElementException) {
         System.err.println();
         noSuchElementException.printStackTrace();
      }
   }

   // test push method with integer stack
   private static void testPushInteger(
      Stack<Integer> stack, int[] values) {
      System.out.printf("%n%sPushing elements onto integerStack%n");
      // push elements to Stack
      for (int value : values) {
         System.out.printf("%d ", value);
         stack.push(value); // push onto integerStack
      }
   }

   // test pop method with integer stack
   private static void testPopInteger(Stack<Integer> stack) {
      // pop elements from stack
      try {
         System.out.printf("%nPopping elements from integerStack%n");
         int popValue; // store element removed from stack

         // remove all elements from stack
         while (true) {
            popValue = stack.pop(); // pop from intStack
            System.out.printf("%d ", popValue);
         }
      }
      catch (NoSuchElementException noSuchElementException) {
         System.err.println();
         noSuchElementException.printStackTrace();
      }
   }
}
```

```
Pushing elements onto doubleStack
1.1 2.2 3.3 4.4 5.5
Popping elements from doubleStack
5.5 4.4 3.3 2.2 1.1
java.util.NoSuchElementException: Stack is empty, cannot pop
at Stack.pop(Stack.java:28)
at StackTest.testPopDouble(StackTest.java:44)
at StackTest.main(StackTest.java:16)
```

图 20.8 | 泛型 Stack 类测试程序。（第 2 部分，共 3 部分）。

