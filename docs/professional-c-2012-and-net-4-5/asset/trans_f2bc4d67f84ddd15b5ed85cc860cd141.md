

每个项目的密钥文件。可以使用少数几个密钥来代替整个公司的密钥。根据安全要求创建不同的密钥很有用（参见第 22 章）。

在 Visual Studio 中设置签名选项会将 /keyfile 选项添加到编译器设置中。Visual Studio 还允许你创建受密码保护的密钥文件。如图所示，此类文件的扩展名为 .pfx。

![](img/9fdff676649c44eb6299d9627f96c2c3_565_0.png)

图 19-11

重新生成后，公钥可以在清单中找到。可以使用 /ildasm 进行验证，如图 19-12 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_565_1.png)

图 19-12

## 安装共享程序集

将带有公钥的程序集使用全局程序集缓存工具 gacutil 和 /i 选项安装到全局程序集缓存中。/i 选项会强制将程序集写入 GAC，即使它已存在：

```
gacutil /i SharedDemo.dll /f
```

然后可以使用全局程序集缓存查看器或 gacutil /l SharedDemo 来检查共享程序集的版本，以查看是否安装成功。

## 使用共享程序集

要使用共享程序集，请创建一个名为 Client 的 C# 控制台应用程序。将命名空间名称更改为 Wrox.ProCSharp.Assemblies。共享程序集的引用方式与私有程序集相同：从菜单中选择 Project ➤ Add Reference。

> 注意 对于共享程序集，引用属性 Copy Local 可以设置为 false。这样，程序集不会被复制到输出文件目录，而是从 GAC 加载。

将文件 quotes.txt 添加到项目项中，并将属性 Copy to Output Directory 设置为 Copy if newer。

客户端应用程序的代码如下（代码文件 Client/Program.cs）：

```
using System;
namespace Wrox.ProCSharp.Assemblies
{
    class Program
    {
        static void Main()
        {
            var quotes = new SharedDemo("Quotes.txt");
            for (int i = 0; i < 3; ++i)
            {
                Console.WriteLine(quotes.GetQuoteOfTheDay());
                Console.WriteLine();
            }
        }
    }
}
```

![](img/9fdff676649c44eb6299d9627f96c2c3_566_0.png)

图 19-13

使用 ildasm 查看客户端程序集的清单（参见图 19-13），可以看到对共享程序集 SharedDemo 的引用：.assembly extern SharedDemo：这些引用信息的一部分是下一节将讨论的版本号，以及公钥标记。

还可以使用强名称实用工具在共享程序集中查看公钥标记：sn -T 显示程序集中的公钥标记，sn -Tp 显示标记和公钥。注意使用大写 T！

使用示例 quotes.txt 文件运行程序的结果如下：

> "我们不喜欢他们的声音。吉他音乐已经过时了。"
> "Decca Recording Co.，在拒绝披头士乐队时，1962"
> 
> "普通的“无马马车”目前是富人的奢侈品；虽然其价格未来可能会下降，但它永远不会像自行车那样普及。” – 《文学文摘》，1899
> 
> "在月球上着陆和移动对人类来说存在如此多的严重问题，以至于科学可能还需要 200 年才能解决它们，”开尔文勋爵（1824-1907）

## 程序集的延迟签名

公司的私钥应安全存储。大多数公司不会让所有开发人员都能访问私钥；只有少数安全人员拥有它。这就是为什么程序集的签名可以在稍后添加的原因，例如在分发之前。当程序集属性 AssemblyDelaySign 设置为 true 时，程序集中不会存储签名，但会预留足够的空间以便稍后添加。不使用密钥，你无法测试程序集并将其安装到 GAC；但是，你可以使用临时密钥进行测试，稍后再用真实的公司密钥替换此密钥。

延迟签名程序集需要以下步骤：

- 1. 使用强名称实用工具 sn 创建公钥/私钥对。生成的文件 mykey.snk 包含公钥和私钥。

```
sn -k mykey.snk
```

- 2. 提取公钥以供开发人员使用。选项 -p 从密钥文件中提取公钥。文件 mykeypub.snk 仅包含公钥。

```
sn -p mykey.snk mykeypub.snk
```

公司中的所有开发人员都可以使用此密钥文件 mykeypub.snk 并使用 /delaysign+ 选项编译程序集。这样，签名不会添加到程序集中，但可以稍后添加。在 Visual Studio 2012 中，可以在签名设置中通过复选框设置延迟签名选项。

- 3. 关闭签名验证，因为程序集没有签名：

```
sn -Vr SharedDemo.dll
```

- 4. 在分发之前，可以使用 sn 实用工具对程序集重新签名。使用 -R 选项对先前签名或延迟签名的程序集进行重新签名。程序集的重新签名可以由创建应用程序部署包并拥有用于分发的私钥的人员执行。

```
sn -R MyAssembly.dll mykey.snk
```

> 注意 签名验证应仅在开发过程中关闭。切勿分发未经验证的程序集，因为程序集可能会被恶意程序集替换。

> 注意 可以通过在 MSBuild 文件中定义任务来自动化程序集的重新签名。这在第 17 章“Visual Studio”中讨论。

## 引用

GAC 中的程序集可以关联引用。这些引用负责确保，如果应用程序仍需要缓存的程序集，则无法删除该程序集。例如，如果共享程序集由 Microsoft 安装程序包（.msi 文件）安装，则只能通过卸载应用程序来删除它，而不能直接从 GAC 中删除。尝试从 GAC 删除程序集会导致以下错误消息：

```
*Assembly <name> could not be uninstalled because it is required by other applications.*
```

可以使用 gacutil 实用工具和 /r 选项为程序集设置引用。/r 选项需要引用类型、引用 ID 和说明。引用类型可以是以下三个选项之一：UNINSTALL_KEY、FILEPATH 或 OACACHE。当定义卸载时也需要的注册表项时，MSI 使用 UNINSTALL_KEY。可以使用 FILEPATH 指定目录。有用的目录是应用程序的根目录。OPAQUE 引用类型允许设置任何类型的引用。

命令行：

```
gacutil /i shareddemo.dll /r FILEPATH c:\ProCSharp\Assemblies\Client "Shared Demo"
```

将程序集 shareddemo 安装到 GAC 中，并引用客户端应用程序的目录。可以使用不同的路径或 OPAQUE ID 再次安装同一程序集，例如：

```
gacutil /i shareddemo.dll /r OPAQUE 4711 "opaque installation"
```

现在，程序集在 GAC 中只存在一份，但有两个引用。要从 GAC 删除程序集，必须删除这两个引用：

```
gacutil /u shareddemo /r OPAQUE 4711 "opaque installation"
gacutil /u shareddemo /r FILEPATH c:\ProCSharp\Assemblies\Client "Shared Demo"
```

> 注意 要删除共享程序集，选项 /u 需要不带文件扩展名 .DLL 的程序集名称。相反，选项 /i 用于安装共享程序集，需要包含文件扩展名的完整文件名。

> 注意 第 18 章介绍了程序集的部署，其中 MSI 包中处理引用计数。

## 本机映像生成器

使用本机映像生成器 Ngen.exe，可以在安装时将 IL 代码编译为本机代码。这样，程序启动速度会更快，因为运行时不再需要编译。从性能角度来看，预编译的程序集与需要 JIT 编译器运行的程序集在 IL 代码编译后没有区别。本机映像生成器最大的改进是应用程序启动更快，因为不需要运行 JIT。此外，在运行期间也不需要 JIT，因为 IL 代码已经编译完成。如果你的应用程序不占用大量 CPU 时间，可能看不到明显的改进。缩短应用程序的启动时间可能足以成为使用本机映像生成器的理由。如果确实从可执行文件创建了本机映像，还应为可执行文件加载的所有 DLL 创建本机映像。否则，JIT 编译器仍然需要运行。

ngen 实用工具将本机映像安装到本机映像缓存中。本机映像的物理目录是 <windows>\assembly\NativeImages_<RuntimeVersion>。

使用 ngen install myassembly，可以将 MSIL 代码编译为本机代码并安装到本机映像缓存中。如果要将程序集放入本机映像缓存，应从安装程序执行此操作。

使用 ngen，还可以使用 display 选项显示本机映像缓存中的所有程序集。如果向 display 选项添加程序集名称，则会获取依赖于该程序集的所有程序集的信息，并在长列表之后，可以看到安装的该程序集的所有版本：

```
C:\>ngen display System.Core
```

```
Microsoft (R) CLR Native Image Generator - Version 4.0.30319.17626
```

