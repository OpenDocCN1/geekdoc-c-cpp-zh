

- 3. 服务器计算机接收文件请求，检索请求的文件，并以HTTP响应消息的形式将文件发送回给你。

- 4. Web浏览器接收文件，解释其中包含的HTML，并在屏幕上显示结果。

关于普通Web交互最需要注意的是它们是静态的。所谓静态，是指发送给用户的文件内容始终相同。如果用户连续20次请求同一文件，同一页面会显示20次。

相比之下，Servlet提供了一种使内容动态化的方法。Servlet只是一个扩展javax.servlet.Servlet类的Java程序。Servlet类使程序能够响应用户请求在Web服务器上运行，并将Servlet的输出作为HTML页面发送回Web用户。

当你使用Servlet时，前面步骤中的第1、2、4步是相同的；关键的第3步是Servlet与众不同之处。如果用户指定的URL指的是Servlet而不是文件，第3步大致如下：

- 3. 服务器计算机接收Servlet请求，定位请求指示的Java程序，运行它，并以HTTP响应消息的形式返回程序的输出。

换句话说，服务器发送的不是文件内容，而是由Servlet程序生成的输出。通常，Servlet程序生成由浏览器显示的某些HTML。

Servlet的设计目的是快速完成工作然后结束。每次Servlet运行时，它处理来自浏览器的一个请求，生成发送回浏览器的一个页面，然后结束。下次该用户或任何其他用户请求同一个Servlet时，Servlet会再次运行。

## 使用Tomcat

不幸的是，你不能在任何旧计算机上运行Servlet程序。首先，你必须安装一个名为Servlet引擎的特殊程序，将你的计算机变成能够运行Servlet的服务器。最著名的Servlet引擎是Apache Tomcat，可从Apache软件基金会免费获得，网址为http://tomcat.apache.org。本章中，我使用了早期版本的Tomcat 8。

Tomcat也可以作为基本Web服务器工作。在实际生产环境中，Tomcat通常与专门的Web服务器（如Apache的HTTP Server）配合使用。

### 安装和配置Tomcat

安装Tomcat并非难事，但也不像烤吐司那么容易。以下是设置Tomcat 8的步骤：

- 1. 从Apache网站下载Tomcat Zip文件（http://tomcat.apache.org）。虽然Apache也提供用于安装Tomcat的可执行设置文件，但我建议你下载Zip文件。

- 2. 右键单击Zip文件并选择“全部提取”来提取其内容；然后指定c:\作为提取文件的位置。我知道你不希望在根目录中堆积一堆文件，但Tomcat Zip文件只包含一个名为apache-tomcat-8_0_0的文件夹（版本号可能不同），因此只会创建这一个文件夹。所有文件提取完成后，为该文件夹重命名为一个更易于输入的名称。我建议使用c:\tomcat。

- 3. 创建名为JAVA_HOME的环境变量，指向你的Java开发工具包（JDK）的位置。要创建环境变量，请打开控制面板，双击“系统”图标，然后单击“高级系统设置:环境变量:新建”，创建一个名为JAVA_HOME的变量。该变量的值需要是JDK安装文件夹的完整路径，例如c:\Program Files\Java\jdk1.8.0。一个常见的错误是将此变量设置为bin目录或Java运行时环境（JRE）的目录，而不是JDK。如果Tomcat后来无法启动，请再次检查JAVA_HOME目录。

- 4. 将servlet-api.jar文件复制到JDK根目录下的jre\lib\ext文件夹中。如果你的JDK安装在c:\Program Files\Java\jdk1.8.0，请将此文件复制到c:\Program Files\Java\jdk1.8.0\jre\lib\ext。假设你将Tomcat文件提取到c:\tomcat，则可以在c:\tomcat\lib中找到servlet-api.jar文件。如果你跳过此步骤或将servlet-api.jar文件复制到错误的位置，则无法编译Servlet程序。如果收到编译器消息，抱怨javax.servlet包不存在，请再次检查此步骤以确保你正确执行了该步骤。

![](img/a7a3ea72276c112c1453bb006c12f3e8_708_0.png)

![](img/a7a3ea72276c112c1453bb006c12f3e8_708_1.png)

### 启动和停止Tomcat

安装并配置Tomcat后，你可以通过打开命令窗口、切换到c:\tomcat\bin目录并输入startup来启动它。将运行一个批处理文件来启动Tomcat。Tomcat启动时，会打开一个显示各种状态消息的第二个命令窗口。图2-1显示了状态窗口的运行情况。

![](img/a7a3ea72276c112c1453bb006c12f3e8_709_0.png)

图2-1：启动Tomcat。

当你看到类似于以下的行时，就知道Tomcat已启动，该行指示启动所需时间：

INFO: Server startup in 1196 ms

如果Tomcat窗口出现几秒钟，然后异常消息飞快闪过并关闭窗口，最可能的问题是你的系统上已经有一个Web服务器在运行，该服务器已占用Tomcat想要用于HTTP通信的端口。解决该问题的方法是编辑c:\tomcat\conf中的server.xml文件，并查找以下标记：

<Connector port="8080" ... />

将端口号从8080更改为其他号码，例如18080。以后在浏览器窗口中显示Servlet时，你需要将此号码指定为HTTP端口号，而不是8080。

启动Tomcat后，除非你更改了其中一个配置文件，否则不需要关闭Tomcat。如果更改了，可以通过运行c:\tomcat\bin目录中的shutdown批处理文件来关闭Tomcat。然后，你可以运行startup批处理文件重新启动Tomcat。

### 测试Tomcat

要了解是否正确安装了Tomcat，可以尝试运行安装Tomcat时自动安装的测试Servlet。打开Web浏览器窗口，输入以下地址：

http://localhost:8080

（如果你如前一节所述通过编辑server.xml文件更改了端口号，请使用你指定的端口号，而不是8080。）

将出现图2-2所示的页面。如果没有出现，请参阅本章前面的“安装和配置Tomcat”部分，并再次检查每个步骤以确保你正确执行。

![](img/a7a3ea72276c112c1453bb006c12f3e8_710_0.png)

图2-2 测试Tomcat。

## 创建简单Servlet

好了，配置的内容就这些；现在你可以开始编写代码了。以下部分将介绍创建简单HelloWorld类型Servlet的基础知识。

### 导入Servlet包

大多数Servlet需要访问至少三个包：javax.servlet、javax.servlet.http和java.io。因此，你通常以这些import语句开始：

```
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
```

根据Servlet执行的其他处理，你可能需要额外的import语句。

### 扩展HttpServlet类

要创建Servlet，你需要编写一个扩展HttpServlet类的类。

表2-1列出了可以在Servlet类中重写的六个方法。

| 方法 | 调用时机 | 签名 |
|---|---|---|
| doDelete | HTTP DELETE请求 | public void doDelete(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException |
| doGet | HTTP GET请求 | public void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException |
| doPost | HTTP POST请求 | public void doPost(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException |
| doPut | HTTP PUT请求 | public void doPut(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException |
| init() | Servlet首次运行时 | public void init() throws ServletException |
| destroy() | Servlet被销毁时 | public void destroy() |

大多数Servlet至少重写doGet方法。当用户在浏览器地址栏中输入Servlet地址或单击指向Servlet的链接时，Servlet引擎会调用此方法。

两个参数被传递给doGet方法：

- 一个表示来自用户的传入请求的HttpServletRequest对象。你主要使用request参数来检索用户在表单字段中输入的数据。你将在本章后面的“从用户获取输入”部分了解如何执行此操作。

