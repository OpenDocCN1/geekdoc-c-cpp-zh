

```swift
postfix func ++ (inout a:Ingredient) -> Ingredient {
    a.quantity += 1
    return a
}
var someGin = Ingredient(quantity: 2.5, type: .Gin)
someGin++
```

现在你可以创建一个原料并将其数量加 1。在这里，你使用的是后缀运算符，因为你将运算符放在结构体实例之后。你使用 `inout` 是因为你想修改对象本身。通常，对于这些一元运算符，你会使用 `inout` 参数。还要注意，如果你定义了多个二元运算符和一元运算符，可以在彼此的定义中使用它们。例如，如果你定义了一个二元加法运算符，可以使用它来为 `++` 运算符的定义增加数量。

你无法重新定义的唯一运算符是赋值运算符和三元运算符（即 `a = b` 和 `c ? d : e`）。带有问号的那个是三元运算符。

## 创建你自己的运算符

除了重新定义运算符之外，你还可以创建自己的运算符。自定义运算符可以以以下字符开头：

```
/ = - + * % < > ! & | ^ . ~
```

它们也可以以 Unicode 数学、符号、箭头、装饰图案和线条/方框绘制字符开头。第一个字符之后的所有字符可以是上述字符和/或 Unicode 字符中的任意一种。在本节中，你将定义二元运算符 `~<**>~`，只是为了极致。（这个手舞足蹈、星星眼仰望的运算符不会做任何令人印象深刻或有用的事情。）

要定义运算符，必须使用关键字 `operator`，并将其定义为 `prefix`、`infix` 或 `postfix`，如下所示：

```
infix operator ~<**>~ {}
```

在这里，你让运算符诞生了。你尚未实际定义它的功能。

接下来，你定义运算符的功能。请注意，因为这里使用了 `sqrt`，所以需要导入 UIKit：

点击此处查看代码图片

```
func ~<**>~ (a:Ingredient,b:Ingredient) -> Ingredient {
    let c = sqrt(a.quantity)
    let d = sqrt(b.quantity)
    let e = pow(c, d)
    return Ingredient(quantity: e, type: a.type)
}
var someDryVermouth = Ingredient(quantity: 0.5,type: .Dry_Vermouth)
var someAbsolut = Ingredient(quantity: 2.5, type: .Absolut)
var newIng = someDryVermouth ~<**>~ someAbsolut
newIng.quantity //0.578115871271409
```

运算符实际的功能由你决定。此时，新运算符完全没用，但你可以看到，你可以随心所欲地命名运算符。

创建运算符时有三种选择：中缀运算符、前缀运算符和后缀运算符。中缀运算符在运算符两侧都有参数，你刚刚创建的运算符就是这种类型的示例。前缀运算符位于参数之前。这是一个示例：

点击此处查看代码图片

```
prefix operator - {}
prefix func - (inout a:Ingredient) -> Ingredient {
    a.quantity -= 2
    return a
}
-someGin
```

在这里，你创建了一个三重减量递减运算，它会减去 2 而不是 1。它是前缀运算符，因为你在变量之前写三重减号。

后缀运算符在变量之后使用。这是一个自定义后缀运算符的示例：

点击此处查看代码图片

```
postfix operator +++ {}
postfix func +++ (inout a:Ingredient) -> Ingredient {
    a.quantity += 2
    return a
}
someGin+++
```

在这里，你创建了一个三重加量递增运算，它会加上 2 而不是 1。它是后缀运算符，因为你在变量之前写三重加号。

## 现实生活中的位和字节

在本节中，你将导入一个文件并读取其位和字节。你应该能够根据规范解码该文件。让我们看看你能用它做什么。如果你使用的是 Mac，已经安装了 Python，这意味着你可以在不安装任何东西的情况下简单地启动本地 Web 服务器。你将托管一个 GIF 文件并读取它。你可以使用任何想要的 GIF，但我为你准备了一个，位于

http://i.imgur.com/j74SykU.gif

要启动新的单视图应用程序，请执行以下步骤：

- 1. 选择“文件” > “新建” > “项目”。
- 2. 确保已选择 iOS、应用程序，然后单击“单视图应用程序”。
- 3. 将产品名称设置为 GIFReader，并确保语言设置为 Swift。
- 4. 单击“下一步”。
- 5. 在保存屏幕上，单击“创建”。你现在有 `AppDelegate.swift`、`Main.storyboard` 和 `ViewController.swift`。
- 6. 打开 `ViewController.swift` 并编辑 `viewDidLoad` 函数，如下所示：
  ```swift
  override func viewDidLoad() {
      super.viewDidLoad()
      loadGIF()
  }
  ```

- 7. 为 `loadGIF` 函数编写骨架，如下所示：

```
func loadGIF() {
}
```

- 8. 创建一个执行 URL 请求的新文件。将其命名为 `Service.swift` 并添加以下内容：

点击此处查看代码图片

```
import UIKit
class Service {
    var url = "http://i.imgur.com/j74SykU.gif"
    func getGIF(callback: (NSData)->()) {
        request(url, callback: callback)
    }
    func request(url:String, callback:(NSData)->()) {
        let nsURL = NSURL(string: url)
        let task = NSURLSession.sharedSession().dataTaskWithURL(nsURL!) {
            (data, response, error) in
            callback(data!)
        }
        task.resume()
    }
}
```

在这里，你创建了一个通用请求方法，用于从任何 URL 请求任何数据并返回该数据。代码量不小，因此你应该将其抽象化。你使用 `NSURLSession.sharedSession().dataTaskWithURL(url)` 从 URL 获取一些数据。你可以轻松地将其修改为返回 JSON 数据。如果你正在编写一个更大的应用程序，可以编写类似 `getPosts`、`getComments` 或 `getWhatever` 的函数，你只需调用 `request(url, callback)` 即可。

- 9. 保存文件并返回 `ViewController.swift`。在 `viewDidLoad` 方法正上方，作为类的第一行，实例化你的服务以便使用：

```
var service = Service()
```

- 10. 在新的 `loadGIF` 函数中，加载 GIF：

点击此处查看代码图片

```
func loadGIF() {
    service.getGIF() {
        (data) in
        println("Got GIF: \(data.length)")
    }
}
```

注意加载 GIF 的函数非常简洁。你已经抽象化了所有混乱的加载过程，并创建了一个简单的闭包来加载 GIF。现在，`data` 参数中应该包含整个 GIF，其类型为 `NSData`。现在可以开始处理位和字节了。通过 Command-R 运行应用程序进行测试。你应该会看到一条 `trace` 语句，表明已获取数据并将打印长度。（如果你用 Command-I 检查实际文件，可以确定长度是否正确。当我这样做时，看到文件大小为 1.97MB。`println` 命令为我返回了 "Got GIF: 1978548"，这表明数据长度以字节为单位。）

- 12. 删除 `println`。现在你需要从数据中获取每个字节，并将每个字节放入数组中。你可以使用 `UInt8` 数组，一次将所有内容分成 1 个字节。经过这几行代码后，你将得到一个新数组，每个数组元素包含 1 个字节。将所有内容加载到内存中并不总是有用，但本示例的重点是向你展示如何处理位和字节。你将使用 `NSData` 中的 `getBytes`，并提供整个内容的长度。在现实生活中，你可能希望一次加载一点。希望你不是在使用 300MB 的 GIF。按如下更改代码：

点击此处查看代码图片

```
func loadGIF() {
    service.getGIF() {
        (data) in
        var bytes = [UInt8](count:data.length, repeatedValue:0)
        data.getBytes(&bytes, length: data.length)
        print(bytes.count)
    }
}
```

在这里，你创建了一个与数据长度相同的 0 数组。然后，你获取该数组并创建一个缓冲区来填充数据。你基本上将 `bytes` 数组作为 `inout` 参数传入，它会用正确的字节填充它。现在你可以检查位和字节，看其是否符合 GIF 文件规范。这不是很多代码，而且大部分代码都用于加载文件。

但是，你不需要将字节存储在数组中。有时你需要这样做，但这次不需要。还有更简单的方法来读取数据。你需要获取前 6 个字节，看它们是否等于 "GIF89a" 或其他内容。你可以用一行代码完成此操作，重写 `loadGIF()`：

点击此处查看代码图片

```
func loadGIF() {
    service.getGIF() {
        (data) in
        print(NSString(data:
            data.subdataWithRange(NSMakeRange(0, 6)), encoding:
            NSUTF8StringEncoding))
    }
}
```

在这里，你使用 `NSString`，它有一个初始化器，可从数据创建字符串。你不需要所有数据，只想检查前 6 个字节，因此使用 `NSMakeRange` 创建从 0 到 6 的范围。你将编码设置为 `NSUTF8StringEncoding`。运行此代码时，控制台应显示 "GIF89a"（或类似内容）。这意味着 GIF 文件是合法的，因为截至 1990 年 7 月 10 日，版本号为 1987 年 5 月的 "87a" 和 1989 年 7 月的 "89a"。

- 13. 获取文件在第 7 和第 8 字节以及第 9 和第 10 字节处的宽度和高度：

点击此处查看代码图片

