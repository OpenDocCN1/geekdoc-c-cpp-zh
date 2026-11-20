

你可以大致将 Java 流 I/O 的世界分为两个阵营：

- 字符流：字符流读写表示字符串的文本字符。你可以将字符流连接到文本文件，以在硬盘上存储文本数据。通常，文本文件使用称为分隔符的特殊字符来分隔文件中的元素。例如：
  - 逗号分隔文件使用逗号分隔单个字段的数据。
  - 制表符分隔文件使用制表符分隔字段。

通常你可以在文本编辑器中显示文本文件，并对其内容有所了解。

- 二进制流：二进制流读写表示原始数据类型的单个字节。你可以将二进制流连接到二进制文件，以在硬盘上存储二进制数据。二进制文件的内容对读写它们的程序来说非常有意义，但如果你尝试在文本编辑器中打开二进制文件，文件的内容看起来就像乱码。

从概念上讲，理解流的工作原理最棘手的部分是理清所有不同的类。Java 有近 100 个用于处理流的类。幸运的是，对于大多数文件 I/O 应用程序，你只需要了解其中几个。在本章的其余部分，我将介绍用于处理字符流和二进制流的最重要的类。（有关文件 I/O 类的完整列表，请浏览 http://download.java.net/jdk8/docs/api/ 并在页面左上角附近的包列表中单击 Java.io。）

本章中的所有类都在 java.io 包中，因此处理文件流的程序包含 import java.io.* 语句。

## 读取字符流

要通过字符流读取文本文件，你通常使用以下类：

- File：File 类（我在第 VIII 册第 1 章中详细介绍）表示硬盘上的一个文件。在文件 I/O 应用程序中，File 类的主要用途是标识你想要读取或写入的文件。

- FileReader：FileReader 类提供从源自文件的字符流读取数据的基本方法。它提供一次读取一个字符的方法。通常，你不会直接使用此类。相反，你创建一个 FileReader 对象将程序连接到文件，然后将该对象传递给 BufferedReader 类的构造函数，后者提供对文件的更高效访问。（此类扩展抽象类 Reader，后者是可从流读取字符数据的各种类的基类。）

- BufferedReader：此类“包装” FileReader 类以提供更高效的输入。此类向输入流添加一个缓冲区，允许从硬盘以大块而不是一次一个字节的方式读取输入，这可以带来巨大的性能提升。BufferedReader 类允许你一次读取一个字符或一行数据。在大多数程序中，你一次读取一行数据，然后使用 Java 的字符串处理功能将行拆分为单个字段。

表 2-1 列出了这些类的最重要构造函数和方法。

| 构造函数 | 描述 |
|---|---|
| BufferedReader(Reader in) | 从扩展 Reader 类的任何对象创建缓冲读取器。通常你将此构造函数传递一个 FileReader 对象。 |
| FileReader(File file) | 从指定的 File 对象创建文件读取器。如果文件不存在或它是目录而不是文件，则抛出 FileNotFoundException。 |
| FileReader(String path) | 从指定的路径名创建文件读取器。如果文件不存在或它是目录而不是文件，则抛出 FileNotFoundException。 |
| 方法 | 描述 |
| void close() | 关闭文件并抛出 IOException。 |
| int read() | 从文件读取单个字符并将其作为整数返回。如果已到达文件末尾，则该方法返回 –1。它抛出 IOException。 |
| String readLine() | 读取整行并将其作为字符串返回。如果已到达文件末尾，则该方法返回 null。它抛出 IOException。 |
| void skip(long num) | 跳过指定数量的字符。 |

在以下部分中，你将了解如何读取名为 movies.txt 的文件，该文件包含我十部最喜欢的电影，每部电影一行。文件的每一行包含电影标题、一个制表符、电影上映年份、另一个制表符以及我为其支付的价格。以下是文件的内容：

```
It's a Wonderful Life→1946→14.95
Young Frankenstein→1974→16.95
Star Wars→1977→17.95
The Princess Bride→1987→16.95
Glory→1989→14.95
The Game→1997→14.95
Shakespeare in Love→1998→19.95
Zombieland→2009→18.95
The King's Speech→2010→17.85
Star Trek: Into Darkness→2013→19.95
```

（在此列表中，箭头表示制表符字符。）在本章后面，我将向你展示一个向此文件写入数据的程序。

如果你使用文本编辑器创建此文件，请确保你的文本编辑器正确保留制表符。

![](img/a7a3ea72276c112c1453bb006c12f3e8_767_0.png)

## 创建 BufferedReader

将字符流连接到文件的常用方法是为文件创建一个 File 对象，使用第 VIII 册第 1 章中介绍的技术之一。然后你可以调用 FileReader 构造函数创建一个 FileReader 对象，并将此对象传递给 BufferedReader 构造函数以创建一个 BufferedReader 对象，如下例所示：

```
File f = new File("movies.txt");
BufferedReader in = new BufferedReader(
new FileReader(f));
```

此处创建了一个 BufferedReader 对象来读取 movies.txt 文件。

## 从字符流读取

要从文件读取一行，你使用 BufferedReader 类的 readLine 方法。当到达文件末尾时，此方法返回 null。因此，在 while 循环中测试 readLine 方法返回的字符串以处理文件中的所有行是常见的做法。

此代码片段从文件读取每一行并将其打印到控制台：

```
String line = in.readLine();
while (line != null)
{
    System.out.println(line);
    line = in.readLine();
}
```

从文件读取一行数据后，你可以使用 Java 的字符串处理功能从行中提取单个数据位。特别是，你可以使用 split 方法将行拆分为由制表符分隔的单个字符串。然后你可以使用相应的解析方法（例如 parseInt 和 parseDouble）将每个字符串转换为正确的数据类型。

以下是一个将从 movies.txt 文件读取的一行转换为标题（字符串）、年份（int）和价格（double）的例程：

```
String[] data = line.split("\t");
String title = data[0];
int year = Integer.parseInt(data[1]);
double price = Double.parseDouble(data[2]);
```

![](img/a7a3ea72276c112c1453bb006c12f3e8_768_0.png)

读取完整个文件后，你可以通过调用 close 方法关闭流，如下所示：

```
in.close();
```

## 读取 movies.txt 文件

清单 2-1 显示了一个完整的（虽然简单）程序，该程序读取 movies.txt 文件并将文件内容打印到控制台。

## 清单 2-1：从文本文件读取

```
import java.io.*;
import java.text.NumberFormat;

public class ReadFile
{
   public static void main(String[] args)
   {
      NumberFormat cf = NumberFormat.getCurrencyInstance();

      BufferedReader in = getReader("movies.txt");

      Movie movie = readMovie(in);
      while (movie != null)
      {
         String msg = Integer.toString(movie.year);
         msg += " : " + movie.title;
         msg += " (" + cf.format(movie.price) + ")";
         System.out.println(msg);
         movie = readMovie(in);
      }
   }

   private static BufferedReader getReader(String name)
   {
      BufferedReader in = null;
      try
      {
        File file = new File(name);
        in = new BufferedReader(
            new FileReader(file) );
      }
      catch (FileNotFoundException e)
      {
        System.out.println(
            "The file doesn't exist.");
        System.exit(0);
      }
      return in;
   }
}

private static Movie readMovie(BufferedReader in)
{
  String title;
  int year;
  double price;
  String line = "";
  String[] data;
  try
  {
    line = in.readLine();
  }
  catch (IOException e)
  {
    System.out.println("I/O Error");
    System.exit(0);
  }
  if (line == null)
    return null;
  else
  {
    data = line.split("\\t");
    title = data[0];
    year = Integer.parseInt(data[1]);
    price = Double.parseDouble(data[2]);
    return new Movie(title, year, price);
  }
}

private static class Movie
{
  public String title;
  public int year;
  public double price;

  public Movie(String title, int year, double price)
  {
    this.title = title;
    this.year = year;

