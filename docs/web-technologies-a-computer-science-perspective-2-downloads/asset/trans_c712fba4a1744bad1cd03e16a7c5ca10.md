

在引用变量时，按照相同的顺序进行搜索：从 page 开始，到 application 结束。该属性将从第一个包含它的作用域对象中移除（如果有的话）。请注意，尽管表示作用域变量的对象的引用已被移除，但如果 Web 应用程序中仍有其他对它的引用，则该对象本身将继续存在。

out 操作具有一个必需的 value 属性，用于指定要写入 out JSP 隐式对象的值。默认情况下，XML 特殊字符 <、>、& 以及引号字符 ' 和 " 会被转义（即，表示为 XML 引用，例如 &#60;）。如第 6 章所述，从 servlet 的 HTTP 请求中获取并在生成的 HTML 文档中包含的任何字符数据都必须进行转义。否则，至少 HTML 文档可能无法在浏览器中正确显示；更糟糕的是，您的 Web 应用程序可能面临跨站点脚本攻击等安全风险。

如果 out 操作要写入的值为 null，则默认情况下将写入空字符串（即什么都不写入）。可以通过为 default 属性指定值，或者将字符数据作为 out 元素的内容来包含，从而覆盖此默认行为。无论哪种情况，如果 value 为 null，则将输出指定的默认值。out 元素的任何字符数据内容的前导和尾随空白将被修剪。

url 操作的唯一必需属性是 value，其值应为一个 URL，可以是绝对 URL 或相对 URL。如果 URL 以 / 开头，则将其视为相对于 Web 应用程序上下文路径。如果启用了 session、禁用了 cookies，并且 URL 是相对的，则将执行 URL 重写。此外，该元素可以包含 param 元素，这些元素将用于定义参数（名称-值对），这些参数将添加到 URL 的查询字符串中。这些参数的值将自动进行 URL 编码。例如，如果您的 Web 应用程序的上下文路径为 /myApp 且未执行 URL 重写，则以下 JSP 标记

```
<c:url value="somewhere">
    <c:param name="username" value="Kim Sam" />
</c:url>
```

将字符串 /myApp/somewhere?username=Kim+Sam 写入隐式对象 out。或者，如果为 url 操作指定了 var，则该字符串将被分配给指定的作用域变量，而不是写入 out。

实际上，value 既不是 set 也不是 param 的必需属性。如果未指定 value，则这些操作将对其内容执行 JSP 处理，但将生成的 String 值视为已为 value 指定，而不是将字符串写入 out 隐式对象。字符串的前导和尾随空白也会被移除。例如，以下标记将作用域变量 messy 的 String 值的 XML 转义版本分配给变量 clean：

```
<c:set var="clean">
    <c:out value="${messy}" />
</c:set>
```

让我强调，在这种情况下，out 操作不会向隐式对象 out 写入任何内容，尽管该操作的名称可能会让您以为它始终写入输出。

if 操作可以以两种方式中的一种或两种方式使用。在前面的示例中

```
<c:if test="${empty visits}">
<c:set var="visits" scope="application" value="0" />
</c:if>
```

该操作被用作控制其正文内容是否会被处理的一种手段。如果指定为 test 值的条件计算结果为 true（在自动转换为布尔值之后），则将处理 if 的内容，并且任何包含的模板数据都将写入对象 out。否则，不会处理该元素的内容。

顺便说一句：您会注意到，示例中的 test 如果 visits 存在于任何作用域对象中（而不仅仅是 application 中），则返回 false。如果我们想专门测试 visits 是否仅存在于 application 中，则可以使用以下标记

```
<c:if test="${empty applicationScope.visits}">
```

在 if 的第二种形式中，该操作用于计算条件并将生成的布尔值分配给作用域变量。此版本包含 var 属性，并可选地包含 scope 属性。如果 if 元素为空，则其唯一目的是向作用域变量分配一个值。如果它不为空，则（如前所述）如果条件计算结果为 true，则将处理其内容。例如，以下标记在默认 page 作用域中创建（或设置，如果变量已存在）名为 testResult 的作用域变量，并且如果条件为 true，则将包含的字符数据发送到 out 对象：

```
<c:if test="${visits gt 3}" var="testResult">
You're becoming a regular!
</c:if>
```

if 操作的局限性在于它不提供 else 子句。通常可以通过编写第二个 if 来模拟 else 子句，其 test 为原始 if 的 test 的否定。或者，可以使用更通用的 choose 操作。choose 元素的内容必须完全由 when 元素组成，后面可选地跟一个 otherwise 元素。每个 when 元素都必须指定 test 属性且不能为空。otherwise 元素（与 choose 本身一样）没有属性，但与 choose 不同的是，其内容没有限制。整个 choose 元素充当 if-then-else：处理第一个 test 计算结果为 true 的 when 的内容，如果这些测试都没有计算结果为 true，则处理 otherwise（如果存在）的内容。

JSTL 中用于迭代的主要操作是 forEach。此操作可以以两种不同的方式使用。首先，它可以用作标准 for 循环，其中作用域变量将从指定的起始值依次取值到指定的结束值。以这种方式使用时，forEach 元素的内容将为分配给变量的每个值处理一次。此情况下的语法由以下示例说明：

```
<c:forEach var="i" begin="2" end="8" step="2">
${i}
</c:forEach>
```

这将把数字 2、4、6 和 8（加上空白）写入 out 对象。如果循环中不需要变量，则无需指定 var 属性。同样，如果未指定 step，则默认值为 1。与许多编程语言不同，step 值必须为正数。如果结束值小于开始值，则 forEach 元素的内容根本不会被处理。

forEach 操作的第二种形式用于遍历数据结构，类似于 JavaScript 的 for-in 语句。可以遍历各种 Java 集合样式的数据结构，包括数组以及实现 java.util 接口 Map、Collection、Iterator 或 Enumeration 中任意一个的任何类。（但是，请注意，对于实现 Iterator 或 Enumeration 的任何对象，通常应在每个 JSP 文档中仅执行一次迭代，因为没有 JSP 机制在遍历之后重置该对象。）

作为此形式 forEach 元素语法的示例，请考虑以下标记，它遍历 header EL 隐式对象，并输出一个列表，其中包含正在处理的 HTTP 请求中每个头字段的一项（我们将稍后了解如何格式化头字段输出）：

```
<ul>
<c:forEach var="header" items="${header}">
<li><c:out value="${header}"/></li>
</c:forEach>
</ul>
```

与 forEach 的另一种形式一样，var 属性是可选的。此外，在此形式中可以指定 begin 和 end 以及可选的 step 属性。如果指定了这些属性，则 forEach 的内容最多将处理与未指定 items 时相同的次数。例如，如果 header 隐式对象中有八个项目，则以下内容将只处理四次，因此只会输出四个头字段：

```
<ul>
<c:forEach var="header" items="${header}" begin="1" end="4">
<li><c:out value="${header}"/></li>
</c:forEach>
</ul>
```

请注意，只要指定了 items，作用域变量 var 就会从 items 中获取值，无论是否也指定了 begin 和 end。

这些示例中 forEach 操作生成的确切输出取决于具体实现。原因是 forEach 在将 java.util.Map.Entry 对象分配给 var 时

