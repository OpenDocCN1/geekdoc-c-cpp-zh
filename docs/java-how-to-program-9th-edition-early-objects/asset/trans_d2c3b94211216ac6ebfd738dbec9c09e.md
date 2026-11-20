

## 步骤 1 和 2：创建公共类并添加 package 语句

对于步骤 1，我们修改图 8.1 中声明的公共类 Time1。新版本如图 8.15 所示。类的实现未做任何修改，因此我们在此不再讨论其实现细节。

对于步骤 2，我们添加一个 package 声明（第 3 行），用于声明名为 com.deitel.jhtp.ch08 的 package。在 Java 源文件开头放置 package 声明，表示文件中声明的类属于指定的 package。只有 package 声明、import 声明和注释可以出现在类声明的大括号之外。Java 源代码文件必须遵循以下顺序：

```java
// Fig. 8.15: Time1.java
// Time1 class declaration maintains the time in 24-hour format.
package com.deitel.jhtp.ch08;

public class Time1
{
   private int hour; // 0 - 23
   private int minute; // 0 - 59
   private int second; // 0 - 59

   // set a new time value using universal time; throw an
   // exception if the hour, minute or second is invalid
   public void setTime( int h, int m, int s )
   {
      // validate hour, minute and second
      if ( ( h >= 0 && h < 24 ) && ( m >= 0 && m < 60 ) &&
         ( s >= 0 && s < 60 ) )
      {
         hour = h;
         minute = m;
         second = s;
      } // end if
      else
         throw new IllegalArgumentException(
            "hour, minute and/or second was out of range" );
      } // end method setTime

   // convert to String in universal-time format (HH:MM:SS)
   public String toUniversalString()
   {
      return String.format( "%02d:%02d:%02d", hour, minute, second );
   } // end method toUniversalString

   // convert to String in standard-time format (H:MM:SS AM or PM)
   public String toString()
   {
      return String.format( "%d:%02d:%02d %s",
         ( ( hour == 0 || hour == 12 ) ? 12 : hour % 12 ),
         minute, second, ( hour < 12 ? "AM" : "PM" ) );
   } // end method toString
} // end class Time1
```

- 1. package 声明（如果有），
- 2. import 声明（如果有），然后
- 3. 类声明。

特定文件中只能有一个类声明为 public。文件中的其他类被放置在 package 中，并且只能被 package 中的其他类使用。非 public 类位于 package 中，以支持 package 中的可重用类。

为提供唯一的 package 名称，请以互联网域名的逆序开头每个 package 名称。例如，我们的域名是 deitel.com，因此我们的 package 名称以 com.deitel 开头。对于域名 yourcollege.edu，package 名称应以 edu.yourcollege 开头。域名逆序后，您可以为 package 选择任何想要的其他名称。如果您是拥有多个部门的公司或拥有多个学院的大学的一部分，您可能希望将部门或学院的名称用作 package 中的下一个名称。我们选择使用 jhtp 作为 package 名称中的下一个名称，以指示此类来自 Java How to Program。package 名称中的最后一个名称指定此 package 适用于第 8 章 (ch08)。

## 步骤 3：编译打包的类

步骤 3 是编译该类，以便将其存储在相应的 package 中。编译包含 package 声明的 Java 文件时，生成的类文件将放置在声明指定的目录中。图 8.15 中的 package 声明表示类 Time1 应放置在目录

```
com
deitel
jhtp
ch08
```

package 声明中的名称指定了 package 类的确切位置。

在编译 package 中的类时，javac 命令行选项 -d 会导致 javac 命令根据类的 package 声明创建适当的目录。该选项还指定目录的存储位置。例如，在命令窗口中，我们使用了编译命令

```
javac -d . Time1.java
```

以指定 package 名称中的第一个目录应放置在当前目录中。前面命令中 -d 后面的句点 (.) 表示 Windows、UNIX、Linux 和 Mac OS X 操作系统（以及其他几种系统）上的当前目录。执行编译命令后，当前目录包含一个名为 com 的目录，com 包含一个名为 deitel 的目录，deitel 包含一个名为 jhtp 的目录，jhtp 包含一个名为 ch08 的目录。在 ch08 目录中，您可以找到文件 Time1.class。[注意：如果不使用 -d 选项，则在编译后必须将类文件复制或移动到相应的目录中。]

package 名称是完全限定类名的一部分，因此类 Time1 的名称实际上是 com.deitel.jhtp.ch08.Time1。您可以在程序中使用此完全限定名称，也可以导入该类并在程序中使用其简单名称（仅类名本身——Time1）。如果另一个 package 也包含 Time1 类，则可以使用完全限定类名来区分程序中的类并防止名称冲突（也称为名称碰撞）。

## 步骤 4：导入可重用类

一旦编译并存储在其 package 中，该类就可以导入到程序中（步骤 4）。在图 8.16 的 TimePackageTest 应用程序中，第 3 行指定应导入类 Time1 以供类 TimePackageTest 使用。该类位于默认 package 中，因为其 .java 文件不包含 package 声明。由于两个类位于不同的 package 中，因此第 3 行的 import 是必需的，以便类 TimePackageTest 可以使用类 Time1。

```java
// Fig. 8.16: Time1PackageTest.java
// Time1 object used in an application.
import com.deitel.jhtp.ch08.Time1; // import class Time1

public class TimePackageTest
{
   public static void main( String[] args )
   {
      // create and initialize a Time1 object
      Time1 time = new Time1(); // invokes Time1 constructor

      // output string representations of the time
      System.out.printf( "The initial universal time is: " );
      System.out.println( time.toUniversalString() );
      System.out.printf( "The initial standard time is: " );
      System.out.println( time.toString() );
      System.out.println(); // output a blank line

      // change time and output updated time
      time.setTime( 13, 27, 6 );
      System.out.printf( "Universal time after setTime is: " );
      System.out.println( time.toUniversalString() );
      System.out.printf( "Standard time after setTime is: " );
      System.out.println( time.toString() );
      System.out.println(); // output a blank line

      // attempt to set time with invalid values
      try
      {
         time.setTime( 99, 99, 99 ); // all values out of range
      } // end try
      catch ( IllegalArgumentException e )
      {
         System.out.printf( "Exception: %s\\n\\n", e.getMessage() );
      } // end catch

      // display time after attempt to set invalid values
      System.out.printf( "\\n\\nAfter attempting set invalid settings:" );
      System.out.printf( "\\nUniversal time: " );
      System.out.println( time.toUniversalString() );
      System.out.printf( "Standard time: " );
      System.out.println( time.toString() );
   } // end main
} // end class Time1PackageTest
```

```
The initial universal time is: 00:00:00
The initial standard time is: 12:00:00 AM
Universal time after setTime is: 13:27:06
Standard time after setTime is: 1:27:06 PM
Exception: hour, minute and/or second was out of range
After attempting invalid settings:
Universal time: 13:27:06
Standard time: 1:27:06 PM
```

### 图 8.16 | 应用程序中使用的 Time1 对象。（第 2 部分，共 2 部分。）

第 3 行称为 **单类型导入声明**——也就是说，导入声明指定导入一个类。当您的程序使用同一 package 中的多个类时，可以使用单个导入声明导入这些类。例如，导入声明

```
import java.util.*; // import classes from package java.util
```

在其末尾使用星号 (*) 来通知编译器，java.util package 中的所有 public 类均可在程序中使用。这称为 **按需类型导入声明**。JVM 仅加载程序中使用的 java.util package 中的类。前面的 import 允许您在程序中使用 java.util package 中任何类的简单名称。在本书中，我们使用单类型导入声明以保持清晰。

> **常见编程错误 8.11**
> 使用导入声明 `import java.*;` 会导致编译错误。您必须指定要从中导入类的 package 的精确名称。

## *编译期间指定类路径*

编译 Time1PackageTest 时，javac 必须定位 Time1 的 .class 文件，以确保类 Time1PackageTest 正确使用类 Time1。编译器使用一个称为类加载器的特殊对象来定位其所需的类。类加载器首先搜索与 JDK 捆绑的标准 Java 类。然后它搜索 **可选 package**。Java 提供了一个 **扩展机制**，使新的（可选）package 可以添加到 Java 中以用于开发和执行目的。如果类未在标准 Java 类或扩展类中找到，则类加载器搜索 **类路径**，其中包含存储类的位置列表。类加载器由目录或存档文件列表组成，每个由目录分隔符分隔——Windows 上的分号 (;) 或 UNIX/Linux/Mac OS X 上的冒号 (:)。存档文件是包含其他文件目录的单个文件，通常以压缩格式。例如，您的程序使用的标准类包含在存档文件 rt.jar 中，该文件随 JDK 一起安装。存档文件通常以 .jar 或 .zip 文件名扩展名结尾。类路径中指定的目录和存档文件包含您希望提供给 Java 编译器和 JVM 的类。

默认情况下，类路径仅包含当前目录。但是，类路径可以通过

