

就我个人而言，我发现键更易读，即使只指定一个选项，我也倾向于使用它们。你也可以使用键来指定范围行为：minimum 和 maximum。

这就引出了修改选择器的话题。有很多不同的选择器修饰符，其中大多数不常用。这些修饰符归纳为五种类型，将在以下各节中描述。

### 指定元素的 DOM ID

你可以使用 # 通过 DOM ID 指定元素，例如 'div#user_name_3'。如果需要，可以省略 HTML 标签：'#user_name_3' 匹配具有该 ID 的任何 DOM 元素，无论标签类型如何。在任何 assert_select() 选择器中，? 的行为与 ActiveRecord SQL 条件字符串中的行为相同，作为稍后指定的值的占位符。因此，使用 Rails dom_id() 方法指定元素的常见用例可以写成如下形式：¹

```
assert_select("div#?", dom_id(user, :name))
```

这通常比重复井号来插值字符串更易读。如前所述，我建议经常测试 ID。

1. 请记住，你需要在测试类中包含 ActionView::Helpers::RecordIdentificationHelper 才能使用 dom_id()。

### 指定元素的 CSS 类

要搜索的元素的 CSS 类可以使用 . 来指定，例如 'div.headline'。同样，你可以省略 HTML 标签。除了查看类而不是 ID 之外，行为与前面描述的完全相同。

### 指定任意 HTML 属性的值

assert_select() 方法可以被设计为查找任何任意 HTML 属性。在搜索 input 标签的 name 属性时最有用。其他非牵强的示例包括 form 标签的 action 属性、img 标签的 src 属性和 a 标签的 href 属性。基本语法如下：

```
assert_select("input[name=user_id]")
```

请注意，在测试使用 Rails 命名约定的表单时，如果名称实际上包含括号，你可能希望使用 ? 语法；否则，可以将整个名称放在引号中：

```ruby
assert_select("input[name=?]", "user[email]")
assert_select("input[name=user[email]]")
```

= 运算符表示与属性值的精确匹配。= 有几个修饰符用于不同的匹配行为。我最常用的是 *=，如果属性值包含指定文本则为 true，例如 assert_select("input[name *= email]")。你还可以使用 ^= 和 $=，分别表示以...开头和以...结尾。

### 使用伪类

可以添加到选择器的伪类修饰符有多种，包括以下内容：

```ruby
assert_select("div:first-child")
assert_select("div:last-child")
assert_select("div:only-child")
assert_select("div:nth-child(3)")
assert_select("div:nth-last-child(3)")
```

为了消除任何混淆，你可以将这些读作“一个 div 元素，它是其父元素的第一个子元素”，而不是“div 元素的第一个子元素”。当我测试具有特定顺序的输出（例如排序列表）时，我发现这些很有帮助。测试 'li:nth-child(2)' 比尝试通过正则表达式提取所有列表元素文本并测试结果列表的元素要容易。另外，请注意这些伪类名称中使用的是连字符而不是下划线。我似乎总是把它们打成下划线，然后当伪类不被识别时感到惊讶。

这些中的每一个都有一个更具体的修饰符，将 child 替换为 of-type，例如 first-of-type，这意味着匹配的标签必须是给定 HTML 类型的兄弟元素中的第一个。将 div:first-of-type 读作“一个 div 元素，它是其父元素的第一个 div 元素子元素”。（我需要提到你可以将任何数字作为 nth 修饰符的参数吗？）

不属于 first/last/only 类别的其他修饰符包括以下内容：

```ruby
assert_select("div:root")
assert_select("div:empty")
assert_select("div:not(.headline)")
```

列表中的第一个修饰符检查给定类型且恰好是根元素的元素。第二个查找空标签，而 not 修饰符查找该类型中不匹配给定选择器的元素——在此例中，是不具有 headline CSS 类的 div 元素。我倾向于觉得前两个对于有用的测试来说太过琐碎，但我相信某个地方肯定有宝贵的用例。not 结构对于负面测试可能很有帮助。

### 组合多个选择器

你可以使用 assert_select() 来测试不同的标签组合。同样，语法与标准 CSS 类似。

```
assert_select("div.headline span")
```

该片段查找 class 为 'headline' 的 div 内部的所有 span 元素。在两个元素之间放置 > 运算符意味着第二个元素必须是第一个元素的直接子元素，而不是任意后代元素。+ 运算符意味着第二个元素必须在文档中紧跟在第一个元素之后，而 ~ 运算符意味着第二个元素在第一个元素之后的某个位置。

你可以对与选择器匹配的元素进行进一步测试。当你想要执行仅限于 HTML 主体特定部分的第二次匹配时，这最有价值，例如，如果你想测试特定文本输入字段的存在，但仅限于页面上的特定表单。执行此类搜索最常见的方法是嵌套 assert_select() 调用。嵌套的 assert_select() 调用有一种显式形式，展示了大致思路：

```
assert_select("div.headline") do |matching_elements|
  matching_elements.each do |element|
    assert_select(element, "span")
  end
end
```

首先，这个示例揭示了 assert_select() 尚未提及的一个功能。如果 assert_select() 调用的第一个参数是 Rails HTML::Node 类，则搜索仅限于该 HTML 节点内的内容。如果未指定 HTML 节点，那么如前所述，默认是正在测试的响应的响应体。

如果向 assert_select() 传递了一个块元素，则块的参数是一个包含所有与选择器匹配的 HTML 节点的数组：在此例中，是任何具有 DOM 类 headline 的 div 元素。在块内部，可以对匹配的元素进行迭代。在此例中，它们被迭代的目的是验证所有 headline 元素都包含一个 span 子元素。

这种模式非常常见，以至于它有一个快捷方式，即通过传递一个不带参数的块：

```
assert_select("div.headline") do
  assert_select("span")
end
```

在此例中，块内调用的任何 `assert_select()` 方法都会自动应用于所有匹配的元素，并且必须通过所有这些元素，整个断言才能通过——这意味着此片段和前一个完全等价，并且每个都验证每个 `div.headline` 元素至少包含一个 `span` 元素。

块带有参数的形式更灵活，虽然老实说，我多年来一直在使用 `assert_select()` 而不需要这种灵活性——坦白说，甚至不知道这种灵活性的存在。如果你需要更多灵活性，`assert_select()` 也会返回相同的匹配数组，因此相同的测试可以这样写：

```
matching_elements = assert_select("div.headline")
matching_elements.each do |element|
  assert_select(element, "span")
end
```

这可以说是对第一种形式的改进：它更短。这种结构最有助于调试失败的 `assert_select()` 测试。

良好地使用 `assert_select()` 是实际有帮助的视图测试与让你抓狂的视图测试之间的区别，所以将其指向那些 DOM ID 并利用这些快捷方式，你就离一个良好的开端不远了。

## 9.4 测试发送邮件

测试发送邮件的过程与视图测试密切相关。通常，你有兴趣验证两个独立的逻辑部分：首先，你的应用程序在预期时发送电子邮件；其次，电子邮件内容是你想要的。Rails ActionMailer 的某种间接性质使得测试电子邮件不如可能的那样明显，但并不困难。本节假设你正在使用 ActionMailer——如果你使用第三方工具来管理电子邮件，你可能需要找到不同的测试方法。

