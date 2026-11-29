

```java
import java.io.*;

/*
 * This class uses synchronized class methods to synchronize thread
 * access to a file containing a counter.
 */
public class CounterFile
{
    private static final String filename = new String("count.dat");

    /* Increment the counter, creating a file if it does not exist */
    synchronized public static void incr()
    throws IOException
    {
        int count;        // Value stored in file

        // Create File object associated with the count file
        File countFile = new File(filename);

        // Get count from file if it exists, and use default value 0 o.w.
        count = readCount(countFile);
        // Update the count and output it to the file
        count++;
        writeCount(countFile, count);
    }

    /** Return current value of the counter and reset to 0 */
    synchronized public static int readAndReset()
    throws IOException
    {
        int count;        // Value stored in file

        // Create File object associated with the count file
        File countFile = new File(filename);

        // Get count from file if it exists, and use default value 0 o.w.
        count = readCount(countFile);

        // Output reset value to the file
        writeCount(countFile, 0);

        // Return the count read from the file
        return count;
    }
}
```

图 6.31 CounterFile 类的第一部分，提供对共享文件的同步访问。

```java
/** Create output stream for countFile and output count. */
private static void writeCount(File countFile, int count)
    throws IOException
{
    DataOutputStream outstream =
        new DataOutputStream(new FileOutputStream(countFile));
    outstream.writeInt(count);
    outstream.close();
}
/** Input count from file, returning 0 if file does not exist */
private static int readCount(File countFile)
    throws IOException
{
    int count = 0; // Default value if file does not exist
    if (countFile.exists()) {
        DataInputStream instream =
            new DataInputStream(new FileInputStream(countFile));
        count = instream.readInt();
        instream.close();
    }
    return count;
}
```

图 6.32 CounterFile 类的第二部分，提供对共享文件的同步访问。

```java
// Obtain a PrintWriter object for creating the body
// of the response
PrintWriter servletOut = response.getWriter();

// Increment the number of visits to the URL for this servlet
CounterFile.incr();
```

图 6.33 CounterWriter servlet 的部分代码，用于递增访问计数。HTML 输出与 ServletHello 相同。

```java
// Obtain a PrintWriter object for creating the body
// of the response
PrintWriter servletOut = response.getWriter();

// Compute the number of visits to the URL for this servlet
visits = CounterFile.readAndReset();
```

图 6.34 CounterReader servlet 的部分代码，用于显示和重置访问计数。HTML 输出与 HelloCounter 相同。

that "collapse" 相关的对共享资源的访问序列，使得该序列不可被中断。但是，请注意：一旦应用程序拥有两个或更多锁，就可能出现这样的状态：有两个线程，每个线程都持有另一个线程正在等待的锁。此时，这些线程被认为发生了死锁，通常两者都无法完成执行。如果你意识到这种可能性，避免死锁通常相当容易。关于死锁避免的一般讨论超出了本书的范围；有关详细信息，请参阅典型的操作系统教材。

### 6.11.6 总结与结束语

我们已经探讨了 Web 服务器中并发可能产生的一些关键问题，并提出了基于 Java 的解决方案。然而，你可能已经意识到，在复杂应用程序中正确处理并发问题可能很困难。好消息是，大多数基于 Web 的系统中的主要共享资源是数据库，而数据库管理系统通常提供表锁定和事务管理等设施，可用于管理并发。如何使用这些设施超出了本文的范围，但标准数据库教材中提供了详细信息。本节概述的技术应该能很大程度上帮助处理大多数其他并发问题，这些问题通常比数据库中出现的问题更简单。

Java 还提供了几种其他同步功能，包括将 synchronized 关键字应用于代码块而非方法，以及 wait()、notify() 和 notifyAll() 方法。这些同步功能在 servlet 中通常不需要，因此在此不予介绍。有关这些方法的信息，请参阅 Java API 文档 [SUN-J2SE-1.4.2]；有关代码块级同步的信息，请参阅 Java 语言参考 [SUN-JLS-2]。

## 6.12 案例研究

我们现在准备为博客应用程序开发服务器端代码，这将最终为我们提供一个功能系统（尽管可能存在 XML 特殊字符的一些问题；我们将在下一章解决这些问题）。

请回顾，博客应用程序有两个表单，一个用于登录（图 2.28 是此表单的无样式版本），另一个用于预览/添加博客条目（图 2.30）。我们将编写 Login 和 AddOrPreview servlet 来处理这些表单中的表单数据。我们还将编写第三个 servlet ViewBlog，它生成表示主（查看博客）页面的 HTML 文档（图 1.12）。当用户单击查看博客页面右侧的任何导航链接时，此 servlet 将接收请求。此外，AddOrPreview servlet 向博客添加条目后，它会将请求重定向到 ViewBlog（通过调用 sendRedirect()）。然后，浏览器将向 ViewBlog 发送请求并显示从此 servlet 接收的响应。因此，如果用户添加条目（通过向 AddOrPreview 发送请求），然后单击浏览器的刷新按钮，刷新请求将发送到 ViewBlog，而不是 AddOrPreview。如果我们不使用重定向，而是让 AddOrPreview 直接生成查看博客页面，单击刷新将重新发送添加条目表单数据到 AddOrPreview，这可能会产生不需要的重复博客条目。

除了这三个 servlet，我们还将编写一些支持类。首先，Entry 类表示单个博客条目。此类的构造函数是

```java
Entry(String rawTitle, String rawText) {
    this.entryID = -1; // Valid ID assigned when stored
    this.rawTitle = rawTitle;
    this.cookedTitle = cookTitle(rawTitle);
    this.rawText = rawText;
    this.cookedText = cookText(rawText);
    this.createDateTime = Calendar.getInstance();
}
```

如所示，此构造函数接受博客标题和正文，同时存储这些字符串的原始版本和 cooked 版本，还存储 Entry 实例创建的日期和时间（java.util.Calendar 类的 getInstance() 方法返回表示当前日期和时间的对象）。在本章中，对字符串进行“cooking”处理涉及通过调用 WebTechUtil.escapeXML() 对其中的所有 XML 特殊字符进行转义。entryID 实例变量将在下一段中讨论。此类的其余部分只是变量声明、cookTitle() 和 cookText() 方法的实现，以及用于设置/获取各种实例变量的方法。特别是，getTitle()、getText() 和 getCreateDateTime() 分别返回 cookedTitle、cookedText 和 createDateTime。

我们将依赖 DataStore 类将博客信息存储在文件系统中。此类的完整实现应提供多个 public static 方法：

- void initialize(): 必须在调用任何其他方法之前调用。如果调用多次，第一次之后的调用无效。
- java.util.Vector getEntries(int month, int year): 返回在指定月份和年份创建的所有 Entry 对象的向量。条目在向量中按逆时间顺序排列（最近的在前）。
- java.util.Vector getAllMonths(): 返回一个 Calendar 对象的向量，每个博客条目所在的月份对应一个对象。对象在向量中按时间顺序排列。
- void addEntry(Entry entry): 将 entry 添加到博客数据中。此方法还将 entry 的 entryID 变量设置为唯一值。
- Entry getEntry(int entryID): 返回具有给定 entryID 的 Entry，如果不存在该对象，则返回 null。
- void updateEntry(Entry entry): 用于通知数据存储 entry 已被修改。

getEntry() 和 updateEntry() 方法在我们的博客应用程序实现中未使用，但如果应用程序扩展了（例如，添加编辑条目的功能），它们会很有用。基于对象序列化的 DataStore 前四种方法的一种可能实现将在附录 B 中讨论。

最后一个支持类是 PlayBlog，它生成查看博客和预览页面的实际 HTML。此类只有一个 public 方法 display()。如所示

