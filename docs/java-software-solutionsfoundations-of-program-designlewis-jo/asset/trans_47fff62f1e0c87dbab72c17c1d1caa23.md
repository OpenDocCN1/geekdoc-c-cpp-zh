

## 清单 7.3（续）

```
r4 = r1.add(r2);
r5 = r1.subtract(r2);
r6 = r1.multiply(r2);
r7 = r1.divide(r2);

System.out.println("r1 + r2: " + r4);
System.out.println("r1 - r2: " + r5);
System.out.println("r1 * r2: " + r6);
System.out.println("r1 / r2: " + r7);
}
}
```

## 输出

第一个有理数: 3/4
第二个有理数: 1/3
r1 和 r2 不相等。
r1 的倒数是: 4/3
r1 + r2: 13/12
r1 - r2: 5/12
r1 * r2: 1/4
r1 / r2: 9/4

有理数类在清单 7.4 中显示。在检查此类时，请记住，从有理数类创建的每个对象都表示一个单一的有理数。有理数类包含对有理数的各种操作，例如加法和减法。

## 清单 7.4

```
//********************************************************************
// RationalNumber.java Author: Lewis/Loftus
// Represents one rational number with a numerator and denominator.
//********************************************************************

public class RationalNumber
{
   private int numerator, denominator;

//--------------------------------------------------------------
// Constructor: Sets up the rational number by ensuring a nonzero
// denominator and making only the numerator signed.
//--------------------------------------------------------------
public RationalNumber (int numer, int denom)
{
    if (denom == 0)
        denom = 1;

    // Make the numerator "store" the sign
    if (denom < 0)
    {
        numer = numer * -1;
        denom = denom * -1;
    }

    numerator = numer;
    denominator = denom;

    reduce();
}

//--------------------------------------------------------------
// Returns the numerator of this rational number.
//--------------------------------------------------------------
public int getNumerator ()
{
    return numerator;
}

//--------------------------------------------------------------
// Returns the denominator of this rational number.
//--------------------------------------------------------------
public int getDenominator ()
{
    return denominator;
}

//--------------------------------------------------------------
// Returns the reciprocal of this rational number.
//--------------------------------------------------------------
public RationalNumber reciprocal ()
{
    return new RationalNumber (denominator, numerator);
}

//--------------------------------------------------------------
// Adds this rational number to the one passed as a parameter.
// A common denominator is found by multiplying the individual
// denominators.
//
// ----------------------------------------------------------
public RationalNumber add (RationalNumber op2)
{
    int commonDenominator = denominator * op2.getDenominator();
    int numerator1 = numerator * op2.getDenominator();
    int numerator2 = op2.getNumerator() * denominator;
    int sum = numerator1 + numerator2;

    return new RationalNumber (sum, commonDenominator);
}

//--------------------------------------------------------------
// Subtracts the rational number passed as a parameter from this
// rational number.
//
// ----------------------------------------------------------
public RationalNumber subtract (RationalNumber op2)
{
    int commonDenominator = denominator * op2.getDenominator();
    int numerator1 = numerator * op2.getDenominator();
    int numerator2 = op2.getNumerator() * denominator;
    int difference = numerator1 - numerator2;

    return new RationalNumber (difference, commonDenominator);
}

//--------------------------------------------------------------
// Multiplies this rational number by the one passed as a
// parameter.
//
// ----------------------------------------------------------
public RationalNumber multiply (RationalNumber op2)
{
    int numer = numerator * op2.getNumerator();
    int denom = denominator * op2.getDenominator();

    return new RationalNumber (numer, denom);
}

//--------------------------------------------------------------
// Divides this rational number by the one passed as a parameter
// by multiplying by the reciprocal of the second rational.
//
// ----------------------------------------------------------
public RationalNumber divide (RationalNumber op2)
{
   return multiply (op2.reciprocal());
}

//--------------------------------------------------
// Determines if this rational number is equal to the one passed
// as a parameter. Assumes they are both reduced.
//--------------------------------------------------
public boolean isLike (RationalNumber op2)
{
   return ( numerator == op2.getNumerator() &&
            denominator == op2.getDenominator() );
}

//--------------------------------------------------
// Returns this rational number as a string.
//--------------------------------------------------
public String toString ()
{
   String result;
   if (numerator == 0)
      result = "0";
   else
      if (denominator == 1)
         result = numerator + "";
      else
         result = numerator + "/" + denominator;
   return result;
}

//--------------------------------------------------
// Reduces this rational number by dividing both the numerator
// and the denominator by their greatest common divisor.
//--------------------------------------------------
private void reduce ()
{
   if (numerator != 0)
   {
      int common = gcd (Math.abs(numerator), denominator);
      numerator = numerator / common;
      denominator = denominator / common;
   }
}

// Computes and returns the greatest common divisor of the two
// positive parameters. Uses Euclid's algorithm.
//---------------------------------------------------------
private int gcd (int num1, int num2)
{
   while (num1 != num2)
      if (num1 > num2)
         num1 = num1 - num2;
      else
         num2 = num2 - num1;

   return num1;
}
}
```

有理数类的方法，如 add、subtract、multiply 和 divide，使用正在执行该方法的有理数对象作为第一个（左）操作数，并使用作为参数传递的有理数对象作为第二个（右）操作数。

有理数类的 isLike 方法用于确定两个有理数是否本质相等。因此，诱人地将该方法命名为 equals，类似于用于比较 String 对象的方法（在第 5 章中讨论）。但是，在第 9 章中，我们将讨论由于继承，equals 方法有些特殊，并且应该以特定方式实现。因此，为了避免混淆，我们暂时将此方法命名为 isLike。

请注意，有理数类中的一些方法（包括 reduce 和 gcd）被声明为私有可见性。这些方法是私有的，因为我们不希望它们从 RationalNumber 对象外部直接执行。它们仅存在以支持对象的其他服务。

## 聚合

有些对象由其他对象组成。例如，一辆汽车由其发动机、底盘、车轮和其他几个部件组成。这些其他部件中的每一个都可以被视为一个独立的对象。因此，我们可以说汽车是一个聚合——它至少部分地由其他对象组成。聚合有时被描述为 has-a 关系。例如，一辆汽车有一个底盘。

### 关键概念
聚合对象由其他对象组成，形成 has-a 关系。

在软件世界中，我们将 *聚合对象* 定义为任何包含对其他对象的引用作为实例数据的对象。例如，Account 对象包含（among other things）一个表示账户所有者姓名的 String 对象。我们有时会忘记字符串是对象，但从技术上讲，这使得每个 Account 对象都成为一个聚合对象。

聚合是一种特殊的依赖关系。也就是说，部分由另一个类定义的类依赖于该类。聚合对象的方法通常会调用其组成对象的方法。

让我们考虑另一个示例。清单 7.5 中显示的程序 StudentBody 创建两个 Student 对象。每个 Student 对象部分地由两个 Address 对象组成，一个用于学生在学校的地址，另一个用于学生的家庭地址。main 方法只不过是创建 Student 对象并将其打印出来。再次，我们将对象传递给 println 方法，依赖于对 toString 方法的自动调用，以创建适合打印的对象的有效表示。

清单 7.6 中显示的 Student 类表示一个单一的学生。如果要表示学生的所有方面，此类将需要大幅扩展。我们目前故意保持简单，以便清楚地显示对象聚合。Student 类的实例数据包括对两个 Address 对象的引用。在创建学生的字符串表示时，我们在 toString 方法中引用这些对象。通过将 Address 对象与另一个字符串连接，Address 中的 toString 方法会被自动调用。

## 清单 7.5

```
//********************************************************************
//  StudentBody.java       Author: Lewis/Loftus
//
//  Demonstrates the use of an aggregate class.
//********************************************************************

public class StudentBody
{
   //-----------------------------------------------------------------
   //  Creates some Address and Student objects and prints them.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      Address school = new Address ("800 Lancaster Ave.", "Villanova",
                                     "PA", 19085);
      Address jHome = new Address ("21 Jump Street", "Lynchburg",
                                     "VA", 24551);
```

