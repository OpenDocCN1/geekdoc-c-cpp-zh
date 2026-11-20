

## 编译程序

你可以使用 javac 命令从命令提示符编译程序。不过，在此之前，你需要一个要编译的程序。请执行以下步骤：

- 1. 使用任意文本编辑器，在文件中键入以下文本，并将其另存为 HelloApp.java：

```
public class HelloApp
{
   public static void main(String[] args)
   {
      System.out.println("Hello, World!");
   }
}
```

请特别注意大小写。例如，如果你将 Public 键入为 public，程序将无法运行。（如果你不想费事输入，可以从此书的网站 www.dummies.com/extras/javaaio 下载示例程序。）

![](img/a7a3ea72276c112c1453bb006c12f3e8_47_0.png)

- 2. 将文件保存到任意目录。

- 3. 打开命令提示符，使用 cd 命令切换到保存程序文件的目录，然后输入命令 javac HelloApp.java。

该命令编译程序（javac）并创建名为 HelloApp.class 的类文件。

假设你输入的程序完全正确，javac 命令根本不会显示任何消息。但是，如果程序包含任何错误，屏幕上会显示一条或多条错误消息。如果你尽管我在这一节前面已警告过，却仍将 Public 键入为 public，编译器将显示以下错误消息：

```
C:\java\samples>javac HelloApp.java
HelloApp.java:1: error: class, interface, or enum expected
Public class HelloApp
^
1 error
C:\java\samples>
```

编译器错误消息表明 HelloApp.java 文件第 1 行存在错误。如果编译器报告类似这样的错误消息，说明你的程序中存在编码错误。你需要找到错误，将其更正，然后重新编译程序。

## 编译多个文件

通常，`javac` 命令只编译命令行中指定的文件，但你可以使用下文段落中描述的任意技术，诱导 `javac` 一次编译多个文件：

- ◆ 如果你在命令行中指定的 Java 文件引用了另一个由同一文件夹中的 `.java` 文件定义的 Java 类，Java 编译器也会自动编译该类。

假设你有一个名为 TestProgram 的 Java 程序，它引用了一个名为 TestClass 的类，且 TestClass.java 文件与 TestProgram.java 文件位于同一文件夹中。当你使用 `javac` 命令编译 TestProgram.java 文件时，编译器也会自动编译 TestClass.java 文件。

- ◆ 你可以在 `javac` 命令中列出多个文件名。以下命令编译三个文件：

```
javac TestProgram1.java TestProgram2.java TestProgram3.java
```

- ◆ 你可以使用通配符编译文件夹中的所有文件，如下所示：

```
javac *.java
```

- ◆ 如果你需要同时编译大量文件，但又不想使用通配符（也许你想编译大量文件，但不是文件夹中的所有文件），可以创建一个参数文件，用于列出要编译的文件。在参数文件中，你可以输入任意数量的文件名，并使用空格或换行符将其分隔。以下是一个名为 TestPrograms 的参数文件，其中列出了三个要编译的文件：

```
TestProgram1.java
TestProgram2.java
TestProgram3.java
```

你可以在 `javac` 命令行中使用 @ 字符后跟参数文件名，来编译此文件中的所有程序，如下所示：

```
javac @TestPrograms
```

## 使用 Java 编译器选项

javac 命令提供了一大堆选项，你可以使用这些选项来影响其编译程序的方式。供你参考，我将这些选项列在表 2-3 中。

| 选项 | 说明 |
| :--- | :--- |
| -g | 生成所有调试信息。 |
| -g:none | 不生成调试信息。 |
| -g:{lines,vars,source} | 仅生成部分调试信息。 |
| -nowarn | 不生成警告。 |
| -verbose | 输出编译器正在执行的操作的消息。 |
| -deprecation | 输出使用已弃用 API 的源位置。 |
| -classpath <path> | 指定查找用户类文件的位置。 |
| -cp <path> | 指定查找用户类文件的位置。 |
| -sourcepath <path> | 指定查找输入源文件的位置。 |
| -bootclasspath <path> | 覆盖引导类文件的位置。 |
| -extdirs <dirs> | 覆盖已安装扩展的位置。 |
| -endorseddirs <dirs> | 覆盖受支持标准路径的位置。 |
| -d <directory> | 指定放置生成的类文件的位置。 |
| -encoding <encoding> | 指定源文件使用的字符编码。 |
| -source <release> | 提供与指定版本的源兼容性。 |
| -target <release> | 为特定虚拟机版本生成类文件。 |
| -version | 提供版本信息。 |
| -help | 打印标准选项的概要。 |
| -X | 打印非标准选项的概要。 |
| -J<flag> | 将 <flag> 直接传递给运行时系统。 |

要使用一个或多个这些选项，请在源文件名前或后输入选项。例如，以下任一命令都会在启用 -verbose 和 -deprecation 选项的情况下编译 HelloApp.java 文件：

```
javac HelloWorld.java -verbose -deprecation
javac -verbose -deprecation HelloWorld.java
```

如果你不明白所有这些选项的作用，请不要慌张。其中大多数选项仅在特殊情况下有用。你最常用的选项如下：

- -classpath 或 -cp：如果你的程序使用存储在单独文件夹中的类文件，请使用此选项。

- -deprecation：如果你希望编译器在你使用已弃用的 API 方法时发出警告，请使用此选项。（已弃用的方法是曾经属于 Java 标准 API 但正在走向淘汰的旧方法。它们仍然可用，但在未来的 Java 版本中可能无法正常工作。）

- -source：使用此选项可将编译器限制在 Java 的早期版本。不过请注意，此选项仅适用于 Java 语言本身的特性，而不适用于 API 类库。例如，如果指定 -source 1.4，编译器将不允许你使用在 1.4 之后的版本中引入的新 Java 语言特性，例如泛型、增强型 for 循环或 Lambda 表达式。但你仍然可以使用随版本 1.5 添加的新 API 特性，例如 Scanner 类。

- -help：使用此选项可列出 javac 命令可用的选项。

## 运行 Java 程序

成功编译 Java 程序后，可以输入 java 命令后跟包含程序 main 方法的类名来运行该程序。JRE 会随你指定的类一起加载，然后运行该类中的 main 方法。例如，要运行 HelloApp 程序，请输入此命令：

```
C:\java\samples>java HelloApp
```

程序将显示消息“Hello, World!”作为响应。

该类必须包含在与类名同名的文件中，且文件扩展名必须为 .class。通常你不必担心类文件的名称，因为使用 javac 命令编译程序时会自动创建它。因此，如果你在名为 HelloApp.java 的文件中编译程序，编译器会创建一个名为 HelloApp 的类，并将其保存在名为 HelloApp.class 的文件中。

## 理解错误消息

如果 Java 找不到与类对应的文件名，你会收到一条简单的错误消息，指示找不到该类。如果你将 JelloApp 键入为 HelloApp，会出现以下情况：

```
C:\java\samples>java JelloApp
Exception in thread "main"
java.lang.NoClassDefFoundError: JelloApp
```

此错误消息仅表示 Java 找不到名为 JelloApp 的类。

## 指定选项

与 Java 编译器一样，Java 运行时命令允许你指定可影响其行为的选项。表 2-4 列出了最常用的选项。

| 选项 | 说明 |
| :--- | :--- |
| -client | 运行客户端虚拟机。 |
| -server | 运行服务器虚拟机，该虚拟机针对服务器系统进行了优化。 |
| -classpath directories and archives | 列出用于查找类文件的目录或 JAR 或 Zip 存档文件。 |
| -cp <search path> | 与 -classpath 执行相同的操作。 |
| -D name=value | 设置系统属性。 |
| -verbose | 启用详细输出。 |
| -version | 显示 JRE 版本号，然后停止。 |
| -showversion | 显示 JRE 版本号，然后继续。 |
| -? 或 -help | 列出标准选项。 |
| -X | 列出非标准选项。 |
| -ea 或 -enableassertions | 启用 assert 命令。 |
| -ea classes or packages | 为指定的类或包启用断言。 |
| -esa 或 -enablesystemassertions | 启用系统断言。 |
| -dsa 或 -disablesystemassertions | 禁用系统断言。 |

