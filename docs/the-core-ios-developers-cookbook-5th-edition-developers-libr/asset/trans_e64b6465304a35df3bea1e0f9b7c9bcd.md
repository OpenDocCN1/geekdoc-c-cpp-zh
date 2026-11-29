
## 实用网站

在处理正则表达式时，你可能需要参考一些便捷的网站来辅助你的工作：

-   [正则表达式库](http://regexlib.com) 网站索引了来自世界各地贡献者的成千上万条正则表达式。
-   前往 [Regex Pal](http://regexpal.com) 使用交互式 JavaScript 工具测试你的正则表达式。
-   使用 [txt2re 生成器](http://txt2re.com) 构建代码，从你提供的源字符串中提取元素。它支持 C 语言以及多种其他语言目标的输出。

### 注

在 iOS 7 的 Text Kit 中，使用配方 6-9 和 6-10 中提到的 `UITextField` 委托的一种替代方法是子类化 `NSTextStorage` 并重写 `processEditing` 方法。

### 配方 6-10 使用谓词和正则表达式检测文本模式

```objc
@implementation TestBedViewController
{
    UITextField *textField;
    UISegmentedControl *segmentedControl;
}

- (void)updateStatus:(NSString *)string
{
    // This is a predicate matching U.S. telephone numbers
    NSPredicate *telePredicate = [NSPredicate predicateWithFormat:
        @"SELF MATCHES "
        "*\\\\?(\\\?[0-9][0-9][0-9])\\\?[.-]\\\\?[2-9][0-9]\\\\?[2-9]\\\\?\\"
        "[-."];
    BOOL match = [telePredicate evaluateWithObject:string];
    self.title = match ? @"Phone Number" : nil;
}

- (BOOL)textField:(UITextField *)aTextField
shouldChangeCharactersInRange:(NSRange)range
replacementString:(NSString *)string
{
    NSString *newString = [textField.text
        stringByReplacingCharactersInRange:range withString:string];

    if ([string.length])
    {
        [self updateStatus:newString];
        return YES;
    }

    NSMutableCharacterSet *cs = [NSMutableCharacterSet
        characterSetWithCharactersInString:@""];
    [cs formUnionWithCharacterSet:
        [NSCharacterSet decimalDigitCharacterSet]];
    [cs addCharactersInString:@"[].- "];

    // Legal characters check
    NSString *filtered = [[string componentsSeparatedByCharactersInSet:
        cs invertedSet] componentsJoinedByString:@""];
    BOOL basicTest = [string isEqualToString:filtered];

    // Test for phone number
    [self updateStatus:basicTest ? newString : textField.text];

    return basicTest;
}
```

```objc
- (void)loadView
{
    self.view = [[UIView alloc] init];

    textField = [[UITextField alloc] initWithFrame:
        CGRectMake(0.0f, 0.0f, 300.0f, 30.0f)];
    textField.placeholder = @"Enter Phone Number";
    [self.view addSubview:textField];

    PREF CONSTRAINTS(textField);
    CONSTRAIN(self.view, textField, @^V:|-30-[textField(^)]);
    CONSTRAIN(self.view, textField, @^H:|-[textField(->0)-|]^);

    textField.delegate = self;
    textField.returnKeyType = UIReturnKeyDone;
    textField.clearButtonMode = UITextFieldViewModeAlways;
    textField.borderStyle = UITextBorderStyleRoundedRect;
    textField.autocorrectionType = UITextAutocorrectionTypeNo;
}

@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 6 章的文件夹。

## 配方：在 UITextView 中检测拼写错误

UITextChecker 类提供了一种自动扫描文本拼写错误的方式。要使用此类，你首先必须设置目标语言——例如，英语使用 en，美式英语使用 en_US，加拿大法语使用 fr_CA。语言代码使用 ISO 639-1 和可选的 ISO 3166-1 区域的组合。因此，虽然你可以选择使用通用英语词典 (en)，但也可以区分美国 (en_US)、澳大利亚 (en_AU) 和英国 (en_GB) 的使用情况。查询 UITextChecker 以获取可用语言数组，供你选择。

UITextChecker 类还允许你学习新单词 (learnWord:) 和遗忘单词 (unlearnWord:)，以根据用户的需求定制内置词典。学习的单词适用于所有语言；因此，当你添加一个人的名字时，该名字将通用可用。Checker 对象也可以使用实例方法设置要忽略的单词。

配方 6-11 演示了如何通过迭代选择每个拼写错误的单词将拼写检查器集成到你的应用程序中。为此，你需要控制文本视图的范围选择。要在 UITextView 中选择文本，它必须已经是第一响应者。检查响应者状态，并在必要时更新视图：

```objc
if (![textView isFirstResponder]) {
    [textView becomeFirstResponder];
}
```

然后计算你想要选择的范围，确保考虑内容长度，并设置文本视图的 selectedRange 属性：

```objc
textView.selectedRange = NSMakeRange(offset, length);
```

由于文本视图必须可编辑并且是第一响应者，因此在你执行任何范围选择时，键盘会出现在屏幕上。由于用户可以编辑屏幕上的任何内容，请添加代码以处理用户编辑可能会干扰应用程序的情况。

### 配方 6-11 搜索拼写错误

```objc
@implementation TestBedViewController

- (void)nextMisspelling:(id)sender
{
    if (![textView isFirstResponder])
    {
        [textView becomeFirstResponder];
    }
    NSRange entireRange = NSMakeRange(0, textView.text.length);

    // Scan for a new word from the current offset
    NSRange range = [textChecker
        rangeOfMisspelledWordInString:textView.text
        range:entireRange
        startingAt:textOffset
        wrap:YES language:@"en"];

    // Skip forward each time a new misspelling is found / select the word
    if (range.location != NSNotFound)
    {
        textOffset = range.location + range.length;
        textView.selectedRange = range;
    }
    else
        textOffset = 0;
}

@end
```

### 获取此配方的代码

要找到此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook 并进入第 6 章的文件夹。

### 拼写检查器协议

使用 UITextChecker，你可以为 NSString 添加一个方便的小协议，用于检查任何字符串的拼写正确性（参见列表 6-1）。

### 列表 6-1 拼写检查器协议

```objc
@implementation NSString (SpellCheck)
- (BOOL)isSpelledCorrectly
{
    UITextChecker *checker = [[UITextChecker alloc] init];
    NSRange checkerRange = NSMakeRange(0, self.length);
    NSString *language = [[NSLocale currentLocale]
        objectForKey:NSLocaleLanguageCode];
    NSRange range = [checker rangeOfMisspelledWordInString:self
        range:checkerRange startingAt:0 wrap:NO language:language];
    return (range.location != NSNotFound);
}
@end
```

## 搜索文本字符串

将配方 6-11 改编用于文本搜索只需很少的工作。要实现搜索，请在导航栏中添加一个文本字段，并将栏按钮更改为“查找”。使用 NSString 的 rangeOfString:options:range: 方法来定位所需的字符串。小心：你要搜索的字符串不能为 nil。找到目标文本的范围后（并假设位置不是 NSNotFound），你可以通过调用 scrollRangeToVisible: 将文本视图滚动到正确的位置。传递字符串方法返回的范围。

### 注

NSNotFound 是一个常量，用于指示范围未成功定位。搜索后检查位置字段，以确保已设置有效值。

## 总结

本章介绍了许多在 iOS 应用程序中创造性使用文本的方法。在本章中，你阅读了关于控制键盘和调整视图大小以容纳文本输入的内容。你发现了如何创建自定义输入视图以及如何过滤文本并测试其有效输入。在你离开本章之前，以下是一些值得铭记的最后几点思考：

-   不要假设你的用户会或不会使用蓝牙键盘。使用硬件和软件文本输入来测试你的应用程序。

-   尽管附件视图提供了为文本输入任务添加额外功能的好方法，但不要过度使用附件。iPhone 和 iPod touch 上的键盘已经占据了屏幕的很大一部分。添加附件视图会进一步缩小用户空间。在可能的情况下，让你的附件设计保持简朴和极简。

-   永远不要假设用户会摇动以撤销（shake-to-undo），这是一个价值存疑的功能。直接在应用程序的 GUI 中提供撤销/重做支持，让用户能够立即识别要做什么，而不是回想苹果添加了那个晦涩的功能并且它可供使用。摇动以撤销应始终补充其他撤销/重做支持，而不是取代它。撤销/重做按钮是附件视图的最佳场景。

-   即使你可能无法构建一个完美的正则表达式来测试用户输入，也不要忽视足以覆盖大多数情况的正则表达式。并且不要忘记，你可以始终使用多个正则表达式依次测试针对同一问题的不同方法。

-   查看 Text Kit 提供的新功能。Text Kit 比 Core Text 更容易上手，并为文本渲染和文本输入带来了大量的功能性和灵活性。

