

对象的精确类，也可能是对象精确类所实现的接口。这提供了一种子类型多态。精确类是声明类型的子类型。大多数静态类型检查的、基于类的面向对象语言以类似方式提供多态。

这种多态有一个隐藏的代价。在编译时，当语言系统看到方法调用时，它知道对象的声明类型，但不一定知道对象的精确类。由于编译时不知道精确类，语言系统无法决定调用目标方法的哪个实现。它必须将决定推迟到运行时，此时对象的实际类已知。这种机制称为动态分派。C++将动态分派作为一种选项；在Java和大多数其他面向对象语言中，动态分派始终被使用。请记住Java中非面向对象的工作列表实现，其中每个方法都必须根据工作列表类型进行分支。动态分派必须执行完全相同的分支类型。由于这种隐藏的分支，多态方法调用会稍微减慢。（动态分派还要求语言系统在运行时表示对象的精确类。这可能会使对象在内存中占用稍多空间——尽管大多数面向对象语言有其他功能，这些功能已经要求每个对象携带关于其精确类的信息。）

为了支持这种多态，语言必须提供某种方式让类拥有超类型。Java有两种方法：实现接口和扩展基类。当类实现接口时，它只获得超类型。它必须实现符合指定接口类型所需的方法。当类扩展基类时，它既获得超类型又继承实现。它将基类作为超类型，并继承基类的所有方法和字段定义。

借助这两种重叠的机制，Java在获得超类型和继承实现之间做出了部分区分。其他面向对象语言在分离继承的这两个方面的程度上各不相同。C++提供的分离程度低于Java。它只有一种通用继承机制，派生类从其基类同时获得超类型和实现。（如果基类未指定任何实现，派生类只获得类型。使用私有继承，派生类可以隐藏继承的类型，实际上只获得实现。）相比之下，Sather比Java提供了更多的继承两个方面的分离——实际上是完全分离。Sather类可以包含其他类，在这种情况下它只获得实现而不获得类型。类还可以声明它是抽象类（Sather中接口的等价物）的子类，在这种情况下它只获得超类型而不获得实现。

一些面向对象语言不是静态类型检查的。Smalltalk和Self是两个例子。Smalltalk实现方法调用的方式与前一节中的面向对象ML示例类似。要调用对象的方法，你向对象发送一条包含方法名称及任何参数的消息。对象可能能够也可能不能响应该特定消息，但编译时不会进行任何检查。（在运行时，如果语言系统发现对象的类无法处理该消息，它会尝试超类，依此类推，直到根类。）这是完全的自由。任何对象的任何方法都可以在任何上下文中调用。多态是获得这种自由的一部分，而无需放弃静态类型检查的好处。它与根本不进行静态类型检查的Smalltalk等语言无关。

## 16.4 结论

许多程序员只接触过Java语言这一种面向对象。这种陋见有时会导致一对误解：认为面向对象编程等同于使用面向对象语言，以及认为使用面向对象语言等同于使用Java。本章试图消除这两种误解。

消除这种误解，正是编程语言研究的真谛，也是本书的主旨。掌握多门语言——尤其是几门截然不同的语言——能提供视角，帮助区分通用原则与语言特有的怪癖。

这种国际化视角对面向对象编程和语言尤其重要，因为它们很时髦且发展迅速。本章避免给出面向对象的定义，不仅因为没有广泛接受的定义（也为了避免让读者感到无聊），还因为面向对象是一个不断变化的目标。没有一种面向对象编程风格。新的风格正在演变。也没有一组特定的特征使语言成为面向对象。关于这一点的看法正在演变，而且毫无疑问，尚未发明的新面向对象语言特征还会出现。

## 练习

练习1 在ML中实现一个面向对象队列，使用与第300页开始的栈示例相同的消息传递风格。你的队列应该处理栈处理的相同消息（Add、HasMore和Remove）。

练习2 下面的Java类FormattedInteger存储一个整数值。它有getInt和setInt方法来获取和设置存储的值。它还有getString和setString方法，允许客户端使用字符串表示来获取和设置存储的值。该类处理三种不同的字符串表示：普通有符号十进制整数，例如"-2"；以"0x"开头的十六进制整数，例如"0xfffffffe"；以及以"0"开头的八进制整数，例如"037777777776"。（这三个示例都是同一个数字的字符串表示。）该类使用枚举来编码它将理解的三种格式之一。setString方法是唯一稍微复杂的方法。它检查字符串以确保其具有适当的格式，如果有任何问题则返回错误消息。以下是该类的代码，也可在本书的网站上找到（http://www.webber-labs.com/mpl.html）：

```java
public class FormattedInteger {
    public static final int HEX = 0;
    public static final int PLAIN = 1;
    public static final int OCTAL = 2;
    private int value;
    private int format;
    public FormattedInteger(int f) {
        format = f;
    }
    public int getInt() {
        return value;
    }
    public String getString() {
        String result = null;
        if (format == HEX)
            result = "0x" + Integer.toHexString(value);
        else if (format == PLAIN)
            result = Integer.toString(value);
        else if (format == OCTAL)
            result = "0" + Integer.toOctalString(value);
        return result;
    }
    public void setInt(int v) {
        value = v;
    }
    public String setString(String s) {
        if (format == HEX) {
            if (!(s.startsWith("0x")))
                return "Hex strings must start with \"0x\".\n";
            int i = 2;
            while (i < s.length()) {
                char c = s.charAt(i);
                if (!((c >= '0' && c <= '9') ||
                    ((c >= 'a' && c <= 'f') ||
                    (c >= 'A' && c <= 'F'))))
                    return "Hex digits are 0..9 and A..F" +
                        " (or a..f).";
                i++;
            }
            value = (int) Long.parseLong(s.substring(2), 16);
        } else if (format == PLAIN) {
            boolean negative = false;
            if (s.charAt(0) == '-') {
                negative = true;
                s = s.substring(1);
            } else if (s.charAt(0) < '0' || s.charAt(0) > '9')
                return "First char must be a decimal digit" +
                    " or a minus sign.";
            int i = 0;
            while (i < s.length()) {
                char c = s.charAt(i);
                if (!(c >= '0' && c <= '9'))
                    return "Decimal digits must be 0..9";
                i++;
            }
            value = Integer.parseInt(s);
            if (negative) value = -value;
        } else {
            if (s.charAt(0) != '0')
                return "Octal requires a leading zero.";
            int i = 0;
            while (i < s.length()) {
                char c = s.charAt(i);
                if (!(c >= '0' && c <= '7'))
                    return "Octal digits must be 0..7";
                i++;
            }
            value = (int) Long.parseLong(s, 8);
            return "";
        }
    }
}
```

