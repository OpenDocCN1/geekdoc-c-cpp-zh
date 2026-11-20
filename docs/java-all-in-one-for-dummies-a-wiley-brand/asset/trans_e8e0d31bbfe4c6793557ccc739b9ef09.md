

## 第 8 章：打包和记录你的类

### 本章内容

- 为你的类创建包
- 将你的包存档到 JAR 文件中
- 使用 JavaDocs 记录你的类

本章将向你展示如何处理你创建的类。具体来说，我将向你展示如何将类组织成整齐的包。包使你能够将你的类与 Java API 中的类分开，允许你在其他应用程序中重用你的类，甚至允许你分发你的类（如果其他人可能对你的类感兴趣的话）。如果是这种情况，你可能不想把那些单独的类文件发送给那些人。相反，将它们捆绑到一个名为 JAR 文件的单一文件中。本章也会介绍这一点。

最后，你将了解如何使用名为 JavaDocs 的功能，该功能允许你向类添加文档注释。使用 JavaDocs，你可以自动构建外观专业的文档页面。当你将 JavaDoc 页面发布到你的网站时，你的朋友会认为你是一个真正的 Java 大师。

### 使用包

包是一组属于同一组的类。如果没有包，整个 Java 类的宇宙将是一个巨大的、无组织的混乱。想象一下 Java API 中可用的成千上万个类，加上全世界 Java 程序员创建的数百万个 Java 类，全部被扔进一个大锅里。包让你能够将这大量的类组织成较小的、可管理的相关类集合。

### 导入类和包

当你在 Java 源文件开头使用 import 语句时，你会使 import 语句中提到的包中的类在整个文件中可用。（我在第 II 册，第 1 章中介绍了 import 语句，但在这里重复一遍也没有坏处。）

import 语句可以使用星号通配符导入包中的所有类。这里导入了 java.util 包中的所有类：

```
import java.util.*;
```

或者，你可以一次导入一个类。这里只导入了 ArrayList 类：

```
import java.util.ArrayList;
```

注意：你不需要使用 import 语句来使用包中的类。但是，如果你不使用 import 语句，则必须对类的任何引用使用完全限定名。例如，你可以在不导入 java.util 的情况下使用 ArrayList 类：

```
java.util.ArrayList = new java.util.ArrayList();
```

因为完全限定名总是拼写起来很麻烦，你应该始终使用 import 语句来导入应用程序使用的包或单个类。

你永远不需要显式导入两个包：

- java.lang：这个包包含使用非常普遍的类，以至于 Java 编译器使它们对每个程序都可用。这个包中的类示例包括 String、Exception 和各种包装类，例如 Integer 和 Boolean。（有关此包和本书中描述的所有其他 Java 类的完整文档，请参阅 http://download.oracle.com/javase/6/docs/api/。）

- 默认包：这个包包含没有被特别放入其他包中的类。本书到目前为止展示的所有程序都依赖于默认包。

对于简单的程序开发和实验，使用默认包是可以接受的。但是，如果你开始开发严肃的 Java 应用程序，请为其创建一个单独的包，并将应用程序的所有类放在那里。你将在下一节中了解如何执行此操作。

你不能导入默认包，即使你想导入也不行。假设你有两个包——默认包和 com.lowewriter.util 包。默认包的代码包含语句 import com.lowewriter.util.*。这没问题。但是默认包没有名称——至少没有你可以在程序中使用的名称。com.lowewriter.util 包的代码不能包含这样的语句：

```
import that_default_package_you_know_the_one_with_no_name
```

### 创建你自己的包

创建自己的包来保存你的类很容易。好吧，相对容易。你必须经历几个步骤：

1. 为你的包选择一个名称。

你可以使用任何你想要的名称，但我建议你遵循既定的惯例，使用你的互联网域名（如果你有），只是反过来。我拥有一个名为 LoweWriter.com 的域，所以我为所有我的包使用名称 com.lowewriter。（使用反向域名可确保你的包名称是唯一的。）

请注意，包名称全部使用小写字母。这不是绝对要求，但这是一个你应该遵循的 Java 惯例。如果你开始在包名称中使用大写字母，你肯定会被贴上叛逆者的标签。而且由于 Java 区分大小写，名为 com.lowewriter 的包与名为 com.LoweWriter 的包是不同的包。

如果你想，可以在域名之外添加更多级别。例如，我将实用程序类放在名为 com.lowewriter.util 的包中。

如果你没有专属的域名，尝试使用你的电子邮件地址反过来。例如，如果你的电子邮件地址是 SomeBody@SomeCompany.com，请使用 com.somecompany.somebody 作为你的包名称。这样它们仍然是唯一的。（如果你想分发你的 Java 包，你应该注册一个域名。没有什么比以 com.aol 开头的包名称更能说明“业余”了。而且，虽然从反向电子邮件地址创建的包名称几乎肯定是唯一的，但也有微小的可能性它不是唯一的。）

2. 选择硬盘上的一个目录作为类库的根目录。

你需要在硬盘上有一个地方来存储你的类。我建议你创建一个目录，例如 c:\javaclasses。

这个文件夹成为你的 Java 包的根目录。

3. 在根目录中为你的包名称创建子目录。

例如，对于名为 com.lowewriter.util 的包，在 c:\javaclasses 目录中创建一个名为 com 的目录（假设那是你的根目录的名称）。然后，在 com 目录中，创建一个名为 lowewriter 的目录。然后，在 lowewriter 中，创建一个名为 util 的目录。因此，包含 com.lowewriter.util 包的类的目录的完整路径是 c:\javaclasses\com\lowewriter\util。

4. 将你的包的根目录添加到 ClassPath 环境变量中。

执行此操作的确切过程取决于你的操作系统。你可以通过双击控制面板中的 System 来设置 ClassPath。单击 Advanced 选项卡，然后单击 Environment Variables。

小心不要打乱 ClassPath 中已经列出的任何目录。要将根目录添加到 ClassPath，请在 ClassPath 值的末尾添加一个分号，后跟根目录的路径。例如，假设你的 ClassPath 已经设置为：

```
.;c:\util\classes
```

然后你将其修改为如下所示：

```
.;c:\util\classes;c:\javaclasses
```

这里我在 ClassPath 值的末尾添加了 ;c:\javaclasses。

5. 将你希望位于特定包中的任何类的文件保存到该包的目录中。

例如，将属于 com.lowewriter.util 包的类的文件保存在 c:\javaclasses\com\lowewriter\util 中。

6. 向属于包的每个源文件开头添加 package 语句。

package 语句只是提供文件中任何类所放置的包的名称。例如：

![](img/a7a3ea72276c112c1453bb006c12f3e8_359_0.png)

```
package com.lowewriter.util;
```

package 语句必须是文件中第一个非注释语句。

### 示例

假设你已经开发了一个名为 Console 的实用程序类，它有一堆方便的静态方法，用于从控制台获取用户输入。例如，这个类有一个名为 askYorN 的静态方法，它从用户那里获取 Y 或 N，并返回一个布尔值以指示用户输入了哪个值。你决定将此类提供在一个名为

