

![](img/931f28a06e14c31e8292242490ebd567_189_0.png)

图 7.4 长按 EditText 控件通常会启动用于选择、剪切和复制的上下文菜单。（当您已复制文本时，会出现“粘贴”选项。）

## 使用输入过滤器限制用户输入

有时候，您不希望用户随意输入任何内容。在用户输入内容后验证输入是一种方法。但是，避免浪费用户时间的更好方法是过滤输入。EditText 控件提供了一种设置 InputFilter 的方法，仅用于此目的。

Android SDK 提供了一些可供使用的 InputFilter 对象。InputFilter 对象强制执行诸如仅允许大写文本和限制输入文本长度等规则。您可以通过实现 InputFilter 接口来创建自定义过滤器，该接口包含名为 filter() 的单一方法。以下是一个带有两个内置过滤器的 EditText 控件示例，这些过滤器可能适用于两个字母的州缩写：

```
final EditText text_filtered = (EditText) findViewById(R.id.input_filtered);
text_filtered.setFilters(new InputFilter[] {
    new InputFilter.AllCaps(),
    new InputFilter.LengthFilter(2)
});
```

setFilters() 方法调用接受一个 InputFilter 对象数组。这对于组合多个过滤器很有用，如所示。在此示例中，我们将所有输入转换为大写。此外，我们将最大长度设置为两个字符。EditText 控件的外观与其他控件相同，但如果您尝试输入小写，文本将转换为大写，并且字符串限制为两个字符。这并不意味着所有可能的输入都是有效的，但它确实有助于用户避免输入过长或担心输入的大小写。它还通过保证来自此输入的任何文本长度为两个字符来帮助您的应用程序。不过，它并不将输入限制为仅字母。

## 使用自动完成功能帮助用户

除了使用 EditText 控件提供基本文本编辑器外，Android SDK 还提供了一种方法来帮助用户将常用数据输入到表单中。此功能通过自动完成功能提供。

自动完成功能有两种形式。一种是基于用户输入内容填充整个文本条目的更标准样式。如果用户开始输入与开发者提供的列表中的单词匹配的字符串，用户可以选择只需轻点一下即可完成单词。这是通过 AutoCompleteTextView 控件完成的（参见图 7.5，左侧）。第二种方法允许用户输入一个项目列表，每个项目都具有自动完成功能（参见图 7.5，右侧）。这些项目必须以某种方式分隔，方法是向处理此方法的 MultiAutoCompleteTextView 对象提供一个 Tokenizer。为逗号分隔的列表提供了一种常见的 Tokenizer 实现，方法是指定 MultiAutoCompleteTextView.CommaTokenizer 对象。这对于指定常见标签等列表很有帮助。

![](img/931f28a06e14c31e8292242490ebd567_190_0.png)

图 7.5 使用 AutoCompleteTextView（左侧）和 MultiAutoCompleteTextView（右侧）。

两个自动完成功能的文本编辑器都使用 Adapter 来获取用于向用户提供补全的文本列表。此示例展示了如何提供一个 AutoCompleteTextView，它可以帮助用户从代码中的数组输入一些基本颜色：

```
final String[] COLORS = { "red", "green", "orange", "blue", "purple",
    "black", "yellow", "cyan", "magenta" };
ArrayAdapter<String> adapter = new ArrayAdapter<String>(this,
    android.R.layout.simple_dropdown_item_1line, COLORS);
AutoCompleteTextView text = (AutoCompleteTextView)
    findViewById(R.id.AutoCompleteTextView01);
text.setAdapter(adapter);
```

在此示例中，当用户在字段中开始输入时，如果他或她以 COLORS 数组中的某个字母开头，将显示一个下拉列表，列出所有可用的补全项。请注意，这并不限制用户可以输入的内容。用户仍然可以自由输入任何文本（例如“puce”）。Adapter 控制下拉列表的外观。在此示例中，我们使用专为此类用途设计的内置布局。以下是此 AutoCompleteTextView 控件的布局资源定义：

```
<AutoCompleteTextView
    android:id="@+id/AutoCompleteTextView01"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:completionHint="Pick a color or type your own"
    android:completionThreshold="1"/>
```

这里还有几点需要注意。首先，您可以通过为 completionThreshold 属性填写一个值来选择显示补全下拉列表的时间。在此示例中，我们将其设置为单个字符，因此如果有匹配项，它会立即显示。默认值是在显示自动补全选项之前输入两个字符。其次，您可以在 completionHint 属性中设置一些文本。这将显示在下拉列表底部以帮助用户。最后，补全的下拉列表大小与 TextView 一致。这意味着它应该足够宽，以显示补全项和 completionHint 属性的文本。

MultiAutoCompleteTextView 与常规自动补全基本相同，区别在于您必须为其分配一个 Tokenizer，以便控件知道每个自动补全应从何处开始。以下是一个示例，它使用与前一个示例相同的 Adapter，但包括一个用于用户颜色响应列表的 Tokenizer，每个响应之间用逗号分隔：

```
MultiAutoCompleteTextView mtext =
    (MultiAutoCompleteTextView) findViewById(R.id.multiAutoCompleteTextView01);
mtext.setAdapter(adapter);
mtext.setTokenizer(new MultiAutoCompleteTextView.CommaTokenizer());
```

如您所见，唯一的更改是设置 Tokenizer。在此，我们使用 Android SDK 提供的内置 CommaTokenizer。在此示例中，每当用户从列表中选择一种颜色时，颜色名称会被补全，并且会自动添加一个逗号，以便用户可以立即开始输入下一种颜色。与之前一样，这并不限制用户可以输入的内容。如果用户输入“maroon”并在其后放置一个逗号，当用户输入另一种颜色时，自动补全会重新开始，无论它是否帮助用户输入了颜色 maroon。您可以通过实现 MultiAutoCompleteTextView.Tokenizer 接口来创建自己的 Tokenizer。如果您更喜欢用分号或其他更复杂的分隔符分隔条目，可以这样做。

## 使用 Spinner 控件为用户提供选择

有时，您希望限制用户可用的输入选项。例如，如果用户将输入州名，您不妨将其限制为仅有效的州，因为这是一个已知集合。虽然您可以通过让他们输入内容然后阻止无效条目来实现这一点，但您也可以使用 Spinner 控件提供类似的功能。与自动补全方法一样，Spinner 的可能选项可以来自 Adapter。您还可以在布局定义中使用 entries 属性和数组资源（具体来说，是引用为类似 @array/state-list 的字符串数组）来设置可用选项。Spinner 控件实际上并不是 EditText，尽管它经常以类似的方式使用。以下是用于选择颜色的 Spinner 控件的 XML 布局定义示例：

```
<Spinner
    android:id="@+id/Spinner01"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:entries="@array/colors"
    android:prompt="@string/spin_prompt" />
```

这会在屏幕上放置一个 Spinner 控件。关闭的 Spinner 控件如图 7.5 所示，仅显示第一个选项 red。打开的 Spinner 控件如图 7.6 所示，显示所有可用的颜色选择。当用户选择此控件时，弹出窗口会显示提示文本，后跟可能选项的列表。此列表

