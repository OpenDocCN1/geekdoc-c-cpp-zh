

- 4. ref 和 out 在行为上有什么区别？

ref 要求调用方在传递前初始化相关变量。被调用方法可以更改（或不更改）ref 变量的值。out 要求变量在被调用方法返回前由该方法赋值。注意：这些关键字之前已在第 21 章“方法（简介）”中解释过。

- 5. 在下面的程序中，我们尝试在名为 Modify 的被调用方法中修改某些变量。请预测程序针对 int、使用关键字 ref 按引用传递的 int、int[]、string、string[] 和 StringBuilder 各自尝试修改时的输出。

```
using System;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        public static void Modify(int z1, ref int z2, int[] a, string str01, string[] sa01,
                                  StringBuilder sb01)
        {
            z1++; z2++;
            str01 = str01 + "Modified!"; // Try to modify the integers
            sb01.Append("Modified!"); // Try to modify the string
            sa01[0] += " Modified!"; // Try to modify the StringBuilder
            if (a.Length < 1) return; // Try to modify the string in the array
            for (int count = 0; count < a.Length; count++)
                a[count]++;
        }

        static void Main(string[] args)
        {
            int z1 = 500; int z2=221;
            int[] a = new int[] { 1, 2, 3, 4, 5 };
            string str01 = "Hello. ";
            string[] sArray01 = new String[] { "String element 0 " };
            StringBuilder sb01 = new StringBuilder("Hello. ");

            Modify(z1, ref z2, a, str01, sArray01, sb01);

            Console.WriteLine("1. Integer : z1={0}, z2={1}", z1, z2);
            Console.WriteLine("2. Int Array : The int array contents are : ");
            for (int count = 0; count < a.Length; count++)
                Console.WriteLine("{0}", a[count]);
            Console.WriteLine("3. String : {0}", str01);
            Console.WriteLine("4. String Array : sArray01[0]={0}", sArray01[0]);
            Console.WriteLine("5. StringBuilder: {0}", sb01);
            Console.ReadKey();
        }
    }
}
```

| Results | Explanation |
|---|---|
| 1. Integer : z1=500, z2=222; | 1. 传递的 int z1 不会被修改，因为整数是值类型。要修改值类型，必须按引用传递（使用 ref 或 out），就像对 z2 所做的那样。可以看出 z2 已成功修改。 |
| 2. Int Array : The int array contents are: 2 3 4 5 6 | 2. 数组是引用类型！因此，当我们将数组传递给方法时，传递的是数组的地址，从而隐式传递了其每个元素的地址。因此，尽管该数组是整数（值类型）的数组， |
| 3. String : Hello. | 3. 字符串未被修改。如前所述，字符串是不可变的引用类型，可以看作是以值类型的方式传递给其他方法。 |
| 4. String Array : sArray[0]=String element 0: Modified!! | 4. 数组是引用类型！因此其内容可以被被调用方法更改。 |
| 5. StringBuilder: Hello. Modified!! | 5. StringBuilder 是引用类型，因此其内容可以被修改。 |
| 6. 解释为什么前面示例中的字符串 str01 不可修改，但数组 sArray[0] 中的字符串在传递给另一个方法时是可修改的。 | 6. 当字符串变量 str01 传递给方法 Modify 时未被更改，因为如前所述，字符串是不可变的引用类型，并且以值类型的方式传递给其他方法。（字符串的不可变性在字符串章节中已讨论过）。那么，数组中的字符串为什么是可更改的呢？原因实际上是，字符串数组像任何其他数组一样是引用类型，因此在传递时，其地址（从而隐式地其内容的地址）也被传递，因此当目标方法修改数组中索引所指向的字符串时，由于它确实拥有目标字符串的地址，就能够更改该地址处的内容。 |

## 7. 传递对象

这段代码的预期输出是什么？

```
using System;
namespace PracticeYourCSharp
{
    public class Person
    {
        public string firstName;
        public string lastName;
    }
    class Program
    {
        public static void Modify(Person y)
        {
            y.firstName = "Me";
            y.lastName = "Myself";
        }
        static void Main(string[] args)
        {
            Person p = new Person(); //see class Person defined above
            Modify(p);
            Console.WriteLine("The person is: {0} {1}", p.firstName, p.lastName);
            Console.ReadKey();
        }
    }
}
```

输出：The person is: Me Myself

这里所展示的是：对象作为引用类型，传递的是其地址，因此其值可以被被调用方法修改。

具体发生的情况是：当对象被传递时，编译器本质上将方法 Modify 的声明中参数 y 设置为 Main 中 person p 的内存地址。现在我们有两个变量（Modify 中的 y 和 Main 中的 p）指向同一个对象。

请用这个类比来思考：我有一张写着某人地址的纸条，我想把地址给你。我可以把我的纸条给你，也可以把地址抄到另一张纸上并保留我的原纸条。在这种情况下，我把地址抄到了另一张纸上并给了你。

- 8. 如果 person p 按如下修改（以粗体显示）使用 ref 选项传递，与前一个练习的代码相比有什么不同？

```
public static void Modify(ref Person y)
{
    y.firstName = "Me";
    y.lastName = "Myself";
}
```

```
static void Main(string[] args)
{
    Person p = new Person();
    Modify(ref p);
    Console.WriteLine("The person is: {0} {1}", p.firstName, p.lastName);
    Console.ReadKey();
}
```

输出没有区别（如预期），但是，在这种情况下，我们实际上是将 Main 中的 p 传递给了方法 Modify！使用前一个练习中的类比，Main 实际上是把 Main 写有 p 地址的那张纸条给了 Modify。如果 Modify 丢失了纸条（通过在方法 Modify 中将 y 设置为 null），那么 Main 和 Modify 都将不再拥有该地址（即我们对该对象的任何引用都将丢失，实际上该对象本身也将在内存中丢失！）。实际上，一旦垃圾回收器看到没有对该对象的引用，它就会销毁该对象。

- 9. 预测这段代码的输出，其中我们在前面所示的方法 Modify 中将 y 设置为 null。

```
public static void Modify(ref Person y)
{
    y.firstName = "Me";
    y.lastName = "Myself";
    y = null;
}
```

```
static void Main(string[] args)
{
    Person p = new Person();
    Modify(ref p);
    Console.WriteLine("The person is: {0} {1}", p.firstName, p.lastName);
    Console.ReadKey();
}
```

当我们在 Main 中尝试打印 p.firstName 和 p.lastName 的值时，将发生 System.NullReferenceException 异常。这是因为，使用我们之前的类比：将写有地址的纸条传递给另一个方法，该方法随后“碎纸”了纸张（通过将 y 设置为 null），Main 不再知道在哪里找到 p 了！它（Main）将自己写有 p 地址的纸条给了 Modify，Modify 碎纸了这张纸，因此 Main 不再知道 p 在哪里！

- 10. 预测这段代码的输出。（在这段代码中，我们不再按引用传递 p，但在方法 Modify 中将 y 设置为 null）。

```
public static void Modify(Person y)
{
    y.firstName = "Me";
    y.lastName = "Myself";
    y = null;
}
```

```
static void Main(string[] args)
{
    Person p = new Person();
    Modify(p);
    Console.WriteLine("The person is: {0} {1}", p.firstName, p.lastName);
    Console.ReadKey();
}
```

输出：The person is Me Myself

