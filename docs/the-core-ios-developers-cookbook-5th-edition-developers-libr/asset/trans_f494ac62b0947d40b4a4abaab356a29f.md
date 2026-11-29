

```objective-c
- (void)showAlert
{
    UIAlertView *av = [[UIAlertView alloc]
        initWithTitle:@"Alert View Sample"
        message:@"Select a button"
        delegate:self
        cancelButtonTitle:@"Cancel"
        otherButtonTitles:@"One", @"Two", @"Three", nil];
    // Tag your UIAlertView so it can be distinguished
    // from others in your delegate callbacks.
    av.tag = MAIN_ALERT;
    [av show];
}
@end
```

如果你的控制器需要处理多个警告框，标签可以帮助你识别某个回调是由哪个警告框触发的。与使用 target-action 配对的控件不同，所有警告框都会触发相同的方法。添加一个基于警告框标签的 switch 语句，可以让你针对每个警告框做出不同的响应。

## 显示警告框

show 实例方法会让警告框显示出来。显示之后，警告框以模态方式工作。也就是说，它会将背后的屏幕变暗，并阻止用户与警告框之外的应用程序进行交互。这种模态交互会一直持续，直到用户通过点击按钮（通常是选择 OK 或 Cancel）确认警告框为止。当用户这样做时，控制权会传递给警告框的委托，使该委托能够完成对警告框的处理并响应用户选中的按钮。

警告框的属性在创建之后仍然可以修改。你可以通过更新 title 或 message 属性来自定义警告框。message 是可选文本，显示在警告框标题下方、按钮上方。你可以通过 addButtonWithTitle: 添加更多按钮。

## 警告框的种类

alertViewStyle 属性允许你创建多种警告框样式。默认样式（UIAlertViewStyleDefault）会创建一个标准警告框，包含标题和消息文本，后面跟着按钮，如图 3-1 所示。它是警告框世界里的主力，让你可以查询按钮按下情况，例如 Yes/No、Cancel/OK 以及其他简单的选择。

iOS 还提供了另外三种样式，专门用于输入文本：

-   UIAlertViewStylePlainTextInput——这种警告框样式使用户可以输入文本。
-   UIAlertViewStyleSecureTextInput——当安全性成为问题时，这种警告框样式允许用户输入文本，并在输入时自动将其隐藏。文本显示为一连串的大圆点，但委托回调可以通过编程方式读取输入内容。
-   UIAlertViewStyleLoginAndPasswordInput——这种警告框样式提供两个输入字段，包括一个纯文本的账户登录字段和一个隐藏的文本密码字段。

在使用文本输入型警告框时，保持按钮选择简单。最多使用两个并排的按钮——通常是 OK 和 Cancel。按钮太多会造成不合适的视觉效果，文本字段会悬浮在警告框上方或两侧。

你可以取回警告框中每个文本字段里输入的文本。textFieldAtIndex: 方法接受一个参数，即从 0 开始的整数索引，并返回该索引处的文本字段。在实际使用中，唯一不在索引 0 处的文本字段是密码字段，它使用索引 1。取得文本字段后，你可以通过其 text 属性查询其内容，如下所示：

```
NSLog(@"%@", [myAlert textFieldAtIndex:0].text);
```

## 示例：在警告框中使用块

使用警告框的委托回调可能会产生不必要的复杂代码。你所有的处理代码最终都集中在一个公共例程中。你必须实现标签机制来区分你的方法需要处理哪个警告框。你还必须时刻留意哪个按钮对应你想要执行的功能，如图 3-2 中的警告框所示。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_132_0.png)

图 3-2 这个警告框在创建 UIAlert 按钮时传入块来处理响应，而不是在传统的委托回调中处理。

一个简单得多的解决方案是在声明按钮时就指定预期的实现。块正是为此任务而设计的。

## 块

块是 C 语言的一种扩展，最早在 iOS 4 中得到支持。它们在概念上与可以存储在变量中的方法或函数类似。C 提供了一种类似的存储函数的机制：函数指针。块超越了函数指针，因为它除了存储可执行代码块之外，还存储了外围作用域的一份副本。

定义块时，会创建本地栈的一份副本并将其附加到块上。当块最终执行时，它可以访问这份栈的副本。这非常强大，允许将一段代码及其周围的状态传递给某个方法。这段代码可以在未来某个时刻执行，或者在特定上下文中执行，例如在另一个线程上或按某种顺序执行。

块的语法可能有点令人困惑。它大量继承了 C 函数指针的特性，对于不熟悉的人来说可能显得有些不自然。插入符号（^）表示一个块。通用语法包括返回类型、参数列表以及代码块本身：

```
^ (return type)(argument list) { // code block }
```

如果返回类型为 void，可以省略返回类型。如果没有参数，可以完全省略参数列表。那么最简单的块可以定义如下：

```
^ { // your code here }
```

引用块的 typedef 语法与上面的略有不同：

```
typedef (return type)(^TypeName)(argument list);
```

块定义之后，就可以执行它，如下所示：

```
typedef void (^SomeBlock)(BOOL);
SomeBlock myBlock = ^(BOOL success){
    if (success){
        NSLog(@"Successful!");
    }
    else
        NSLog(@"FAILED!");
};
myBlock(YES);
```

这段代码所做的事情，用标准方法调用也几乎都能做到。然而，将块作为参数传递给方法会带来许多机会，例如在遍历数组时调用块。块的独特之处在于能够访问外围作用域中的变量。下面的示例访问了被捕获的 myBaseNumber：

```
NSInteger myBaseNumber = 7;
NSArray *numbers = @[@2, @3, @5, @8, @9, @11];
```

```
[numbers enumerateObjectsUsingBlock:^(id obj, NSUInteger idx, BOOL *stop) {
    NSInteger current = [obj integerValue];
    NSLog(@"%d %d = %d", myBaseNumber, current, myBaseNumber * current);
}];
```

即使已经离开了该变量的作用域，块仍然可以访问其捕获的上下文。

块捕获外围作用域的能力确实有几个注意事项。与块一起存储的栈是一份副本。在块声明之后、运行之前对捕获变量所做的任何修改都不会反映在块中。在块内对捕获变量所做的任何修改在块外都会丢失。

要在块内修改捕获的变量，该变量必须使用 __block 存储类型修饰符声明。该变量将驻留在原始代码的外围作用域与块之间共享的存储中。任何一方的更改都会影响另一方。

块与捕获作用域的第二个问题是循环引用（retain cycle）。

## 循环引用与块

使用块时，要警惕循环引用的产生。很容易在块内无意中保留 self。这可以通过直接引用 self 发生，也可以通过使用实例变量（ivar）间接捕获 self 而发生。

为避免循环引用，捕获 self 的弱引用变体，然后在块内使用之前将弱引用赋给一个强引用。在块的最开始添加强引用，可以确保如果强引用是可能的，它将在整个块作用域内持续存在。不要忘记检查对 self 的强引用是否为 nil。下面的代码清单避免了循环引用和 nil 引用的问题：

```
__weak TestBedViewController *weakSelf = self;
[blockAlertView addButtonWithTitle:@"OK" actionBlock:^{
    TestBedViewController *strongSelf = weakSelf;
    if (strongSelf)
    {
        NSString *name = [strongSelf->blockAlertView textFieldAtIndex:0].text;
        NSLog(@"Tapped OK after entering: %@", name);
    }
}];
```

块使 API 更清晰，并大大简化了多线程编程。本节只是触及了块的能力和用途的皮毛。Apple 文档中有大量关于块和 Grand Central Dispatch 的信息，值得探索。

