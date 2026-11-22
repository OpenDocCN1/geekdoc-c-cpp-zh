

本页故意留空

## 分类、伪装与协议

在本章中，我们将探讨 Objective-C 面向对象编程的三个特性：分类、伪装和协议。

分类允许你通过向类添加方法来扩展类——并且你不需要访问基类代码即可做到这一点；你可以在不编辑类在代码中定义的情况下为类创建新方法。当你无法访问类的源代码，或者不想更改源代码，或者想以不同方式自定义类时，这很有用。

要使用分类，你需要创建一个包含新方法接口的新文件，使用 Objective-C 语法指示你正在扩展另一个类，然后将新方法的实现放在另一个文件中。“分类”是你添加到类中的新方法的实际名称。

伪装涉及让一个类“伪装”成另一个类。假设你有一个类 Class1，以及另一个从 Class1 派生的类 Class2。你当然可以创建 Class1 的对象。但你也可以告诉 Class2 伪装成 Class1。从那时起，在你的代码中，每当你创建 Class1 的对象时，你实际上将创建 Class2 的对象。换句话说，Class2 正在伪装成 Class1。

还有其他方法可以做到同样的事情——例如，你可以使用多态（参见上一章）。但使用伪装可能更清晰，因为你不必在代码中始终跟踪变量中存储的是什么类型的指针。

协议很像 Java 中所谓的接口。协议是方法的规范，很像其原型。当你指示某个类使用特定协议时，你指示该类实现那些方法。换句话说，协议允许你声明方法；由你在类中定义实现。

这是 Objective-C 最接近多继承的方式，在多继承中，你从多个类继承，因为使用协议，你可以确保所有派生类实现相同的方法（尽管每个类中的实际实现可能不同）。例如，如果你有两个名为 Animal 和 Pet 的基类，并希望从它们派生名为 Cat 和 Dog 的类，这很有用。你可以通过使用协议来确保 Cat 和 Dog 实现 Animal 和 Pet 的方法。当 Cat 和 Dog 使用由 Animal 和 Pet 定义的协议时，Cat 和 Dog 都会自动实现一系列方法。

### 关于分类

分类允许你通过定义新方法来扩展类，即使你无法访问该类的源代码或无法更改它。

假设你有一个类 Class1，其头文件中有一个名为 method1 的单一方法：

```objc
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(return_type) method1;
@end
```

假设该方法也在类的实现文件中定义：

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>

@implementation Class1
-(return_type) method1
{
    .
    .
    .
}
@end
```

如果你想通过添加名为 method2 的新方法来扩展 Class1，你可以创建一个新头文件来列出 method2 接口，如下所示：

```objc
@interface Class1 (Extender)
-(return_type) method2;
@end
```

注意类名后括号中的术语 Extender。你可以在这里使用任何你想要的术语来指示你正在扩展基类，并为该扩展命名。当你在其自己的文件中创建 method2 的实现时，你会在括号中使用相同的术语：

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>

@implementation Class1 (Extender)
-(return_type) method2
{
    .
    .
    .
}
@end
```

通过这种方式，Objective-C 允许你扩展类而无需修改其源代码文件。

### 分类：创建基类

在此任务中，你将创建一个基类，你将在下一个任务中使用分类来扩展它。你将创建一个名为 Class1 的类，其中包含一个名为 print 的方法。以下是 print 方法的样子：它只是打印消息“This is Class 1！”

```objc
-(void) print
{
    printf("This is Class 1.\n");
}
```

**要创建将被扩展的基类：**

- 1. 创建名为 class1.m 的程序。
- 2. 在 class1.m 中，输入清单 8.1 中的代码。此代码创建 Class1 类。
- 3. 在 class1.m 中，添加代码以创建 print 方法。（清单 8.2）。
- 4. 保存 class1.m。
- 5. 创建名为 class1.h 的头文件。
- 6. 在 class1.h 中，输入清单 8.3 中显示的代码。
- 7. 保存 class1.h。
- 现在你准备好扩展类了。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1
.
.
.
@end
```

清单 8.1 启动 class1.m。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1

-(void) print
{
    printf("This is Class 1.\n");
}

@end
```

清单 8.2 class1.m 程序。

```objc
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end
```

清单 8.3 class1.h 文件。

### 分类：创建分类

在前一个任务中，你创建了 Class1，并配备了 print 方法。在此任务中，你将使用分类扩展 Class1 以包含一个新方法 print2。

print2 方法如下所示：

```objc
-(void) print2
{
    printf(
        "This is Class 1 extended.\n");
}
```

将此方法添加到 Class1 后，你将在下一个任务中同时调用这两个方法，method1 和 method2。

### 要向类添加分类：

- 1. 创建名为 classextender.m 的程序。
- 2. 在 classextender.m 中，输入清单 8.4 中的代码。此代码指示你想要使用分类扩展 Class1。
- 3. 在 classextender.m 中，添加代码以创建 print2 方法。（清单 8.5）。
- 4. 保存 classextender.m。
- 5. 创建名为 classextender.h 的文件。
- 6. 在 classextender.h 中，输入清单 8.6 中的代码。
- 7. 保存 classextender.h。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Classextender.h"

@implementation Class1 (Extender)
.
.
.
@end
```

清单 8.4 启动 classextender.m。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Classextender.h"

@implementation Class1 (Extender)
-(void) print2
{
    printf(
        "This is Class 1 extended.\n");
}
@end
```

清单 8.5 classextender.m 程序。

```objc
@interface Class1 (Extender)
-(void) print2;
@end
```

清单 8.6 classextender.h 文件。

### 分类：汇总

在前两个任务中，你创建了 Class1 并使用分类对其进行了扩展。在此任务中，你将把 Class1 类及其扩展分类投入使用。

### 要将基类与分类一起使用：

- 1. 创建名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 8.7 中显示的代码。
- 此代码包含 class1.h 和 classExtender.h 头文件，以确保你的代码了解 Class1 及其扩展分类。
- 3. 在 main.m 中，添加代码以创建 Class1 的新对象（清单 8.8）。

```objc
#import <stdio.h>
#import "Class1.h"
#import "ClassExtender.h"

int main(void)
{
    .
    .
    .
}
```

清单 8.7 启动 main.m。

```objc
#import <stdio.h>
#import "Class1.h"
#import "ClassExtender.h"

int main(void)
{
    Class1 *c1 = [Class1 new];
    .
    .
    .
}
```

清单 8.8 编辑 main.m。

- 4. 在 main.m 中，添加清单 8.9 中显示的代码。

此代码调用 Class1 类中内置的 print 方法以及你用于扩展 Class1 的 print2 方法。

- 5. 保存 main.m。

- 6. 如果你使用 Linux、UNIX 或 Windows，请创建名为 GNUmakefile 的新 makefile。

- 7. 在 GNUmakefile 中，输入清单 8.10 中显示的代码。

- 8. 保存 GNUmakefile。

- 9. 运行 main.m 分类程序。你应该看到来自 print 方法和扩展的 print2 方法的输出：

这是 Class 1。
这是 Class 1 扩展。

```objc
#import <stdio.h>
#import "Class1.h"
#import "Class1extender.h"
#import "FractionMath.h"

int main(void)
{
    Class1 *c1 = [Class1 new];

    [c1 print];
    [c1 print2];

    return 0;
}
```

```makefile
include $(GNUSTEP_MAKEFILES)/common.make

TOOL_NAME = categories
categories_OBJC_FILES = Class1.m
Class1extender.m main.m

include $(GNUSTEP_MAKEFILES)/tool.make
```

