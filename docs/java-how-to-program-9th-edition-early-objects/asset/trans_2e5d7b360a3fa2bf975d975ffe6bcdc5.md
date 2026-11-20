

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
xmlns:h="http://java.sun.com/jsf/html">
<h:head>
<title>WebTime: A Simple Example</title>
<meta http-equiv="refresh" content="60" />
</h:head>
<h:body>
<h1>Current time on the web server: #{webTimeBean.time}</h1>
</h:body>
</html>
```

图 29.5 | 显示 Web 服务器当前时间的 JSF 页面。（第 2 部分，共 2 部分。）

## Facelets：XHTML 和 JSF 标记

你在 JSF 中使用 Facelets（XHTML 标记和 JSF 标记的组合）来展示 Web 应用的内容。XHTML（可扩展超文本标记语言）指定在 Web 浏览器中显示的网页内容。XHTML 将文档的呈现（即浏览器渲染时文档的外观）与文档数据的结构分离。文档的呈现可能指定浏览器应在网页中放置元素的位置，或应使用什么字体和颜色来显示元素。XHTML 1.0 Strict 规范仅允许文档的结构出现在有效的 XHTML 文档中，而不允许其呈现。呈现通过层叠样式表（CSS）指定。JSF 默认使用 XHTML 1.0 Transitional 规范。过渡性标记可能包含一些非 CSS 格式，但不推荐这样做。

### XML 声明、注释和 DOCTYPE 声明

除第 3-4 行、第 10-11 行和第 14 行外，图 29.5 中显示的代码由 NetBeans 生成。第 1 行是 XML 声明，指示 JSF 文档使用 XML 1.0 语法。第 3-4 行是我们添加到文档中的注释，用于指示其文件名和用途。第 5-6 行是 DOCTYPE 声明，指示标记中使用的 XHTML 版本。Web 浏览器可以使用它来验证文档的语法。

### 指定文档中使用的 XML 命名空间

第 7 行开始文档的根 html 元素，该元素跨越第 7–16 行。每个元素通常由开始标记和结束标记组成。开始的 <html> 标记（第 7–8 行）可能包含一个或多个 xmlns 属性。每个 xmlns 属性都有一个名称和一个值，由等号（=）分隔，并指定文档中使用的元素的 XML 命名空间。正如 Java 包可用于区分类名一样，XML 命名空间可用于区分元素集。当出现命名冲突时，可以使用完全限定的标记名来解决冲突。

第 7 行为 <html> 元素指定了必需的 xmlns 属性及其值（http://www.w3.org/1999/xhtml）。这表明 html 元素和任何其他未限定的元素名称都属于本文档中使用的默认 XHTML 命名空间。

xmlns:h 属性（第 8 行）为 JSF 的 HTML 标记库指定了前缀和 URL，允许文档使用该库中的 JSF 元素。标记库定义了一组可以插入到 XHTML 标记中的元素。HTML 标记库中的元素生成 XHTML 元素。根据第 7 行，我们从 HTML 标记库使用的每个元素都必须以 h: 前缀开头。此标记库是 JSF 支持的多个标记库之一，可用于创建 Facelets 页面。我们将在使用时讨论其他标记库。有关 JSF 标记库及其元素和属性的完整列表，请访问

```
javaserverfaces.java.net/nonav/docs/2.0/pdldocs/facelets/
```

### h:head 和 h:body 元素

h:head 元素（第 9–12 行）定义 XHTML 页面的 head 元素。在此示例中，head 包含一个 HTML title 元素和一个 meta 元素。文档的标题（第 10 行）通常出现在浏览器窗口的标题栏中，或者如果你在浏览器中一次打开多个网页，则出现在浏览器标签页中。当搜索引擎索引你的网页时，也会使用该标题。meta 元素（第 11 行）告诉浏览器每 60 秒刷新一次页面。这会强制浏览器每分钟重新请求一次页面。

h:body 元素（第 13–15 行）表示页面的内容。在此示例中，它包含一个 XHTML h1 标题元素（第 14 行），该元素表示在 Web 浏览器中呈现此文档时要显示的文本。h1 元素包含一些文本（Current time on the web server:），该文本仅放置在发送到客户端的响应中，以及一个 JSF 表达式语言（EL）表达式，用于动态获取值并将其插入到响应中。该表达式

```
#{webTimeBean.time}
```

指示 Web 应用有一个名为 webTimeBean 的对象，该对象包含名为 time 的属性。该属性的值将替换发送到客户端的响应中的表达式。我们将稍后更详细地讨论此 EL 表达式。

## 29.4.2 检查 WebTimeBean 类

JSF 文档通常与一个或多个 Java 对象交互以执行应用的任务。如你所见，此示例获取服务器上的时间，并将其作为响应的一部分发送。

### JavaBeans

JavaBeans 对象是遵循特定类设计约定的类的实例。每个 JavaBean 类通常包含数据和方法。JavaBean 将其数据作为属性暴露给 JSF 文档。根据用途，这些属性可以是读写、只读或只写。要定义读写属性，JavaBean 类为该属性提供 set 和 get 方法。例如，要创建一个 String 属性 firstName，该类将提供以下开头的方法：

```
public String getFirstName()
public void setFirstName( String name )
```

两个方法名都包含大写“F”的“FirstName”这一事实，表明该类暴露了一个小写“f”的 firstName 属性。此命名约定是 JavaBeans 规范（可在 bit.ly/JavaBeansSpecification 获取）的一部分。只读属性仅包含 get 方法，只写属性仅包含 set 方法。JSF 中使用的 JavaBeans 也是 POJO（普通旧式 Java 对象），这意味着——与早期版本的 JSF 不同——你不需要扩展特殊类来创建 JSF 应用中使用的 bean。相反，使用各种注解将功能“注入”到你的 bean 中，以便它们可以轻松在 JSF 应用中使用。JSF 框架负责为你创建和管理 JavaBean 类的对象——你将很快了解如何启用此功能。

### 类 WebTimeBean

图 29.6 展示了 WebTimeBean 类，该类允许 JSF 文档获取 Web 服务器的时间。你可以像命名其他类一样命名 bean 类。我们选择在类名末尾加上“bean”以指示该类代表一个 JavaBean。该类仅包含一个 getTime 方法（第 13–17 行），该方法定义了类的只读 time 属性。回想一下，我们在图 29.5 的第 14 行访问此属性。第 15–16 行创建一个 Date 对象，然后将时间格式化并作为 String 返回。

```
// WebTimeBean.java
// Bean that enables the JSF page to retrieve the time from the server

package webtime;

import java.text.DateFormat;
import java.util.Date;

import javax.faces.bean.ManagedBean;

@ManagedBean( name="webTimeBean" )
public class WebTimeBean
{
   // return the time on the server at which the request was received
   public String getTime()
   {
      return DateFormat.getTimeInstance( DateFormat.LONG ).format(
         new Date() );
   } // end method getTime
} // end class WebTimeBean
```

图 29.6 | 使 JSF 页面能够从服务器检索时间的 Bean。

### @ManagedBean 注解

第 9 行使用 @ManagedBean 注解（来自 javax.faces.bean 包）来指示 JSF 框架应创建和管理应用中使用的 WebTimeBean 对象。注解后面的括号包含可选的 name 属性——在此例中，指示 JSF 框架创建的 bean 对象应称为 webTimeBean。如果你在没有括号和 name 属性的情况下指定该注解，JSF 框架将使用类名（首字母小写，即 webTimeBean）作为默认 bean 名称。

### 处理 EL 表达式

当 Faces servlet 遇到访问 bean 属性的 EL 表达式时，它会根据属性使用的上下文自动调用属性的 set 或 get 方法。在图 29.5 的第 14 行，访问属性 webTimeBean.time 会导致调用 bean 的 getTime 方法，该方法返回 Web 服务器的时间。如果此 bean 对象尚不存在，JSF 框架将实例化它，然后在 bean 对象上调用 getTime 方法。框架还可以丢弃不再使用的 bean。[注意：我们仅讨论本章中使用的 EL 表达式。有关更多 EL 详细信息，

