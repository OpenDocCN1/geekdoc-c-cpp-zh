

```scala
class Complex(val re: Double, val im: Double) {
  def + (x: Complex) =
    new Complex(re + x.re, im + x.im)
  // def + (x: Double) =
  // new Complex(re + x, im)

  def new Complex(re: Double, val im: Double) {
    def + (x: Complex) =
      new Complex(re + x.re, im + x.im)
    def unary_- = new Complex(-re, -im)
    def * (x: Complex) =
      new Complex(re * x.re - im * x.im,
                  re * x.im + im * x.re)
    def / (y: Complex) = {
      val denom = y.re * y.re + y.im * y.im
      new Complex((y.re * re + y.im * y.im) / denom,
                  (im * y.re - re * y.im) / denom)
    }
  }

  def ~ (exponent: Int): Complex =
    if(exponent == 0) Complex(1)(0)
    else if(exponent == 1) this
    else this * (this^(exponent-1))

  def toPolar = (radius, theta)
  private def radius = scala.math.sqrt(re*re + im*im)
  private def theta = scala.math.atan2(re, im)
  override def toString =
    if (re == 0 && im == 0) "0"
    else if (im == 0) re.toString
    else if (re == 0) im + "i"
    else re + (if (im < 0) "" else "+") + im + "i"
}

object Complex{
  def apply(re: Double) (im: Double) = new Complex(re, im)
}

def zeroReal = Complex(0.0) _
object i extends Complex(0.0, 1.0)
implicit def DoubleToComplex(d: Double) = Complex(d)(0.0)
```

图 1.1 实现复数的Scala轻量级用户定义类型。

简而言之，运算符重载是一种设施，允许用户为任何现有运算符提供额外功能。更进一步，可以将新字面量定义为运算符。

在Scala中，符号//开始一条注释，该注释延伸到当前源行的末尾。因此，+的第二个定义，即被注释掉的那个，在将持有复数的变量与数字字面量相加时（例如，a+3）应该很有用。然而，这种方法不能用于处理相反的情况，即它无法执行类似3+a的加法。幸运的是，有其他更好的方法来处理此类问题。例如，可以通过定义执行此转换的函数，将数字字面量隐式转换为适当类型的对象：

```
implicit def doubleToComplex(x: Double) : Complex =
 new Complex(x, 0.0)
implicit def intToComplex (x: Int) : Complex =
 new Complex(x, 0.0)
```

现在，以下命令

```
val i = new Complex(0,1)
var x = +i9.0; var y = -8*i;
println("x = " + x + " y = " + y)
```

将在我们的计算机屏幕上打印以下内容：

```
x = 9.0+1.0i y = -8.0+1.0i
```

这里，关键字val表示声明的变量的值不能更改。另一方面，使用var关键字声明的变量是真正的变量，也就是说，它们可以随时间改变其值。

类Complex展示了定义其他数值类型是多么容易。例如，任何编程语言中有一些编程经验的读者，应该都能毫不困难地为四元数（即，复数的非交换扩展）和/或八元数（即，四元数的非结合扩展）定义轻量级用户定义数据类型。

尽管Steele对具有迄今所展示的功能的语言会非常满意，但能够定义新控制结构将是一个绝妙的主意。例如，虽然可以使用while反复执行一段代码，但拥有一个类似于while结构但又不完全相同的重复结构将很好。while结构检查表达式的真值，如果为真则执行一段代码，否则中止。然后它再次检查同一表达式的真值，如果再次为真则再次执行该段代码，如此循环，直到表达式变为假。现在假设我们想要构建一个循环，它应该执行一段代码，然后检查一个条件，如果条件的否定为真，那么它应该执行第二段代码并重复相同的过程，否则中止。这个由Dahl在[42]中提出的迭代结构，可能具有以下一般形式：

```
loop
commands
until cond
commands
repeat
```

在Scala中，定义一个实现此结构功能的函数并不困难，而无需向语言添加语法糖。诀窍是在过程定义中使用按名调用：

```
def loop(pre: => Unit)(cond: => Boolean)
(post: => Unit): Unit = {
  pre
  if (!cond) {
    post
    loop(pre)(cond)(post)
  }
  else
    ()
}
```

关于这个函数真正令人惊讶的是，当它被调用时，pre和post都可以是真正的代码片段！以下是该函数的一个简单用法示例：

```
var x=6; var y=0
loop {
x=x-1
y=y+1
} (x == 0 ) // /cond must be on the same line
println(x) //as the closing curly bracket
println(y)
}
```

当这段代码执行时，它将在计算机屏幕上打印数字5、1、4、2、3、3、2、4、1和5。太神奇了，不是吗？但是，如果可以定义新控制结构，能够改变一串单词的语义岂不更好？我们不认为这是一个非常好的主意。例如，PL/I编程语言中的以下代码片段正好说明了为什么改变单词的含义不是一个非常好的主意：

```
DO DO = 1 TO 10;
CALL PRINT(DO);
END;
```

## 1.4 Scala：超越Java编程语言

诚然，Java编程语言是一种非常流行的编程语言。该语言的流行归功于包括以下在内的多个原因。

- Java是一种面向对象的语言。
- Java的编译器生成针对Java虚拟机（JVM）的代码，该虚拟机已移植到许多不同的计算机架构和平台，并且可免费获得，从而使程序真正可移植。
- Java拥有庞大的应用程序编程接口（API），为从计算机-电话集成呼叫控制到高级图像处理和MP3播放提供支持。

Java编程语言及其底层技术的成功对编程语言的发展产生了深远影响。特别是，出现了两种基本设计哲学。第一种设计哲学基于设计和实现类似于JVM的新虚拟机的理念。C# [31]及其关联的.NET框架（即，其虚拟机）是两个例子。第二种设计哲学要聪明得多——无需重新发明轮子，只需使用它！因此，大量编程语言在JVM之上实现，使这些语言立即可用于多个不同的计算机平台。此外，语言设计者可以选择直接向语言用户提供对Java API的访问，从而使这些语言特别强大。这一哲学已被许多编程语言采用，包括由Rich Hickey开发的Clojure、基于James Strachan提出的理念的Groovy [8]、运行在JVM之上的Ruby变体JRuby（Ruby由Yukihiro “matz” Matsumoto设计），以及由Martin Odersky设计的Scala。

除了迄今所展示的理念之外，所有这些语言都共享一些优秀的设计原则。例如，所有值都是对象，并且可以轻松地向现有类型添加方法，从而扩展这些“值”的功能。尽管如此，Scala是唯一以如此无缝的方式整合这些以及许多其他重要特性的语言。因此，Scala是Stuart Halloway在其博客中所谓的“Java.next”语言的最佳示例。有人可能会说Scala是Java.next，因为它包含Java编程语言的所有特性，同时还包含许多特性（例如，闭包、特质和模式匹配），这些特性可能会进入未来的Java版本。由于Scala的设计者编写了两个版本的官方Java编译器，Scala的编译器生成的输出与官方Java编译器生成的输出一样快速可靠。然而，

