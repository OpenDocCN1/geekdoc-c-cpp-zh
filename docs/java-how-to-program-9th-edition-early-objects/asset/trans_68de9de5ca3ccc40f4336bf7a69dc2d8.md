

```java
import javax.swing.event.ListSelectionEvent;
import javax.swing.event.ListSelectionListener;

public class SiteSelector extends JApplet
{
private HashMap< String, URL > sites; // site names and URLs
private ArrayList< String > siteNames; // site names
private JList siteChooser; // list of sites to choose from

// read parameters and set up GUI
public void init()
{
sites = new HashMap< String, URL >(); // create HashMap
siteNames = new ArrayList< String >(); // create ArrayList

// obtain parameters from HTML document
getSitesFromHTMLParameters();

// create GUI components and lay out interface
add( new JLabel( "Choose a site to browse" ), BorderLayout.NORTH );

siteChooser = new JList( siteNames.toArray() ); // populate JList
siteChooser.addListSelectionListener(
new ListSelectionListener() // anonymous inner class
{
// go to site user selected
public void valueChanged( ListSelectionEvent event )
{
// get selected site name
Object object = siteChooser.getSelectedValue();

// use site name to locate corresponding URL
URL newSite = sites.get( object );

// get applet container
AppletContext browser = getAppletContext();

// tell applet container to change pages
browser.showDocument( newSite );
} // end method valueChanged

}); // end call to addListSelectionListener

add( new JScrollPane( siteChooser ), BorderLayout.CENTER );
} // end init

// obtain parameters from HTML document
private void getSitesFromHTMLParameters()
{
String title; // site title
String location; // location of site
URL url; // URL of location
int counter = 0; // count number of sites
```

```java
66 title = getParameter( "title" + counter ); // get first site title
67
68 // loop until no more parameters in HTML document
69 while ( title != null )
70 {
71 // obtain location
72 location = getParameter( "location" + counter );
73
74 try // place title/URL in HashMap and title in ArrayList
75 {
76 url = new URL( location ); // convert location to URL
77 sites.put( title, url ); // put title/URL in HashMap
78 siteNames.add( title ); // put title in ArrayList
79 } // end try
80
81 catch ( MalformedURLException urlException )
82 {
83 urlException.printStackTrace();
84 } // end catch
85
86 ++counter;
87 title = getParameter( "title" + counter ); // get next site title
88 } // end while
89 } // end method getSitesFromHTMLParameters
90 } // end class SiteSelector
```

![](img/7bdfb16b216e105fe58410de9f72b932_1160_0.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1160_1.png)

图 27.2 | 将 URL 中的文档加载到浏览器中。（第 3 部分，共 3 部分。）

类 SiteSelector 还包含一个 ArrayList（java.util 包），其中存放站点名称，以便用于初始化 JList（JList 构造函数的一个版本接收由 ArrayList 的 toArray 方法返回的对象数组）。ArrayList 是可动态调整大小的引用数组。类 ArrayList 提供 add 方法，用于在 ArrayList 末尾添加新元素。（ArrayList 和 HashMap 在第 20 章中已讨论。）

小程序 init 方法（第 23–57 行）中的第 25–26 行创建一个 HashMap 对象和一个 ArrayList 对象。第 29 行调用我们的实用方法 getSitesFromHTMLParameters（在第 60–89 行声明），以获取调用该小程序的 HTML 文档中的 HTML 参数。

方法 getSitesFromHTMLParameters 使用 Applet 方法 getParameter（第 67 行）获取网站标题。如果标题不为 null，则执行第 73–87 行。第 73 行使用 Applet 方法 getParameter 获取网站位置。第 77 行将位置用作新 URL 对象的值。URL 构造函数确定其参数是否表示有效 URL。如果不是，URL 构造函数会抛出 MalformedURLException。URL 构造函数必须在 try 块中调用。如果 URL 构造函数生成 MalformedURLException，则对 printStackTrace（第 83 行）的调用会导致程序向 Java 控制台输出堆栈跟踪。在 Windows 计算机上，可以通过右键单击任务栏通知区域中的 Java 图标来查看 Java 控制台。在 Mac 上，转到 应用程序 > 实用工具 并启动 Java 首选项应用。然后在 Java 控制台下的 高级 选项卡中，选择 显示控制台。在其他平台上，通常可以通过桌面图标访问。然后程序尝试获取下一个网站标题。程序不会将无效 URL 的站点添加到 HashMap，因此标题不会在 JList 中显示。

对于有效 URL，第 78 行将标题和 URL 放入 HashMap，第 79 行将标题添加到 ArrayList。第 87 行从 HTML 文档获取下一个标题。当第 87 行对 getParameter 的调用返回 null 时，循环终止。

## 构建小程序的 GUI

当方法 getSitesFromHTMLParameters 返回到 init 时，第 32–56 行构建小程序的 GUI。第 32 行将 JLabel “选择要浏览的站点” 添加到 JApplet 的 BorderLayout 的 NORTH。第 34 行创建 JList siteChooser，以允许用户选择要查看的网页。第 35–44 行注册 listSelectionListener 以处理 JList 的事件。第 56 行将 siteChooser 添加到 JFrame 的 BorderLayout 的 CENTER。

## 处理用户选择

当用户在 siteChooser 中选择网站时，程序调用方法 valueChanged（第 39–52 行）。第 42 行从 JList 获取所选站点名称。第 45 行将所选站点名称（键）传递给 HashMap 方法 get，该方法查找并返回对应 URL 对象（值）的引用，该引用赋给引用 newDocument。

第 48 行使用 Applet 方法 getAppletContext 获取表示小程序容器的 AppletContext 对象的引用。第 51 行使用此引用调用方法 showDocument，该方法接收 URL 对象作为参数，并将其传递给 AppletContext（即浏览器）。浏览器在当前浏览器窗口中显示与该 URL 关联的资源。在此示例中，所有资源都是 HTML 文档。

## 为方法 showDocument 指定目标框架

AppletContext 方法 showDocument 的第二个版本使小程序能够指定显示 Web 资源的目标框架。它接受两个参数：一个指定要显示的资源的 URL 对象和一个表示目标框架的 String。有一些特殊目标框架可用作第二个参数。目标框架 _blank 会打开一个新的 Web 浏览器窗口以显示指定 URL 的内容。目标框架 _self 指定应在与小程序相同的框架中显示指定 URL 的内容（在此情况下，小程序的 HTML 页面会被替换）。目标框架 _top 指定浏览器应移除浏览器窗口中的当前框架，然后在当前窗口中显示指定 URL 的内容。

### 错误预防提示 27.1

图 27.2 中的小程序必须从 Web 浏览器运行，才能显示显示另一个网页的结果。appletviewer 只能执行小程序——它会忽略所有其他 HTML 标记。如果程序中的网站包含 Java 小程序，则当用户选择网站时，只有这些小程序会出现在 appletviewer 中。每个小程序将在单独的 appletviewer 窗口中执行。

## 27.3 读取 Web 服务器上的文件

图 27.3 中的应用程序使用 Swing GUI 组件 JEditorPane（来自包 javax.swing）来显示 Web 服务器上文件的内容。用户在窗口顶部的 JTextField 中输入 URL，应用程序会在 JEditorPane 中显示相应的文档（如果存在）。类 JEditorPane 能够呈现纯文本和基本 HTML 格式的文本，如两个屏幕截图（图 27.4）所示，因此此应用程序充当简单的 Web 浏览器。该应用程序还演示了当用户单击 HTML 文档中的超链接时如何处理 HyperlinkEvent。本示例中显示的技术也可用于小程序。但是，小程序只允许读取其下载所在服务器上的文件。[注意：如果 Web 浏览器必须通过代理服务器访问 Web，此程序可能无法正常工作。如果为该程序创建 JNLP 文档并使用 Java Web Start 启动它，Java Web Start 将使用默认 Web 浏览器的代理服务器设置。有关 Java Web Start 的更多信息，请参见第 23–24 章。]

```java
1 // Fig. 27.3: ReadServerFile.java
2 // Reading a file by opening a connection through a URL.
3
4 import java.awt.BorderLayout;
5 import java.awt.event.ActionEvent;
6 import java.awt.event.ActionListener;
7 import java.io.IOException;
8 import javax.swing.JEditorPane;
9 import javax.swing.JFrame;
10 import javax.swing.JOptionPane;
11 import javax.swing.JScrollPane;
12 import javax.swing.JTextField;
13 import javax.swing.event.HyperlinkEvent;
14 import javax.swing.event.HyperlinkListener;
15
16 public class ReadServerFile extends JFrame
17 {
18    private JTextField enterField; // JTextField to enter site name
19    private JEditorPane contentsArea; // to display website
20
21    // set up GUI
22    public ReadServerFile()
23    {
```

图 27.3 | 通过打开 URL 连接读取文件。（第 1 部分，共 2 部分。）

