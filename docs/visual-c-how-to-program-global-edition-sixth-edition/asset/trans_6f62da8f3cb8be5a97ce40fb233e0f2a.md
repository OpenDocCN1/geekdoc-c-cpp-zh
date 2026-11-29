

控制在 try 块之后的第一个 catch（第 119–127 行）处继续。在此示例中，抛出的类型（Exception）与 catch 中指定的类型匹配，因此第 121 行输出一条指示异常发生位置的消息。第 124 行使用 throw 语句重新抛出异常。这表明 catch 块对异常进行了部分处理，现在正在再次抛出异常（在此示例中，返回到方法 Main）以进行进一步处理。

你也可以使用带有操作数的 throw 语句版本来重新抛出异常，该操作数是捕获的异常的引用。但是，需要注意的是，这种形式的 throw 语句会重置抛出点，因此原始抛出点的堆栈跟踪信息将丢失。第 13.7 节演示了从 catch 块中使用带有操作数的 throw 语句。在该节中，你将看到，在捕获异常后，你可以从 catch 块中创建并抛出不同类型的异常对象，并可以将原始异常作为新异常对象的一部分包含在内。类库设计师经常这样做，以自定义其类库中方法抛出的异常类型或提供额外的调试信息。

> **软件工程观察 13.2**
> 一般来说，抛出新异常并将原始异常传递给新异常的构造函数，被认为比重新抛出原始异常更好的做法。这样可以保留原始异常的所有堆栈跟踪信息。我们将在第 13.7.3 节中演示将现有异常传递给新异常的构造函数。

方法 ThrowExceptionCatchRethrow 中的异常处理不会完成，因为第 124 行的 throw 语句会立即终止 catch 块——如果第 124 行和块末尾之间有任何代码，它们都不会执行。当第 124 行执行时，方法 ThrowExceptionCatchRethrow 终止并将控制返回给 Main 以查找合适的 catch。再次，finally 块（第 128–132 行）执行并输出一条消息，然后控制才返回到 Main。当控制返回到 Main 时，第 42–46 行的 catch 块捕获异常并显示一条指示异常已被捕获的消息。然后程序终止。

## 13.5.5 finally 块之后返回

finally 块终止后要执行的下一条语句取决于异常处理状态。如果 try 块成功完成，或者 catch 块捕获并处理了异常，则程序继续执行 finally 块之后的下一条语句。但是，如果未捕获异常，或者 catch 块重新抛出异常，则程序控制将继续在下一个封闭的 try 块中。封闭的 try 可能位于调用方法或其调用者之一中。也可以在 try 块中嵌套 try 语句；在这种情况下，外部 try 语句的 catch 块将处理内部 try 语句中未捕获的任何异常。如果 try 块执行并具有相应的 finally 块，则即使 try 块因 return 语句而终止，finally 块也会执行。return 发生在 finally 块执行之后。

> **常见编程错误 13.3**
> 如果在 finally 块执行时有未捕获的异常等待处理，并且 finally 块抛出一个在 finally 块中未被捕获的新异常，则第一个异常将丢失，新异常将传递给下一个封闭的 try 块。

> **错误预防提示 13.4**
> 将可能抛出异常的代码放在 finally 块中时，始终将代码放在捕获适当异常类型的 try 语句中。这可以防止在 finally 块执行之前发生的任何未捕获和重新抛出的异常丢失。

> **软件工程观察 13.3**
> 不要在每个可能抛出异常的语句周围都放置 try 块——这会使程序难以阅读。相反，应在一大段代码周围放置一个 try 块，并在该 try 块后跟随处理每个可能异常的 catch 块。然后在 catch 块后跟随一个单一的 finally 块。使用单独的 try 块来区分多个可以抛出相同异常类型的语句。

## 13.6 using 语句

通常，资源释放代码应放在 finally 块中，以确保无论在相应的 try 块中使用资源时是否发生异常，都会释放资源。另一种表示法——using 语句（不要与用于使用命名空间的 using 指令混淆）——简化了编写获取资源、在 try 块中使用资源并在相应的 finally 块中释放资源的代码。例如，文件处理应用程序（第 17 章）可以使用 using 语句处理文件，以确保在不再需要文件时正确关闭文件。资源必须是实现 IDisposable 接口的对象，因此具有 Dispose 方法。using 语句的一般形式是

```
using (var exampleObject = new ExampleClass())
{
    exampleObject.SomeMethod(); // do something with exampleObject
}
```

其中 ExampleClass 是实现 IDisposable 接口的类。此代码创建 ExampleClass 类型的对象并在语句中使用它，然后调用其 Dispose 方法来释放对象使用的任何资源。using 语句隐式地将其主体中的代码放在一个 try 块中，并带有一个相应的 finally 块来调用对象的 Dispose 方法。例如，前面的简短代码段等效于

```
{
    var exampleObject = new ExampleClass();
    try
    {
        exampleObject.SomeMethod();
    }
    finally
    {
        if (exampleObject != null)
        {
            exampleObject.Dispose();
        }
    }
}
```

finally 块中的 if 语句确保 exampleObject 不为 null——即它引用一个对象——否则，在尝试调用 Dispose 时会发生 NullReferenceException。第 13.9 节介绍了 C# 6 的新 ?. 运算符，可以用它将上述 if 语句更优雅地表示为一行代码。

## 13.7 异常属性

如在第 13.4 节中讨论的，异常类型派生自类 Exception，该类具有多个属性。这些属性常用于构建指示已捕获异常的错误消息。两个重要属性是 Message 和 StackTrace。属性 Message 存储与 Exception 对象关联的字符串错误消息。此消息可以是异常类型中定义的默认消息，也可以是在抛出 Exception 对象时传递给 Exception 对象构造函数的自定义消息。属性 StackTrace 包含表示方法调用堆栈的字符串。请记住，运行时环境始终保留一个已进行但尚未返回的打开方法调用列表。StackTrace 表示在发生异常时尚未完成处理的一系列方法。如果编译器为方法生成的调试信息可供 IDE 访问（例如，代码是您项目的一部分，而不是某个第三方库），则堆栈跟踪还包括行号；第一个行号指示抛出点，后续行号指示堆栈跟踪中方法被调用的位置。

### 13.7.1 属性 InnerException

另一个常用属性是 InnerException。当类库中发生异常时，库通常会捕获该异常，然后抛出一个包含有助于客户端代码程序员确定异常原因的新异常。类库程序员通常将原始异常对象“包装”在新异常对象中——这使客户端代码程序员能够完整了解导致异常的原因。

例如，实现会计系统所用库的程序员可能有账号处理代码，其中账号作为字符串输入，但在代码中表示为 int。请记住，程序可以使用 int.Parse 将字符串转换为 int 值，如果遇到无效的数字格式，它会抛出 FormatException。发生这种情况时，库程序员可能希望使用与 FormatException 提供的默认消息不同的错误消息，或者可能希望指示新的异常类型，例如 InvalidAccountNumberException。

在这种情况下，库程序员会提供代码来捕获 FormatException，然后在 catch 块中创建 InvalidAccountNumberException 对象，并将原始异常作为构造函数参数传递。原始异常对象成为 InvalidAccountNumberException 对象的 InnerException。第 13.8 节展示了如何创建自定义异常类。

当在使用会计系统的代码中发生 InvalidAccountNumberException 时，catch 处理程序可以通过属性 InnerException 引用原始异常。因此，InvalidAccountNumberException 既可以指示用户指定了无效的账号，也可以指示数字格式无效。如果 InnerException 属性为 null，则表示异常不是由另一个异常引起的。

