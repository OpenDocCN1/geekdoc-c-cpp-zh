

## 清单 7.14

```java
//****************************************************
// PigLatinTranslator.java      Author: Lewis/Loftus
//
// Represents a translator from English to Pig Latin.  Demonstrates
// method decomposition.
//****************************************************

import java.util.Scanner;

public class PigLatinTranslator
{
   //-----------------------------------------------------------------
   //  Translates a sentence of words into Pig Latin.
   //-----------------------------------------------------------------
   public static String translate (String sentence)
   {
      String result = "";

      sentence = sentence.toLowerCase();

      Scanner scan = new Scanner (sentence);

      while (scan.hasNext())
      {
         result += translateWord (scan.next());
         result += " ";
      }

      return result;
   }

   //-----------------------------------------------------------------
   //  Translates one word into Pig Latin.  If the word begins with a
   //  vowel, the suffix "yay" is appended to the word.  Otherwise,
   //  the first letter or two are moved to the end of the word,
   //  and "ay" is appended.
   //-----------------------------------------------------------------
   private static String translateWord (String word)
   {
      String result = "";

      if (beginsWithVowel(word))
         result = word + "yay";
      else
         if (beginsWithBlend(word))
            result = word.substring(2) + word.substring(0,2) + "ay";
         else
            result = word.substring(1) + word.charAt(0) + "ay";

      return result;
   }

   //--------------------------------------------------
   // Determines if the specified word begins with a vowel.
   //--------------------------------------------------
   private static boolean beginsWithVowel (String word)
   {
      String vowels = "aeiou";

      char letter = word.charAt(0);

      return (vowels.indexOf(letter) != -1);
   }

   //--------------------------------------------------
   // Determines if the specified word begins with a particular
   // two-character consonant blend.
   //--------------------------------------------------
   private static boolean beginsWithBlend (String word)
   {
      return ( word.startsWith ("sc") || word.startsWith ("sh") ||
               word.startsWith ("bl") || word.startsWith ("sk") ||
               word.startsWith ("ch") || word.startsWith ("sl") ||
               word.startsWith ("cl") || word.startsWith ("sm") ||
               word.startsWith ("cr") || word.startsWith ("sn") ||
               word.startsWith ("dr") || word.startsWith ("sp") ||
               word.startsWith ("dw") || word.startsWith ("sq") ||
               word.startsWith ("fl") || word.startsWith ("st") ||
               word.startsWith ("fr") || word.startsWith ("sw") ||
               word.startsWith ("gl") || word.startsWith ("th") ||
               word.startsWith ("gr") || word.startsWith ("tr") ||
               word.startsWith ("kl") || word.startsWith ("tw") ||
               word.startsWith ("ph") || word.startsWith ("wh") ||
               word.startsWith ("pl") || word.startsWith ("wr") );
   }
}
```

将整个句子翻译成猪拉丁文并非易事。如果写在一个大方法中，它会非常长且难以理解。更好的解决方案，如在 PigLatinTranslator 类中实现的那样，是分解 translate 方法，并使用几个其他支持方法来帮助完成任务。

translate 方法使用 Scanner 对象将字符串分隔为单词。回顾一下，Scanner 类（在第 3 章中讨论过）的一个作用是将字符串分隔为称为标记的较小元素。在此例中，标记由空格字符分隔，因此我们可以使用默认的空白分隔符。PigLatin 程序假设输入中不包含标点符号。

translate 方法将每个单词传递给私有支持方法 translateWord。即使翻译单个单词的工作也有些复杂，因此 translateWord 方法使用了另外两个私有方法，即 beginsWithVowel 和 beginsWithBlend。

beginsWithVowel 方法返回一个布尔值，指示作为参数传递的单词是否以元音开头。请注意，该方法的代码不是单独检查每个元音，而是声明一个包含所有元音的字符串，然后调用 String 类的 indexOf 方法来确定单词的第一个字符是否在元音字符串中。如果找不到指定字符，indexOf 方法返回 -1。

beginsWithBlend 方法也返回一个布尔值。方法体仅包含一个带有大型表达式的 return 语句，该表达式多次调用 String 类的 startsWith 方法。如果这些调用中有任何一个返回 true，则 beginsWithBlend 方法也返回 true。

请注意，translateWord、beginsWithVowel 和 beginsWithBlend 方法均声明为私有可见性。它们不打算直接为类外部的客户端提供服务。相反，它们存在是为了帮助 translate 方法（这是该类中唯一的真正服务方法）完成其工作。通过将它们声明为私有可见性，它们无法从此类之外调用。例如，如果 PigLatin 类的 main 方法尝试调用 translateWord 方法，编译器将发出错误消息。

### 图 7.4 PigLatin 程序的 UML 类图

![](img/1efaab5d34a978460f04ec9facb45c1a_362_0.png)

## 再论方法参数

与方法设计相关的另一个重要问题是将参数传递给方法的方式。在 Java 中，所有参数均按值传递。也就是说，调用中实际参数的当前值会被复制到方法标题中的形式参数中。我们在第 4 章中提到过这个问题；现在让我们更详细地探讨它。

本质上，参数传递就像一条赋值语句，将实际参数中存储的值的副本赋给形式参数。在方法内部对形式参数进行更改时，必须考虑这个问题。形式参数是传入值的单独副本，因此对其所做的任何更改都不会影响实际参数。控制权返回到调用方法后，实际参数将具有调用方法之前的相同值。

> **关键概念**
> 
> 当将对象传递给方法时，实际参数和形式参数将成为别名。

然而，当我们将对象传递给方法时，实际上是传递该对象的引用。被复制的值是对象的地址。因此，形式参数和实际参数彼此成为别名。如果我们通过方法内部的形式参数引用更改对象的状态，那么我们正在更改实际参数引用的对象，因为它们引用同一个对象。另一方面，如果我们更改形式参数引用本身（例如，使其指向一个新对象），我们并没有改变实际参数仍然引用原始对象这一事实。

清单 7.15 中的程序说明了参数传递的细微差别。请仔细跟踪此程序的处理过程，并注意输出的值。ParameterTester 类包含一个 main 方法，该方法调用 ParameterModifier 对象中的 changeValues 方法。changeValues 的两个参数是 Num 对象，每个对象仅存储一个整数值。另一个参数是原始整数值。

### 清单 7.15

```java
//********************************************************************
//
// ParameterTester.java       Author: Lewis/Loftus
//
// Demonstrates the effects of passing various types of parameters.
//********************************************************************

public class ParameterTester
{
   //-----------------------------------------------------------------
   //  Sets up three variables (one primitive and two objects) to
   //  serve as actual parameters to the changeValues method.  Prints
   //  their values before and after calling the method.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      ParameterModifier modifier = new ParameterModifier();

      int a1 = 111;
      Num a2 = new Num (222);
      Num a3 = new Num (333);

      System.out.println ("Before calling changeValues:");
      System.out.println ("a1\ta2\ta3");
      System.out.println (a1 + "\t" + a2 + "\t" + a3 + "\n");

      modifier.changeValues (a1, a2, a3);

      System.out.println ("After calling changeValues:");
      System.out.println ("a1\ta2\ta3");
      System.out.println (a1 + "\t" + a2 + "\t" + a3 + "\n");
   }
}
```

### 输出

Before calling changeValues
a1      a2      a3
111     222     333

Before changing the values:
f1      f2      f3
111     222     333

