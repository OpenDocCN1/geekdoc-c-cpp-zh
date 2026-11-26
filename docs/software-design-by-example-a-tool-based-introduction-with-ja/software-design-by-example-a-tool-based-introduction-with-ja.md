# 软件设计示例：JavaScript 工具基础介绍





![](img/ef0b32257c91306664f4afb70f15ec6f_0_0.png)


# 通过示例进行软件设计

学习任何领域设计的最佳方法是研究示例，而软件设计中一些最佳示例来自程序员在自己的工作中使用的工具。*通过示例进行软件设计：基于 JavaScript 的工具导向介绍* 因此构建了程序员使用的工具的小型版本，以消除神秘感，并让读者了解经验丰富的程序员是如何思考的。从文件备份系统和测试框架，到正则表达式匹配器、浏览器布局引擎和非常小的编译器，我们探讨常见的设计模式，展示如何让代码更易于测试也能让代码更易于复用，并帮助读者理解调试器、性能分析器、包管理器和版本控制系统的工作原理，以便他们能够更有效地使用这些工具。

本材料可用于自学、用于软件设计的本科课程，或作为面向在职程序员的为期一周的密集研讨会的核心内容。每章都包含一组练习，大小和难度从半打行到一整天的工作不等。读者应熟悉现代 JavaScript 的基础知识，但语言的更高级特性将在引入时进行解释和说明。

本项目中的所有书面材料均可根据 Creative Commons - Attribution 许可证的条款自由重用，而所有软件均根据 Hippocratic License 的条款提供。本书销售所得全部收入将用于支持多伦多的 Red Door 家庭庇护所。

## 特色

- 通过向程序员展示如何构建他们每天使用的工具来教授软件设计
- 每章都包含练习，帮助读者检查和加深理解
- 所有示例代码均可下载、重用和修改，采用开源许可证

**格雷格·威尔逊** 在工业界和学术界工作了 35 年，是多本书的作者、合著者或编辑，包括 *优雅代码*、*开源软件架构*、*面向数据科学的 JavaScript*、*一起教授技术* 和 *使用 Python 进行研究软件工程*。他是 Software Carpentry 的联合创始人和首任执行主任，并于 2020 年获得 ACM SIGSOFT 影响力教育家奖。

![](img/ef0b32257c91306664f4afb70f15ec6f_2_0.png)

## 献词

献给 Brian Kernighan，他教会了我们所有人如何撰写关于编程的文章。

献给所有参加 CSC49X 的学生：愿你们长久运行。

本书销售所得全部版税将用于支持多伦多的 Red Door 家庭庇护所。


# 1 简介

学习设计的最佳方法是研究示例 [Schon1984; Petre2016]，而软件设计的最佳示例之一来自程序员在自己的工作中使用的工具。在这些课程中，我们构建文件备份系统、测试框架、正则表达式匹配器和浏览器布局引擎等小型版本，既为了揭开它们的神秘面纱，也为了了解经验丰富的程序员的思维方式。我们从 [Brown2011; Brown2012; Brown2016]、Mary Rose Cook 的 ‘Gitlet’ 以及向整整一代程序员介绍 Unix 哲学的书籍中汲取灵感 [Kernighan1979; Kernighan1981; Kernighan1983; Kernighan1988]。

本项目中的所有书面材料均可根据知识共享 - 署名 - 非商业性使用 许可证³ 的条款自由重用，而所有软件均根据希波克拉底许可证⁴ 的条款提供。本项目的所有收益将用于支持红门家庭庇护所⁵。

## 1.1 我们的受众是谁？

每节课都应针对特定学习者编写。以下三个角色⁶ 描述了我们的受众：

- Aisha 在会计课程中开始编写 Excel 的 VB 宏，再也没有回头。在花了三年时间做前端 JavaScript 工作后，她现在想学习如何构建后端应用程序。这些材料将填补她编程知识中的一些空白，并教给她一些常见的设计模式。
- Rupinder 在大学学习计算机科学。他学习了大量算法理论，虽然他在作业中使用 Git 和单元测试工具，但他觉得自己不了解它们的工作原理。这些材料将让他更好地理解这些工具以及如何设计新工具。
- Yim 以开发移动应用为生，同时还教授两门大学课程：一门是使用 JavaScript 和 Node 进行全栈 Web 开发，另一门名为“软件设计”。他对前者感到满意，但对后者感到沮丧，因为许多关于软件设计的书籍都在抽象地讨论它，并使用学生无法产生共鸣的示例。这些材料将填补这些空白，并为各种课程作业提供起点。

像这三个角色一样，读者应该能够：

- 使用循环、数组、函数和类编写 JavaScript 程序。

¹https://maryrosecook.com/
²http://gitref.github.com/
³https://creativecommons.org/licenses/by-nc/4.0/
⁴https://firstdooharm.dev/
⁵https://www.reddoorshelter.ca/
⁶https://teachtogether.tech/en/index.html#s-process-personas

- 使用 HTML 和 CSS 创建静态网页。
- 在计算机上安装 Node 并从命令行运行程序。
- 使用 Git 保存和共享文件。（不了解那些冷门的命令也没关系。）
- 解释什么是树以及如何递归处理它。（这是我们不解释的最复杂的数据结构和算法。）

本书可以独立阅读，也可作为课堂资源使用。如果你正在寻找软件设计课程的项目，添加本书所涵盖的工具之一既有趣又有教育意义。更多详情请参见第 21 章。

## 1.2 我们涵盖哪些工具和理念？

程序员发明了大量工具来让自己的生活更轻松。本卷侧重于单个开发者在编写软件时使用的少数工具；我们希望未来的卷册将探讨程序员构建的应用程序中使用的工具。

附录 E 定义了我们在这些课程中引入的术语，而这些术语又定义了它们的范围：

- 如何将程序像处理其他文本一样进行处理。
- 如何将程序转换为可分析和修改的数据结构。
- 什么是设计模式以及哪些设计模式最常用。
- 程序如何执行以及我们如何控制和检查其执行。
- 我们如何分析程序性能以便进行明智的设计权衡。
- 如何即时查找和运行代码模块。





## 1.3 这些课程是如何安排的？

我们以如下方式显示 JavaScript 源代码：

```
for (const thing in collection) {
    console.log(thing)
}
```

Unix shell 命令以如下方式显示：

```
for filename in *.dat
do
    cut -d , -f 10 $filename
done
```

以及数据和输出如下所示：

```
Package,Releases
0,1
0-0,0
0-0-1,1
00print-lol,2
00smallinux,0
01changer,0
```

我们有时会以不自然的方式换行源代码，以使清单适合打印页面，并有时使用 ... 来显示省略了哪些行。出于同样的原因，如果需要换行输出，我们会在除最后一行外的所有行末尾使用单个反斜杠 \\。完整的清单均可在我们的 Git 仓库10 和我们的网站11 上找到。

最后，我们将函数写为 functionName 而非 functionName()；后者更常见，但人们不会对对象使用 objectName{} 或对数组使用 arrayName[]，而空括号使得难以判断我们是在谈论“函数本身”还是“调用无参数的函数”。

## 1.4 我们是如何走到今天的？

2000年代初，多伦多大学请 Greg Wilson12 讲授一门关于软件架构的本科课程。讲授三次后，他告诉大学应该取消这门课：他购买的十几本标题中包含“软件架构”字样的教科书加起来，描述实际系统设计的内容总共不足30页。

对此感到沮丧，他和 Andy Oram13 说服一些知名程序员各自贡献一个章节，汇编成一本名为 *优雅代码* [Oram2007] 的合集，该书随后获得了2007年的Jolt奖。书中的条目涵盖了从判断三点是否共线到Linux核心组件和火星车软件的方方面面，但使其阅读起来有趣的广度也意味着它们不太适合教学。

为弥补这一不足，Greg Wilson、Amy Brown14、Tavish Armstrong15 和 Mike DiBernardo16 在2011年至2016年间编辑了一套名为 *开源应用架构*17 的四卷本丛书。在前两卷中，五十个开源项目的创建者描述了他们的系统设计；第三本书探讨了这些系统的性能，而在第四卷中，贡献者构建了常见工具的比例模型，以展示这些工具的工作原理。这些书更接近讲师在软件设计本科课程中所需的内容，但仍不完全合适：目标读者可能不熟悉许多问题领域，并且由于每位作者使用自己选择的编程语言，大部分代码可能难以理解。

*JavaScript 中的软件工具*旨在解决这些不足：所有代码都使用一种语言编写，示例都是程序员每天使用的工具。大多数程序不足60行，最长的不足200行；我们相信每一章可以在1-2小时的课堂时间内讲完，而练习的难度从几分钟到几天不等。

## 1.5 人们如何使用和贡献这些材料？

本站点上的所有书面材料均根据 Creative Commons - 署名 - 非商业性 4.0 国际许可证 (CC-BY-NC-4.0) 提供，而软件则根据希波克拉底许可证 提供。前者允许您为非商业目的使用和再创作这些材料（无论是原始形式还是改编形式），前提是注明其原始出处；后者允许您使用和再创作本站点上的软件，前提是不违反管辖人权的国际协议。详情请参见附录 A。

如果您希望改进我们现有的内容或添加新材料，请参见附录 B 中的行为准则和附录 C 中的贡献者指南。如果您有疑问或希望在课程中使用这些材料，请在我们的 GitHub 仓库18 中提交问题或给我们发送电子邮件。

- 13 http://www.graagaroma.com/
- 14 http://www.amybrownadorn.com/
- 15 http://tavisharmstrong.com/
- 16 https://mikedeo.com/
- 17 https://aosabook.org/
- 18 https://github.com/gwilson/sdxjs/

## 1.6 谁帮助了我们？

我谨感谢 diagrams.net19、Emacs20、ESLint21、Glosario22、GNU Make23、LaTeX24、Node25、NPM26、Standard JS27、SVG Screenshot28、WAVE29 以及创建这些课程所使用的所有其他开源工具的创建者：人人贡献一点，人人都能获得很多。我还要感谢 Darren McElligott、Evan Schultz 和 Juanan Pereira 的反馈；任何剩余的错误、遗漏或误解完全由我本人负责。

- 19 https://www.diagrams.net/
- 20 https://www.gnu.org/software/emacs/
- 21 https://eslint.org/
- 22 https://github.com/carpentries/glosario
- 23 https://www.gnu.org/software/make/
- 24 https://www.latex-project.org/
- 25 https://nodejs.org/en/
- 26 https://www.npmjs.com/
- 27 https://standardjs.com/
- 28 https://chrome.google.com/webstore/detail/svg-screenshot/nfakpcpmnhllikdpphcjignoknpphdllg
- 29 https://wave.webaim.org/

![](img/ef0b32257c91306664f4afb70f15ec6f_16_0.png)

## Taylor & Francis

Taylor & Francis 集团

http://taylorandfrancis.com

# 系统编程

定义的术语：匿名函数、异步、布尔值、回调函数、认知负载、命令行参数、控制台、当前工作目录、解构赋值、边缘情况、文件扩展名、文件系统、文件、globbing、惯用法、日志消息、路径（文件系统中）、协议、作用域、单线程、字符串插值

JavaScript 与大多数其他编程语言最大的区别在于，JavaScript 中的许多操作都是 **异步** 的。其设计者不希望浏览器在等待数据到达或用户点击时冻结，因此可能较慢的操作是通过描述稍后要做什么来实现的。而且，由于从处理器的角度来看，任何涉及硬盘的操作都很慢，Node1 以同样的方式实现文件系统操作。

> **“慢”有多慢？**
> 
> [Gregg2020] 使用表 2.1 中的类比来展示，如果我们将一个 CPU 周期视为一秒钟，那么计算机完成不同操作需要多长时间。

早期的 JavaScript 程序使用 **回调函数** 来描述异步操作，但正如我们即将看到的，即使在小型程序中，回调也可能难以理解。2015年，该语言的开发者标准化了一种名为 promises 的高级工具，以使回调更易于管理，最近他们又添加了名为 **async** 和 **await** 的新关键字，以使其更加简单。我们需要理解所有三层，以便在出错时进行调试，因此本章探讨回调，而第 3 章展示了 promises 和 **async**/**await** 的工作原理。本章还展示了如何使用 Node 的标准库读写文件和目录，因为我们将大量进行此类操作。

| 操作 | 实际时间 | 相当于... |
| :--- | :--- | :--- |
| 1 个 CPU 周期 | 0.3 纳秒 | 1 秒 |
| 主内存访问 | 120 纳秒 | 6 分钟 |
| 固态磁盘 I/O | 50-150 微秒 | 2-6 天 |
| 机械磁盘 I/O | 1-10 毫秒 | 1-12 个月 |
| 互联网：旧金山到纽约 | 40 毫秒 | 4 年 |
| 互联网：旧金山到澳大利亚 | 183 毫秒 | 19 年 |
| 物理系统重启 | 5 分钟 | 32,000 年 |

表 2.1：以人类尺度计算机操作时间。

![](img/ef0b32257c91306664f4afb70f15ec6f_18_0.png)

图 2.1：Node 如何在 process.argv 中存储命令行参数。

## 2.1 如何列出目录？

首先，让我们尝试以 Python2 或 Java3 中的方式列出目录的内容：

```
import fs from 'fs'

const arcDir = process.argv[2]
const results = fs.readdirSync(arcDir)
for (const name of results) {
  console.log(name)
}
```

我们使用 `import module from 'source'` 来加载库 `source` 并将其内容赋值给 `module`。之后，我们可以使用 `module.component` 引用库中的内容，就像引用任何其他对象中的内容一样。我们可以为模块使用任何想要的名称，这使我们可以为名称冗长的库赋予简短的昵称；我们将在后续章节中利用这一点。

> **require 与 import**
> 
> 2015年，名为 ES6 的新版本 JavaScript 引入了关键字 `import` 用于导入模块。它在多方面改进了较旧的 `require` 函数，但 Node 仍默认使用 `require`。要让它使用 `import`，我们在 Node 包 `.json` 文件的顶层添加了 `"type": "module"`。

我们的小程序使用 fs4 库，该库包含创建目录、读取或删除文件等功能。（其名称是“filesystem”的缩写。）我们使用命令行参数告诉程序列出什么，Node 会自动将这些参数存储在名为 `process.argv` 的数组中。用于运行我们代码的程序名称存储在 `process.argv[0]` 中（在此例中为 `node`），而 `process.argv[1]` 是我们程序的名称（在此例中为 `list-dir-wrong.js`）。`process.argv` 的其余部分保存了我们在运行程序时在命令行中给出的参数，因此 `process.argv[2]` 是我们程序名称之后的第一个参数（图 2.1）。





如果我们用目录名作为参数运行这个程序，`fs.readdir` 会将该目录中的内容作为字符串数组返回。程序使用 `for (const name of results)` 遍历该数组的内容。我们可以使用 `let` 代替 `const`，但最佳实践是尽可能将事物声明为 `const`，这样任何阅读程序的人都知道该变量实际上不会改变——这样做可以降低阅读程序的人的 *认知负荷*。最后，`console.log` 是其他语言中 print 命令的 JavaScript 等价物；它奇怪的名字源于其最初目的是在浏览器控制台中创建日志消息。不幸的是，我们的程序无法工作：

```
node list-dir-wrong.js .
```

```
node:internal/process/esm_loader:74
    internalBinding('errors').triggerUncaughtException(
                                ^
TypeError [ERR_INVALID_CALLBACK]: Callback must be a function. Received \
undefined
    at makeCallback (node:fs:181:3)
    at Object.readdir (node:fs:1030:14)
    at /wstaj/systems-programming/list-dir-wrong.js:4:20
    at ModuleJob._run (node:internal/modules/esm/module_job:154:23)
    at async Loader.import (node:internal/modules/esm/loader:177:24)
    at async Object.loadESM (node:internal/process/esm_loader:68:5) {
  code: 'ERR_INVALID_CALLBACK'
}
```

错误消息来自我们没有编写且源代码难以阅读的东西。如果我们查看文件名（list-dir-wrong.js），可以看到错误发生在第 4 行；其上方的内容都在 `fs.readdir` 内部，而其下方的内容是 Node 加载和运行我们的程序。

问题在于 `fs.readdir` 不返回任何内容。相反，其文档说明它需要一个回调函数，以便在数据可用时告诉它该做什么，因此我们需要探索这些回调函数才能使程序正常工作。

> > **一个定理**
> > 1. 每个程序至少包含一个 bug。
> > 2. 每个程序都可以缩短一行。
> > 3. 因此，每个程序都可以归结为一条错误的语句。
> > — 出处不一

## 2.2 什么是回调函数？

JavaScript 使用 *单线程* 编程模型：正如本课介绍所说，它将文件 I/O 等操作分为“请执行此操作”和“数据可用时执行此操作”。`fs.readdir` 是第一部分，但我们需要编写一个函数来指定第二部分。

![](img/ef0b32257c91306664f4afb70f15ec6f_20_0.png)

图 2.2：JavaScript 如何运行回调函数。

JavaScript 会保存对该函数的引用，并在数据准备好时使用特定参数集调用它（图 2.2）。这些参数定义了连接到库的标准 **协议**，就像 USB 标准允许我们将硬件设备连接在一起一样。

这个修正后的程序为 fs.readdir 提供了一个名为 listContents 的回调函数：

```javascript
import fs from 'fs'

const listContents = (err, files) => {
  console.log('running callback')
  if (err) {
    console.error(err)
  } else {
    for (const name of files) {
      console.log(name)
    }
  }
}

const arcDir = process.argv[2]
fs.readdir(arcDir, listContents)
console.log('last line of program')
```

Node 回调始终将错误（如果有）作为第一个参数，将成功函数调用的结果作为第二个参数。函数可以通过检查错误参数是否为 null 来区分两者。如果是，函数会使用 console.log 列出目录内容；否则，它会使用 console.error 显示错误消息。让我们用当前工作目录（写作 '.'）作为参数运行程序：

```
node list-dir-function-defined.js .
```

```
last line of program
```

import fs from 'fs'

const listContents = (err, files) => {
  console.log('running callback')
  if (err) {
    console.log(err)
  } else {
    for (const name of files) {
      console.log(name)
    }
  }
}

const srcDir = process.argv[2]
fs.readdir(srcDir, listContents)
console.log('last line of program')
```

图 2.3：JavaScript 何时运行回调函数。

```
running callback
Makefile
copy-file-filtered.js
copy-file-unfiltered.js
...
x-trace-anonymous
x-trace-anonymous.md
x-trace-callback
x-trace-callback.md
x-trace-callstack.md
x-where-is-node.md
```

如果不了解 Node 执行此程序中语句的顺序（图 2.3），后面的内容将无法理解：

- 1. 执行第一行以加载 `fs` 库。
- 2. 定义一个带有两个参数的函数并将其赋值给 `listContents`。（请记住，函数只是另一种数据。）
- 3. 从命令行参数中获取目录名。
- 4. 调用 `fs.readdir` 启动文件系统操作，告诉它要读取哪个目录以及在数据可用时调用哪个函数。
- 5. 打印一条消息以显示我们已到达文件末尾。
- 6. 等待文件系统操作完成（此步骤不可见）。
- 7. 运行回调函数，它会打印目录列表。

import fs from 'fs'

const arcDir = process.argv[2]
fs.readdir(arcDir, (err, files) => {
  if (err) {
    console.log(err)
  } else {
    for (const name of files) {
      console.log(name)
    }
  }
})
```

![](img/ef0b32257c91306664f4afb70f15ec6f_22_0.png)

图 2.4：JavaScript 如何以及何时创建和运行匿名回调函数。

## 2.3 什么是匿名函数？

大多数 JavaScript 程序员不会先定义 listContents 函数，然后将其作为回调传递。相反，由于回调只在一个地方使用，更符合习惯的做法是在需要的地方将其定义为匿名函数。这样更容易看出操作完成后会发生什么，尽管这意味着执行顺序与阅读顺序大不相同（图 2.4）。使用匿名函数使我们得到了程序的最终版本：

```javascript
import fs from 'fs'

const arcDir = process.argv[2]
fs.readdir(arcDir, (err, files) => {
  if (err) {
    console.error(err)
  } else {
    for (const name of files) {
      console.log(name)
    }
  }
})
```

> **函数即数据**
> 
> 如上所述，函数只是另一种数据。它不是由数字、字符或像素组成，而是由指令组成，但这些指令像其他任何东西一样存储在内存中。即时定义函数与使用 [1, 3, 5] 就地定义数组没有区别，将函数作为参数传递给另一个函数与传递数组也没有区别。在即将到来的课程中，我们将一遍又一遍地依赖这一洞察。

![](img/ef0b32257c91306664f4afb70f15ec6f_23_0.png)

图 2.5：使用 glob 模式匹配文件名。

## 2.4 如何选择一组文件？

假设我们想要复制一些文件，而不是列出目录的内容。根据情况，我们可能只想复制命令行中给出的文件，或者复制所有文件但排除某些明确指定的文件。我们不想要做的是逐个列出文件；相反，我们希望能够编写 *.js 之类的模式。

要查找匹配此类模式的文件，我们可以使用 glob 模块。（glob（"global" 的缩写）是一个旧的 Unix 术语，指按名称匹配一组文件。）glob 模块提供一个函数，它接受一个模式和一个回调，并对匹配模式的每个文件名执行某些操作：

```javascript
import glob from 'glob'

glob('**/*.*', (err, files) => {
  if (err) {
    console.log(err)
  } else {
    for (const filename of files) {
      console.log(filename)
    }
  }
})
```

```
copy-file-filtered.js
copy-file-filtered.js.bck
copy-file-unfiltered.js
copy-file-unfiltered.js.bck
copy-file-unfiltered.out
...
x-trace-anonymous.md
x-trace-anonymous-trace.js
x-trace-callback.md
x-trace-callback-trace.js
x-where-is-node.md
```

前导 ** 表示“递归进入子目录”，而 *.* 表示“任意字符后跟 . 后跟任意字符”（图 2.5）。不匹配 *.* 的名称不会被包含，默认情况下，以 '.' 字符开头的名称也不会被包含。这是另一个旧的 Unix 约定：名称以 '.' 开头的文件和目录通常包含各种程序的配置信息，因此大多数命令会将其留原处，除非另有指示。

这个程序可以工作，但我们可能不想复制名称以 .bck 结尾的编辑器备份文件。我们可以通过过滤 glob 返回的列表来摆脱它们：



![](img/ef0b32257c91306664f4afb70f15ec6f_24_0.png)

图 2.6: 使用 Array.filter 选择数组元素。

```
import glob from 'glob'

glob('**/*.*', (err, files) => {
  if (err) {
    console.log(err)
  } else {
    files = files.filter((f) => { return f.endsWith('.bck') })
    for (const filename of files) {
      console.log(filename)
    }
  }
})
```

```
copy-file-filtered.js
copy-file-unfiltered.js
copy-file-unfiltered.out
copy-file-unfiltered.sh
copy-file-unfiltered.txt
...
x-trace-anonymous.md
x-trace-anonymous.trace.js
x-trace-callback.md
x-trace-callback.trace.js
x-where-is-node.md
```

Array.filter 会创建一个新数组，其中包含原始数组中通过测试的所有项目（图 2.6）。测试被指定为一个回调函数，Array.filter 会为每个项目调用一次该函数。该函数必须返回一个布尔值，告诉 Array.filter 是否在新数组中保留该项目。Array.filter 不会修改原始数组，因此如果我们想要，可以多次过滤原始文件名列表。

我们可以通过去掉单个参数周围的括号，并只写出我们希望函数返回的表达式，来使我们的 glob 程序更符合惯用写法：

```
import glob from 'glob'

glob('**/*.*', (err, files) => {
  if (err) {
    console.log(err)
  } else {
    files = files.filter(f => !f.endsWith('.bck'))
    for (const filename of files) {
      console.log(filename)
    }
  }
})
```

然而，事实证明 glob 会为我们过滤。根据其文档，该函数接受一个包含控制其行为的键值设置的选项对象。这是 Node 库中的另一种常见模式：函数可以接受一个包含设置的单个对象，而不是接受大量很少使用的参数。

如果我们使用这个，我们的程序就变成了：

```
import glob from 'glob'

glob('**/*.*', { ignore: '*.bck' }, (err, files) => {
  if (err) {
    console.log(err)
  } else {
    for (const filename of files) {
      console.log(filename)
    }
  }
})
```

请注意，我们没有在选项对象中给键加引号。对象中的键几乎总是字符串，如果字符串足够简单，不会让解析器混淆，我们就不需要给它加引号。这里，“足够简单”意味着“看起来可能是一个变量名”，或者等价地，“只包含字母、数字和下划线”。

> **没有人无所不知**
> 
> 我们在函数中结合使用了 `glob.glob` 和 `Array.filter` 超过一年，直到有人指出 `glob.glob` 有 `ignore` 选项。这表明：
> 
> - 生命短暂，所以我们中的大多数人会找到一种方法来解决眼前的问题并重复使用它，而不是寻找更好的东西。
> - 代码审查不仅仅是为了找出 bug：它们也是程序员之间传递知识最有效的方式。即使某人比你有经验得多，你很可能已经偶然发现了一种比他们正在使用的更好的方法（见上文第 #1 点）。

为了完成我们的 glob 程序，让我们在命令行上指定一个源目录，并将其包含在模式中：

```
import glob from 'glob'

const srcDir = process.argv[2]

glob(`${srcDir}/**/*.*`, { ignore: '*.bck' }, (err, files) => {
  if (err) {
    console.log(err)
  } else {
    for (const filename of files) {
      console.log(filename)
    }
  }
})
```

此程序使用 **字符串插值** 将 `srcDir` 的值插入到字符串中。模板字符串用反引号编写，JavaScript 会将每个写作 `${expression}` 的表达式转换为文本。我们可以使用 `srcDir + '/**/*.*'` 通过字符串连接来创建模式，但大多数程序员觉得插值更易读。

![](img/ef0b32257c91306664f4afb70f15ec6f_26_0.png)

## 2.5 我们如何复制一组文件？

如果我们想要复制一组文件，而不仅仅是列出它们，我们需要一种方法来创建我们将要创建的文件的路径。如果我们的程序接受第二个参数来指定所需的输出目录，我们可以通过将源目录的名称替换为该路径来构建完整的输出路径：

```
import glob from 'glob'

const [srcDir, dstDir] = process.argv.slice(2)

glob(`${srcDir}/**/*.*`, { ignore: '*.bck' }, (err, files) => {
  if (err) {
    console.log(err)
  } else {
    for (const srcName of files) {
      const dstName = srcName.replace(srcDir, dstDir)
      console.log(srcName, dstName)
    }
  }
})
```

此程序使用解构赋值通过解包数组的元素一次创建两个变量（图 2.7）。它只有在数组包含足够元素时才能工作，即，命令行上同时给出了源和目标；我们将在练习中为其添加检查。

一个更严重的问题是，此程序只有在目标目录已存在时才能工作：fs 和其他语言中的等效库通常不会自动为我们创建目录。这种需求出现得非常频繁，以至于有一个名为 ensureDir 的函数来完成此操作：

```
import glob from 'glob'
import fs from 'fs-extra'
import path from 'path'

const [srcRoot, dstRoot] = process.argv.slice(2)

glob(`${srcRoot}/**/*.*`, { ignore: '*.bck' }, (err, files) => {
  if (err) {
    console.log(err)
  } else {
    for (const srcName of files) {
      const dstName = srcName.replace(srcRoot, dstRoot)
      const dstDir = path.dirname(dstName)
      fs.ensureDir(dstDir, (err) => {
        if (err) {
          console.error(err)
        }
      })
    }
  }
})
```

请注意，我们从 `fs-extra` 而不是 `fs` 导入；`fs-extra` 模块在 `fs` 基础上提供了一些有用的实用程序。我们还使用 `path` 来操作路径名，而不是连接或插值字符串，因为路径名中有很多棘手的边缘情况，该模块的作者已经为我们解决了这些问题。

> **使用不同的名称**
> 
> 我们现在将命令行参数称为 `srcRoot` 和 `dstRoot`，而不是 `srcDir` 和 `dstDir`。我们最初将 `dstDir` 用作顶级目标目录（来自命令行）的名称和要创建的特定输出目录的名称。这是合法的，因为每个函数都创建一个新作用域，但人们难以理解。

我们的文件复制程序目前创建空目标目录，但并不实际复制任何文件。让我们使用 `fs.copy` 来完成此操作：

```
import glob from 'glob'
import fs from 'fs-extra'
import path from 'path'

const [srcRoot, dstRoot] = process.argv.slice(2)

glob(`${srcRoot}/**/*.*`, { ignore: '*.bck' }, (err, files) => {
  if (err) {
    console.log(err)
  } else {
    for (const srcName of files) {
      const dstName = srcName.replace(srcRoot, dstRoot)
      const dstDir = path.dirname(dstName)
      fs.ensureDir(dstDir, (err) => {
        if (err) {
          console.error(err)
        } else {
          fs.copy(srcName, dstName, (err) => {
            if (err) {
              console.error(err)
            }
          })
        }
      })
    }
  }
})
```

```
glob(`${srcRoot}/**/*.*`, { ignore: '*.bck' }, (err, files) => {
  if (err) {
    console.log(err)
  } else {
    for (const name of files) {
      const dstName = name.replace(srcRoot, dstRoot)
      const dstDir = path.dirname(dstName)
      fs.ensureDir(dstDir, (err) => {
        if (err) {
          console.error(err)
        } else {
          fs.copy(name, dstName, (err) => {
            if (err) {
              console.error(err)
            }
          })
        }
      })
    }
  }
})
```

![](img/ef0b32257c91306664f4afb70f15ec6f_28_0.png)

图 2.8: 运行示例中的三个回调层级。

该程序现在有三个回调层级（图 2.8）：

- 当 `glob` 有数据时，执行操作，然后调用 `ensureDir`。
- 当 `ensureDir` 完成时，复制文件。
- 当 `copy` 完成时，检查错误状态。

我们的程序看起来应该可以工作，但如果我们尝试复制包含这些课程的目录中的所有内容，我们会收到一条错误消息：

```
rm -rf /tmp/out
mkdir /tmp/out
node copy-file-unfiltered.js ../node_modules /tmp/out 2>&1 | head -n 6
```

```
{ "Error: ENOENT: no such file or directory, chmod \
  '/tmp/out/node_modules/fs.stat/README.md' } {
  errno: -2,
  code: 'ENOENT',
  syscall: 'chmod',
  path: '/tmp/out/node_modules/fs.stat/README.md'
}
```

问题是 `node_modules/fs.stat` 和 `node_modules/fs.walk` 匹配我们的 glob 表达式，但它们是目录而不是文件。为了防止我们的程序尝试在目录上使用 `fs.copy`，我们必须使用 `fs.stat` 来获取属性



things glob 给我们的东西，然后检查它们是否是文件。"stat" 这个名字是 "status" 的缩写，由于文件系统中某个东西的状态可能非常复杂，fs.stat 返回一个带有方法的对象，可以回答常见问题^8。

下面是我们文件复制程序的最终版本：

```
import glob from 'glob'
import fs from 'fs-extra'
import path from 'path'

const [srcRoot, dstRoot] = process.argv.slice(2)

glob('{srcRoot}/**/*.*', { ignore: '*.bck' }, (err, files) => {
  if (err) {
    console.log(err)
  } else {
    for (const srcName of files) {
      fs.stat(srcName, (err, stat) => {
        if (err) {
          console.error(err)
        } else if (stat.isFile()) {
          const dstName = srcName.replace(srcRoot, dstRoot)
          const dstDir = path.dirname(dstName)
          fs.mkdir(dstDir, (err) => {
            if (err) {
              console.error(err)
            } else {
              fs.copy(srcName, dstName, (err) => {
                if (err) {
                  console.error(err)
                }
              })
            }
          })
        }
      })
    }
  }
})
```

它可以工作，但四层异步回调对人类来说难以理解。第 3 章将介绍一对工具，使这类代码更易读。

## 2.6 练习

### Node 在哪里？

编写一个名为 wherenode.js 的程序，打印其运行所用的 Node 版本的完整路径。

### 追踪回调

下面的程序按什么顺序打印消息？

```
const red = () => {
  console.log('RED')
}

const green = (func) => {
  console.log('GREEN')
  func()
}

const blue = (left, right) => {
  console.log('BLUE')
  left(right)
}

blue(green, red)
```

### 追踪匿名回调

下面的程序按什么顺序打印消息？

```
const blue = (left, right) => {
  console.log('BLUE')
  left(right)
}

blue(
  (callback) => {
    console.log('GREEN')
    callback()
  },
  () => console.log('RED')
)
```

### 检查参数

修改文件复制程序，检查它是否收到了正确数量的命令行参数，如果没有，则打印一条合理的错误消息（包括用法说明）。

### Glob 模式

下面的每个 Glob 模式匹配哪些文件名？

- results-[0123456789].csv
- results.(tsv|csv)
- results.dat?
- ./results.data

### 过滤数组

在下面的代码中填空，使输出与所示一致。注意：你可以在 JavaScript 中使用 <、>、>= 等运算符比较字符串，因此（例如）person.personal > 'P' 为真，当某人的名字以字母表中 'P' 之后的字母开头时。

```
const people = [
  { personal: 'Jean', family: 'Jennings' },
  { personal: 'Marilyn', family: 'Wescoff' },
  { personal: 'Ruth', family: 'Lichterman' },
  { personal: 'Betty', family: 'Snyder' },
  { personal: 'Frances', family: 'Bilas' },
  { personal: 'Kay', family: 'McNulty' }
]

const result = people.filter(____ => ____)

console.log(result)
```

```
[
  { personal: 'Jean', family: 'Jennings' },
  { personal: 'Ruth', family: 'Lichterman' },
  { personal: 'Frances', family: 'Bilas' }
]
```

### 字符串插值

在下面的代码中填空，使其打印所示消息。

```
const people = [
  { personal: 'Christine', family: 'Darden' },
  { personal: 'Mary', family: 'Jackson' },
  { personal: 'Katherine', family: 'Johnson' },
  { personal: 'Dorothy', family: 'Vaughan' }
]

for (const person of people) {
  console.log(`$____, $____`)
}
```

```
Darden, Christine
Jackson, Mary
Johnson, Katherine
Vaughan, Dorothy
```

### 解构赋值

下面每条语句中，每个命名变量被赋予什么值？

- 1. const first = [10, 20, 30]
- 2. const [first, second] = [10, 20, 30]
- 3. const [first, second, third] = [10, 20, 30]
- 4. const [first, second, third, fourth] = [10, 20, 30]
- 5. const {left, right} = {left: 10, right: 30}
- 6. const {left, middle, right} = {left: 10, middle: 20, right: 30}

### 计数行数

编写一个名为 lc 的程序，统计并报告一个或多个文件的行数以及总行数，例如 lc a.txt b.txt 显示类似：

```
a.txt 475
b.txt 31
total 506
```

### 重命名文件

编写一个名为 rename 的程序，接受三个或更多命令行参数：

- 1. 要匹配的文件扩展名。
- 2. 用于替换的扩展名。
- 3. 一个或多个现有文件的名称。

运行时，rename 会将带有第一个扩展名的任何文件重命名为带有第二个扩展名的文件，但不会覆盖现有文件。例如，假设一个目录包含 a.txt、b.txt 和 b.bck。命令：

```
rename .txt .bck a.txt b.txt
```

这将把 a.txt 重命名为 a.bck，但不会重命名 b.txt，因为 b.bck 已经存在。

# 异步编程

本节定义的术语：调用栈、字符编码、类、构造函数、事件循环、异常、流畅接口、方法、方法链、非阻塞执行、Promise、Promise 化、协议、UTF-8

回调可以工作，但难以阅读和调试，这意味着它们只在有限的意义上“工作”。JavaScript 的开发者在 2015 年向语言中添加了 Promise，以使回调更易于编写和理解，最近他们还添加了 async 和 await 关键字，使异步编程更加容易。为了展示这些是如何工作的，我们将创建一个名为 Pledge 的类，它提供与 Promise 相同的核心功能。我们的解释受到 Trey Huffine 教程的启发，我们也鼓励你阅读该教程。

## 3.1 如何管理异步执行？

JavaScript 围绕事件循环构建。每个任务都由队列中的一个条目表示；事件循环反复从队列前端取出一个任务，运行它，并将其创建的任何新任务添加到队列末尾以便稍后运行。同一时间只有一个任务在运行；每个任务都有自己的调用栈，但对象可以在任务之间共享（图 3.1）。

大多数任务按编写顺序执行所有可用代码。例如，这个单行程序使用 Array.forEach 依次打印数组的每个元素：

```
[1000, 1500, 500].forEach(t => console.log(t))
```

```
1000
1500
500
```

![](img/ef0b32257c91306664f4afb70f15ec6f_33_0.png)

图 3.1：使用事件循环管理并发任务。

然而，少数几个特殊的内置函数会让 Node 切换任务或向运行队列添加新任务。例如，setTimeout 让 Node 在经过一定毫秒数后运行回调函数。其第一个参数是不带参数的回调函数，第二个参数是延迟。调用 setTimeout 时，Node 会将回调搁置请求的时间长度，然后将其添加到运行队列。（这意味着任务至少在指定的毫秒数后运行。）

**为什么是零个参数？**

setTimeout 要求回调函数不带参数，这是协议的另一个例子。一种思考方式是：协议允许旧代码使用新代码：编写 setTimeout 的人无法知道我们想要延迟哪些特定任务，因此他们指定了一种封装任何任务的方式。

如下面的清单所示，原始任务在完成之前可以生成许多新任务，这些任务的运行顺序可能与它们创建的顺序不同（图 3.2）。

```
[1000, 1500, 500].forEach(t => {
  console.log(`about to setTimeout for ${t}`)
  setTimeout(() => console.log(`inside timer handler for ${t}`), t)
})
```

```
about to setTimeout for 1000
about to setTimeout for 1500
about to setTimeout for 500
inside timer handler for 500
inside timer handler for 1000
inside timer handler for 1500
```

如果给 setTimeout 一个零毫秒的延迟，新任务可以立即运行，但任何其他等待中的任务也有机会运行：

```
[1000, 1500, 500].forEach(t => {
  console.log(`about to setTimeout for ${t}`)
  setTimeout(() => console.log(`inside timer handler for ${t}`), 0)
})
```

```
about to setTimeout for 1000
about to setTimeout for 1500
about to setTimeout for 500
inside timer handler for 1000
inside timer handler for 1500
inside timer handler for 500
```

我们可以使用这个技巧来构建一个通用的非阻塞函数，它接受一个定义任务的回调，并在有其他任务可用时切换任务：



![](img/ef0b32257c91306664f4afb70f15ec6f_35_0.png)

图 3.2: 使用 setTimeout 延迟操作。

```
const nonBlocking = (callback) => {
  setTimeout(callback, 0)
}

[1000, 1500, 500].forEach(t => {
  console.log(`about to do nonBlocking for ${t}`)
  nonBlocking(() => console.log(`inside timer handler for ${t}`))
})
```

```
about to do nonBlocking for 1000
about to do nonBlocking for 1500
about to do nonBlocking for 500
inside timer handler for 1000
inside timer handler for 1500
inside timer handler for 500
```

Node 的内置函数 setImmediate 与我们的 nonBlocking 函数的作用完全相同：Node 还拥有 process.nextTick，但它的作用并不完全相同——我们将在练习中探讨两者的区别。

```
[1000, 1500, 500].forEach(t => {
  console.log(`about to do setImmediate for ${t}`)
  setImmediate(() => console.log(`inside immediate handler for ${t}`))
})
```

```
about to do setImmediate for 1000
about to do setImmediate for 1500
about to do setImmediate for 500
inside immediate handler for 1000
inside immediate handler for 500
inside immediate handler for 1500
inside immediate handler for 600
```

![](img/ef0b32257c91306664f4afb70f15ec6f_36_0.png)

图 3.3: Promise 解析时的操作顺序。

## 3.2 Promise 是如何工作的？

在开始构建自己的 Promise 之前，让我们先看看我们希望它们如何工作：

```javascript
import Pledge from './pledge.js'

new Pledge((resolve, reject) => {
  console.log('top of a single then clause')
  setTimeout(() => {
    console.log('about to resolve callback')
    resolve('this is the result')
  }, 0)
}).then((value) => {
  console.log('in then with "${value}"')
  return 'first then value'
})
```

top of a single then clause
about to call resolve callback
in then with "this is the result"

这段简短的程序创建了一个新的 Pledge，其回调函数接受另外两个回调函数作为参数：resolve（当一切顺利时执行）和 reject（当出错时执行）。顶层回调执行我们想要做的第一部分，即我们希望在预期延迟之前运行的任何内容；为了演示目的，我们将使用延迟为零的 setTimeout 来切换任务。一旦此任务恢复，我们就会调用 resolve 回调来触发延迟后应该发生的事情。

现在看看带有 then 的那一行。这是我们刚刚创建的 Pledge 对象的一个方法，它的作用是执行延迟后我们想要做的任何事情。then 的参数是另一个回调函数；它会收到传递给 resolve 的值，这就是动作的第一部分与第二部分通信的方式（图 3.3）。

为了使其工作，Pledge 的构造函数必须接受一个名为 action 的单个函数。该函数必须接受两个回调作为参数：如果操作成功完成要做什么，以及如果不成功要做什么（即如何处理错误）。Pledge 会在适当的时机将这些回调提供给 action。

Pledge 还需要两个方法：`then` 用于启用更多操作，`catch` 用于处理错误。为了稍微简化一下，我们将允许用户链式调用任意数量的 `then`，但只允许一个 `catch`。

## 3.3 如何将操作链式调用在一起？

流畅接口是一种面向对象编程风格，其中对象的方法返回 `this`，以便方法调用可以链式调用在一起。例如，如果我们的类是：

```
class Fluent {
  constructor () { ... }
  first (top) {
    ...do something with top...
    return this
  }
  second (left, right) {
    ...do something with left and right...
  }
}
```

那么我们可以写：

```
const f = new Fluent()
f.first('hello').second('and', 'goodbye')
```

或甚至

```
(new Fluent()).first('hello').second('and', 'goodbye')
```

数组的流畅接口让我们可以编写类似 `Array.filter(...).map(...)` 的表达式，这通常比将中间结果赋值给临时变量更易读。

如果传递给我们的 Pledge 的原始操作成功完成，Pledge 会通过调用 `resolve` 回调给我们一个值。我们将此值传递给第一个 `then`，将该 `then` 的结果传递给第二个 `then`，以此类推。如果其中任何一个失败并抛出 `exception`，我们将该异常传递给错误处理程序。综合起来，整个类如下所示：

```
class Pledge {
  constructor (action) {
    this.actionCallbacks = []
    this.errorCallback = () => {}
    action(this.onResolve.bind(this), this.onReject.bind(this))
  }

  then (thenHandler) {
    this.actionCallbacks.push(thenHandler)
    return this
  }

  catch (errorHandler) {
    this.errorCallback = errorHandler
    return this
  }

  onResolve (value) {
    let storedValue = value
    try {
      this.actionCallbacks.forEach((action) => {
        storedValue = action(storedValue)
      })
    } catch (err) {
      this.actionCallbacks = []
      this.onReject(err)
    }
  }
  onReject (err) {
    this.errorCallback(err)
  }
}
export default Pledge
```

### 绑定 this

Pledge 的构造函数会调用名为 bind 的特殊函数两次。当我们创建一个对象 obj 并调用方法 meth 时，JavaScript 会将特殊变量 this 设置为 meth 内部。但是，如果我们将方法用作回调，this 并不会自动设置为正确的对象。为了将方法转换为带有正确 this 的普通旧函数，我们必须使用 bind。文档⁴ 中有更多详细信息和示例。

让我们创建一个 Pledge 并返回一个值：

```
import Pledge from './pledge.js'
new Pledge((resolve, reject) => {
  console.log('top of a single then clause')
}).then((value) => {
  console.log('then with ${value}')
  return 'first then value'
})
```

top of a single then clause

为什么这不起作用？

- 1. 我们不能在 pledges 中使用 `return`，因为创建 pledge 的任务的调用栈在 pledge 执行时已经消失。相反，我们必须调用 `resolve` 或 `reject`。
- 2. 我们没有做任何延迟执行的事情，即没有调用 `setTimeout`、`setImmediate` 或任何其他会切换任务的内容。我们最初的示例运行正常。

这个示例展示了如何将操作链式调用在一起：

```
import Pledge from './pledge.js'
new Pledge((resolve, reject) => {
  console.log('top of action callback with double then and a catch')
  setTimeout(() => {
    console.log('about to call resolve callback')
    resolve('initial result')
    console.log('after resolve callback')
  }, 0)
  console.log('end of action callback')
}).then((value) => {
  console.log('first then with "${value}"')
  return 'first value'
}).then((value) => {
  console.log('second then with "${value}"')
  return 'second value'
})
```

top of action callback with double then and a catch
end of action callback
about to call resolve callback
first then with "initial result"
second then with "first value"
after resolve callback

注意，在每个 `then` 内部我们确实使用了 `return`，因为这些子句都在单个任务中运行。如我们将在下一节中看到，`Promise` 的完整实现允许我们在 `then` 处理程序中运行普通代码和延迟任务。

最后，在这个示例中，我们通过调用 `reject` 明确发出问题信号，以确保我们的错误处理能按预期工作：

```
import Pledge from './pledge.js'
new Pledge((resolve, reject) => {
  console.log('top of action callback with deliberate error')
  setTimeout(() => {
    console.log('about to reject on purpose')
    reject('error on purpose')
  }, 0)
}).then((value) => {
  console.log('should not be here with "${value}"')
}).catch((err) => {
  console.log('in error handler with "${err}"')
})
```

top of action callback with deliberate error
about to reject on purpose
in error handler with "error on purpose"

## 3.4 真正的 Promise 有什么不同？

让我们使用内置的 Promise 重写我们的链式 pledge：

```
new Promise((resolve, reject) => {
  console.log('top of action callback with double then and a catch')
  setTimeout(() => {
    console.log('about to call resolve callback')
```



```
resolve("initial result")
console.log('after resolve callback')
}, 0)
console.log('end of action callback')
}).then(value => {
console.log('first then with "${value}"')
return 'first value'
}).then(value => {
console.log('second then with "${value}"')
return 'second then'
})
```

```
top of action callback with double then and a catch
end of action callback
about to call resolve callback
after resolve callback
first then with "initial result"
second then with "first value"
```

它看起来几乎一样，但如果我们仔细阅读输出，可以看到回调在主程序完成后才运行。这是一个信号，表明 Node 正在延迟 then 处理程序中代码的执行。

一种非常常见的模式是在 then 内部返回另一个 promise，这样下一个 then 就会在返回的 promise 上调用，而不是在原始 promise 上调用（图 3.4）。这是实现流畅接口的另一种方式：如果一个对象的方法返回第二个对象，我们可以立即调用第二个对象的方法。

```
const delay = (message) => {
return new Promise((resolve, reject) => {
console.log(`constructing promise: ${message}`)
setTimeout(() => {
resolve(`resolving: ${message}`)
}, 1)
})
}

console.log('before')
delay('outer delay')
.then(value => {
console.log(`first then: ${value}`)
return delay('inner delay')
}).then(value => {
console.log(`second then: ${value}`)
})
console.log('after')
```

```
before
constructing promise: outer delay
after
first then: resolving: outer delay
constructing promise: inner delay
second then: resolving: inner delay
```

因此，我们有三条链式调用 promise 的规则：

- 1. 如果我们的代码可以同步运行，只需将其放在 then 中。
- 2. 如果我们想使用自己的异步函数，它必须创建并返回一个 promise。
- 3. 最后，如果我们想使用依赖回调的库函数，必须将其转换为使用 promise。这种做法称为 **承诺化**（因为程序员很少会错过向世界添加一些行话的机会），Node 中的大多数函数已经被承诺化。

![](img/ef0b32257c91306664f4afb70f15ec6f_41_0.png)

## 3.5 如何使用 promise 构建工具？

目前，promise 可能看起来比回调更复杂，但这是因为我们在研究它们的工作原理，而不是如何使用它们。为了探讨后一个主题，让我们使用 promise 来构建一个程序，用于统计一组文件中的行数。在 NPM 上搜索片刻，我们会发现一个名为 fs-extra-promise 的 fs-extra 的 promise 化版本，因此我们将依赖它来进行文件操作。

我们的第一步是统计单个文件中的行数：

```
import fs from 'fs-extra-promise'
const filename = process.argv[2]
fs.readFileAsync(filename, { encoding: 'utf-8' })
  .then(data => {
    const length = data.split('\n').length - 1
    console.log(`${filename}: ${length}`)
  })
  .catch(err => {
    console.error(err.message)
  })
```

```
node count-lines-single-file.js count-lines-single-file.js
```

```
count-lines-single-file.js: 12
```

5 https://www.npmjs.com/

### 字符编码

字符编码指定了字符如何存储为字节。最广泛使用的是 UTF-8，它用一个字节存储西欧语言中常见的字符，并为其他符号使用多字节序列。如果我们不指定字符编码，`fs.readFileAsync` 会给我们一个字节数组，而不是字符串。当我们尝试调用 `String` 的方法，而 Node 告诉我们无法调用时，就可以知道我们犯了这个错误。

下一步是统计多个文件中的行数。我们可以使用 `glob-promise` 来延迟处理 `glob` 的输出，但我们需要一种方法为每个文件创建单独的任务来统计行数，并在退出程序之前等待这些行计数可用。

我们想要的工具是 `Promise.all`，它会等待数组中所有 promise 完成。为了让我们的程序更易读，我们将把每个文件的 promise 创建放在一个单独的函数中：

```
import glob from 'glob-promise'
import fs from 'fs-extra-promise'

const main = (srcDir) => {
  glob(`${srcDir}/**/*.*`)
    .then(files => Promise.all(files.map(f => lineCount(f))))
    .then(counts => counts.forEach(c => console.log(c)))
    .catch(err => console.log(err.message))
}

const lineCount = (filename) => {
  return new Promise((resolve, reject) => {
    fs.readFileAsync(filename, { encoding: 'utf-8' })
      .then(data => resolve(data.split('\n').length - 1))
      .catch(err => reject(err))
  })
}

const srcDir = process.argv[2]
main(srcDir)
```

```
node count-lines-globbed-files.js .
10
1
12
4
1
...
3
2
5
2
14
```

然而，我们希望在显示行数的同时显示所统计文件的名称。为此，我们的 `then` 必须返回两个值。我们可以将它们放在数组中，但更好的做法是构建一个带有命名字段的临时对象（图 3.5）。这种方法允许我们添加或重新排列字段而不会破坏代码，并且也起到了一定的文档作用。经过此更改，我们的行计数程序变为：

```
      second(first())
      ~~~~~~~~~~~~~~
const first = () => {
  return { left: 'LEFT',
           right: 'RIGHT' }
}

const second = (left, right) => {
  // left == 'LEFT'
  // right == 'RIGHT'
}
```

**图 3.5：使用带有命名字段的临时对象来传递值。**

```
import glob from 'glob-promise'
import fs from 'fs-extra-promise'

const main = (srcDir) => {
  glob(`${srcDir}/**/*.*`)
    .then(files => Promise.all(files.map(f => lineCount(f))))
    .then(counts => counts.forEach(
      c => console.log(`${c.lines}: ${c.name}`) ))
    .catch(err => console.log(err.message))
}

const lineCount = (filename) => {
  return new Promise((resolve, reject) => {
    fs.readFileAsync(filename, { encoding: 'utf-8' })
      .then(data => resolve({
        name: filename,
        lines: data.split('\n').length - 1
      }))
      .catch(err => reject(err))
  })
}

const srcDir = process.argv[2]
main(srcDir)
```

与第 2 章一样，这在遇到名称匹配 *.* 的目录之前都有效，当我们统计 `node_modules` 内容的行数时就会遇到这种情况。解决方案再次是使用 `stat` 在尝试读取之前检查某物是否为文件。由于 `stat` 返回的对象不包含文件名，我们创建另一个临时对象来在 `then` 链中传递信息。

```
import glob from 'glob-promise'
import fs from 'fs-extra-promise'

const main = (srcDir) => {
  glob(`${srcDir}/**/*.*`)
    .then(files => Promise.all(files.map(f => statPair(f))))
    .then(files => files.filter(pair => pair.stat.isFile()))
    .then(files => files.map(pair => pair.filename))
    .then(files => Promise.all(files.map(f => lineCount(f))))
    .then(counts => counts.forEach(
      c => console.log(`${c.lines}: ${c.name}`) ))
    .catch(err => console.log(err.message))
}

const statPair = (filename) => {
  return new Promise((resolve, reject) => {
    fs.statAsync(filename)
      .then(stats => resolve({ filename, stats }))
      .catch(err => reject(err))
  })
}

const lineCount = (filename) => {
  return new Promise((resolve, reject) => {
    fs.readFileAsync(filename, { encoding: 'utf-8' })
      .then(data => resolve({
        name: filename,
        lines: data.split('\n').length - 1
      }))
      .catch(err => reject(err))
  })
}

const srcDir = process.argv[2]
main(srcDir)
```

```
node count-lines-with-stat.js .
10: ./assign-immediately.js
11: ./assign-immediately.out
12: ./await-fs.js
13: ./await-fs.out
...
3: ./x-multiple-catch/example.js
5: ./x-trace-load-md
2: ./x-trace-load/config.yml
14: ./x-trace-load/example.js
```

这段代码很复杂，但如果我们使用回调，它会比这复杂得多。

> **排列整齐**
>
> 这段代码使用表达式 `{filename, stats}` 创建一个对象，其键为 `filename` 和 `stats`，其值为相应变量的值。这样做使代码更易读，一方面是因为它更简洁，另一方面是因为它表明与键 `filename` 关联的值正好是同名变量的值。

## 3.6 如何使其更易读？

Promise 消除了与回调的回调相关的深层嵌套，但它们仍然难以跟踪。JavaScript 的最新版本提供了两个新关键字 `async` 和 `await` 来进一步扁平化代码。`async` 意味着“此函数隐式返回一个 promise”，而 `await` 意味着“等待 promise 解析”。这个简短的程序同时使用这两个关键字来打印文件的前十个字符：

```
import fs from 'fs-extra-promise'
```





```
const firstTenCharacters = async (filename) => {
  const text = await fs.readFileAsync(filename, 'utf-8')
  console.log(`inside, raw text is ${text.length} characters long`)
  return text.slice(0, 10)
}

console.log('about to call')
const result = firstTenCharacters(process.argv[2])
console.log(`function result has type ${result.constructor.name}`)
result.then(value => console.log(`outside, final result is "${value}"`))
```

```
about to call
function result has type Promise
inside, raw text is 24 characters long
outside, final result is "Begin as t"
```

### 翻译代码

当 Node 遇到 await 和 async 时，它会静默地将代码转换为使用带有 then、resolve 和 reject 的 promise；我们将在第 15 章中了解其工作原理。为了为这种转换提供上下文，我们必须将 await 放在声明为 async 的函数内部：我们不能简单地在程序顶层函数外部写 await fs.statAsync(...)。这一要求偶尔令人恼火，但既然我们本应将代码放在函数中，也就难以抱怨。

为了看看使用 await 和 async 后代码有多简洁，让我们重写行计数程序以使用它们。首先，我们修改两个辅助函数，使其看起来像是在等待结果并返回它们。它们实际上将结果包装在 promise 中并返回这些 promise，但 Node 现在为我们处理了这些：

```
const statPair = async (filename) => {
  const state = await fs.statAsync(filename)
  return { filename, stats }
}

const lineCount = async (filename) => {
  const data = await fs.readFileAsync(filename, 'utf-8')
  return {
    filename,
    lines: data.split('\n').length - 1
  }
}
```

接下来，我们修改 main 以等待操作完成。我们仍然需要使用 Promise.all 来处理为单个文件计数行的 promise，但结果比我们之前的版本更不杂乱。

```
const main = async (argcDir) => {
  const files = await glob(`${argcDir}/**/*.*`)
  const promises = await Promise.all(
    files.map(async filename => await statPair(filename))
  )
  const filtered = pairs
    .filter(pair => pair.stats.isFile())
    .map(pair => pair.filename)
  const counts = await Promise.all(
```

```
async function returnImmediately() {
try {
return Promise.reject(new Error('deliberate'))
} catch (err) {
console.log('caught exception')
}
}
```

- 1. 为以后执行创建 promise
- 2. 检查错误（无）
- 3. 引发异常

图 3.6：异步代码中错误处理的错误和正确方式

```
filtered.map(async name => await lineCount(name))
counts.forEach(
({ filename, lines }) => console.log(`${lines}: ${filename}`)
)
}
const srcDir = process.argv[2]
main(srcDir)
```

## 3.7 如何处理异步代码中的错误？

我们在行计数程序中创建了几个中间变量，以使步骤更清晰。这样做也有助于错误处理；为了了解如何操作，我们将分阶段构建一个示例。

首先，如果我们在不使用 `await` 的情况下返回一个失败的 promise，那么我们的主函数将在错误发生之前完成运行，而我们的 try/catch 无法帮助我们（图 3.6）：

```
async function returnImmediately () {
try {
return Promise.reject(new Error('deliberate'))
} catch (err) {
console.log('caught exception')
}
}
returnImmediately()
```

/u/stjs/async-programming/return-immediately.js:3

解决此问题的一个方法是保持一致性，始终返回某个值。因为函数被声明为 async，下面代码中的 Error 会自动包装在 promise 中，因此我们可以像以前一样使用 .then 和 .catch 来处理它：

```
async function returnImmediately () {
try
return Promise.reject(new Error('deliberate'))
} catch (err) {
return new Error('caught exception')
}
}
```

```
const result = returnImmediately()
result.catch(err => console.log('caller caught ${err}'))
```

```
caller caught Error: deliberate
```

如果我们改用 `return await`，函数会在返回之前等待 promise 完成。因为 promise 失败，它会被转换为异常，并且由于我们在 try/catch 块的作用域内，一切都会按我们想要的方式工作：

```
async function returnAwait () {
  try {
    return await Promise.reject(new Error('deliberate'))
  } catch (err) {
    console.log('caught exception')
  }
}
returnAwait()
```

```
caught exception
```

我们更喜欢第二种方法，但无论你选择哪种，请保持一致性。

## 3.8 练习

### 立即执行与下一个 tick

`setImmediate` 和 `process.nextTick` 之间有什么区别？你会在什么情况下使用每一个？

### 跟踪 promise 执行

- 1. 这段代码会打印什么，为什么？

```
Promise.resolve('hello')
```

- 2. 这段代码会打印什么，为什么？

```
Promise.resolve('hello').then(result => console.log(result))
```

- 3. 这段代码会打印什么，为什么？

```
const p = new Promise((resolve, reject) => resolve('hello'))
.then(result => console.log(result))
```

提示：尝试在 Node 解释器中交互式地运行每段代码，以及作为命令行脚本运行。

### 多个 catch

假设我们创建一个故意失败的 promise，然后添加两个错误处理程序：

```
const oops = new Promise((resolve, reject) => reject(new Error('failure')))
oops.catch(err => console.log(err.message))
oops.catch(err => console.log(err.message))
```

运行代码时会产生：

```
failure
failure
```

- 1. 跟踪操作顺序：创建了什么，何时执行？

- 2. 如果我们交互式地运行这些相同的行会发生什么？为什么我们看到的与从命令行运行此文件时看到的不同？

### catch 之后的 then

假设我们创建一个故意失败的 promise，并同时附加 then 和 catch 到它：

```
new Promise((resolve, reject) => reject(new Error('failure')))
.catch(err => console.log(err))
.then(err => console.log(err))
```

运行代码时会产生：

```
Error: failure
    at /u/stjs/promises/catch-then/example.js:1:41
    at new Promise (<anonymous>)
    at Object.<anonymous> (/u/stjs/promises/catch-then/example.js:1:1)
    at Module._compile (internal/modules/cjs/loader.js:1151:30)
    at Object.Module._extensions..js \
(internal/modules/cjs/loader.js:1171:10)
    at Module.load (internal/modules/cjs/loader.js:1000:32)
    at Function.Module._load (internal/modules/cjs/loader.js:899:14)
    at Function.executeUserEntryPoint [as runMain] \
(internal/modules/run_main.js:71:12)
    at internal/main/run_main_module.js:17:47
undefined
```

- 1. 跟踪执行顺序。

- 2. 为什么最后会打印 undefined？

### head 和 tail

Unix 的 head 命令显示一个或多个文件的前几行，而 tail 命令显示最后几行。编写程序 head.js 和 tail.js，使用 promises 和 async/await 实现相同的功能，使得：

```
node head.js 5 first.txt second.txt third.txt
```

打印三个文件中各自的前五行，以及：

```
node tail.js 5 first.txt second.txt third.txt
```

打印每个文件的最后五行。

### 行计数直方图

扩展 count-lines-with-stat-async.js 以创建一个名为 lh.js 的程序，该程序打印两列输出：一个或多个文件中的行数，以及行数为该长度的文件数量。例如，如果我们运行：

```
node lh.js promises/*.*
```

输出可能是：

| 长度 | 文件数量 |
|---|---|
| 1 | 7 |
| 3 | 3 |
| 4 | 3 |
| 6 | 7 |
| 8 | 2 |
| 12 | 2 |
| 13 | 1 |
| 15 | 1 |
| 17 | 2 |
| 20 | 1 |
| 24 | 1 |
| 35 | 2 |
| 37 | 3 |
| 38 | 1 |
| 171 | 1 |

### 选择匹配的行

使用 async 和 await，编写一个名为 match.js 的程序，查找并打印包含给定字符串的行。例如：

```
node match.js Toronto first.txt second.txt third.txt
```

将打印三个文件中包含单词“Toronto”的所有行。

### 查找所有文件中的行

使用 async 和 await，编写一个名为 in-all.js 的程序，查找并打印在所有输入文件中都存在的行。例如：

```
node in-all.js first.txt second.txt third.txt
```

将打印在所有三个文件中都出现的行。

### 查找两个文件之间的差异

使用 async 和 await，编写一个名为 file-diff.js 的程序，比较两个文件中的行，并显示哪些行仅在第一个文件中，哪些仅在第二个文件中，哪些在两个文件中都有。例如，如果 left.txt 包含：

```
some
people
```



并且 right.txt 包含：

```
write
some
code
```

然后：

```
node file-diff.js left.txt right.txt
```

将打印：

```
2 code
1 people
* some
* write
2 where
```

其中 1、2 和 * 表示行是仅在第一个文件中、仅在第二个文件中还是在两个文件中都存在。请注意，文件中行的顺序无关紧要。

提示：你可能希望使用 Set 类来存储行。

### 跟踪文件加载

假设我们使用 `fs` 库的 Promise 化版本加载 YAML 配置文件。这个测试程序中的打印语句会按什么顺序出现，为什么？

```
import fs from 'fs-extra-promise'
import yaml from 'js-yaml'

const test = async () => {
  const raw = await fs.readFileAsync('config.yml', 'utf-8')
  console.log('inside test, raw text', raw)
  const cooked = yaml.safeLoad(raw)
  console.log('inside test, cooked configuration', cooked)
  return cooked
}

const result = test()
console.log('outside test, result is', result.constructor.name)
result.then(something => console.log('outside test we have', something))
```

### 任意和全部

- 1. 添加一个方法 `Pledge.any`，它接收一个承诺数组，一旦数组中的某个承诺解决，就返回一个单一的 promise，该 promise 以该承诺的值解决。

- 2. 添加另一个方法 `Pledge.all`，它接收一个承诺数组，并返回一个单一的 promise，该 promise 解决为包含所有这些承诺最终值的数组。

这篇文章<sup>6</sup>可能会有所帮助。

# 单元测试

定义的术语：绝对误差，实际结果（测试的），断言，缓存，防御性编程，设计模式，动态加载，错误（测试中的），异常处理器，预期结果（测试的），探索性编程，失败（测试），夹具，全局变量，内省，生命周期，通过（测试），相对误差，副作用，单例模式，测试运行器，测试对象，抛出（异常），单元测试

在前两章中，我们编写了许多小程序，但并没有真正测试过其中任何一个。对于探索性编程来说，这没关系，但如果我们的软件将被使用而不仅仅是阅读，我们应该努力确保它能正常工作。

编写和运行单元测试的工具是一个很好的第一步。这样的工具应该：

- 查找包含测试的文件；
- 查找这些文件中的测试；
- 运行测试；
- 捕获它们的结果；以及
- 报告每个测试的结果及这些结果的摘要。

我们的设计受到 Mocha^1 和 Jest^2 等工具的启发，而这些工具又受到从 1980 年代开始为其他语言构建的工具的启发 [Meszaros2007; Tudose2020]。

## 4.1 我们应该如何构建单元测试？

与其他单元测试框架一样，每个测试都将是一个零参数函数，以便框架可以以相同的方式运行它们。每个测试将创建一个要测试的夹具，并使用断言将实际结果与预期结果进行比较。结果只能是以下之一：

- 通过：测试对象按预期工作。
- 失败：测试对象有问题。
- 错误：测试本身有问题，这意味着我们不知道测试对象是否正常工作。

为了实现这一点，我们需要一种方法来区分失败的测试和损坏的测试。我们的解决方案依赖于这样一个事实：异常是对象，并且程序可以使用内省来确定对象的类。如果测试抛出的异常类是 assert.AssertionError，那么我们将假设该异常来自我们在测试中作为检查放置的断言之一（图 4.1）。任何其他类型的断言都表明测试本身包含错误。

![](img/ef0b32257c91306664f4afb70f15ec6f_52_0.png)

图 4.1：运行可以通过、失败或包含错误的测试。

## 4.2 我们如何分离注册、执行和报告？

首先，让我们使用一些全局变量来记录测试及其结果：

```
// State of tests.
const HopeTests = []
let HopePass = 0
let HopeFail = 0
let HopeError = 0
```

我们不会立即运行测试，因为我们想用自己的异常处理器包装每个测试。相反，函数 hopeThat 将保存一条描述性消息和一个实现测试的回调函数，存储在 HopeTests 数组中。

```
// Record a single test for running later.
const hopeThat = (message, callback) => {
  HopeTests.push([message, callback])
}
```

**独立性**

因为我们将测试追加到数组中，所以它们将按照注册的顺序运行，但我们不应该依赖此顺序。每个单元测试都应该独立于其他所有测试工作，以便早期测试中的错误或失败不会影响后续测试的结果。

最后，函数 main 运行所有已注册的测试：

```
// Run all of the tests that have been asked for and report summary.
const main = () => {
  HopeTests.forEach(([message, test]) => {
    try {
      test()
      HopePass += 1
    } catch (e) {
      if (e instanceof assert.AssertionError) {
        HopeFail += 1
      } else {
        HopeError += 1
      }
    }
  })
  console.log('pass ${HopePass}')
  console.log('fail ${HopeFail}')
  console.log('error ${HopeError}')
}
```

如果测试在没有异常的情况下完成，则通过。如果测试内部的任何 `assert` 调用引发 `AssertionError`，则测试失败；如果引发任何其他异常，则为错误。运行完所有测试后，`main` 报告每种结果的数量。

让我们试一下：

```
// Something to test (doesn't handle zero properly).
const sign = (value) => {
  if (value < 0) {
    return -1
  } else {
    return 1
  }
}

// These two should pass.
hopeThat('Sign of negative is -1', () => assert(sign(-3) == -1))
hopeThat('Sign of positive is 1', () => assert(sign(19) == 1))

// This one should fail.
hopeThat('Sign of zero is 0', () => assert(sign(0) == 0))

// This one is an error.
hopeThat('Sign misspelled is error', () => assert(sgn(1) == 1))

// Call the main driver.
main()
```

```
pass 2
fail 1
error 1
```

这个简单的“框架”按预期工作，但：

- 1. 它不会告诉我们哪些测试通过了或失败了。
- 2. 那些全局变量应该以某种方式整合，以便清楚它们属于同一组。
- 3. 它不会自动发现测试。
- 4. 我们没有方法来测试那些应该引发 `AssertionError` 的内容。将断言放入代码以检查其行为是否正确称为**防御性编程**：这是一种良好的实践，但我们应该确保这些断言在应该失败时失败，就像我们应该不时测试烟雾探测器一样。

## 4.3 我们应该如何构建测试注册？

我们测试工具的下一个版本通过将测试机制放入一个类中，解决了原始版本中的前两个问题。它使用**单例设计模式**来确保该类只创建一个对象 [Osmani2017]。单例是一种管理属于同一组的全局变量的方法，就像我们用来记录测试及其结果的变量一样。额外的好处是，如果我们后来决定需要这些变量的多个副本，我们可以简单地构建更多类的实例。

文件 hope.js 定义了该类并导出其实例：

```
import assert from 'assert'
import caller from 'caller'

class Hope {
  constructor () {
    this.todo = []
    this.passes = []
    this.fails = []
    this.errors = []
  }

  test (comment, callback) {
    this.todo.push(`[${caller()}]:${comment}`, callback)
  }

  run () {
    this.todo.forEach(([comment, test]) => {
      try {
        test()
        this.passes.push(comment)
      } catch (e) {
        if (e instanceof assert.AssertionError) {
          this.fails.push(comment)
        } else {
          this.errors.push(comment)
        }
      }
    })
  }
}

export default new Hope()
```

此策略依赖于两点：

- 1. Node³ 在加载 JavaScript 模块时执行其中的代码，这意味着它会运行 new Hope() 并导出新创建的对象。
- 2. Node 缓存模块，因此无论导入多少次，给定模块只加载一次。这确保了 new Hope() 确实只被调用一次。

一旦程序导入了 hope，它就可以调用 Hope.test 来记录稍后执行的测试，并调用 Hope.run 来执行到目前为止注册的所有测试（图 4.2）。





![](img/ef0b32257c91306664f4afb70f15ec6f_55_0.png)

### 图 4.2：创建单例、记录测试并运行它们。

最后，我们的 Hope 类可以以简洁的一行摘要和详细列表两种形式报告结果。它还可以提供单个测试的标题和结果，以便如果有人想以不同的方式（例如，作为 HTML）格式化它们，他们可以这样做：

```
terse () {
    return this.test_cases()
        .map(({title, results}) => `<${title}: ${results.length}>`)
        .join('')
}

verbose () {
    let report = ''
    let prefix = ''
    for (const [title, results] of this.test_cases()) {
        report += `${prefix}${title}:`
        prefix = '\n'
        for (const r of results) {
            report += `\t${prefix} ${r}`
        }
    }
    return report
}

cases () {
    return [
        ['passes', this.passes],
        ['fails', this.fails],
        ['errors', this.errors]
    ]
}
```

> **谁在调用？**
> 
> Hope.test 使用 caller^4 模块来获取正在注册测试的函数名称。报告测试名称有助于用户确定从哪里开始调试；通过内省获取名称，而不是要求用户将函数名作为字符串传递，可以减少输入并保证我们报告的内容准确。程序员经常会复制、粘贴和修改测试；迟早（可能是更早）他们会忘记修改传递给 `Hope.test` 的复制粘贴的函数名，然后会浪费时间去弄清楚为什么 `test_this` 失败，而实际失败是在 `test_that` 中。

## 4.4 如何为测试构建命令行界面？

大多数程序员不喜欢编写测试，所以如果我们想做，就必须让它尽可能无痛。几条 `import` 语句来获取 `assert` 和 `hope`，然后每个测试一个函数调用，这大约是我们能让测试本身变得最简单的方式了：

```
import assert from 'assert';
import hope from './hope.js';

hope.test('Sum of 1 and 2', () => assert((1 + 2) === 3))
```

但这只是定义了测试——我们如何找到它们以便运行呢？一个选项是要求人们将包含测试的每个文件 `import` 到另一个文件中：

```
// all-the-tests.js

import './test-add.js';
import './test-sub.js';
import './test-mul.js';
import './test-div.js';

Hope.run()

...
```

在这里，`all-the-tests.js` 导入其他文件，以便它们通过调用 `hope.test` 作为**副作用**注册测试，然后调用 `Hope.run` 来执行它们。这行得通，但迟早（可能是更早）有人会忘记导入其中一个测试文件。

更好的策略是**动态**加载测试文件。虽然 `import` 通常写作语句，但它也可以用作一个 `async` 函数，接受路径作为参数并加载相应的文件。程序 `pray.js`（如下所示）就是这样做的；与之前一样，加载文件会执行其中包含的代码，这会作为副作用注册测试：

```
import minimist from 'minimist';
import glob from 'glob'
import hope from './hope.js';

const main = async (args) => {
  const options = parse(args)
  if (options.filenames.length === 0) {
    options.filenames = glob.sync('${options.root}/**/test-*.js')
  }
}
for (const f of options.filenames) {
  await import(f)
}
hope.run()
const result = (options.output === 'terse')
  ? hope.terse()
  : hope.verbose()
console.log(result)
}

main(process.argv.slice(2))
```

默认情况下，此程序查找当前工作目录下所有名称匹配模式 `test-*.js` 的文件，并使用简洁输出。由于我们可能希望在其他位置查找文件，或请求详细输出，因此程序需要处理命令行参数。minimist 模块以符合 Unix 约定的方式做到这一点。给定程序名称之后的命令行参数（即从 process.argv[2] 开始），它会查找类似 -x something 的模式，并创建一个以标志为键、关联值为值的对象。

### minimist 中的文件名

如果我们使用类似 pray.js -v something.js 的命令行，那么 something.js 将成为 -v 的值。为了表示我们希望将 something.js 添加到与特殊键 _（单下划线）关联的尾随文件名列表中，我们必须写 pray.js -v -- something.js。双破折号是 Unix 中表示参数结束的常见约定。

我们的测试运行器现在已经完成，因此我们可以用一些包含通过、失败和包含错误的测试的文件来试用它：

```
node pray.js -v
```

```
passes:
/u/stja/unit-test/test-add.js::Sum of 1 and 2
/u/stja/unit-test/test-sub.js::Difference of 1 and 2
fails:
/u/stja/unit-test/test-div.js::Quotient of 1 and 0
/u/stja/unit-test/test-mul.js::Product of 1 and 2
errors:
/u/stja/unit-test/test-missing.js::Sum of x and 0
```

### 允许无穷大

test-div.js 包含以下行：

```
hope.test('Quotient of 1 and 0', () => assert((1 / 0) == 0))
```

此测试被视为失败而非错误，因为除以零的结果是特殊值 Infinity，而不是算术错误。

动态加载模块以便它们可以为我们稍后调用注册某些内容，是许多编程语言中的常见模式。在此过程中，控制流在框架和被加载的模块之间来回切换，因此我们必须非常仔细地指定加载模块的生命周期。图 4.3 说明了当我们的框架加载一对文件 test-add.js 和 test-sub.js 时会发生什么：

- 1. pray 加载 hope.js。
- 2. 加载 hope.js 创建 Hope 类的单个实例。
- 3. pray 使用 glob 查找包含测试的文件。
- 4. pray 使用 import 作为函数加载 test-add.js。
- 5. 当 test-add.js 运行时，它加载 hope.js。由于 hope.js 已经加载，这不会创建新的 Hope 实例。

![](img/ef0b32257c91306664f4afb70f15ec6f_58_0.png)

- 6. test-add.js 使用 hope.test 重新运行一个测试（该测试尚未运行）。
- 7. pray 然后加载 test-sub.js...
- 8. ...它加载 Hope...
- 9. ...然后注册一个测试。
- 10. pray 现在可以要求 Hope 的唯一实例运行所有测试，然后从 Hope 单例获取报告并显示它。

## 4.5 练习

### 异步 globbing

修改 pray.js 以使用 glob 的异步版本，而不是 glob.sync。

### 测试计时

安装 microtime 包，然后修改 dry-run.js 示例，使其记录并报告测试的执行时间。

6 https://www.npmjs.com/package/microtime

### 近似相等

1. 编写一个函数 `assertApproxEqual`，如果两个值在某个容差范围内则不执行任何操作，但如果不在则抛出异常：

```
// throws exception
assertApproxEqual(1.0, 2.0, 0.01, 'Values are too far apart')

// does not throw
assertApproxEqual(1.0, 2.0, 10.0, 'Large margin of error')
```

2. 修改该函数，以便在未指定容差时使用默认容差：

```
// throws exception
assertApproxEqual(1.0, 2.0, 'Values are too far apart')

// does not throw
assertApproxEqual(1.0, 2.0, 'Large margin of error', 10.0)
```

3. 再次修改该函数，使其检查相对误差而不是绝对误差。（相对误差是实际值与预期值之差的绝对值，除以绝对值。）

### 矩形覆盖

一个窗口应用程序使用具有四个值的对象表示矩形：x 和 y 是左下角的坐标，而 w 和 h 是宽度和高度。所有值均为非负：屏幕的左下角位于 (0, 0)，屏幕大小为 WIDTHxHEIGHT。

1. 编写测试以检查对象是否表示有效矩形。

2. 函数 `overlay(a, b)` 接受两个矩形，并返回表示它们重叠区域的新矩形，或者如果它们不重叠则返回 null。编写测试以检查 `overlay` 是否工作正确。

3. 你的测试是否假设在边缘相接的两个矩形重叠或不重叠？仅在单个角上相接的两个矩形呢？

### 选择测试

修改 `pray.js`，以便如果用户提供 `-s pattern` 或 `--select pattern`，则程序仅运行文件名中包含字符串 `pattern` 的文件中的测试。

### 标记测试

修改 `hope.js`，以便用户可以选择提供一个字符串数组来标记测试：

```
hope.test('Difference of 1 and 2',
 () => assert(1 - 2 === -1),
 ['math', 'fast'])
```

然后修改 `pray.js`，以便如果用户指定 `-t tagName` 或 `--tag tagName`，则仅运行带有该标记的测试。





### 模拟对象

模拟对象是程序中某部分的简化替代品，其行为比被替换的对象更易于控制和预测。例如，我们可能希望测试在读取文件时发生错误时，程序是否会做正确的事情。为此，我们编写一个包装 fs.readFileSync 的函数：

```
const mockReadFileSync = (filename, encoding = 'utf-8') => {
  return fs.readFileSync(filename, encoding)
}
```

然后修改它，使其在我们控制的条件下抛出异常。例如，如果我们像这样定义 MOCK_READ_FILE_CONTROL：

```
const MOCK_READ_FILE_CONTROL = [false, false, true, false, true]
```

那么对 mockReadFileSync 的第三次和第五次调用会抛出异常，而不是读取数据，第五次之后的任何调用也是如此。编写这个函数。

### 设置和拆卸

测试框架通常允许程序员指定一个在每个测试之前运行的设置函数，以及一个在每个测试之后运行的相应拆卸函数。（设置通常重新创建复杂的测试夹具，而拆卸函数有时用于在测试后清理，例如关闭数据库连接或删除临时文件。）修改本章中的测试框架，使得如果测试文件包含类似这样的内容：

```
const createFixtures = () => {
  ... do something...
}
```

```
hope.setup(createFixtures)
```

那么函数 createFixtures 将在该文件中的每个测试之前恰好被调用一次。添加类似的方式，使用 hope.teardown 创建拆卸函数。

### 多个测试

添加一个 hope.multiTest 方法，允许用户一次为函数指定多个测试用例。例如，这样：

```
hope.multiTest('check all of these', functionToTest, [
  ['arg1a', 'arg1b', 'result1'],
  ['arg2a', 'arg2b', 'result2'],
  ['arg3a', 'arg3b', 'result3']
])
```

应当等同于这样：

```
hope.test('check all of these 0',
  () => assert(functionToTest('arg1a', 'arg1b') == 'result1')
)
hope.test('check all of these 1',
  () => assert(functionToTest('arg2a', 'arg2b') == 'result2')
)
hope.test('check all of these 2',
  () => assert(functionToTest('arg3a', 'arg3b') == 'result3')
)
```

### 集合和映射的断言

- 1. 编写函数 assertSetEqual 和 assertMapEqual，用于检查两个 Set 实例或两个 Map 实例是否相等。

- 2. 编写一个函数 assertArraySame，用于检查两个数组是否具有相同的元素，即使这些元素的顺序不同。

### 测试 Promise

修改单元测试框架以处理异步函数，使得：

```
hope.test('delayed test', async () => { ... })
```

能够正确工作。（注意，可以使用 typeof 来确定传递给 hope.test 的对象是函数还是 Promise。）

![](img/ef0b32257c91306664f4afb70f15ec6f_62_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 文件备份

已定义的术语：应用程序编程接口、冲突、逗号分隔值、协调世界时、加密哈希函数、数据迁移、处理程序、哈希码、哈希函数、JavaScript 对象表示法、模拟对象、管道、竞态条件、SHA-1 哈希、流、流式 API、检查时间/使用时间、时间戳、版本控制系统

既然我们可以测试软件，就有了值得保存的东西。像 Git 这样的版本控制系统会跟踪文件的更改，以便在需要时恢复旧版本。其核心是一种存档文件的方式，它：

- 1. 记录哪些文件的哪些版本同时存在（以便我们可以回到一致的先前状态），并且
- 2. 仅存储文件的任何特定版本一次，以免浪费磁盘空间。

在本章中，我们将构建一个同时完成这两项任务的工具。它不会做 Git 做的一切：特别是，它不会让我们创建和合并分支。如果你想了解其工作原理，请参阅 Mary Rose Cook 的出色 Gitlet 项目。

## 5.1 我们如何唯一地标识文件？

为了避免存储文件的冗余副本，我们需要一种方法来判断两个文件是否包含相同的数据。我们不能依赖文件名，因为文件会随时间重命名或移动；我们可以逐字节比较文件，但更快的方法是使用哈希函数，它将任意数据转换为固定长度的比特字符串（图 5.1）。

哈希函数对于给定的输入总是产生相同的哈希码。加密哈希函数有两个额外属性：

![](img/ef0b32257c91306664f4afb70f15ec6f_63_0.png)

图 5.1：哈希函数如何加快查找速度。

- 1. 输出取决于整个输入：更改即使一个字节也会导致不同的哈希码。

- 2. 输出看起来像随机数：它们是不可预测的且均匀分布的（即，得到任何特定哈希码的概率相同）。

编写一个糟糕的哈希函数很容易，但要编写一个符合加密标准的哈希函数却非常困难。因此，我们将使用一个库来计算文件的 160 位 SHA-1 哈希。这些哈希不足以防止耐心且资金充足的攻击者窃取数据，但这并不是我们使用它们的目的：我们只需要哈希看起来足够随机，以使冲突的可能性极低。

### 生日问题

两个人共享生日的概率是 1/365（忽略 2 月 29 日）。因此，他们_不_共享生日的概率是 364/365。当我们增加第三个人时，他们与前两个人中任何一人都不共享生日的概率是 363/365，因此没有人共享生日的总体概率是 (365/365)×(364/365)×(363/365)。如果继续计算，在仅 23 人的群体中，有 50% 的概率两个人共享生日，而在 70 人时则有 99.9% 的概率。

我们可以使用相同的数学方法来计算，在有 50% 的概率发生冲突之前，需要对多少个文件进行哈希处理。我们不使用 365，而是使用 2^160（160 位长度的值的数量），查阅 Wikipedia 并使用 Wolfram Alpha 进行一些计算后，我们计算出需要大约 10^24 个文件才能有 50% 的概率发生冲突。我们愿意承担这个风险。

Node 的 crypto 模块提供了创建 SHA-1 哈希的工具。要使用它们，我们创建一个跟踪哈希计算当前状态的对象，告诉它我们希望如何编码（或表示）哈希值，然后向它输入一些字节。完成后，我们调用其 .end 方法，然后使用其 .read 方法获取最终结果：

```
import crypto from 'crypto'

// create a SHA1 hasher
const hash = crypto.createHash('sha1')

// encode as hex (rather than binary)
hash.setEncoding('hex')

// send it some text
const text = process.argv[2]
hash.write(text)

// signal end of text
hash.end()

// display the result
const sha1sum = hash.read()
console.log(`SHA1 of ${text} is ${sha1sum}`)
```

```
node hash-text.js something
```

```
SHA1 of "something" is 1af17e73721dbe0c40011b82ed4b1ba7db3e3c29
```

对文件进行哈希处理而不是对固定字符串进行哈希处理很简单：我们只需读取文件的内容，并将这些字符传递给哈希对象：

```
import fs from 'fs'
import crypto from 'crypto'

const filename = process.argv[2]
const data = fs.readFileSync(filename, 'utf-8')

const hash = crypto.createHash('sha1').setEncoding('hex')
hash.write(data)
hash.end()
const shasum = hash.read()

console.log(`SHA1 of "${filename}" is ${shasum}`)
```

```
node hash-file.js hash-file.js
```

```
SHA1 of "hash-file.js" is c54c8ee3e576770d29ae20d073568e5a5c49eac0
```

但是，以流的方式处理文件更高效：

```
import fs from 'fs'
import crypto from 'crypto'

const filename = process.argv[2]
const hash = crypto.createHash('sha1').setEncoding('hex')
fs.createReadStream(filename).pipe(hash)
hash.on('finish', () => {
  const final = hash.read()
  console.log('final', final)
})
console.log('program ends')
```

```
node hash-stream.js hash-stream.js
```

```
program ends
final d49e6c231e243860dace2dbf5284b5121062b60e
```

这种接口被称为**流式 API**，因为它旨在一次处理一个数据块，而不是要求所有数据一次性都在内存中。许多应用程序使用流，这样程序就不必将整个（可能很大的）文件读入内存。

首先，这个程序请求 `fs` 库为文件创建一个读取流，并将该流中的数据**管道**传输到哈希对象（图 5.2）。然后，它告诉哈希对象在没有更多数据时该做什么，方法是为 "finish" 事件提供一个**处理程序**。这是异步调用的：如输出所示，主程序在处理数据结束的任务被调度和运行之前就结束了。大多数程序还为 "data" 事件提供一个处理程序，以便在每个数据块到达时对其进行处理；我们程序中的 `hash` 对象为我们做了这件事。





![](img/ef0b32257c91306664f4afb70f15ec6f_66_0.png)

图 5.2: 将文件作为分块流处理。

![](img/ef0b32257c91306664f4afb70f15ec6f_66_1.png)

图 5.3: 备份文件存储的组织方式。

## 5.2 我们如何备份文件？

许多文件在创建后只会偶尔更改，或者根本不会更改。如果版本控制系统在用户每次想要保存项目快照时都制作副本，那将是浪费的，因此，我们的工具会将每个唯一文件复制到类似 `abcd1234.bck` 的位置，其中 `abcd1234` 是文件内容的哈希值。然后它将存储一个数据结构，记录每个快照的文件名和哈希键。哈希键告诉它哪些唯一文件是快照的一部分，而文件名告诉我们在制作快照时每个文件的内容被称为什么（因为文件可以被移动或重命名）。要恢复特定快照，我们只需将保存的 `.bck` 文件复制回原来的位置即可（图 5.3）。

我们可以使用承诺（第 3 章）来构建完成此任务所需的工具。主函数创建一个承诺，它使用 `glob` 的异步版本查找文件，然后：

- 1. 检查列表中的条目是否实际为文件；
- 2. 将每个文件读入内存；以及
- 3. 为这些文件计算哈希值。

```javascript
import fs from 'fs-extra-promise'
import glob from 'glob-promise'
import crypto from 'crypto'

const hashExisting = (rootDir) => {
  const pattern = `${rootDir}/**/*`;
  return new Promise((resolve, reject) => {
    glob(pattern, {})
    .then(matches => Promise.all(
        matches.map(path => statPath(path)))
    .then(pairs => pairs.filter(
        ([path, stat]) => stat.isFile()))
    .then(pairs => Promise.all(
        pairs.map(([path, stat]) => readPath(path))))
    .then(pairs => Promise.all(
        pairs.map(([path, content]) => hashPath(path, content))))
    .then(pairs => resolve(pairs))
    .catch(err => reject(err))
  })
}
```

此函数使用 Promise.all 等待列表中所有文件的操作完成后再进行下一步。另一种设计将 stat、read 和 hash 合并为一个步骤，以便每个文件独立处理，并在最后使用一个 Promise.all 将它们全部汇总。

hashExisting 依赖的前两个辅助函数将异步操作封装在承诺中：

```javascript
const statPath = (path) => {
    return new Promise((resolve, reject) => {
        fs.statAsync(path)
        .then(stat => resolve([path, stat]))
        .catch(err => reject(err))
    })
}

const readPath = (path) => {
    return new Promise((resolve, reject) => {
        fs.readFileAsync(path, 'utf-8')
        .then(content => resolve([path, content]))
        .catch(err => reject(err))
    })
}
```

最后一个辅助函数同步计算哈希，但我们仍然可以使用 Promise.all 等待这些操作完成：

```javascript
const hashPath = (path, content) => {
    const hasher = crypto.createHash('sha1').setEncoding('hex')
    hasher.write(content)
    hasher.end()
    return [path, hasher.read()]
}
```

让我们尝试运行它：

```javascript
import hashExisting from './hash-existing-promise.js'

const root = process.argv[2]
hashExisting(root).then(pairs => pairs.forEach(
    ([path, hash]) => console.log(path, hash)
))
```

```bash
node run-hash-existing-promise.js . | fgrep -v test/ | fgrep -v '""'
```

```
./backup.js 11422489e11be3d8ff76278503457665f6152ebe
./check-existing-files.js 6b6933fc79792e9a204171040e0f8b530ec3f4f
./figures-hash-function.pdf 0b82ef3e799e5ae2b3b003c8010262f2f8170e
./figures/hash-function.svg 563996575d581f20e93e9547fabad189d0773
./figures/mock-fs.pdf 0b3bba4469e1222e63bc9d77c18c8b4fc7cf22
...
./x-from-to.md fd0f3b576042dc5000209ffdccc3c42f275d
./x-io-streams.md f1b4d8f7785c5b7b2f1e29585e2a28401cde1a
./x-json-manifests.md 223e04e167acfcd6481b76ba1287b90234c9e22
./x-mock-hashes.md 580edfc0b8e6acaf4370037002a1e0e97af8d2
./x-pre-commit.md b7d945af4554cf0f64b7087e735417bee8b33eef
```

我们编写的代码比使用回调更清晰（如果你不相信，可以尝试重写它），但围绕一切的承诺层仍然掩盖了其含义。使用 async 和 await 编写时，相同的操作更易于阅读：

```javascript
const statPath = async (path) => {
  const stat = await fs.statAsync(path)
  return [path, stat]
}

const readPath = async (path) => {
  const content = await fs.readFileAsync(path, 'utf-8')
  return [path, content]
}

const hashPath = (path, content) => {
  const hasher = crypto.createHash('sha1').setEncoding('hex')
  hasher.write(content)
  hasher.end()
  return [path, hasher.read()]
}

const hashExisting = async (rootDir) => {
  const pattern = `${rootDir}/**/*`
  const options = {}
  const matches = await glob(pattern, options)
  const stats = await Promise.all(matches.map(path => statPath(path)))
  const files = stats.filter(([path, stat]) => stat.isFile())
  const contents = await Promise.all(
    files.map(([path, stat]) => readPath(path)))
  const hashes = contents.map(
    ([path, content]) => hashPath(path, content))
  return hashes
}
```

此版本创建和解析与前一个版本完全相同的承诺，但这些承诺由 Node 自动为我们创建。为了验证它是否有效，让我们对相同的输入文件运行它：

```javascript
import hashExisting from './hash-existing-async.js'

const root = process.argv[2]
hashExisting(root).then(
  pairs => pairs.forEach(([path, hash]) => console.log(path, hash)))
```

```bash
node run-hash-existing-async.js . | fgrep -v test/ | fgrep -v ''
```

```
./backup.js 11422489e11be3b8df76278503457665f615e2be
./check-existing-files.js 6b6933fc79e92a9e20a4171040e0f8b530ec3f4f
./figures-hash-function.pdf 0b2e8e3799e9a5e2b3100b38c0102e2f2f8170e
./figures/hash-function.svg 563996575d581f20e9e395e47faba4d189d0773
./figures/mock-fs.pdf 0b3bba4e694122e653bc9d777c18c8d4b7f7c2f2
...
./x-from-to.md fd063b576042dfc0050029ffddccc3c42f2e75d
./x-io-streams.md f1b44d8f7785c57b2f1e29585e2a284101cde1a
./x-json-manifests.md 223e4e4167ac4cd64481b76ba1287b90234c5e22
./x-mock-hashes.md 580edfc0cb8eacaf43700307002a1e0e097af8d2
./x-pre-commit.md b7d945af4554fc0f64b708e735417bee8b33eef
```

## 5.3 我们如何跟踪哪些文件已经备份？

备份工具的第二部分跟踪哪些文件已备份、哪些未备份。它在一个目录中存储备份，该目录包含类似 `abcd1234.bck` 的备份文件以及描述特定快照内容的文件。后者命名为 `sssssssss.csv`，其中 `sssssssss` 是备份创建的 **UTC 时间戳**，`.csv` 扩展名表示文件格式为 **逗号分隔值**。（我们可以将这些文件存储为 **JSON**，但 CSV 对人们来说更易读。）

> **检查时间/使用时间**
>
> 如果我们尝试每秒创建多个备份，索引文件的命名约定将失效。这可能看起来不太可能，但许多故障和安全漏洞都是程序员假设某些事情不会发生的结果。
>
> 我们可以尝试通过使用两部分命名方案 `ssssssss-a.csv`、`ssssssss-b.csv` 等等来避免这个问题，但这会导致一种称为 **检查时间/使用时间** 的 **竞态条件**。如果两个用户同时运行备份工具，他们都会看到当前时间戳还没有文件，因此都会尝试创建第一个文件。

```javascript
import glob from 'glob-promise'
import path from 'path'

const findNew = async (rootDir, pathHashPairs) => {
  const hashToPath = pathHashPairs.reduce((obj, [path, hash]) => {
    obj[hash] = path
    return obj
  }, {})

  const pattern = `${rootDir}/*.bck`
  const options = {}
  const existingFiles = await glob(pattern, options)

  existingFiles.forEach((filename) => {
    const stripped = path.basename(filename).replace(/\.bck$/, '')
    delete hashToPath[stripped]
  })
}
```


return hashToPath
}
export default findNew

要测试我们的程序，让我们手动创建带有制造的（缩短的）哈希的测试目录：

```
tree test
```

```
test
├── bck-0-csv-0
│   ├── bck-1-csv-1
│   │   ├── 0001.csv
│   │   └── abcd1234.bck
├── bck-4-csv-2
│   ├── 0002.csv
│   ├── 3028.csv
│   ├── 3456cdef.bck
│   ├── abcd1234.bck
│   └── bcde2345.bck
├── test-backup.js
├── test-find-mock.js
└── test-find.js
3 directories, 10 files
```

我们使用 Mocha 来管理测试。每个测试都是一个异步函数；Mocha 会自动等待它们全部完成后再报告结果。要运行它们，我们添加这一行：

```
"test": "mocha */test/test-*.js"
```

在我们项目的 package.json 文件的 scripts 部分中，这样当我们运行 npm run test 时，Mocha 会在保存我们课程的目录的 test 子目录中查找文件。

以下是我们的前几个测试：

```
import assert from 'assert'
import findNew from './check-existing-files.js'
describe('pre-existing hashes and actual filesystem', () => {
it('finds no pre-existing files when none given or exist', async () => {
    const expected = []
    const actual = await findNew('file-backup/test/bck-0-csv-0', [])
    assert.deepStrictEqual(expected, actual,
    'Expected no files')
})
it('finds some files when one is given and none exist', async () => {
    const check = [['sometime.txt', '9876fedc']]
    const expected = { '9876fedc': 'somefile.txt' }
    const actual = await findNew('file-backup/test/bck-0-csv-0', check)
    assert.deepStrictEqual(expected, actual,
    'Expected one file')
})
it('finds nothing needs backup when there is a match', async () => {
    const check = [['alpha.js', 'abcd1234']]
```

```
const expected = {}
const actual = await findNew('file-backup/test/bck-1-csv-1', check)
assert.deepStrictEqual(expected, actual,
	'Expected no files')
})

it('finds something needs backup when there is a mismatch', async () => {
	const check = [['alpha.js', 'a1b2c3d4']]
	const expected = { 'a1b2c3d4': 'alpha.js' }
	const actual = await findNew('file-backup/test/bck-1-csv-1', check)
	assert.deepStrictEqual(expected, actual,
		'Expected one file')
})

it('finds mixed matches', async () => {
	const check = [
		['matches.js', '3456cdef'],
		['matches.txt', 'abcd1234'],
		['mismatch.txt', '12345678']
	]
	const expected = { '12345678': 'mismatch.txt' }
	const actual = await findNew('file-backup/test/bck-4-csv-2', check)
	assert.deepStrictEqual(expected, actual,
		'Expected one file')
})

```

以下是 Mocha 的报告：

```
> stja@01.0.0 test
> mocha "/test/test-*.js" -g "pre-existing hashes"

pre-existing hashes and actual filesystem
✓ finds no pre-existing files when none given or exist
✓ finds some files when one is given and none exist
✓ finds nothing needs backup when there is a match
✓ finds something needs backup when there is a mismatch
✓ finds mixed matches

5 passing (16ms)
```

## 5.4 我们如何测试修改文件的代码？

我们的工具最后需要做的事情是复制需要复制的文件并创建一个新的索引文件。代码本身相对简单，但测试会变得复杂，因为我们的测试需要在运行前创建目录和文件，然后在之后删除它们（以免污染后续测试）。

更好的方法是使用**模拟对象**而不是真实的文件系统。模拟对象具有它所替换的函数、对象、类或库的相同接口，但专为测试而设计。Node 的 `mock-fs` 库提供与 `fs` 库相同的函数，但将所有内容存储在内存中（图 5.4）。这防止了我们的测试从

![](img/ef0b32257c91306664f4afb70f15ec6f_72_0.png)

意外地干扰文件系统，并且使测试快得多（因为内存操作比触及磁盘的操作快几千倍）。

我们可以通过向库提供文件及其应包含内容的 JSON 描述来创建模拟文件系统：

```
import assert from 'assert'
import mock from 'mock-fs'

import findNew from './check-existing-files.js'

describe('checks for pre-existing files using mock filesystem', () => {
  beforeEach(() => {
    mock({
      'bck-0-csv-0': {},
      'bck-1-csv-1': {},
      '0001.csv': { 'alpha.js': 'abcd1234' },
      'abcd1234.bck': { 'alpha.js': 'content' },
      'bck-4-csv-2': {
        '0001.csv': { 'alpha.js': 'abcd1234' },
        'beta.txt': { 'bcd2345.js': join('\n\n') },
        '3024.csv': { 'alpha.js': 'abcd1234' },
        'gamma.png': { 'gamma.png': 'content' },
        'abcd1234.bck': { 'alpha.js': 'content' },
        'bcde2345.bck': { 'beta.txt': 'became subdir/renamed.txt' }
      }
    })
  })

  afterEach(() => {
    mock.restore()
  })
})
```

Mocha 在运行每个测试之前会自动调用 beforeEach，在每个测试完成后调用 afterEach（这也是另一种协议）。所有测试都保持完全相同，并且由于 mock-fs 用自己的函数替换了标准 fs 库中的函数，我们的应用程序也不需要做任何更改。

我们终于准备好编写实际备份文件的程序了：

```
import fs from 'fs-extra-promise'

import hashExisting from './hash-existing-async.js'
import findNew from './check-existing-files.js'

const backup = async (src, dst, timestamp = null) => {
  if (timestamp === null) {
    timestamp = Math.round((new Date()).getTime() / 1000)
  }
  timestamp = String(timestamp).padStart(10, '0')

  const existing = await hashExisting(src)
  const needToCopy = await findNew(dst, existing)
  await copyFiles(dst, needToCopy)
  await saveManifest(dst, timestamp, existing)
}

const copyFiles = async (dst, needToCopy) => {
  const promises = Object.keys(needToCopy).map(hash => {
    const srcPath = needToCopy[hash]
    const dstPath = `${dst}/${hash}.bck`
    fs.copyFileAsync(srcPath, dstPath)
  })
  return Promise.all(promises)
}

const saveManifest = async (dst, timestamp, pathHash) => {
  pathHash = pathHash.sort()
  const content = pathHash.map(
    ([path, hash]) => `${path} ${hash}`).join('\n')
  const manifest = `${dst}/${timestamp}.csv`
  fs.writeFileAsync(manifest, content, 'utf-8')
}

export default backup
```

这的测试比我们之前编写的测试更复杂，因为我们想使用实际文件哈希进行检查。让我们设置一些用于运行测试的测试夹具：

```
import backup from './backup.js'

const hashString = (data) => {
  const hasher = crypto.createHash('sha1').setEncoding('hex')
  hasher.write(data)
  hasher.end()
  return hasher.read()
}

const Contents = {
  aaa: 'AAA',
  bbb: 'BBB',
  ccc: 'CCC'
}

const Hashes = Object.keys(Contents).reduce((obj, key) => {
  obj[key] = hashString(Contents[key])
  return obj
}, {})

const Fixture = {
  source: {
    'alpha.txt': Contents.aaa,
    'beta.txt': Contents.bbb,
    gamma: {
      'delta.txt': Contents.ccc
    }
  },
  backup: {}
}

const InitialBackups = Object.keys(Hashes).reduce((set, filename) => {
  set.add(`backup/${Hashes[filename]}.bck`)
  return set
}, new Set())
```

然后运行一些测试：

```
```javascript
describe('check entire backup process', () => {
  beforeEach(() => {
    mockFixture()
  })

  afterEach(() => {
    mock.restore()
  })

  it('creates an initial CSV manifest', async () => {
    await backup('source', 'backup', 0)

    assert.strictEqual((await glob('backup/*')).length, 4,
      'Expected 4 files')

    const actualBackups = new Set(await glob('backup/*.bck'))
    assert.deepStrictEqual(actualBackups, InitialBackups,
      'Expected 3 backup files')

    const actualManifests = await glob('backup/*.csv')
    assert.deepStrictEqual(actualManifests, ['backup/0000000000.csv'],
      'Expected one manifest')
  })

  it('does not duplicate files unnecessarily', async () => {
    await backup('source', 'backup', 0)
    assert.strictEqual((await glob('backup/*')).length, 4,
      'Expected 4 files after first backup')

    await backup('source', 'backup', 1)
    assert.strictEqual((await glob('backup/*')).length, 5,
      'Expected 5 files after second backup')
    const actualBackups = new Set(await glob('backup/*.bck'))
    assert.deepStrictEqual(actualBackups, InitialBackups,
      'Expected 3 backup files after second backup')

    const actualManifests = (await glob('backup/*.csv')).sort()
    assert.deepStrictEqual(actualManifests,
      ['backup/0000000000.csv', 'backup/0000000001.csv'],
      'Expected two manifests')
  })

  it('adds a file as needed', async () => {
    await backup('source', 'backup', 0)
    assert.strictEqual((await glob('backup/*')).length, 4,
      'Expected 4 files after first backup')

    await fs.writeFileAsync('source/newfile.txt', 'NNN')
    const hashOfNewFile = hashString('NNN')

    await backup('source', 'backup', 1)
```
```




```javascript
assert.strictEqual((await glob('backup/*')).length, 6,
    'Expected 6 files after second backup')
const expected = new Set(InitialBackup)
    .add('backup/${hashOfNewFile}.bck')
const actualBackups = new Set(await glob('backup/*.bck'))
assert.deepStrictEqual(actualBackups, expected,
    'Expected 4 backup files after second backup')
const actualManifests = (await glob('backup/*.csv')).sort()
assert.deepStrictEqual(actualManifests,
    ['backup/0000000000.csv', 'backup/0000000001.csv'],
    'Expected two manifests ')
})
})
```

```
> stjs@1.0.0 test
> mocha */test/test-*.js -g "check entire backup process"

check entire backup process
✓ creates an initial CSV manifest
✓ does not duplicate files unnecessarily
✓ adds a file as needed

3 passing (18ms)
```

### 测试设计

评估软件设计的最佳方法——也许是最好的方法——之一是思考可测试性 [Feathers2004]。我们能够使用模拟文件系统而不是真实文件系统，因为文件系统有一个定义明确的 API，由单个库提供给我们，因此替换它只需更改一个位置的一件事。如果你必须更改代码的几个部分才能对其进行测试，那么代码在告诉你将这些部分合并到一个组件中。

## 5.5 练习

### 碰撞概率

如果哈希只有 2 位长，那么在没有先前碰撞的假设下，每个连续文件发生碰撞的概率是：

| 文件数量 | 碰撞概率 |
|---|---|
| 1 | 0% |
| 2 | 25% |
| 3 | 50% |
| 4 | 75% |
| 5 | 100% |

你的一位同事说，这意味着如果我们哈希四个文件，那么发生任何碰撞的概率只有 75%。实际概率是多少？

### 流式 I/O

编写一个小程序，使用 fs.createReadStream 和 fs.createWriteStream 分段复制文件，而不是将其读入内存然后再写出。

### 备份排序

修改备份程序，使清单按顺序编号为 00000001.csv、00000002.csv 等，而不是使用时间戳。为什么这不能解决前面提到的检查时间/使用时间竞态条件？

### JSON 清单

- 1. 修改 backup.js，使其可以根据命令行标志保存 JSON 清单以及 CSV 清单。
- 2. 编写另一个名为 migrate.js 的程序，将一组清单从 CSV 转换为 JSON。（该程序的名称源自数据迁移一词。）
- 3. 修改 backup.js 程序，使每个清单存储创建它的用户名以及文件哈希，然后修改 migrate.js 以将旧文件转换为新格式。

### 模拟哈希

- 1. 修改文件备份程序，使其使用名为 ourHash 的函数来哈希文件。
- 2. 创建一个替换项，返回某些可预测的值，例如数据的前几个字符。
- 3. 重写测试以使用此函数。

你如何修改主程序，以便测试可以控制使用哪个哈希函数？

### 比较清单

编写一个名为 compare-manifests.js 的程序，读取两个清单文件并报告：

- • 哪些文件名称相同但哈希不同（即，它们的内容已更改）。
- • 哪些文件哈希相同但名称不同（即，它们已被重命名）。
- • 哪些文件在第一个哈希中，但它们的名称和哈希都不在第二个哈希中（即，它们已被删除）。
- • 哪些文件在第二个哈希中，但它们的名称和哈希都不在第一个哈希中（即，它们已被添加）。

### 从一种状态到另一种状态

- 1. 编写一个名为 from-to.js 的程序，它将目录名和清单文件名作为命令行参数，然后在目录中添加、删除和/或重命名文件，以恢复清单中描述的状态。该程序应仅在需要时执行文件操作，例如，如果内容未更改，则不应删除文件并重新添加它。
- 2. 使用 Mocha 和 mock-fs 为 from-to.js 编写一些测试。

### 文件历史

- 1. 编写一个名为 file-history.js 的程序，它将文件名作为命令行参数，并通过在可用清单中回溯来显示该文件的历史记录。
- 2. 使用 Mocha 和 mock-fs 为你的程序编写测试。

### 预提交钩子

修改 backup.js，以加载并运行存储在正在备份的文件根目录中的名为 pre-commit.js 的文件中的名为 preCommit 的函数。如果 preCommit 返回 true，则备份继续；如果它返回 false 或抛出异常，则不创建备份。

![](img/ef0b32257c91306664f4afb70f15ec6f_78_0.png)

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

# 数据表

定义的术语：字符编码、列主序存储、数据帧、固定宽度（字符串）、垃圾回收、异构、同构、不可变、索引（数据库中）、JavaScript 对象表示法、连接、填充（字符串）、行主序存储、稀疏矩阵、SQL、标记数据、测试框架

第 2 章指出，内存中的操作比触及文件系统的操作快数千倍，但不同的内存操作之间呢——它们相互如何比较？换句话说，我们如何判断几种设计中哪一种将是最高效的？

最好的答案是进行一些实验。为了了解如何做到这一点，我们将查看几种实现带有一个或多个命名列和零个或多个行的数据表的方法。每行每个列都有一个值，列中的所有值都具有相同的类型（图 6.1）。数据表在编程中反复出现，从电子表格和数据库到 R 的 tidyverse¹ 包中的数据帧、Python² 的 Pandas³ 库，或 JavaScript 的 DataForge⁴ 库 [Davis2018]。

数据表的关键操作是 SQL 提供的操作：filter、select、summarize 和 join。这些操作可以在大约 500 行代码中实现，但其性能取决于数据表的存储方式。

![](img/ef0b32257c91306664f4afb70f15ec6f_79_0.png)

图 6.1：数据表的结构。

![](img/ef0b32257c91306664f4afb70f15ec6f_80_0.png)

## 6.1 如何实现数据表？

存储表的一种方法是行主序，即每行的值在内存中存储在一起。这有时也被称为异构存储，因为每个“存储单元”可以包含不同类型的值。我们可以在 JavaScript 中使用对象数组来实现这种设计，每个对象都具有相同的键（图 6.2）。

另一种选择是列主序或同构顺序，即列中的所有值存储在一起。在 JavaScript 中，这可以使用一个对象来实现，其成员全是相同长度的数组。

为了找出哪种更好，我们将构建一个行主序表和一个列主序表，尝试一些操作，记录它们的执行时间和内存使用情况，然后进行比较。至关重要的是，答案将取决于实现本身以及我们测量的操作组合。例如，如果一种策略对 filter 更好，而另一种对 select 更好，那么 filter 与 select 的比率可能决定哪种是“最佳”。

> > **不可变性**
> > 我们的所有实现都将把每个数据表视为不可变：一旦创建，我们就不会修改其内容。这实际上对性能影响不大，并使编程更容易、更安全，因为共享数据结构是错误的丰富来源。

作为我们的第一个实验，让我们构建一个带有一定数量列的行主序表。为了保持简单，我们将使用行索引来填充表：

```
export const buildRows = (nRows, labels) => {
    const result = []
    for (let iR = 0; iR < nRows; iR += 1) {
        const row = {}
        labels.forEach(label => {
            row[label] = iR
        })
        result.push(row)
    }
    return result
}
```

接下来，我们为以这种方式布局的表编写 filter 和 select。我们需要为 filter 提供一个回调函数来确定保留哪些行，类似于 Array.filter 的回调；对于选择列，我们提供一个标识我们想要的列的键列表。





![](img/ef0b32257c91306664f4afb70f15ec6f_81_0.png)

图 6.3：行主序数据表上的操作。

keep. 我们预期过滤速度相对较快，因为它是在复用行，而选择应该相对较慢，因为我们需要构建一组新数组（图 6.3）。

```javascript
const rowFilter = (table, func) => {
  return table.filter(row => func(row))
}
```

```javascript
const rowSelect = (table, tokeep) => {
  return table.map(row => {
    const newRow = {}
    tokeep.forEach((label) => {
      newRow[label] = row[label]
    })
    return newRow
  })
}
```

现在让我们对列主序存储做同样的事情。构建保存列的对象非常简单：

```javascript
export const buildCols = (nRows, labels) => {
  const result = {}
  labels.forEach(label => {
    result[label] = []
    for (let iR = 0; iR < nRows; iR += 1) {
      result[label].push(iR)
    }
  })
  return result
}
```

过滤更复杂，因为每行的值分散在多个数组中，但选择只需在新表中复用我们想要的数组。我们预期选择速度相对较快，因为只需复制列的引用，而过滤速度相对较慢，因为我们正在构建多个新数组（图 6.4）。请注意，此代码假设存在一个名为 `label_1` 的列，可以通过它来查找表中有多少行。将此代码投入生产环境是一件可怕的事情，但足以进行一些简单的性能测试。

![](img/ef0b32257c91306664f4afb70f15ec6f_82_0.png)

图 6.4：列主序数据表上的操作。

```javascript
const colFilter = (table, func) => {
  const result = {}
  const labels = Object.keys(table)
  labels.forEach(label => {
    result[label] = []
  })
  for (let iR = 0; iR < table.label_1.length; iR += 1) {
    if (func(table, iR)) {
      labels.forEach(label => {
        result[label].push(table[label][iR])
      })
    }
  }
  return result
}
```

```javascript
const colSelect = (table, toKeep) => {
  const result = {}
  toKeep.forEach(label => {
    result[label] = table[label]
  })
  return result
}
```

### 并非真正的多态

如果过滤和选择的两个版本接受完全相同的参数，我们的测试会更容易编写，但过滤的行测试函数不同，因为表的存储方式存在差异。我们可以通过（例如）将每行的值打包到列主序实现中的临时对象，并将其传递给用于行主序实现的相同过滤函数，来强制它们相同，但这额外的工作会使性能比较偏向行主序。

## 6.2 我们如何测试实现的性能？

既然我们有了表和操作，就可以构建一个 **测试框架** 来在不同大小的数据表上运行这些操作。我们任意决定保留一半的列和三分之一的行；这些比例会影响我们对哪种更好的决定，因此如果我们是在为真实应用程序做这个，我们会测试当这些分数变化时会发生什么。如前所述，相对性能还取决于每次选择执行多少次过滤；我们的平衡应基于我们打算支持的应用程序的数据。

我们的性能测量程序如下所示：

```javascript
const RANGE = 3

const main = () => {
  const nRows = parseInt(process.argv[2])
  const nCols = parseInt(process.argv[3])
  const filterPerSelect = parseFloat(process.argv[4])

  const labels = [...Array(nCols)].keys().map(i => `label_${i + 1}`)
  const someLabels = labels.slice(0, Math.floor(labels.length / 2))
  assert(someLabels.length > 0,
    'Must have some labels for select (array too short)')

  const [rowTable, rowSize, rowHeap] = memory(buildRows, nRows, labels)
  const [colTable, colSize, colHeap] = memory(buildCols, nRows, labels)

  const rowFilterTime =
    time(rowFilter, rowTable,
      row => ((row.label_1 % RANGE) == 0))
  const rowSelectTime =
    time(rowSelect, rowTable, someLabels)
  const colFilterTime =
    time(colFilter, colTable,
      (table, iR) => (table.label_1[iR] % RANGE) == 0))
  const colSelectTime =
    time(colSelect, colTable, someLabels)

  const ratio = calculateRatio(filterPerSelect,
    rowFilterTime, rowSelectTime,
    colFilterTime, colSelectTime)

  const result = {
    nRows,
    nCols,
    filterPerSelect,
    rowSize,
    rowHeap,
    colSize,
    colHeap,
    rowFilterTime,
    rowSelectTime,
    colFilterTime,
    colSelectTime,
    ratio
  }
  console.log(yaml.safeDump(result))
}
```

实际执行测量的函数使用 microtime 库来获取微秒级计时，因为 JavaScript 的 Date 只能提供毫秒级分辨率。我们使用 object-sizeof 来估计我们的结构需要多少内存；我们还调用 process.memoryUsage() 并查看 heapUsed 值，以了解程序运行时 Node 使用了多少内存，但这可能受垃圾回收以及许多其他我们无法控制的因素的影响。

```javascript
const memory = (func, ...params) => {
  const before = process.memoryUsage()
  const result = func(...params)
  const after = process.memoryUsage()
  const heap = after.heapUsed - before.heapUsed
  const size = sizeof(result)
  return [result, size, heap]
}
```

```javascript
const time = (func, ...params) => {
  const before = microtime.now()
  func(...params)
  const after = microtime.now()
  return after - before
}
```

```javascript
const calculateRatio = (f2S, rFilterT, rSelectT, cFilterT, cSelectT) => {
  return ((f2S * rFilterT) + rSelectT) / ((f2S * cFilterT) + cSelectT)
}
```

让我们为一个具有 100 行和 3 列、过滤与选择比例为 3:1 的表运行我们的程序：

```
node table-performance.js 100 3 3
```

```
nRows: 100
nCols: 3
filterPerSelect: 3
rowSize: 6600
rowHeap: 26512
colSize: 2442
colHeap: 8536
rowFilterTime: 75
rowSelectTime: 111
colFilterTime: 137
colSelectTime: 48
Ratio: 0.7320261437908496
```

如果我们将表大小增加到 10,000 行乘以 30 列，保持相同的 3:1 过滤/选择比例，会怎样？

```
nRows: 10000
nCols: 30
filterPerSelect: 3
rowSize: 7020000
rowHeap: 18392064
colSize: 2400465
colHeap: 34736800
rowFilterTime: 2929
```

| 值 | 100-03-03 | 10000-30-03 | 10000-30-10 |
|---|---|---|---|
| nRows | 100 | 10000 | 10000 |
| nCols | 3 | 30 | 30 |
| filterPerSelect | 3 | 3 | 10 |
| rowFilterTime | 75 | 2929 | 2376 |
| rowSelectTime | 111 | 15863 | 15566 |
| colFilterTime | 137 | 4529 | 4380 |
| colSelectTime | 48 | 104 | 90 |

表 6.1：行主序和列主序数据表上操作的相对性能。

```
rowSelectTime: 15863
colFilterTime: 4529
colSelectTime: 104
ratio: 1.8004628522386969
```

如果我们保持表大小不变，但使用 10:1 的过滤/选择比例，会怎样？

```
nRows: 10000
nCols: 30
filterPerSelect: 10
rowSize: 7020000
rowHeap: 18287160
colSize: 2400462
colHeap: -3645056
rowFilterTime: 2376
rowSelectTime: 15566
colFilterTime: 4380
colSelectTime: 90
ratio: 0.9860127591706539
```

表 6.1 的结果表明，列主序存储更好。它使用的内存更少（可能是因为列标签不会每行重复一次），并且与行主序存储进行选择时构建新对象所需的时间超过了与列主序存储进行过滤时向数组追加的开销。不幸的是，列主序存储的代码编写起来稍微复杂一些，这是实验中无法体现的代价。

## 6.3 保存表格的最高效方式是什么？

数据很有价值，因此我们将以某种文件形式存储数据表。如果一种存储方案比另一种高效得多，并且我们经常读取或写入，这可能会改变我们对选择哪种实现的看法。

两种简单的基于文本的方案是行导向 JSON 和列导向 JSON——基本上只是打印我们拥有的数据结构。让我们运行 10,000×30 的测试：

```
nRows: 10000
nCols: 30
rowStringSize: 57342
rowStringSize: 9393402
colStringSize: 13267
colStringSize: 2924164
```





![](img/ef0b32257c91306664f4afb70f15ec6f_86_0.png)

图 6.5：JavaScript 如何使用带标记的数据结构存储对象。

行主序版本所需的时间几乎是列主序版本的十倍；我们认为主要是标签的冗余打印造成的，就像标签的冗余存储导致行主序占用更多内存一样。

如果该诊断正确，那么行主序存储的打包版本应该更快。我们只需保存一次列标题，然后将数据值复制到数组的数组中并保存它：

```
const asPackedJson = (table) => {
  const temp = {}
  temp.keys = Object.keys(table[0])
  temp.values = table.map(row => temp.keys.map(k => row[k]))
  return JSON.stringify(temp)
}
```

```
nRows: 10000
nCols: 30
packedRowStringTime: 29659
packedRowStringSize: 2974084
```

这些结果表明，为存储更改布局比将现有数据结构转换为字符串更快。同样，我们认为这是因为复制数据所需的时间少于反复将标签转换为字符串，但列主序存储仍然是最佳方法。

## 6.4 二进制存储能提高性能吗？

让我们尝试另一种存储表格的策略。JavaScript 在带标记的数据结构中存储值：一些位定义值的类型，而其他位以类型相关的方式存储值本身（图 6.5）。

我们可以通过自己跟踪类型并仅存储表示值的位来节省空间。JavaScript 有一个 ArrayBuffer 类正是为此目的而设。它将我们想要的任何值存储为一组位；然后我们通过一个视图来访问这些位，该视图将数据呈现为特定类型，例如 Boolean（每个值一个字节）或 number（每个数字 64 位）。如图 6.6 所示，我们可以在单个 ArrayBuffer 中混合不同类型的数据，但由我们自己跟踪哪些字节属于哪些值。

要存储列主序表格，我们将用以下内容填充一个 ArrayBuffer：

- 1. 两个整数，存储表格的大小（行数和列数）。
- 2. 一个由换行符连接的列标签字符串。（我们使用换行符作为分隔符，因为我们假设列标签中不包含换行符。）
- 3. 数字本身。

![](img/ef0b32257c91306664f4afb70f15ec6f_87_0.png)

图 6.6：将对象值作为带查找信息的位存储。

```
const asBinary = (table) => {
  const labels = Object.keys(table)
  const nCols = labels.length
  const nRows = table[labels[0]].length
  const dimensions = new Uint32Array(nCols, nRows)

  const allLabels = labels.join('\n')
  const encoder = new TextEncoder()
  const encodedLabels = encoder.encode(allLabels)

  const dataSize = sizeof(0) * nCols * nRows
  const totalSize =
    dimensions.byteLength + encodedLabels.byteLength + dataSize

  const buffer = new ArrayBuffer(totalSize)
  const result = new Uint8Array(buffer)
  result.set(dimensions, 0)
  result.set(encodedLabels, dimensions.byteLength)

  let current = dimensions.byteLength + encodedLabels.byteLength
  labels.forEach((label) => {
    const temp = new Float64Array(table[label])
    result.set(temp, current)
    current += temp.byteLength
  })

  return result
}
```

```
nRows: 10000
nCols: 30
packedColBinaryTime: 6074
packedColBinarySize: 24000268
```

打包数据表可以节省时间，因为复制位比将数字转换为字符更快，但它节省的空间没有预期的那么多。原因是双精度数字长度为 8 字节，但由于我们在测试中选择了简单的整数值，它们只需 5 个字符（即 10 字节）即可表示。如果我们有“真实”数字，存储优势可能会更明显；再次强调，我们实验的结果取决于我们选择的测试用例。

### 工程

如果科学是使用实验方法来探索世界，那么工程就是使用实验方法来探索和改进人们构建的事物。优秀的软件设计师不断收集和分析数据，以找出某个网站设计是否比另一个更好 [Kohavi2020] 或提高 CPU 的性能 [Patterson2017]；像这样的几个简单实验有时可以节省数周或数月的工作。

## 6.5 练习

### 不同的过滤行为

如果在过滤时保留 1% 的行而不是三分之一，我们关于哪种存储格式更好的决定会如何改变？如果保留 90% 的行呢？

### 按字符串过滤

修改 filter 和 select 的比较，使其适用于包含字符串列而不是数字列的表格，并查看这如何改变性能。为了测试，使用字符 A-Z 创建随机的 4 字母字符串，然后按以下条件过滤：

- 精确匹配，
- 以特定字符开头的字符串，以及
- 包含特定字符的字符串。

### 连接性能

连接根据匹配的键合并两个表的数据。例如，如果两个表为：

| 键 | 左 |
|-----|------|
| A | a1 |
| B | b1 |
| C | c1 |

和：

| 键 | 右 |
|-----|-------|
| A | a2 |
| A | a3 |
| B | b2 |

那么连接结果为：

| 键 | 左 | 右 |
|-----|------|-------|
| A | a1 | a2 |
| A | a1 | a3 |
| B | b1 | b2 |

编写一个测试，比较基于匹配数字键连接两个表时行式与列式存储的性能。答案是否取决于匹配键的比例？

### 连接优化

连接两个表的最简单方法是使用双重循环查找匹配的键。另一种方法是为每个表构建索引，然后使用它来构建匹配。例如，假设表格为：

| 键 | 左 |
|-----|------|
| A | a1 |
| B | b1 |
| C | c1 |

和：

| 键 | 右 |
|-----|-------|
| A | a2 |
| A | a3 |
| B | b2 |

第一步是创建一个 Map，显示每个键在第一个表中的位置：

```
{A: [0], B: [1], C: [2]}
```

第二步是为第二个表创建类似的 Map：

```
{A: [0, 1], B: [2]}
```

然后我们可以遍历其中一个映射中的键，在第二个映射中查找值，并构建所有匹配项。

编写一个以这种方式连接两个表的函数。它比使用双重循环更快还是更慢？答案如何取决于键的数量和匹配的比例？

### 翻转存储

我们的测试表明，将行导向表存储为 JSON 比存储列导向表慢得多。编写一个测试，以确定将行导向表转换为列导向表然后保存后者是否比直接保存行导向表更快。

### 稀疏存储

稀疏矩阵是指大多数值为零的矩阵。与其存储所有值，不如程序可以使用映射来存储非零值，并使用查找函数对未显式存储的任何内容返回零：

```
def sparseMatrixGet(matrix, row, col) => {
  return matrix.contains(row, col)
    ? matrix.get(row, col)
    : 0
}
```

如果数据表中的大多数条目缺失，也可以使用相同的技术。编写一个函数来创建一个稀疏表，其中随机 5% 的值为非零，其余 95% 为零，然后比较此实现与行式和列式存储的 filter 和 select 的内存需求和性能。

### 加载时间

修改本节中的程序，以测量将数据表从 JSON 或二进制形式转换回数据结构所需的时间。

### 保存固定宽度字符串

为了提高性能，数据库通常存储固定宽度字符串，即将列中字符串的长度限制为某个固定大小，并填充比该大小短的字符串。

- 1. 编写一个函数，接受一个字符串数组和一个整数宽度，并创建一个包含填充到该宽度的字符串的 ArrayBuffer。如果任何字符串长于指定宽度，该函数应抛出异常。
- 2. 编写另一个函数，接受 ArrayBuffer 作为输入并返回一个字符串数组。该函数应删除填充，以便比固定宽度短的字符串恢复到其原始形式。

### 保存可变宽度字符串

固定宽度存储对于合同、小说和简历等大块文本效率低下，因为将每个文档填充到最长长度可能会浪费大量空间。以二进制方式存储这些内容的替代方法是将每个条目保存为 (长度, 文本) 对。

- 1. 编写一个函数，接受字符串列表作为输入并返回包含 (长度, 文本) 对的 ArrayBuffer。
- 2. 编写另一个函数，接受这样的 ArrayBuffer 并返回包含原始文本的数组。
- 3. 使用 Mocha 编写测试以确认您的函数工作正确。





### ASCII 存储

原始 ASCII 标准规定了英语中常用字母的 7 位字符编码，许多数据文件至今仍只使用数字代码在 0–127 范围内的字符。

- 1. 编写一个函数，该函数接受一个单字母字符串数组作为输入，并返回一个 ArrayBuffer。如果所有字符都能放入 7 位，则每个字符使用一个字节进行存储；如果任何字符需要超过 7 位，则每个字符使用多个字节。
- 2. 编写另一个函数，该函数接受第一个函数生成的 ArrayBuffer 并重新创建字符数组。该函数只能将 ArrayBuffer 作为参数，因此 ArrayBuffer 的第一个元素应指示如何解释其余内容。
- 3. 使用 Mocha 编写测试，以检查你的函数是否工作正确。

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

![](img/ef0b32257c91306664f4afb70f15ec6f_92_0.png)

# 模式匹配

本节定义的术语：基类，职责链模式。子节点（在树中），耦合，深度优先，派生类，文档对象模型，急切匹配，贪婪算法，惰性匹配，节点，开闭原则，多态性，查询选择器，正则表达式，范围蔓延，测试驱动开发

自第 2 章以来，我们一直在使用 glob 来匹配文件名。本课将通过构建一个简单版本的正则表达式来探讨其工作原理，这些正则表达式用于从编辑器和 shell 命令到网页抓取器等各种场景中匹配文本。我们的方法受到 Brian Kernighan 在 [Oram2007] 中条目的启发。

正则表达式启发了许多其他类型数据的模式匹配，例如 HTML 的查询选择器。与用于匹配文本的模式相比，它们更易于理解和实现，因此我们将先从它们入手。

## 7.1 我们如何匹配查询选择器？

程序使用文档对象模型（DOM）将 HTML 页面存储在内存中。页面中的每个元素，如标题或段落，都是一个节点；节点的子节点是它包含的元素（图 7.1）。

第一步是定义我们想要支持的模式（表 7.1）。根据此语法，blockquote#important p.highlight 是 ID 为 "important" 的 blockquote 内部的高亮段落。要查找页面中与其匹配的元素，我们的 select 函数将查询拆分为片段，并使用 firstMatch 递归地向下搜索文档树，直到查询字符串中的所有选择器都匹配或未找到匹配项（图 7.2）。

```html
<html>
<head>
<title>Example</title>
</head>
<body>
<h1 id="hl">Title</h1>
<blockquote id="important">
<p class="highlight">
<p class="highlight">Opening</p>
<p class="highlight">Explanation</p>
<p class="highlight">Warning</p>
</blockquote>
</body>
</html>
```

![](img/ef0b32257c91306664f4afb70f15ec6f_93_0.png)

图 7.1: 将 HTML 文档表示为树。

[^1]: https://en.wikipedia.org/wiki/Brian_Kernighan

| 含义 | 选择器 |
|---|---|
| 标记为 "elt" 的元素 | elt |
| class="cls" 的元素 | .cls |
| id="ident" 的元素 | #ident |
| 父元素内部的子元素 | parent child |

表 7.1: 支持的模式。

![](img/ef0b32257c91306664f4afb70f15ec6f_94_0.png)

图 7.2: 匹配一组简单的查询选择器。

```javascript
import assert from 'assert'

const select = (root, selector) => {
  const selectors = selector.split('.').filter(s => s.length > 0)
  return firstMatch(root, selectors)
}

const firstMatch = (node, selectors) => {
  assert(selectors.length > 0,
    'Require selector(s)')
  // Not a tag.
  if (node.type !== 'tag') {
    return null
  }

  // This node matches.
  if (matchHere(node, selectors[0])) {
    // This is the last selector, so matching worked.
    if (selectors.length === 1) {
      return node
    }
    // Try to match remaining selectors.
    return firstChildMatch(node, selectors.slice(1))
  }

  // This node doesn't match, so try further down.
  return firstChildMatch(node, selectors)
}

export default select
```

`firstMatch` 函数处理三种情况：

- 1. 该节点不是元素，即它是纯文本或注释。这无法匹配选择器，且这些节点没有子节点，因此函数返回 null 以指示匹配失败。
- 2. 该节点与当前选择器匹配。如果没有剩余选择器，则整个模式必然已匹配，因此函数将此节点作为匹配结果返回。如果还有 _更多_ 选择器，我们尝试将剩余选择器与此节点的子节点匹配，并返回其产生的任何结果。
- 3. 该节点 _不_ 与当前选择器匹配，因此我们逐个搜索子节点，以查看下方是否存在匹配项。

此算法称为 **深度优先搜索**：它在考虑任何其他可能性之前，会先探索一个可能的匹配直到结束。`firstMatch` 依赖于一个名为 `firstChildMatch` 的辅助函数，该函数查找节点的第一个子节点以匹配一组选择器：

```javascript
const firstChildMatch = (node, selectors) => {
  assert(node.type === 'tag', `Should only try to match first child of tag, not ${node.type}`)
  // First working match.
  for (const child of node.children) {
    const match = firstMatch(child, selectors)
    if (match) {
      return match
    }
  }
  // Nothing worked.
  return null
}
```

以及用于将节点与选择器进行比较的函数 `matchHere`：

```javascript
const matchHere = (node, selector) => {
  let name = null
  let id = null
  let cls = null
  if (selector.includes('*')) {
    [name, id] = selector.split('*')
  } else if (selector.includes('.')) {
    [name, cls] = selector.split('.')
  } else {
    name = selector
  }
  return ((id == null) || (node.attribs.id == id)) &&
    ((cls == null) || (node.attribs.class == cls))
}
```

此版本的 `matchHere` 简单但低效，因为它在每次调用时都将选择器拆分为部分，而不是只做一次并重用结果。我们将在练习中构建一个更高效的版本，但先试用一下现有的版本。我们的测试用例都在一段 HTML 中：

```html
<main>
<p>text of first p</p>
<p id="id-01">text of p#id-01</p>
<p id="id-02">text of p#id-02</p>
<p class="class-03">text of p.class-03</p>
<div>
  <p>text of div / p</p>
  <p id="id-04">text of div / p#id-04</p>
  <p class="class-05">text of div / p.class-05</p>
  <p class="class-06">should not be found</p>
</div>
<div id="id-07">
  <p>text of div#id-07 / p</p>
  <p class="class-06">text of div#id-07 / p.class-06</p>
</div>
</main>
```

```javascript
const main = () => {
  const doc = htmlparser2.parseDOM(HTML)[0]
  const tests = [
    ['p#id-01', 'text of first p'],
    ['p#id-01', 'text of p#id-01'],
    ['p#id-02', 'text of p#id-02'],
    ['p.class-03', 'text of p.class-03'],
    ['div p', 'text of div / p'],
    ['div p#id-04', 'text of div / p#id-04'],
    ['div p.class-05', 'text of div / p.class-05'],
    ['div#id-07 p', 'text of div#id-07 / p'],
    ['div#id-07 p.class-06', 'text of div#id-07 / p.class-06']
  ]
  tests.forEach(([selector, expected]) => {
    const node = select(doc, selector)
    const actual = getText(node)
    const result = (actual === expected) ? 'pass' : 'fail'
    console.log(`*${selector}*: *${result}*`)
  })
}
main()
```

```javascript
const getText = (node) => {
  if (!node) {
    return 'MISSING NODE'
  }
  if (!('children' in node)) {
    return 'MISSING CHILDREN'
  }
  if (node.children.length !== 1) {
    return 'WRONG NUMBER OF CHILDREN'
  }
  if (node.children[0].type !== 'text') {
    return 'NOT TEXT'
  }
  return node.children[0].data
}
```


当我们运行程序时，它会产生以下结果：

```
"p": pass
"p#id-01": pass
"p#id-02": pass
"p.class-03": pass
"div p": pass
"div#id-04 p": pass
"div p.class-05": pass
"div#id-07 p": pass
"div#id-07 p.class-06": pass
```

我们将在练习中使用 Mocha² 重写这些测试。

### 测试后构建

我们实际上在实现匹配查询选择器的代码之前就编写了测试用例，以给自己一个奋斗目标。这种做法被称为 **测试驱动开发**，或 TDD；虽然研究不支持它能让程序员更高效的说法 [Fucici2016; Fucici2017]，但我们发现它有助于在编写课程时防止 **范围蔓延**。

## 7.2 我们如何实现一个简单的正则表达式匹配器？

将正则表达式与文本匹配依赖于与将查询选择器与HTML页面中的节点匹配相同的递归策略。如果模式的第一个元素与当前位置匹配，我们检查模式的其余部分是否匹配剩余内容；否则，我们检查模式是否会在更后面匹配。我们的匹配器最初将仅处理表 7.2 中显示的五种情况。这些情况只是JavaScript提供的一个小子集，但正如Kernighan所写：“这是一个非常有用的类；就我日常使用正则表达式的经验而言，它轻松占据了所有实例的95%。”

| 含义 | 字符 |
|---|---|
| 任何字面字符 c | c |
| 任何单个字符 | . |
| 输入开头 | ^ |
| 输入结尾 | $ |
| 前一个字符的零个或多个 | * |

表 7.2：模式匹配情况。

用户调用的顶层函数处理模式开头处 ^ 匹配被搜索目标字符串开头的特殊情况。然后它尝试将模式与目标字符串的每个连续子串匹配，直到找到匹配或用完字符：

```
const match = (pattern, text) => {
// ^ at start of pattern matches start of text.
if (pattern[0] == '-') {
  return matchHere(pattern, 1, text, 0)
}

// Try all possible starting points for pattern.
// let iText = 0
do {
  if (matchHere(pattern, 0, text, iText)) {
    return true
  }
  iText += 1
} while (iText < text.length)

// Nothing worked.
return false
}
```

matchHere 执行匹配和递归：

```
const matchHere = (pattern, iPattern, text, iText) => {
  // There is no more pattern to match.
  if (iPattern === pattern.length) {
    return true
  }

  // '$' at end of pattern matches end of text.
  if ((pattern[iPattern] === '$') &&
      (pattern[iPattern] === '$') &&
      (iText === text.length)) {
    return true
  }

  // '*' following current character means match many.
  if ((pattern.length - iPattern > 1) &&
      (pattern[iPattern + 1] === '*')) {
    while ((iText < text.length) && (text[iText] === pattern[iPattern])) {
      iText += 1
    }
    return matchHere(pattern, iPattern + 2, text, iText)
  }

  // Match a single character.
  if ((pattern[iPattern] === '.') ||
      (pattern[iPattern] === text[iText])) {
    return matchHere(pattern, iPattern + 1, text, iText + 1)
  }

  // Nothing worked.
  return false
}
```

同样，我们使用测试用例和预期结果的表来测试它：

```
const main = () => {
  const tests = [
    ['a', 'a', true],
    ['b', 'a', false],
    ['a', 'ab', true],
    ['b', 'ab', true],
    ['ab', 'ab', true],
    ['ab', 'ba', false],
    ['-a', 'ab', true],
    ["'b'", "ab", false],
    ["a*", "ab", false],
    ["a$", "ba", true],
    ["a*", "", true],
    ["a*", "baac", true],
    ["a*b+c", "aac", true],
    ["ab*c", "abcc", true],
    ["ab*c", "abbc", true],
    ["ab*c", "abbc", false],
  ]
}
```

```
const testFor = (regexp, text, expected) => {
  const actual = match(regexp, text)
  const result = (actual === expected) ? 'pass' : 'fail'
  console.log(`${regexp} X ${text}: ${result}`)
}
```

```
"a*" X "a": pass
"b*" X "a": pass
"a*" X "ab": pass
"a*" X "aab": pass
"ab" X "ab": pass
"a*b" X "aab": pass
"=a*" X "ab": pass
"=b" X "ab": pass
"a$" X "ab": pass
"a$" X "ba": pass
"a*" X "ba": pass
"a*" X "": pass
"a*" X "baac": pass
"a*" X "": pass
"a*" X "baac": pass
"ab*c" X "ac": pass
"ab*c" X "abc": pass
"ab*c" X "abbc": pass
"ab*c" X "abbc": pass
"ab*c" X "abbc": pass
```

这个程序似乎可以工作，但它实际上包含一个我们将在练习中纠正的错误。（想想如果将模式 /a*b/ 与字符串 'aab' 匹配会发生什么。）我们的设计也难以扩展：处理像 /a(bc)*d/ 这样的模式中的括号将需要重大更改。我们需要探索不同的方法。

## 7.3 我们如何实现一个可扩展的匹配器？

与将所有代码塞进一个长函数中不同，我们可以将每种匹配实现为单独的函数。这样做使添加更多匹配器变得容易得多：我们只需定义一个函数，可以与我们已有的函数调用混合使用。

不过，与让这些函数立即执行匹配不同，我们将让每个函数返回一个知道如何将自身与某些文本匹配的对象。这样做允许我们一次构建复杂的匹配并多次重用。这是文本处理中的常见模式：我们可能希望将正则表达式应用到大量文件的每一行，因此回收匹配器将使我们的程序更高效。

每个匹配对象都有一个方法，以目标字符串和开始匹配的索引作为输入。其输出是继续匹配的索引或 undefined，表示匹配失败。然后我们可以组合这些对象来匹配复杂模式（图 7.3）。

![](img/ef0b32257c91306664f4afb70f15ec6f_100_0.png)

图 7.3：使用嵌套对象匹配正则表达式。

实现这一点的第一步是编写测试用例，这迫使我们定义将要支持的语法

```
import Alt from './regex-alt.js';
import Any from './regex-any.js';
import End from './regex-end.js';
import Lit from './regex-lit.js';
import Seq from './regex-seq.js';
import Start from './regex-start.js';

const main = () => {
  const tests = [
    ['a', 'a', true, Lit('a')],
    ['a', 'ab', false, Lit('b')],
    ['a', 'ab', true, Lit('a')],
    ['b', 'ab', true, Lit('b')],
    ['ab', 'ab', true, Seq(Lit('a'), Lit('b'))],
    ['ba', 'ab', false, Seq(Lit('b'), Lit('a'))],
    ['ab', 'ba', false, Lit('ab')],
    ['*a', 'ab', true, Seq(Start(), Lit('a'))],
    ['*b', 'ab', false, Seq(Start(), Lit('b'))],
    ['ab', 'ab', false, Seq(Lit('a'), End())],
    ['a*', 'ba', true, Seq(Alt(Lit('a'), End()))],
    ['a*', 'b', true, Any('a')],
    ['*a', 'bac', true, Any('a')],
    ['abc', 'ac', true, Seq(Lit('a'), Any('b'), Lit('c'))],
    ['abc', 'abc', true, Seq(Lit('a'), Any('b'), Lit('c'))],
    ['abc', 'abbc', true, Seq(Lit('a'), Any('b'), Lit('c'))],
    ['abc', 'abbc', false, Seq(Lit('a'), Any('b'), Lit('c'))],
    ['abcd', 'xbaby', true, Alt(Lit('ab'), Lit('cd'))],
    ['abcd', 'xbaby', true, Alt(Lit('ab'), Lit('cd'))],
    ['a(b|c)d', 'abady', true,
     Seq(Lit('a'), Alt(Lit('b'), Lit('c')), Lit('d'))],
    Seq(Lit('a'), Alt(Lit('b'), Lit('c')), Lit('d'))],
    ['a(b|c)d', 'abady', false,
     Seq(Lit('a'), Alt(Lit('b'), Lit('c')), Lit('c')), Lit('d'))]
  ];
  tests.forEach(([pattern, text, expected, matcher]) => {
    const actual = matcher.match(text);
    const result = (actual === expected) ? 'pass' : 'fail';
    console.log(`*${pattern}* X *${text}*: ${result}`)
  })
}
main()
```

接下来，我们定义一个所有匹配器都将继承的基类。这个类包含用户将调用的 match 方法，以便无论我们在模式顶层拥有什么类型的匹配器，都可以立即开始匹配。

```
class RegexBase {
  match(text) {
    for (let i = 0; i < text.length; i += 1) {
      if (this._match(text, i)) {
        return true
      }
    }
    return false
  }

  _match(text, start) {
    throw new Error('derived classes must override "_match"')
  }
}

export default RegexBase
```

基类还定义了一个 _match 方法（带前导下划线），其他类将用实际匹配代码填充它。此方法的基实现会抛出异常，以便如果我们忘记在派生类中提供 _match，我们的代码会以有意义的提示失败。

> ### 统一接口调用它们全部
>
> 我们的设计使用了 **多态**，字面意思是“具有多种形式”。如果一组对象都具有可以以相同方式调用的方法，那么这些对象可以互换使用：换句话说，程序可以使用它们而不需要知道它们究竟是什么。多态减少了程序不同部分之间的 **耦合**，从而使这些程序更容易演进。

我们现在可以为每个匹配类定义空版本，它们都说“没有此处匹配”，如下所示用于字面字符：

```
import RegexBase from './regex-base.js'

class RegexLit extends RegexBase {
  constructor (chars) {
    super()
    this.chars = chars
  }

  _match (text, start) {
    return undefined // FIX ME
  }
}

export default (chars) => new RegexLit(chars)
```

我们的测试现在可以运行，但大多数都失败了：“大多数”是因为我们预期有些测试不会匹配，所以测试运行器报告 true。

```
"a" X "a": fail
"b" X "a": pass
```


```
"a*" X "ab": fail
"b" X "ab": fail
"ab" X "ab": fail
"ba" X "ab": pass
"ab" X "ba": pass
"-a" X "ab": fail
"-" X "ab": pass
"a*" X "ab": pass
"ag" X "ab": pass
"a+" X "ab": fail
"a+" X "ba": fail
"a*" X "": pass
"a*" X "baac": fail
"ab+c" X "aac": fail
"ab+c" X "abc": fail
"ab+c" X "abbc": pass
"ab+cd" X "abcy": fail
"ab|cd" X "abcd": fail
"a(b|c)d" X "abady": fail
"a(b|c)d" X "xbady": pass
```

这段输出告诉我们还剩下多少工作要做：当所有这些测试都通过时，我们就完成了。

让我们先实现一个字面量字符串匹配器：

```
import RegexBase from './regex-base.js'

class RegexLit extends RegexBase {
  constructor (chars) {
    super()
    this.chars = chars
  }

  _match (text, start) {
    const nextIndex = start + this.chars.length
    if (nextIndex > text.length) {
      return undefined
    }
    if (text.slice(start, nextIndex) !== this.chars) {
      return undefined
    }
    return nextIndex
  }
}

export default (chars) => new RegexLit(chars)
```

现在有些测试通过了，其他测试仍然按预期失败：

```
"a*" X "a": pass
"b" X "a": pass
"a" X "ab": pass
"b" X "ab": pass
"ab" X "ab": pass
"ba" X "ab": fail
"ab" X "ba": pass
"-a" X "ba": pass
"-a" X "ab": fail
"-b" X "ab": pass
"a+" X "ab": pass
"a+" X "ba": fail
"a*" X "": fail
"a*" X "baac": fail
```

## 

![](img/ef0b32257c91306664f4afb70f15ec6f_103_0.png)

图 7.4：过度贪婪匹配为什么行不通。

![](img/ef0b32257c91306664f4afb70f15ec6f_103_1.png)

图 7.5：使用 `rest` 匹配模式的其余部分。

```
"ab*<c" X "ac": fail
"ab*<c" X "abc": fail
"ab*+c" X "abbc": fail
"ab*+c" X "abbc": pass
"ab|cd" X "xaby": fail
"ab|cd" X "acdc": fail
"a(b|c)d" X "abydy": fail
"a(b|c)d" X "abydy": pass
"a(b|c)d" X "xbaby": pass
```

接下来我们将处理 RegexSeq，以便可以组合其他匹配器。这就是为什么我们有针对 Seq(Lit('a'), Lit('b')) 和 Lit('ab') 的测试：所有子匹配器都必须按顺序匹配，中间不能有间隙。

但等等：假设我们有模式 /a*ab/。它本应匹配文本 "ab"，但会匹配吗？* 是贪婪的：它会尽可能多地匹配（这也称为急切匹配）。结果，/a*/ 会匹配开头的 "a"，留给字面量 /a/ 匹配的内容就没有了（图 7.4）。当这种情况发生时，我们当前的实现没有提供一种方法来尝试其他可能的匹配。

让我们重新思考设计，让每个匹配器接受自己的参数和一个包含其余匹配器的 rest 参数（图 7.5）。（我们将在创建函数中提供 null 的默认值，这样就不必反复输入 null 了。）每个匹配器将尝试其每种可能性，然后查看其余部分是否也能匹配。这种设计意味着我们可以摆脱 RegexSeq，但确实使我们的测试稍微难以阅读一些：

```
import Alt from './regex-alt.js';
import Any from './regex-any.js';
import End from './regex-end.js';
import Lit from './regex-lit.js';
import Start from './regex-start.js';

const main = () => {
  const tests = [
    ['a', 'a', true, Lit('a')],
    ['b', 'a', false, Lit('b')],
    ['a', 'ab', true, Lit('a')],
    ['b', 'ab', true, Lit('b')],
    ['ab', 'ab', true, Lit('a'), Lit('b')],
    ['ba', 'ab', false, Lit('b'), Lit('a')],
    ['ab', 'ba', false, Lit('ab')],
    ['a', 'ab', true, Start(Lit('a'))],
    ['b', 'ab', false, Start(Lit('b'))],
    ['a$', 'ab', false, Lit('a', End())],
    ['a$', 'ba', true, Lit('a', End())],
    ['a*', 'a', true, Any(Lit('a'))],
    ['a*', 'baa', true, Any(Lit('a'))],
    ['abc*', 'abcccc', true, Any(Lit('b'), Lit('c'))],
    ['abc*', 'abc', true, Lit('a', Any(Lit('b'), Lit('c')))],
    ['abc*', 'abbcc', true, Lit('a', Any(Lit('b'), Lit('c')))],
    ['abc*', 'abbc', false, Lit('a', Any(Lit('b'), Lit('c')))],
    ['ab|cd', 'xaby', true, Alt(Lit('ab'), Lit('cd'))],
    ['ab|cd', 'xacd', true, Alt(Lit('ab'), Lit('cd'))],
    ['ab(b|cd)', 'xabby', true, Alt(Lit('a'), Alt(Lit('b'), Lit('c')), Lit('d'))],
    ['a(b|c)d', 'xabd', true, Alt(Lit('a'), Alt(Lit('b'), Lit('c')), Lit('d')))]
  ]

  tests.forEach(({pattern, text, expected, matcher}) => {
    const actual = matcher.match(text)
    const result = (actual === expected) ? 'pass' : 'fail'
    console.log(`"${pattern}" X "${text}": ${result}`)
  })
}

main()
```

以下是匹配字面量表达式的工作原理：

```
import RegexBase from './regex-base.js';

class RegexLit extends RegexBase {
  constructor (chars, rest) {
    super(rest)
    this.chars = chars
  }

  _match (text, start) {
    const nextIndex = start + this.chars.length
    if (nextIndex > text.length) {
      return undefined
    }
    if (text.slice(start, nextIndex) !== this.chars) {
      return undefined
    }
    if (this.rest == null) {
      return nextIndex
    }
    return this.rest._match(text, nextIndex)
  }
}

export default (chars, rest = null) => new RegexLit(chars, rest)
```

`_match` 方法检查模式是否从当前位置开始匹配目标文本的全部内容。如果是，它会检查整体模式的其余部分是否匹配剩余内容。匹配起始 `//` 和结束 `$/` 锚点同样简单：

```
import RegexBase from './regex-base.js';

class RegexStart extends RegexBase {
  _match (text, start) {
    if (start !== 0) {
      return undefined
    }

    if (this.rest === null) {
      return 0
    }
    return this.rest._match(text, start)
  }
}

export default (rest = null) => new RegexStart(rest)
```

```
import RegexBase from './regex-base.js';

class RegexEnd extends RegexBase {
  _match (text, start) {
    if (start !== text.length) {
      return undefined
    }

    if (this.rest === null) {
      return text.length
    }
    return this.rest._match(text, start)
  }
}

export default (rest = null) => new RegexEnd(rest)
```

匹配“或”的方式是先尝试第一个模式及其余部分，如果失败，则尝试第二个模式及其余部分：

```
import RegexBase from './regex-base.js';

class RegexAlt extends RegexBase {
  constructor (left, right, rest) {
    super(rest)
    this.left = left
    this.right = right
  }

  _match (text, start) {
    for (const pat of [this.left, this.right]) {
      const afterPat = pat._match(text, start)
      if (afterPat !== undefined) {
        if (this.rest === null) {
          return afterPat
        }
        const afterRest = this.rest._match(text, afterPat)
        if (afterRest !== undefined) {
          return afterRest
        }
      }
    }
    return undefined
  }
}
```

```
const create = (left, right, rest = null) => {
    return new RegexAlt(left, right, rest)
}

export default create
```

要匹配重复，我们先算出可能剩余的最大匹配次数，然后倒计时直到某次成功。（我们从最大值开始，因为匹配应该是贪婪的。）每个非空重复至少匹配一个字符，因此剩余字符的数量就是值得尝试的最大匹配次数。

```
import RegexBase from './regex-base.js'

class RegexAny extends RegexBase {
 constructor(child, rest) {
   super(rest)
   this.child = child
 }

 _match (text, start) {
   const maxPossible = text.length - start
   for (let num = maxPossible; num >= 0; num -= 1) {
     const afterMany = this._matchMany(text, start, num)
     if (afterMany !== undefined) {
       return afterMany
     }
   }
   return undefined
 }

 _matchMany (text, start, num) {
   for (let i = 0; i < num; i += 1) {
     start = this.child._match(text, start)
     if (start === undefined) {
       return undefined
     }
   }

   if (this.rest !== null) {
     return this.rest._match(text, start)
   }
   return start
 }
}

const create = (child, rest = null) => {
  return new RegexAny(child, rest)
}

export default create
```

有了这些类，我们的测试全部通过了：

```
"a" X "a": pass
"b" X "a": pass
"a" X "ab": pass
"b" X "ab": pass
"ab" X "ab": pass
"ba" X "ab": pass
"ab" X "ba": pass
"a" X "ab": pass
"-a" X "ab": pass
```



"--b" X "ab": pass
"a*" X "ab": pass
"a?" X "ba": pass
"a*" X "": pass
"a*" X "baac": pass
"ab+c" X "ac": pass
"ab+c" X "abc": pass
"ab+c" X "abbc": pass
"ab*c" X "abc": pass
"ab*c" X "ac": pass
"ab.cd" X "abcd": pass
"a(b|c)d" X "xabdy": pass
"a(b|c)d" X "xabady": pass

这个设计最重要的地方在于其可扩展性：如果我们想要添加其他类型的匹配，只需增加更多类即可。这种可扩展性源于缺乏集中式决策，而这又源于我们使用多态和职责链设计模式。每个组件完成自己的部分，并请求其他组件处理剩余工作；只要每个组件接受相同的输入，我们就可以随意组合它们。

> **开闭原则**
> 
> 开闭原则指出，软件应对扩展开放，对修改关闭，即可以在不重写现有代码的前提下扩展功能。如第 3 章所述，这允许旧代码使用新代码，但前提是我们的设计允许人们想要进行的那种扩展。由于我们无法预料一切，因此在最初尝试扩展设计时，修改一两三次是正常的。换个角度看，我们构建的事物在使用和改进过程中会学会更好地完成工作 [Brand1995]。

## 7.4 练习

### 一次拆分

修改查询选择器代码，使类似 div#id 和 div.class 的选择器只被拆分一次，而不是每次调用 matchHere 时都重新拆分。

### 查找并修复错误

第一个正则表达式匹配器包含一个错误：模式 'a*b' 应该匹配字符串 'aab' 但没有匹配。找出失败原因并修复它。

### 单元测试

重写选择器和正则表达式的测试，以使用 Mocha。

### 使用查询选择器查找所有匹配项

修改查询选择器，使其返回所有匹配项，而不仅仅是第一个。

### 基于属性选择

修改查询选择器以处理 [attribute="value"] 选择器，以便（例如）div[align=center] 返回所有 align 属性值为 "center" 的 div 元素。

### 子选择器

表达式 parent > child 选择所有类型为 child 且是类型为 parent 的节点的直接子节点——例如，div > p 选择所有是 div 元素直接子节点的段落。修改 simple-selectors.js 以处理这种匹配。

### 使用正则表达式查找所有匹配项

修改正则表达式匹配器，使其返回所有匹配项，而不仅仅是第一个。

### 使用正则表达式匹配一个或多个

扩展正则表达式匹配器以支持 +，表示“一个或多个”。

### 匹配字符集

添加一个新的正则表达式匹配类，用于匹配集合中的任何字符，以便 Charset('aeiou') 匹配任何小写元音。

### 使重复更高效

重写 RegexpAny，使其不重复重新匹配文本。

### 惰性匹配

到目前为止我们看到的正则表达式都是贪婪的：它们会尽可能多、尽可能早地匹配。另一种选择是惰性匹配，即表达式只匹配所需的最少内容。例如，给定字符串 "aab"，使用表达式 /ab*/ 的匹配器会匹配两个字母（因为 /b*/ 在有 'b' 时会匹配一个 'b'），但惰性匹配只会匹配第一个字母（因为 /b*/ 可以匹配零个字母）。为 * 运算符实现惰性匹配。

### 可选匹配

? 运算符表示“可选”，因此 /a?/ 匹配零个或一个字母 'a'。实现此运算符。

# 解析表达式

定义的术语：有限状态机、字面量、解析器、优先级、标记、图灵机、格式良好、YAML

在第 7 章中，我们通过构建对象来创建正则表达式。像我们为 HTML 选择器所做的那样，将它们写成字符串可以节省大量输入，但如果要这样做，我们需要某种东西将这些字符串转换为所需的对象。换句话说，我们需要编写一个解析器。

| 含义 | 字符 |
|---|---|
| 任何字面字符 c | c |
| 输入开头 | ^ |
| 输入结尾 | $ |
| 前一项的零次或多次 | * |
| 或 | \| |
| 分组 | (...) |

表 8.1：正则表达式语法。

表 8.1 显示了我们将要处理的语法。完成后，我们应该能够将 /^([a|b])*$z$/ 解析为“文本开头”、“任意数量的 ‘a’、‘b’ 或 ‘$’”、“单个 ‘z’”和“文本结尾”。（我们在斜杠内编写正则表达式，以将其与字符串区分开。）为保持简单，我们将创建一个对象树（图 8.1），而不是第 7 章中的正则表达式类的实例；练习将处理后者。

> 请不要编写解析器
> 
> 对人们来说易于阅读的语言通常对计算机来说难以理解，反之亦然，因此我们需要解析器将人类友好的表示法转换为计算机友好的表示。然而，世界不需要更多文件格式；如果您需要配置文件或查找表，请使用 CSV、JSON、YAML 或其他已有缩写的格式，而不是自行发明一种格式。

![](img/ef0b32257c91306664f4afb70f15ec6f_109_0.png)

图 8.1：将正则表达式解析结果表示为树。

## 8.1 我们如何将文本分解为标记？

标记是文本的一个原子，例如构成数字的数字或构成变量名的字母。在我们的语法中，标记是特殊字符 *、|、(、)、~ 和 $，以及任何一个或多个其他字符的序列（这些序列算作一个多字母标记）。这种分类指导了解析器的设计。

- 如果字符是特殊字符，则为其创建一个标记。
- 如果它是字面量，则将其与当前字面量合并（如果存在），或开始一个新字面量。
- 由于 ~ 和 $ 根据位置既可以是特殊字符也可以是普通字符，因此我们必须根据它们出现的位置，将它们视为单独的标记或字面量的一部分。

我们可以将这些规则几乎直接翻译成代码，以创建一个对象列表，其键为 kind 和 loc（location 的缩写），并带有用于字面量值的额外键 value：

```javascript
const SIMPLE = {
 '*': 'Any',
 '|': 'Alt',
 '(': 'GroupStart',
 ')': 'GroupEnd'
}

const tokenize = (text) => {
 const result = []
 for (let i = 0; i < text.length; i += 1) {
   const c = text[i]
   if (c in SIMPLE) {
     result.push({ kind: SIMPLE[c], loc: i })
   } else if (c === '~') {
     if (i === 0) {
       result.push({ kind: 'Start', loc: i })
     } else {
       combineOrPush(result, c, i)
     }
   } else if (c === '$') {
     if (i === (text.length - 1)) {
       result.push({ kind: 'End', loc: i })
     } else {
       combineOrPush(result, c, i)
     }
   } else {
     combineOrPush(result, c, i)
   }
 }

 return result
}

export default tokenize
```

辅助函数 combineOrPush 正是说到做到。如果列表中最近添加的项不是字面量，则新字符成为一个新标记；否则，我们将新字符追加到正在构建的字面量中：

```javascript
const combineOrPush = (soFar, character, location) => {
  const topIndex = soFar.length - 1
  if (soFar.length === 0 || (soFar[topIndex].kind !== 'Lit')) {
    soFar.push({ kind: 'Lit', value: character, loc: location })
  } else {
    soFar[topIndex].value += character
  }
}
```

我们可以用一个三行的测试程序来试一下：

```javascript
import tokenize from './tokenizer-collapse.js'

const test = "a*b"
const result = tokenize(test)
console.log(JSON.stringify(result, null, 2))
```

```json
[
  {
    "kind": "Start",
    "loc": 0
  },
  {
    "kind": "Lit",
    "value": "a",
    "loc": 1
  },
  {
    "kind": "Lit",
    "value": "*",
    "loc": 2
  },
  {
    "kind": "Lit",
    "value": "b",
    "loc": 3
  },
  {
    "kind": "Any",
    "loc": 4
  }
]
```

这个简单的分词器可读、高效，但也是错误的。问题在于表达式 /ab*/ 表示“一个 a 后跟零个或多个 b”。然而，如果我们在读取时将 a 和 b 合并，就会得到“零个或多个 ‘ab’ 的重复”。（如果你没有发现这个问题，不要难过：我们在实现下一步之前也没有注意到这个问题！）

解决方案是在此阶段将每个常规字符视为其自身的字面量，然后稍后再合并。这样做还可以消除处理 ~ 和 $ 的嵌套 if：

```javascript
const SIMPLE = {
  '*': 'Any',
  '|': 'Alt',
  '(': 'GroupStart',
  ')': 'GroupEnd'
}
```

```javascript
const tokenize = (text) => {
  const result = []
```





for (let i = 0; i < text.length; i += 1) {
    const c = text[i]
    if (c in SIMPLE) {
        result.push({ kind: SIMPLE[c], loc: i })
    } else if (c === '*' && (i === 0)) {
        result.push({ kind: 'Start', loc: i })
    } else if (c === '$' && (i === text.length - 1)) {
        result.push({ kind: 'End', loc: i })
    } else if (c === '(') {
        result.push({ kind: '(', loc: i })
    } else {
        result.push({ kind: 'Lit', loc: i, value: c })
    }
}

return result
}

export default tokenize

软件在经过测试之前并未完成，因此让我们为我们的分词器构建一些 Mocha¹ 测试。下面的清单展示了其中几个测试，以及完整测试集的输出：

```
import assert from 'assert'

import tokenize from './tokenizer.js'

describe('tokenizes correctly', async () => {
    it('tokenizes a single character', () => {
        assert.deepStrictEqual(tokenize('a'), [
            { kind: 'Lit', value: 'a', loc: 0 }
        ])
    })

    it('tokenizes a sequence of characters', () => {
        assert.deepStrictEqual(tokenize('ab'), [
            { kind: 'Lit', value: 'a', loc: 0 },
            { kind: 'Lit', value: 'b', loc: 1 }
        ])
    })

    it('tokenizes start anchor alone', () => {
        assert.deepStrictEqual(tokenize('^'), [
            { kind: 'Start', loc: 0 }
        ])
    })

    it('tokenizes start anchor followed by characters', () => {
        assert.deepStrictEqual(tokenize('a'), [
            { kind: 'Start', loc: 0 },
            { kind: 'Lit', value: 'a', loc: 1 }
        ])
    })

    it('tokenizes a complex expression', () => {
        assert.deepStrictEqual(tokenize('**a(bcd|e)*f$gh$'), [
            { kind: 'Lit', loc: 0, value: 'a' },
            { kind: 'Any', loc: 2 },
            { kind: 'GroupStart', loc: 3 },
            { kind: 'Lit', loc: 4, value: 'b' },
            { kind: 'Lit', loc: 5, value: 'c' },
            { kind: 'Lit', loc: 6, value: 'd' },
            { kind: 'Alt', loc: 7 },
            { kind: 'Lit', loc: 8, value: 'e' },
            { kind: 'Lit', loc: 9, value: "'" },
            { kind: 'GroupEnd', loc: 10 },
            { kind: 'Any', loc: 11 },
            { kind: 'Lit', loc: 12, value: 'f' },
            { kind: 'Lit', loc: 13, value: 'g' },
            { kind: 'Lit', loc: 14, value: 'g' },
            { kind: 'Lit', loc: 15, value: 'h' },
            { kind: 'End', loc: 16 }
        ])
    })
})
```

```
> stjs@0.1.0 test /w/stjs
> mocha *./test/test-*.js -g "tokenizes correctly"

tokenizes correctly
✔ tokenizes a single character
✔ tokenizes a sequence of characters
✔ tokenizes start anchor alone
✔ tokenizes start anchor followed by characters
✔ tokenizes circumflex not at start
✔ tokenizes start anchor alone
✔ tokenizes end anchor preceded by characters
✔ tokenizes dollar sign not at end
✔ tokenizes repetition alone
✔ tokenizes repetition after string
✔ tokenizes repetition at end of string
✔ tokenizes alternation alone
✔ tokenizes alternation in string
✔ tokenizes alternation at start of string
✔ tokenizes the start of a group alone
✔ tokenizes the start of a group in a string
✔ tokenizes the end of a group alone
✔ tokenizes the end of a group at the end of a string
✔ tokenizes a complex expression

19 passing (12ms)
```

## 8.2 如何将令牌列表转换为树？

我们现在有一个令牌列表，但需要一棵树来捕获括号引入的嵌套以及 * 如何应用于其前面的内容。让我们追踪几个案例，以了解如何构建这棵树：

- 1. 如果正则表达式是 /a/，我们为字母 a 创建一个 Lit 令牌（“create”意味着“追加到输出列表”）。
- 2. 如果正则表达式是 /a*/ 呢？我们首先为 a 创建一个 Lit 令牌并将其追加到输出列表。当我们看到 * 时，将该 Lit 令牌从输出列表的尾部移除，并用一个将该 Lit 令牌作为子节点的 Any 令牌替换它。

- 3. 我们的下一个思想实验是 /(ab)/。当我们看到 ( 时，不知道组会有多长，因此将括号作为标记放入输出。然后我们为 a 和 b 添加 Lit 令牌，直到看到 )，此时我们从输出列表末尾拉取令牌，直到回到 ( 标记。找到它后，我们将暂时收集的所有内容放入一个 Group 令牌，并将其追加到输出列表。此算法会自动处理 /(a)/ 和 /(a(b)c)/。

- 4. /a|b/ 怎么办？我们为 a 追加一个 Lit 令牌，得到 | —— 然后我们就卡住了，因为我们还没有完成构建 Alt 所需的下一个令牌。

解决此问题的一种方法是，每次追加新令牌时检查栈顶的内容是否正在等待组合。然而，这种方法不能正确处理 /a|b*/。该模式本应表示“一个 a 或任意数量的 b”，但检查并组合策略会将其变成 /(ab)*/ 的等价形式。

更好的（即正确的）解决方案是将一些未完成的令牌留在输出中，稍后再压缩它们（图 8.2）。如果我们的输入是模式 /a|b/，我们可以：

- 1. 为 a 追加一个 Lit 令牌。
- 2. 当我们看到 | 时，将该 Lit 令牌设为 Alt 的左子节点，并追加它，而不填充右子节点。
- 3. 为 b 追加一个 Lit 令牌。
- 4. 处理完所有令牌后，查找未完成的 Alt 令牌，并将其后面的内容设为其右子节点。

同样，这会自动处理 /(ab)|c*(de)/ 等模式。

是时候将这些想法转化为代码了。我们解析器的主要结构如下：

```
import assert from 'assert'
import tokenize from './tokenizer.js'
const parse = (text) => {
  const result = []
  const allTokens = tokenize(text)
  for (let i = 0; i < allTokens.length; i += 1) {
    const token = allTokens[i]
    const last = i === allTokens.length - 1
    handle(result, token, last)
  }
  return compress(result)
}
export default parse
```

我们逐个处理令牌（附带一些断言，以检查模式是否格式正确）：

```
const handle = (result, token, last) => {
  if (token.kind === 'Lit') {
    result.push(token)
  } else if (token.kind === 'Start') {
```

![](img/ef0b32257c91306664f4afb70f15ec6f_115_0.png)

图 8.2：解析正则表达式时组合令牌的机制。

```
assert(result.length === 0,
    'Should not have start token after other tokens')
    result.push(token)
} else if (token.kind === 'End') {
    assert(last,
    'Should not have end token before other tokens')
    result.push(token)
} else if (token.kind === 'GroupStart') {
    result.push(token)
} else if (token.kind === 'GroupEnd') {
    result.push(groupEnd(result, token))
} else if (token.kind === 'Any') {
    assert(result.length > 0,
    'No operand for "*" (location ${token.loc})')
    result.push(token)
} else if (token.kind === 'Alt') {
    assert(result.length > 0,
    'No operand for "*" (location ${token.loc})')
    token.left = result.pop()
    token.right = null
    result.push(token)
} else {
    assert(false, 'UNIMPLEMENTED')
}
}
```

当我们找到标记组结束的 ) 时，我们从输出列表末尾获取项目，直到找到匹配的开始，并使用它们来创建一个组：

```
const groupEnd = (result, token) => {
    const group = {
        kind: 'Group',
        loc: null,
        end: token.loc,
        children: []
    }
    while (true) {
        assert(result.length > 0,
          `Unmatched end parenthesis (location ${token.loc})`)
        const child = result.pop()
        if (child.kind === 'GroupStart') {
          group.loc = child.loc
          break
        }
        group.children.unshift(child)
    }
    return group
}
```

最后，处理完输入后，我们最后一次遍历输出列表，以填充 Alt 的右侧：

```
const compress = (raw) => {
  const cooked = []
  while (raw.length > 0) {
    const token = raw.pop()
    if (token.kind === 'Alt') {
      assert(cooked.length > 0,
        `No right operand for alt (location ${token.loc})`)
      token.right = cooked.shift()
    }
    cooked.unshift(token)
  }
  return cooked
}
```

同样，在测试之前，它还未完成：

```
import assert from 'assert'

import parse from '../parser.js'

describe('parses correctly', async () => {
  it('parses the empty string', () => {
    assert.deepStrictEqual(parse(''), [])
  })

  it('parses a single literal', () => {
    assert.deepStrictEqual(parse('a'), [
      { kind: 'Lit', loc: 0, value: 'a' }
    ])
  })

  it('parses multiple literals', () => {
    assert.deepStrictEqual(parse('ab'), [
      { kind: 'Lit', loc: 0, value: 'a' },
      { kind: 'Lit', loc: 1, value: 'b' }
    ])
  })

  it('parses alt of groups', () => {
    assert.deepStrictEqual(parse('a(bc)', [
```



```
{
 kind: 'Alt',
 loc: 1,
 left: { kind: 'Lit', loc: 0, value: 'a' },
 right: {
 kind: 'Group',
 loc: 2,
 end: 5,
 children: [
 { kind: 'Lit', loc: 3, value: 'b' },
 { kind: 'Lit', loc: 4, value: 'c' }
 ]
 }
})
})
```

```
> stjs@0.1.0 test /u/stjs
> mocha #/test/test-*.js --grep "parses correctly"

parses correctly
✓ parses the empty string
✓ parses a single literal
✓ parses multiple literals
✓ parses start anchors
✓ handles circumflex not at start
✓ parses end anchors
✓ parses circumflex not at start
✓ parses empty groups
✓ parses groups containing characters
✓ parses groups containing characters
✓ parses any
✓ parses any of group
✓ parses alt
✓ parses alt of any
✓ parses alt of groups

15 passing (11ms)
```

虽然我们的最终解析器不足90行代码，但它在做很多复杂的事情。不过，与JSON和YAML等解析器相比，它仍然非常简单。如果我们有更多具有不同**优先级**的运算符，我们应该切换到调度场算法²，如果我们需要处理像JavaScript这样的语言，我们应该探索ANTLR³等工具，它可以根据要解析的语言描述自动生成解析器。不过，正如我们开头所说，如果我们的设计要求我们编写解析器，我们应该尝试提出更好的设计。CSV、JSON、YAML和其他格式都有其怪癖⁴，但至少它们在各处以相同的方式损坏。

![](img/ef0b32257c91306664f4afb70f15ec6f_118_0.png)

图 8.3：与正则表达式等价的有限状态机。

### 计算的极限

计算机科学中最重要的理论结果之一是，每种形式语言都对应一种抽象机器，反之亦然，并且有些语言（或机器）比其他语言更强大或更弱。例如，每个正则表达式都对应一个**有限状态机**（FSM），如图8.3所示。尽管有限状态机功能强大，但它们无法匹配嵌套括号或HTML标签等内容，试图这样做是一种罪过。如果向系统添加一个栈，你可以处理更丰富的语言集，如果添加两个栈，你就拥有了等价于**图灵机**的东西，它可以执行任何可想象的计算。[Conery2021]为自学开发者介绍了这一想法和其他想法。

## 8.3 练习

### 创建对象

修改解析器以返回从RegexBase派生的类的实例。

### 转义字符

修改解析器以处理转义字符，例如，将\*解释为“字面星号”，将\\解释为“字面反斜杠”。

### 惰性匹配

修改解析器，使*?被解释为一个单一标记，表示“惰性匹配零次或多次”。

### 字符集

修改解析器，使像[xyz]这样的表达式被解释为“匹配字符x、y或z中的任意一个”。

### 后向引用

修改分词器，使其识别\1、\2等，表示“后向引用”。数字可以包含任意数量的数字。

### 命名组

- 1. 修改分词器以识别命名组。例如，命名组/(?<triple>aaa)/将创建一个名为triple的命名组，它匹配恰好三个连续出现的‘a’。
- 2. 为修改后的分词器编写Mocha测试。它能处理嵌套命名组吗？

### 对象流

编写一个解析器，将由空行分隔的键值对文件转换为对象。例如，如果输入是：

```
left: "left value"
first: 1

middle: "middle value"
second: 2

right: "right value"
third: 3
```

那么输出将是：

```
[
  {left: "left value", first: 1},
  {middle: "middle value", second: 2},
  {right: "right value", third: 3}
]
```

键始终是大写和小写字符；值可以是带双引号的字符串或未加引号的数字。

### HTML分词

- 1. 编写一个HTML子集的分词器，该子集包括：
  - 不带属性的开始标签，例如<div>和<p>
  - 结束标签，例如</p>和</div>
  - 标签之间不包含‘<’或‘>’字符的纯文本
- 2. 修改分词器以处理开始标签中的key="value"属性。
- 3. 为你的分词器编写Mocha测试。

### 调度场算法

- 1. 使用调度场算法6来实现一个简单算术子集的分词器，该子集包括：
  - 单字母变量名
  - 单数字数字
  - +、*和^运算符，其中+的优先级最低，^的优先级最高

6 https://en.wikipedia.org/wiki/Shunting-yard_algorithm

- 2. 为你的分词器编写Mocha测试。

### 错误处理

- 1. 正则表达式分词器如何处理包含未匹配的左括号的表达式，例如/a(b/？包含未匹配的右括号的表达式（如/ab)/）呢？
- 2. 修改它，使其生成更有用的错误消息。

# 页面模板

**定义的术语：** 裸对象，动态作用域，环境，词法作用域，栈帧，静态站点生成器，访问者模式

每个程序都需要文档才能可用，而放置文档的最佳位置是网页。手动编写和更新页面既耗时又容易出错，特别是当许多部分相同时，因此大多数文档网站使用某种**静态站点生成器**来从模板创建网页。

每个静态站点生成器的核心都是页面模板系统。在过去三十年里，每种流行编程语言中都编写了成千上万个这样的系统（还有一种语言，PHP¹，就是为此目的而创建的）。这些系统大多使用三种设计之一（图9.1）：

- 1. 使用某种标记将JavaScript等语言中的命令与HTML或Markdown混合，以指示哪些部分是命令，哪些部分应按原样处理。EJS²采用了这种方法，我们用它来编写这些课程。
- 2. 创建一种带有自己命令的微型语言，如Jekyll³（由GitHub Pages⁴使用）。微型语言很有吸引力，因为它们比通用语言更小、更安全，但经验表明，它们最终会增长出通用语言的大部分功能。同样，必须使用某种标记来显示页面的哪些部分是代码，哪些部分是普通文本。
- 3. 在HTML中将指令放在特殊命名的属性中。这种方法最不受欢迎，但由于页面是有效的HTML，它消除了对特殊解析器的需求。

在本章中，我们将使用第三种策略构建一个简单的页面模板系统。我们将通过解析HTML并遍历DOM来查找带有特殊属性的节点，独立处理每个页面。我们的程序将执行这些节点中的指令，以执行等效于循环和if/else语句的操作；其他节点将按原样复制以创建文本。

![](img/ef0b32257c91306664f4afb70f15ec6f_121_0.png)

图9.1：实现页面模板的三种不同方式。

## 9.1 我们的系统会是什么样子？

让我们先决定“完成”是什么样子。假设我们想将字符串数组转换为HTML列表。我们的页面将如下所示：

```
<html>
<body>
<p>Expect three items</p>
<ul z-loop="item:names">
<li><span z-var="item"></span></li>
</ul>
</body>
</html>
```

z-loop属性告诉工具重复该节点的内容；循环变量和正在遍历的集合由冒号分隔。z-var属性告诉工具用变量的值填充该节点。

当我们的工具处理此页面时，输出将是标准HTML，没有任何关于它是如何创建的痕迹：

```
<html>
<body style="font-size: 200%; margin-left: 0.5em">
<p>Expect three items</p>
<ul>
<li><span>Johnson</span></li>
<li><span>Vaughan</span></li>
<li><span>Jackson</span></li>
</ul>
</body>
</html>
```

### 人类可读 vs. 机器可读

引言中提到，页面模板的微型语言很快就会开始积累额外功能。我们已经通过将循环变量和循环目标放在单个属性中并拆分该属性来提取它们，开始走上这条路。这样做使循环对人们来说易于输入，但向标准HTML处理工具隐藏了重要信息。它们无法知道这些特定元素的这个特定属性包含多个值，或者应该通过在冒号处拆分字符串来提取这些值。我们可以要求人们使用两个属性，例如：

```
<ul z-loop="names" z-loop-var="item">
```

但我们决定在输入最少化的方向上犯错。并且请注意，严格来说，我们应该将属性命名为data-something而不是z-something，以符合HTML5规范，但在我们完成模板处理时，不应该留下任何z-属性来混淆浏览器。





下一步是定义填充模板的 API。我们的工具需要模板本身、写入输出的位置，以及用于展开的一些变量。这些变量可能来自配置文件、文件本身中的 YAML 头部，或者两者的混合；目前，我们将它们作为对象传递给展开函数。

```
const variables = {
  names: [ 'Johnson', 'Vaughan', 'Jackson' ]
}
const dom = readHtml('template.html')
const expander = new Expander(dom, variables)
expander.walk()
console.log(expander.result)
```

## 9.2 我们如何跟踪值？

说到变量，我们需要一种方法来跟踪它们的当前值；我们说“当前”是因为循环变量的值每次循环迭代时都会改变。我们还需要维护多组变量，以便循环内部使用的变量不会与循环外部的变量冲突。（我们实际上并不“需要”这样做——我们可以只有一组全局变量——但经验告诉我们，如果所有变量都是全局的，那么我们的所有程序都会充满错误。）

管理变量的标准方法是创建一个查找表栈。每个栈帧是一个带有名称和值的对象；当我们需要查找变量时，我们按顺序查看栈帧，以找到该变量的最顶层定义。

> **作用域规则**
> 
> 在程序运行时逐帧搜索栈称为**动态作用域**，因为我们在程序运行时查找变量。相比之下，大多数编程语言使用**词法作用域**，它根据程序文本的结构来确定变量名称指代什么。

运行程序中的值有时被称为**环境**，因此我们将处理栈的类命名为 `Env`。它的方法允许我们压入和弹出新的栈帧，并按名称查找变量；如果找不到变量，`Env.find` 返回 `undefined` 而不是抛出异常（图 9.2）。

![](img/ef0b32257c91306664f4afb70f15ec6f_124_0.png)

图 9.2：使用栈来管理变量。

```
class Env {
  constructor (initial) {
    this.stack = []
    this.push(Object.assign({}, initial))
  }
  push (frame) {
    this.stack.push(frame)
  }
  pop () {
    this.stack.pop()
  }
  find (name) {
    for (let i = this.stack.length - 1; i >= 0; i--) {
      if (name in this.stack[i]) {
        return this.stack[i][name]
      }
    }
    return undefined
  }
  toString () {
    return JSON.stringify(this.stack)
  }
}
export default Env
```

## 9.3 我们如何处理节点？

HTML 页面具有嵌套结构，因此我们将使用**访问者**设计模式来处理它们。Visitor 的构造函数将 DOM 树的根节点作为参数并保存它。当我们不带值调用 `Visitor.walk` 时，它将从保存的根节点开始递归；如果 `.walk` 被给定一个值（如在递归调用期间），则使用该值。

![](img/ef0b32257c91306664f4afb70f15ec6f_125_0.png)

图 9.3：使用访问者模式来评估页面模板。

```
import assert from 'assert'
class Visitor {
  constructor (root) {
    this.root = root
  }
  walk (node = null) {
    if (node === null) {
      node = this.root
    }
    if (this.open(node)) {
      node.children.forEach(child => {
        this.walk(child)
      })
    }
    this.close(node)
  }

  open (node) {
    assert(false,
      'Must implement "open"')
  }

  close (node) {
    assert(false,
      'Must implement "close"')
  }
}
export default Visitor
```

Visitor 定义了两个名为 open 和 close 的方法，分别在我们首次到达节点和处理完节点时调用（图 9.3 中展示了 p 节点的情况）。这些方法的默认实现会抛出异常，以提醒派生类的创建者实现自己的版本。

Expander 类是 Visitor 的一种特化，它使用 Env 来跟踪变量。它为我们支持的每种特殊节点类型导入一个处理程序——我们稍后将编写这些处理程序——并使用它们来处理每种类型的节点：

- 1. 如果节点是纯文本，则将其复制到输出。
- 2. 如果节点有处理程序，则调用处理程序的 open 或 close 方法。
- 3. 否则，打开或关闭常规标签。

```
import assert from 'assert'

import Visitor from './visitor.js'
import Env from './env.js'

import z_if from './z-if.js'
import z_loop from './z-loop.js'
import z_num from './z-num.js'
import z_var from './z-var.js'

const HANDLERS = {
  'z-if': z_if,
  'z-loop': z_loop,
  'z-num': z_num,
  'z-var': z_var
}

class Expander extends Visitor {
  constructor (root, vars) {
    super(root)
    this.env = new Env(vars)
    this.handlers = HANDLERS
    this.result = []
  }

  open (node) {
    if (node.type === 'text') {
      this.output(node.data)
      return false
    } else if (this.hasHandler(node)) {
      return this.getHandler(node).open(this, node)
    } else {
      this.showTag(node, false)
    }
    return true
  }

  close (node) {
    if (node.type === 'text') {
      return
    }
    if (this.hasHandler(node)) {
      this.getHandler(node).close(this, node)
    } else {
      this.showTag(node, true)
    }
  }
}

export default Expander
```

检查特定节点是否有处理程序并获取该处理程序很简单——我们只需查看节点的属性：

```
hasHandler (node) {
  for (const name in node.attribs) {
    if (name in this.handlers) {
      return true
    }
  }
  return false
}

getHandler (node) {
  const possible = Object.keys(node.attribs)
    .filter(name => name in this.handlers)
  assert(possible.length === 1,
    'Should be exactly one handler ')
  return this.handlers[possible[0]]
}
```

最后，我们需要一些辅助方法来显示标签和生成输出：

```
showTag(node, closing) {
if (closing) {
this.output(`</${node.name}>`)
return
}

this.output(`<${node.name}`)
if (node.name == "body") {
this.output(` style="font-size: 200%; margin-left: 0.5em"`)
}
for (const name in node.attribs) {
if (name.startsWith("z-")) {
this.output(` ${name}="${node.attribs[name]}"`)
}
}
this.output(`>`)
}
output(text) {
this.result.push((text === undefined) ? 'UNDEF' : text)
}
getResult() {
return this.result.join("")
}
```

请注意，此类将字符串添加到数组中，并在最后一次性将它们全部连接起来，而不是反复连接字符串。这样做更高效，也有助于调试，因为数组中的每个字符串都对应一次方法调用。

## 9.4 我们如何实现节点处理程序？

到此为止，我们已经构建了大量基础设施，但尚未实际处理任何特殊节点。为此，让我们编写一个处理程序，将常数复制到输出中：

```
export default {
open: (expander, node) => {
expander.showTag(node, false)
expander.output(`[z-num="${node.attribs["z-num"]}"]`)
},
close: (expander, node) => {
expander.showTag(node, true)
}
}
```

当我们进入类似 <span z-num="123"/> 的节点时，此处理程序要求 expander 显示一个开始标签，后跟 z-num 属性的值。当我们退出节点时，处理程序要求 expander 关闭标签。处理程序不知道内容是立即打印、添加到输出列表中还是其他方式；它只知道调用它的人实现了它需要的低级操作。

请注意，这个 expander *不是* 一个类，而是一个带有两个函数的对象，分别存储在 `open` 和 `close` 键下。我们可以为每个处理程序使用一个类，以便处理程序可以存储任何所需的额外状态，但 *裸对象* 在 JavaScript 中很常见且有用（尽管我们将在下面看到，我们 *应该* 使用类）。常数就这么多；那变量呢？

```
export default {
  open: (expander, node) => {
    expander.showTag(node, false)
    expander.output(expander.env.find(node.attribs['z-var']))
  },
  close: (expander, node) => {
    expander.showTag(node, true)
  }
}
```

这段代码与前一个示例几乎相同。唯一的区别是，我们不再直接将属性值复制到输出，而是将其用作键在环境中查找值。

这两组处理程序看起来合理，但它们有效吗？为了找出答案，我们可以构建一个程序，从 JSON 文件加载变量定义，读取 HTML 模板，并执行展开：

```
import fs from 'fs'
import htmlparser2 from 'htmlparser2'

import Expander from './expander.js'

const main = () => {
  const vars = readJSON(process.argv[2])
  const doc = readHtml(process.argv[3])
  const expander = new Expander(doc, vars)
  expander.walk()
  console.log(expander.getResult())
}

const readJSON = (filename) => {
  const text = fs.readFileSync(filename, 'utf-8')
  return JSON.parse(text)
}

const readHtml = (filename) => {
  const text = fs.readFileSync(filename, 'utf-8')
  return htmlparser2.parseDOM(text)[0]
}

main()
```

在编写本章时，我们逐个为测试用例添加了新变量。为了避免反复重复文本，我们一次性展示完整的集合：

```
{
  "firstVariable": "firstValue",
  "secondVariable": "secondValue",
  "variableName": "variableValue",
  "showThis": true,
  "doNotShowThis": false,
  "names": ["Johnson", "Vaughan", "Jackson"]
}
```





### 静态文本

此页面包含：

- 静态
- 文本

图 9.4：由页面模板生成的静态文本。

我们的第一个测试：静态文本是否原样复制（图 9.4）？

```html
<html>
<body>
<h1>Static Text </h1>
<p>This page has: </p>
<ul>
<li>static </li>
<li>text </li>
</ul>
</body>
</html>
```

```
node template.js vars.json input-static-text.html
```

```html
<html>
<body style="font-size: 200%; margin-left: 0.5em">
<h1>Static Text </h1>
<p>This page has: </p>
<ul>
<li>static </li>
<li>text </li>
</ul>
</body>
</html>
```

很好。现在，扩展器是否处理常量（图 9.5）？

```html
<html>
<body>
<p><span z-num="123"></span></p>
</body>
</html>
```

```html
<html>
<body style="font-size: 200%; margin-left: 0.5em">
<p><span>123</span></p>
</body>
</html>
```

单个变量呢（图 9.6）？

图 9.5：由页面模板生成的单个常量。

### 此内容应显示。

图 9.6：由页面模板生成的单个变量。

```html
<html>
<body>
<p><span z-var="variableName"/></p>
</body>
</html>
```

```html
<html>
<body style="font-size: 200%; margin-left: 0.5em">
<p><span>variableValue</span></p>
</body>
</html>
```

包含多个变量的页面呢？如果单变量情况有效，就没有理由失败，但我们仍应检查——再说一遍，软件在经过测试之前并未完成（图 9.7）。

```html
<html>
<body>
<p><span z-var="firstVariable" /></p>
<p><span z-var="secondVariable" /></p>
</body>
</html>
```

```html
<html>
<body style="font-size: 200%; margin-left: 0.5em">
<p><span>firstValue</span></p>
<p><span>secondValue</span></p>
</body>
</html>
```

firstValue

secondValue

图 9.7：由页面模板生成的多个变量。

### 此内容应显示。

图 9.8：由页面模板生成的条件文本。

## 9.5 如何实现控制流？

我们的工具支持两种控制流：条件表达式和循环。由于我们不支持 and 和 or 等布尔表达式，实现条件语句就像查找变量（我们知道如何做）一样简单，然后如果值为真就展开节点：

```javascript
export default {
  open: (expander, node) => {
    const { doNot } = expander.env.find(node.attribs['z-if'])
    if (doNot) {
      expander.showTag(node, false)
    }

    return doRest
  },
  close: (expander, node) => {
    if (expander.env.find(node.attribs['z-if'])) {
      expander.showTag(node, true)
    }
  }
}
```

让我们测试一下（图 9.8）：

```html
<html>
<body>
  <p z-if="showThis">This should be shown.</p>
  <p z-if="doNotShowThis">This should <em>not</em> be shown.</p>
</body>
</html>
```

```html
<html>
  <body style="font-size: 200%; margin-left: 0.5em">
    <p>This should be shown.</p>
  </body>
</html>
```

### 发现错误

if 的 open 和 close 函数都会检查控制变量的值。如果 if 主体内的某些内容更改了该值，我们可能会生成一个没有匹配闭合标签的开始标签。我们尚未实现赋值，因此目前无法发生这种情况，但如果以后添加赋值，这可能会成为一个麻烦。

最后，我们来谈谈循环。对于循环，我们需要从环境中获取要遍历的数组，并对每个元素执行某些操作。这个“某些操作”是：

- 1. 创建一个新的栈帧，保存循环变量的当前值。
- 2. 使用该栈帧展开节点的所有子节点。
- 3. 弹出栈帧以删除临时变量。

```javascript
export default {
  open: (expander, node) => {
    const [indexName, targetName] = node.attribs['z-loop'].split('::')
    delete node.attribs['z-loop']
    expander.showTag(node, false)
    const target = expander.env.find(targetName)
    for (const index of target) {
      expander.env.push({ [indexName]: index })
      node.children.forEach(child => expander.walk(child))
    }
    expander.env.pop()
    return false
  },
  close: (expander, node) => {
    expander.showTag(node, true)
  }
}
```

再次强调，在测试之前它并未完成（图 9.9）：

```html
<html>
  <body>
    <p>Expect three items</p>
    <ul z-loop="item=names">
      <li><span z-var="item"/></li>
    </ul>
  </body>
</html>
```

```html
<html style="font-size: 200%; margin-left: 0.5em">
  <body>
    <p>Expect three items</p>
    <ul>
      <li><span>Johnson</span></li>
      <li><span>Vaughan</span></li>
      <li><span>Jackson</span></li>
    </ul>
  </body>
</html>
```

注意我们如何使用以下方式创建新栈帧：

```javascript
{ [indexName]: index }
```

这是一个丑陋但有用的技巧。我们不能这样写：

```javascript
{ indexName: index }
```

因为这会创建一个以字符串 indexName 为键的对象，而不是以变量 indexName 的值为键的对象。我们也不能这样做：

```javascript
{ '${indexName}': index }
```

尽管看起来我们应该能够做到。相反，我们创建一个包含所需字符串的数组。由于 JavaScript 在需要时会自动通过连接元素将数组转换为字符串，因此我们的表达式是一种快速实现与以下内容相同效果的方法：

```javascript
const temp = {}
temp[indexName] = index
expander.env.push(temp)
```

不过，这三行代码更容易理解，所以我们本不应该那么聪明。

### 预期三个项目

Johnson
Vaughan
Jackson

图 9.9：使用循环由页面模板生成的重复文本。

## 9.6 我们如何知道如何做所有这些？

我们刚刚实现了一种简单的编程语言。它无法进行算术运算，但如果我们想要添加类似这样的标签：

```html
<span z-math="*"><span z-var="width"/></span z-num="1"/>
```

我们可以做到。不太可能有人会使用结果——输入所有这些比输入 `width+1` 笨拙得多，除非别无选择，否则人们不会使用它——但基本设计已经具备。

我们并非从零开始发明这一切，就像我们没有发明第 8 章的解析算法一样。相反，我们做了你现在正在做的事：阅读其他程序员写过的内容，并试图理解关键思想。

问题在于，“理解”取决于我们是谁。当我们使用低级语言时，我们需要承担将微步骤组装成更有意义内容的认知负荷。另一方面，当我们使用高级语言时，我们也会承担类似的负荷，即将函数的函数（的函数...）或基于对象工厂的元类转换为对实际数据的实际操作。

经验更丰富的程序员在曲线的两端都更胜任，但这并非唯一的变化。如果初学者的理解曲线看起来像图 9.10 中的下曲线，那么专家的看起来就像上曲线。专家不仅在所有抽象层级上理解得更多，他们偏好的层级也已转移，以至于 $\sqrt{x^2 + y^2}$ 实际上比中世纪的表达式“面积为两个正方形面积之和的正方形的边长，这两个正方形的边长分别由第一部分和第二部分给出”更易读。

![](img/ef0b32257c91306664f4afb70f15ec6f_134_0.png)

图 9.10：初学者和专家的理解曲线。

这意味着，对于任何给定任务，初学者最快理解的软件几乎肯定与专家最快理解的软件不同。在理想世界中，我们的工具会自动以不同层级重新表示程序，以便我们只需点击一下按钮，就可以将代码查看为以下任一形式：

```
const hosts = links.map(a => a.href.split('://')[1].split('/')[2]).unique()
```

或：

```
hosts = []
for (each a in links) do
  temp <- attr(a, 'href').split('://')[1].split('/')[2]
  if (not (temp in hosts)) do
    hosts.append(temp)
  end
end
end
```

就像我们可以更改语法高亮使用的颜色或循环体缩进深度一样。但当今的工具并不这样做，我怀疑任何足够智能、能够自动在理解层级之间翻译的工具，也足够智能，可以在没有我们帮助的情况下编写代码。

## 9.7 练习

### 跟踪执行

添加一个指令 `<span z-trace="variable"/>`，使用 console.error 打印变量的当前值以进行调试。

### 单元测试

使用 Mocha 为模板展开编写单元测试。

### 修剪文本

修改所有指令以接受额外的可选属性 z-trim="true"。如果设置了此属性，则从指令的展开结果中修剪前导和尾随空格。





### 字面文本

添加一个指令 `<div z-literal="true">...</div>`，它会原样复制封闭的文本，而不解释或展开其中包含的任何指令。（编写模板展开器的文档时需要这样的指令。）

### 包含其他文件

- 1. 添加一个指令 `<div z-include="filename.html"/>`，在正在处理的文件中包含另一个文件。
- 2. 应该先处理被包含的文件并将结果复制到包含文件中，还是应该先复制文本再进行处理？这对变量求值的方式有什么不同？

### HTML 片段

添加一个指令 `<div z-snippet="variable">...</div>`，将一些文本保存在变量中，以便稍后显示。例如：

```
```html
<html>
<body>
<div z-snippet="prefix"><strong>Important:</strong></div>
<p>Expect three items</p>
<ul>
<li z-loop="item:names">
<span z-var="prefix"><span z-var="item"/></li>
</ul>
</body>
</html>
```
```

这将在列表中的每个项目之前以粗体打印单词“重要：”。

### YAML 标头

修改模板展开器以处理正在处理的页面中 YAML 标头定义的变量。例如，如果页面是：

```
---
name: "Dorothy Johnson Vaughan"
---
<html>
<body>
<p><span z-var="name"/></p>
</body>
</html>
```

这将创建一个包含给定名称的段落。

### 展开所有文件

编写一个程序 `expand-all.js`，它接受两个目录名作为命令行参数，通过展开第一个目录或其子目录中找到的所有 HTML 文件，在第二个目录中构建一个网站。

### 计数循环

添加一个指令 `<div z-index="indexName" z-limit="limitName">...</div>`，它从零循环到变量 `limitName` 的值，并将当前迭代索引放在 `indexName` 中。

### 辅助函数

- 1. 修改 Expander，使其接受一个名为 auxiliaries 的额外参数，其中包含零个或多个命名函数：

```
const expander = new Expander(root, vars, {
  max: Math.max,
  trim: (x) => x.trim()
})
```

- 2. 添加一个指令 `<span z-call="functionName" z-args="var,var"/>`，它在 auxiliaries 中查找函数，并使用给定的变量作为参数调用它。

# 构建管理器

定义的术语：自动变量，构建管理器，构建配方，构建规则，构建目标，编译型语言，图中的循环，依赖，有向无环图，驱动程序，解释型语言，链接（程序），模式规则，可运行文档，构建状态，模板方法模式，拓扑顺序

假设我们使用页面模板系统来创建网站（第 9 章）。如果我们更改单个页面，工具应该处理它，但不应浪费时间处理其他页面。另一方面，如果我们更改模板，工具应该意识到网站中的每个页面都可能受到影响，并自动重新处理所有页面。

根据文件之间的依赖关系选择要采取的操作是一种常见模式。例如，用 C 和 Java 等 **编译型语言** 编写的程序在运行之前必须被处理成较低级别的形式。事实上，处理通常分为两个阶段：将每个源文件编译成某种中间形式，然后将编译后的模块相互以及与库 **链接** 以创建可运行程序（图 10.1）。如果源文件未更改，则在链接之前无需重新编译它。

![](img/ef0b32257c91306664f4afb70f15ec6f_137_0.png)

图 10.1：编译源文件并链接生成的模块。

- 1 https://www.gnu.org/software/make/
- 2 https://www.npmjs.com/package/babel
- 3 https://jakajs.com/

![](img/ef0b32257c91306664f4afb70f15ec6f_138_0.png)

图 10.2：构建管理器如何查找并遵循依赖关系。

## 10.1 构建管理器包含什么？

构建管理器的输入是一组规则，每个规则都有：

- 目标，即要更新的文件；
- 一些依赖项，即该文件所依赖的事物；以及
- 一个配方，用于指定如果目标相对于其依赖项过时，如何更新目标。

一个规则的目标可以是另一个规则的依赖项，因此文件之间的关系形成一个有向无环图或 DAG（图 10.2）。该图是有向的，因为“A 依赖于 B”是单向关系；它不能包含循环（或环），因为如果某事依赖于它自己，我们就永远无法完成更新。如果目标比其任何依赖项都旧，我们就说该目标已过时。发生这种情况时，我们使用配方将其更新为最新状态。

我们的构建管理器必须：

- 1. 读取包含规则的文件。
- 2. 构建依赖图。
- 3. 找出哪些目标已过时。
- 4. 构建这些目标，确保在构建任何依赖于它们的东西之前先构建它们。

> **拓扑顺序**
> 
> 图的拓扑排序会安排节点，使每个节点都出现在其依赖的所有内容之后。例如，如果 A 同时依赖于 B 和 C，那么 (B, C, A) 和 (C, B, A) 都是该图的有效拓扑顺序。

## 10.2 我们应该从哪里开始？

我们将把规则存储在如下 YAML 文件中：

```
- target: A
  deps:
  - B
  - C
  recipes:
  - 'update A from B and C'
- target: B
  deps:
  - C
  recipes:
  - "update B from C"
- target: C
  deps: []
  recipes: []
```

我们也同样可以使用 JSON，但使用 CSV 就没有意义了：规则具有嵌套结构，而 CSV 并不特别优雅地表示嵌套。

我们将分阶段创建构建管理器，因此首先编写一个简单的驱动程序，它加载一个 JavaScript 源文件，创建该文件导出的任何类的对象，并使用其余命令行参数运行该对象的 .build 方法：

```
const main = async () => {
const BuilderClass = (await import(process.argv[2])).default
const builder = new BuilderClass(...process.argv.slice(3))
try {
builder.build()
} catch (err) {
console.error('Build failed:', err)
}
}
main()
```

我们在第 4 章中也使用 import 函数来动态加载文件。在这种情况下，它只为我们节省了几行代码，但我们将在未来章节中为更大的程序使用这种通用驱动程序的想法。

为了与我们的驱动程序配合使用，我们的构建管理器的每个版本都必须是满足两个要求的类：

- 1. 其构造函数必须将配置文件作为参数。
- 2. 它必须提供一个不需要参数的 build 方法。

build 方法必须从配置文件创建一个图，检查它不包含任何循环，然后运行更新过时目标所需的任何命令。就像我们在第 9 章构建了一个通用访问者类一样，我们可以为构建管理器构建一个通用基类，它按此顺序执行这些步骤，而不实际实现其中任何一个：

```
import assert from 'assert'
class SkeletonBuilder {
constructor (configFile) {
this.configFile = configFile
}
build () {
this.loadConfig()
this.buildGraph()
this.checkCycles()
this.run()
}
loadConfig () {
assert(false, 'not implemented')
}
buildGraph () {
assert(false, 'not implemented')
}
checkCycles () {
assert(false, 'not implemented')
}
run () {
assert.fail('run method not implemented')
}
}
export default SkeletonBuilder
```

![](img/ef0b32257c91306664f4afb70f15ec6f_140_0.png)

图 10.3：模板方法模式在行动中。

这是 **模板方法** 设计模式的一个示例：父类定义步骤的顺序，子类填充它们（图 10.3）。这种设计模式确保每个子类按相同的顺序执行相同的操作，即使具体做法因情况而异。

我们通常会同时实现 build 方法所需的所有方法；在这里，我们将逐个编写它们，以便更容易跟进不断发展的代码。loadConfig 方法在构建器对象构建过程中加载配置文件：

```
import assert from 'assert'
import fs from 'fs'
import yaml from 'js-yaml'

import SkeletonBuilder from './skeleton-builder.js'

class ConfigLoader extends SkeletonBuilder {
loadConfig () {
this.config = yaml.safeLoad(fs.readFileSync(this.configFile, 'utf-8'))
```



assert(Array.isArray(this.config),
    'Config must be array')

this.config.forEach(rule => {
    assert(('target' in rule) && (typeof rule.target === 'string'),
        `Rule ${JSON.stringify(rule)} does not string as 'target'`)

    assert((('depends' in rule) &&
        Array.isArray(rule.depends) &&
        rule.depends.every(dep => (typeof dep === 'string'))),
        `Bad 'depends' for rule ${JSON.stringify(rule)}`)

    assert((('recipes' in rule) &&
        Array.isArray(rule.recipes) &&
        rule.recipes.every(recipe => (typeof recipe === 'string'))),
        `Bad 'recipes' for rule ${JSON.stringify(rule)}`)
})

export default ConfigLoader

第一行负责加载；方法的其余部分检查规则是否至少表面上看起来合理。我们需要这些检查，因为 YAML 是一种通用文件格式，不了解我们规则的额外要求。和我们在第 3 章中首先看到的那样，我们必须指定文件的字符编码为 UTF-8，以便 JavaScript 知道如何将字节转换为文本。

下一步是将配置转换为内存中的图。我们使用 graphlib 模块来管理节点和链接，而不是为图编写自己的类，并在节点中存储重建节点的配方。graphlib 的两个功能让我们花了一段时间才弄清楚：

- 1. 链接从依赖项指向目标，并且
- 2. setEdge 会在节点不存在时自动添加节点。

graphlib 提供了一些常见图算法的实现，包括用于检查循环的算法，因此我们也可以在这个时候编写该方法：

```javascript
import assert from 'assert'
import graphlib from '@dagrejs/graphlib'

import ConfigLoader from './config-loader.js'

class GraphCreator extends ConfigLoader {
    buildGraph () {
        this.graph = new graphlib.Graph()
        this.config.forEach(rule => {
            this.graph.setNode(rule.target, {
                recipes: rule.recipes
            })
            rule.depends.forEach(dep => this.graph.setEdge(dep, rule.target))
        })
    }

    checkCycles () {
        const cycles = graphlib.alg.findCycles(this.graph)
        assert.strictEqual(cycles.length, 0,
            `Dependency graph contains cycles ${cycles}`)
    }
}
export default GraphCreator
```

我们现在可以创建一个在运行时显示配置但不执行其他操作的东西：

```javascript
import graphlib from '@dagrejs/graphlib'
import GraphCreator from './graph-creator.js'

class DisplayOnly extends GraphCreator {
    run () {
        console.log('Graph')
        console.log(graphlib.json.write(this.graph))
        console.log('Sorted')
        console.log(graphlib.alg.topsort(this.graph))
    }
}
export default DisplayOnly
```

如果我们用三条简单规则作为输入运行此代码，它将显示带有 v 和 w 键的图，以表示链接的两端：

```
node driver.js ./display-only.js three-simple-rules.yml
```

```
Graph
{
 options: { directed: true, multigraph: false, compound: false },
 nodes: [
 { v: 'A', value: [Object] },
 { v: 'B', value: [Object] },
 { v: 'C', value: [Object] },
 ],
 edges: [ { v: 'B', w: 'A' }, { v: 'C', w: 'A' }, { v: 'C', w: 'B' } ]
}
Sorted
[ 'C', 'B', 'A' ]
```

让我们编写一个快速测试，以确保循环检测器按预期工作：

```yaml
- target: A
  depends:
    - B
  recipes:
    - 'update A from B'
- target: B
  depends:
    - A
  recipes:
    - 'update B from A'
```

```
node driver.js ./display-only.js circular-rules.yml
```

```
Build failed: AssertionError [ERR_ASSERTION]: Dependency graph contains cycles B,A
at DisplayOnly.checkCycles (/usr/stjs/build-manager/graph-creator.js:19:12)
at DisplayOnly.build (/usr/stjs/build-manager/skeleton-builder.js:11:10)
at main (/usr/stjs/build-manager/driver.js:5:13) {
  generatedMessage: false,
  code: 'ERR_ASSERTION',
  actual: 1,
  expected: 0,
  operator: 'strictEqual'
}
```

## 10.3 如何指定文件已过时？

下一步是找出哪些文件已过时。Make 通过比较相关文件的时间戳来做到这一点，但这并不总是可靠，因为计算机的时钟可能略有不同步，这可能在网络文件系统上产生错误答案，并且操作系统可能只以毫秒为单位报告文件更新时间（在 1970 年看起来非常短，但今天看起来非常长）。

更现代的系统存储每个文件内容的哈希值，并将当前哈希与存储的哈希进行比较，以查看文件是否已更改。由于我们在第 5 章中已经研究过哈希，因此这里将使用时间戳方法。并且，与我们在第 5 章中使用模拟文件系统不同，我们将简单地加载另一个指定文件伪时间戳的配置文件：

```yaml
A: 2
B: 5
C: 8
```

由于我们要将这些时间戳与文件关联，我们向 buildGraph 添加一个步骤来读取时间戳文件并向图的节点添加信息：

```javascript
import assert from 'assert'
import fs from 'fs'
import yaml from 'js-yaml'

import GraphCreator from './graph-creator.js'

class AddTimestamps extends GraphCreator {
  constructor (configFiles, timesFile) {
    super(configFiles)
    this.timesFile = timesFile
  }

  buildGraph () {
    super.buildGraph()
    this.addTimestamps()
  }

  addTimestamps () {
    const times = yaml.safeLoad(fs.readFileSync(this.timesFile, 'utf-8'))
    for (const node of Object.keys(times)) {
        assert(this.graph.hasNode(node),
            `Graph does not have node ${node}`)
        this.graph.node(node).timestamp = times[node]
    }
    const missing = this.graph.nodes().filter(
        n => !('timestamp' in this.graph.node(n))
    )
    assert.strictEqual(missing.length, 0,
        `Timestamp missing for node(s) ${missing}`)
  }

  run () {
    console.log(this.graph.nodes().map(
        n => `${n}: ${JSON.stringify(this.graph.node(n))}`
    ))
  }
}

export default AddTimestamps
```

**并非我们所期望的**

当我们这样做时，SkeletonBuilder.build 中定义的步骤不会改变，因此阅读代码的人不必改变他们对其整体功能的心理模型。但是，如果我们事先真正知道我们将想要从文件添加时间戳，我们可能会在模板方法中为其添加一个步骤。如果有人想在构建图和添加时间戳之间注入一个新步骤，他们将不得不重写 addTimestamps 并在调用 super.addTimestamps 之前将其步骤放在顶部，这将使代码更难以理解。

在继续之前，让我们确保添加时间戳按我们想要的方式工作：

```
node driver.js ./add-stamps.js three-simple-rules.yml add-stamps.yml
```

```
[
  'A': {"recipes":["update A from B and C"],"timestamp":"2"},
  'B': {"recipes":["update B from C"],"timestamp":"5"},
  'C': {"recipes":[],"timestamp":"8"}
]
```

## 10.4 如何更新过时的文件？

为了确定要执行哪些配方以及执行顺序，我们将假想的当前时间设置为任何文件的最新时间，然后按拓扑顺序查看每个文件。如果文件比其任何依赖项都旧，我们将更新文件及其假想时间戳，以触发任何依赖于它的内容的更新。

我们可以假装更新文件总是需要一个时间单位，因此我们为每个构建将虚构时钟提前一个单位。使用 graphlib.alg.topsort 创建拓扑顺序，我们得到：

```javascript
import graphlib from '@dagrejs/graphlib';

import AddTimestamps from './add-stamps.js';

class UpdateOnTimestamps extends AddTimestamps {
  run () {
    const sorted = graphlib.alg.topsort(this.graph)
    const startTime = 1 * Math.max(...sorted.map(
      n => this.graph.node(n).timestamp))
    console.log(`${startTime}: START`)
    const endTime = sorted.reduce((currTime, node) => {
      if (this.isStale(node)) {
        console.log(`${currTime}: ${node}`)
        this.graph.node(node).recipes.forEach(
          a => console.log(`  update ${a}`))
        this.graph.node(node).timestamp = currTime
        currTime += 1
      }
      return currTime
    }, startTime + 1)
    console.log(`${endTime}: END`)
  }

  isStale (node) {
    return this.graph.predecessors(node).some(
      other => this.graph.node(other).timestamp >=
        this.graph.node(node).timestamp
    )
  }
}

export default UpdateOnTimestamps
```

run 方法：

- 1. 获取排序后的节点列表；
- 2. 将起始时间设置为最大文件时间之后的一个时间单位；然后
- 3. 使用 Array.reduce 按顺序对每个节点（即每个文件）进行操作。如果该文件已过时，我们将打印要运行的步骤，然后更新文件的时间戳。我们只在执行更新时才推进名义上的当前时间。

要检查文件是否过时，我们查看其任何依赖项当前是否具有大于或等于其自身的时间戳。当我们运行此代码时，它似乎做对了：

```
node driver.js ./update-stamps.js three-simple-rules.yml add-stamps.yml
```

```
9: START
9: B
update B from C
10: A
update A from B and C
11: END
```





## 10.5 如何添加通用构建规则?

如果我们的网站有一百篇博客文章或一百页关于特定 JavaScript 文件的文档，我们不想写一百个几乎相同的配方。相反，我们希望能够编写通用构建规则，说明“以相同的方式构建此类所有内容”。这些通用规则需要:

- 一种定义一组文件的方式；
- 一种指定通用规则的方式；以及
- 一种填充该规则部分内容的方式。

我们将通过重写 buildGraph 来用值替换配方中的变量来实现这一点。再次，面向对象编程帮助我们只更改需要更改的部分，前提是我们最初将问题分解为合理的块。

Make 提供了名为 $< 和 $@ 等自动变量来表示规则的各个部分。我们的将更易读：我们将使用 @TARGET 表示目标，使用 @DEPENDENCIES 表示依赖项（按顺序），以及使用 @DEP[1]、@DEP[2] 等表示特定依赖项（图 10.4）。我们的变量展开器如下：

```javascript
import UpdateOnTimestamps from './update-stamps.js'

class VariableExpander extends UpdateOnTimestamps {
  buildGraph () {
    super.buildGraph()
    this.expandVariables()
  }

  expandVariables () {
    this.graph.nodes().forEach(target => {
      try {
        const dependencies = this.graph.predecessors(target)
        const recipes = this.graph.node(target).recipes
        this.graph.node(target).recipes = recipes.map(act => {
          act = act
            .replace('@TARGET', target)
            .replace('@DEPENDENCIES', dependencies.join(' '))
          dependencies.forEach((dep, i) => {
            act = act.replace(`@DEP[${i}]`, dependencies[i])
          })
          return act
        })
      } catch (error) {
        console.error(`Cannot find ${target} in graph`)
        process.exit(1)
      }
    })
  }
}

export default VariableExpander
```

我们首先要做的是测试它在没有任何变量需要展开时是否有效，方法是运行我们之前使用过的同一示例：

![](img/ef0b32257c91306664f4afb70f15ec6f_147_0.png)

图 10.4：将模式规则转换为可运行命令。

```
9: START
9: B
update B from C
10: A
update A from B C
11: END
```

这或许是创建测试的最重要原因：它们会立即告诉我们，我们添加或更改的内容是否破坏了原本正常工作的功能。这为我们在调试新代码时提供了坚实的基础。

现在我们需要添加模式规则。我们对规则文件的第一次尝试如下：

```yaml
- target: left.out
  depends: []
  recipes: []
  timestamp: 1
- target: left.in
  depends: []
  recipes: []
  timestamp: 2
- target: right.out
  depends: []
  recipes: []
  timestamp: 1
- target: right.in
  depends: []
  recipes: []
  timestamp: 3
- target: %.out
  - "%.in"
  - recipes:
  - "update @TARGET from @DEPENDENCIES"
```

我们读取它的第一次尝试是在展开变量之前提取规则：

```javascript
import VariableExpander from './variable-expander.js'

class PatternUserAttempt extends VariableExpander {
  buildGraph() {
    super.buildGraph()
    this.extractRules()
    this.expandVariables()
  }
}
```

```javascript
extractRules() {
    this.rules = new Map()
    this.graph.nodes().forEach((target) => {
    if (target.includes('%')) {
    const data = {
    recipes: this.graph.node(target).recipes
    }
    this.rules.set(target, data)
    }
    })
    this.rules.forEach((value, key) => {
    this.graph.removeNode(key)
    })
}

export default PatternUserAttempt
```

然而，这不起作用：

```
Build failed: AssertionError: [ERR_ASSERTION]: Graph does not have node A
    at PatternUserAttempt.addTimestamps \
    (/u/stjs/build-manager/add-stamps.js:21:7)
    at PatternUserAttempt.buildGraph \
    (/u/stjs/build-manager/pattern-user-attempt.js:15:10)
    at PatternUserAttempt.buildGraph \
    (/u/stjs/build-manager/variable-expander.js:5:11)
    at PatternUserAttempt.buildGraph \
    (/u/stjs/build-manager/pattern-user-attempt.js:5:11)
    at PatternUserAttempt.build \
    (/u/stjs/build-manager/skeleton-builder.js:10:10)
    at main (/u/stjs/build-manager/driver.js:5:13) {
  generatedMessage = false,
  code = 'ERR_ASSERTION',
  actual: false,
  expected: true,
  operator: '=='
}
```

问题在于，我们的简单图加载器会为依赖项创建节点，即使它们不是目标。结果是，在提取规则之前，我们就会因为缺少 %.in 节点而出错。

### 错误变成断言

当我们最初编写 add-stamps.js 时，它不包含打印上述错误消息的断言。然而，在找到我们的 bug 之后，我们添加了该断言，以确保我们不会再次犯同样的错误，并作为可运行的文档来告诉下一位程序员更多关于代码的信息。常规代码告诉计算机该做什么；带有有意义错误消息的断言告诉读者为什么。

我们可以通过重写规则加载器来分离模式规则和简单规则来修复我们的问题；我们可以通过检查规则的依赖项是否包含 % 来区分两者。在此过程中，我们将启用时间戳作为规则中的可选字段，用于测试目的，而不是将它们放在单独的文件中：

```javascript
import assert from 'assert';
import graphlib from 'dagrejs/graphlib';

import VariableExpander from './variable-expander.js'

class PatternUserRead extends VariableExpander {
  buildGraph () {
    this.buildGraphAndRules()
    this.expandVariables()
  }

  buildGraphAndRules () {
    this.graph = new graphlib.Graph()
    this.rules = new Map()
    this.config.forEach(rule => {
      if (rule.target.includes('%')) {
        const data = {
          recipes: rule.recipes,
          depends: rule.depends
        }
        this.rules.set(rule.target, data)
      } else {
        const timestamp = ('timestamp' in rule) ? rule.timestamp : null
        this.graph.setNode(rule.target, {
          recipes: rule.recipes,
          timestamp: timestamp
        })
      }
      rule.depends.forEach(dep => {
        assert(!dep.includes('%'),
          "Can't have '%' in a non-pattern rule")
        this.graph.setEdge(dep, rule.target)
      })
    })
  }
}

export default PatternUserRead
```

在运行此代码之前，让我们添加方法来显示我们数据结构的状态：

```javascript
import graphlib from 'dagrejs/graphlib';

import PatternUserRead from './pattern-user-read.js'

class PatternUserShow extends PatternUserRead {
  run () {
    console.log(JSON.stringify(this.toJSON(), null, 2))
  }

  toJSON () {
    return {
      graph: graphlib.json.write(this.graph),
      rules: Array.from(this.rules.keys()).map(key => {
        return { k: key, v: this.rules.get(key) }
      })
    }
  }
}

export default PatternUserShow
```

```
node driver.js ./pattern-user-show.js pattern-rules.yml
```

```json
{
  "graph": {
    "options": {
      "directed": true,
      "multigraph": false,
      "compound": false
    },
    "nodes": [
      {
        "v": "left.out",
        "value": {
          "recipes": [],
          "timestamp": 1
        }
      },
      {
        "v": "left.in",
        "value": {
          "recipes": [],
          "timestamp": 2
        }
      },
      {
        "v": "right.out",
        "value": {
          "recipes": [],
          "timestamp": 1
        }
      },
      {
        "v": "right.in",
        "value": {
          "recipes": [],
          "timestamp": 3
        }
      }
    ],
    "edges": []
  },
  "rules": [
    {
      "k": "*.out",
      "v": {
        "recipes": [
          "update @TARGET from @DEPENDENCIES"
        ],
        "depends": [
          "%.in"
        ]
      }
    }
  ]
}
```

输出似乎是正确的，所以让我们尝试在构建图和规则之后但在展开变量之前展开规则。

```javascript
import PatternUserRead from './pattern-user-read.js'

class PatternUserRun extends PatternUserRead {
  buildGraph () {
    this.buildGraphAndRules()
    this.expandAllRules()
    this.expandVariables()
  }

  expandAllRules () {
    this.graph.nodes().forEach(target => {
      if (this.graph.predecessors(target).length > 0) {
        return
      }

      const data = this.graph.node(target)
      if (data.recipes.length > 0) {
        return
      }

      const rule = this.findRule(target)
      if (rule) {
        return
      }

      this.expandRule(target, rule)
    })
  }

  findRule (target) {
    const pattern = /^.*\$(target.split('.')[1])>/
    return this.rules.has(pattern)
      ? this.rules.get(pattern)
      : null
  }

  expandRule (target, rule) {
    const stem = target.split('.')[0]
    rule.depends
      .map(dep => dep.replace(/%/, stem))
      .forEach(dep => this.graph.setEdge(dep, target))

    const recipes = rule.recipes.map(act => act.replace(/%/, stem))
    const timestamp = this.graph.node(target).timestamp
    this.graph.setNode(target, {
      recipes: recipes,
      timestamp: timestamp
    })
  }
}

export default PatternUserRun
```

```
4: START
4: left.out
update left.out from left.in
5: right.out
update right.out from right.in
6: END
```





## 10.6 接下来我们该做什么？

我们为原始模板方法添加了许多步骤，这使得声称整体操作未变有点牵强。基于我们现在的了解，我们可以回头修改原始的 `SkeletonBuilder.build` 方法，以包含这些额外步骤并提供空实现。

问题的根源在于，我们在编写模板方法时没有预料到所有涉及的步骤。通常需要几个子类才能让情况稳定下来；如果永远无法稳定，那么模板方法模式可能不适合我们的情况。这并非初始设计的失败：我们在尝试将问题编码时总会了解问题，如果我们知道足够多以预料到将要出现的 100% 的问题，那么是时候将所学内容放入库中以供未来使用了。

## 10.7 练习

### 处理失败

- 1. 修改构建管理器以容纳失败的构建步骤。
- 2. 编写 Mocha 测试以检查此更改是否正确工作。

### 空运行

向构建管理器添加一个选项，以显示如果实际运行构建将执行哪些命令以及原因。例如，输出应显示诸如“更新 A，因为 A 比 B 旧”之类的内容。

### 更改目录

修改构建管理器，使其：

```
node build.js -C some/sub/directory rules.yml timestamps.yml
```

在指定目录中运行构建，而不是在当前目录中运行。

### 合并文件

修改构建管理器，使其可以读取多个配置文件并执行其合并的规则。

### 显示配方

向构建管理器添加一个方法，以显示所有唯一的配方，即如果要求重建所有内容，它可能执行的所有命令。

### 条件执行

修改构建管理器，使其：

- 1. 用户可以在命令行上传递 `variable=true` 和 `variable=false` 参数来定义变量。
- 2. 规则可以包含 `if: variable` 字段。
- 3. 只有在变量已定义且为 true 时，才执行这些规则。
- 4. 编写 Mocha 测试以检查此功能是否正确工作。

### 定义文件集

修改构建管理器，以便用户可以定义文件集：

```
fileset:
  name: everything
  contains:
    - X
    - Y
    - Z
```

然后稍后引用它们：

```
- target: P
  depends:
    - @everything
```

### 通配符匹配

修改构建管理器，使其可以动态构建一组文件：

```
glob:
  name: allAvailableInputs
  pattern: "./**/*.in"
```

然后稍后引用它们：

```
- target: P
  depends:
    - @allAvailableInputs
```

### 使用哈希

- 1. 编写一个名为 `build-init.js` 的程序，为构建配置中提到的每个文件计算哈希值，并将哈希值与文件名一起存储在 `build-hash.json` 中。
- 2. 修改构建管理器，以比较文件的当前哈希值与 `build-hash.json` 中存储的哈希值，从而确定哪些文件已过期，并在每次运行时更新 `build-hash.json`。

### 辅助函数

- 1. 修改构建管理器，使其接受一个额外的参数 `auxiliaries`，其中包含零个或多个命名函数：

```
const builder = new ExtensibleBuilder(configFile, timesFile, {
  slice: (node, graph) => simplify(node, graph, 1)
})
```

- 2. 修改 `run` 方法，以便在为节点执行规则之前调用这些函数，并且只有当它们全部返回 `true` 时才执行规则。

- 3. 编写 Mocha 测试以检查此功能是否正确工作。

# 布局引擎

已定义术语：attribute, cache, confirmation bias, design by contract, easy mode, layout engine, Liskov Substitution Principle, query selector, signature, z-buffering.

你可能正在以 HTML 页面、电子书（基本上是同一回事）或印刷页的形式阅读此内容。在所有三种情况下，布局引擎都会获取一些文本和布局指令，并决定每个字符和图像的位置。本章将基于马特·布鲁科尔的教程构建一个小型布局引擎，以探索浏览器如何决定放置内容的位置。

我们的输入将是 HTML 的一个非常小的子集和一个同样小的 CSS 子集。我们将创建自己的类来表示这些内容，而不是使用各种 Node 库提供的类；为了将 HTML 和 CSS 的组合转换为屏幕上的文本，我们将为 DOM 树中的每个节点贴上适当的样式标签，遍历该树以确定每个可见元素的位置，然后将结果绘制为屏幕上的文本。

> **颠倒**
> 
> 屏幕的坐标系将 (0, 0) 放在左上角而不是左下角。X 向右增加如常，但 Y 随着向下增加而非向上（图 11.1）。这一惯例是电传打字机终端在纸卷上打印行的遗留；正如迈克·霍伊反复指出的那样，过去无处不在。

![](img/ef0b32257c91306664f4afb70f15ec6f_155_0.png)

图 11.1：左上角为 (0, 0) 的坐标系。

- 1 https://limpet.net/mbruceck/
- 2 https://limpet.net/mbruceck/2014/08/08/toy-layout-engine-1.html
- 3 https://nodejs.org/en/
- 4 http://exple.tive.org/blarg/
- 5 http://exple.tive.org/blarg/2020/11/26/punching-holes/

## 11.1 如何调整行和列的大小？

让我们从不带边距、内边距、换行或其他复杂情况的易模式开始。我们可以放在屏幕上的所有内容都表示为矩形单元格，每个单元格要么是行，要么是列，要么是块。块具有固定的宽度和高度：

```
export class Block {
    constructor (width, height) {
        this.width = width
        this.height = height
    }

    getWidth () {
        return this.width
    }

    getHeight () {
        return this.height
    }
}
```

行水平排列一个或多个单元格；其宽度是其子项宽度之和，而其高度是其最高子项的高度（图 11.2）：

```
export class Row {
    constructor (...children) {
        this.children = children
    }

    getWidth () {
        let result = 0
        for (const child of this.children) {
            result += child.getWidth()
        }
        return result
    }

    getHeight () {
        let result = 0
        for (const child of this.children) {
            result = Math.max(result, child.getHeight())
        }
        return result
    }
}
```

最后，列垂直排列一个或多个单元格；其宽度是其最宽子项的宽度，其高度是其子项高度之和。（此处及其他地方，我们在提到列时使用缩写 col。）

```
export class Col {
    constructor (...children) {
        this.children = children
    }

    getWidth () {
        let result = 0
        for (const child of this.children) {
            result = Math.max(result, child.getWidth())
        }
        return result
    }

    getHeight() {
      let result = 0
      for (const child of this.children) {
        result += child.getHeight()
      }
      return result
    }
}
```

![](img/ef0b32257c91306664f4afb70f15ec6f_157_0.png)

图 11.2：计算具有固定宽度和高度的块的大小。

行和列相互嵌套：行不能跨越两个或多个列，列不能跨越两行之间的边界。每当我们具有该属性的结构时，都可以将其表示为嵌套对象的树。给定这样的树，我们可以在需要时每次计算每个单元格的宽度和高度。这很简单但效率低下：我们可以同时计算宽度和高度并缓存这些值以避免重新计算，但我们之所以称其为“易模式”是有原因的。

尽管简单，但此代码仍可能包含错误（开发期间确实如此），因此在尝试构建更复杂的内容之前，我们编写了一些 Mocha6 测试来检查其是否按预期工作。

```
import assert from 'assert'

import {
  Block,
  Row,
  Col
} from './easy-mode.js'

describe('lays out in easy mode', () => {
  it('lays out a single unit block', async () => {
    const fixture = new Block(1, 1)
    assert.strictEqual(fixture.getWidth(), 1)
    assert.strictEqual(fixture.getHeight(), 1)
  })

  it('lays out a large block', async () => {
    const fixture = new Block(3, 4)
    assert.strictEqual(fixture.getWidth(), 3)
    assert.strictEqual(fixture.getHeight(), 4)
  })
})
```

- 6 https://mochajs.org/





```javascript
it('lays out a row of two blocks', async () => {
  const fixture = new Row(
    new Block(1, 1),
    new Block(2, 4)
  )
  assert.strictEqual(fixture.getWidth(), 3)
  assert.strictEqual(fixture.getHeight(), 4)
})

it('lays out a column of two blocks', async () => {
  const fixture = new Col(
    new Block(1, 1),
    new Block(2, 4)
  )
  assert.strictEqual(fixture.getWidth(), 2)
  assert.strictEqual(fixture.getHeight(), 5)
})

it('lays out a grid of rows of columns', async () => {
  const fixture = new Col(
    new Row(
      new Block(1, 2),
      new Block(3, 4)
    ),
    new Row(
      new Block(5, 6),
      new Col(
        new Block(7, 8),
        new Block(9, 10)
      )
    )
  )
  assert.strictEqual(fixture.getWidth(), 14)
  assert.strictEqual(fixture.getHeight(), 22)
})
```

```
> stjs@1.0.0 test /u/stja
> mocha */test/test-*.js -g "easy mode"

lays out in easy mode
  ✓ lays out a single unit block
  ✓ lays out a large block
  ✓ lays out a row of two blocks
  ✓ lays out a column of two blocks
  ✓ lays out a grid of rows of columns

5 passing (7ms)
```

![](img/ef0b32257c91306664f4afb70f15ec6f_159_0.png)

## 11.2 我们如何定位行和列？

现在我们知道了每个单元格的大小，就可以确定将其放置在哪里。假设我们从浏览器的左上角开始：之所以是上方，是因为我们从上到下布局页面；之所以是左方，是因为我们进行从左到右的布局。如果单元格是一个块，我们就将其放置在那里。另一方面，如果单元格是一行，我们先获取其高度，然后计算其下边缘为 y1 = y0 + height。接着，我们将第一个子元素的左下角放置在 (x0, y1)，第二个子元素放置在 (x0 + width0, y1)，依此类推（图 11.3）。同样，如果单元格是一列，我们将第一个子元素放置在 (x0, y0)，下一个放置在 (x0, y0 + height0)，依此类推。

```
export class PlacedBlock extends Block {
  constructor (width, height) {
    super(width, height)
    this.x0 = null
    this.y0 = null
  }

  place (x0, y0) {
    this.x0 = x0
    this.y0 = y0
  }

  report () {
    return {
      'block', this.x0, this.y0,
      this.x0 + this.width,
      this.y0 + this.height
    }
  }
}
```

而我们的列是：

```
export class PlacedCol extends Col {
  constructor (...children) {
    super(...children)
    this.x0 = null
    this.y0 = null
  }

  place (x0, y0) {
    this.x0 = x0
    this.y0 = y0
    let yCurrent = this.y0
    this.children.forEach(child => {
      child.place(x0, yCurrent)
      yCurrent += child.getHeight()
    })
  }

  report () {
    return [
      'col', this.x0, this.y0,
      this.x0 + this.getWidth(),
      this.y0 + this.getHeight(),
      ...this.children.map(child => child.report())
    ]
  }
}
```

而我们的行是：

```
export class PlacedRow extends Row {
  constructor (...children) {
    super(...children)
    this.x0 = null
    this.y0 = null
  }

  place (x0, y0) {
    this.x0 = x0
    this.y0 = y0
    const y1 = this.y0 + this.getHeight()
    let xCurrent = x0
    this.children.forEach(child => {
      const childY = y1 - child.getHeight()
      child.place(xCurrent, childY)
      xCurrent += child.getWidth()
    })
  }

  report () {
    return [
      'row', this.x0, this.y0,
      this.x0 + this.getWidth(),
      this.y0 + this.getHeight(),
      ...this.children.map(child => child.report())
    ]
  }
}
```

同样，我们编写并运行一些测试，以检查一切是否都按预期工作：

```
import assert from 'assert'

import {
  PlacedBlock as Block,
  PlacedCol as Col,
  PlacedRow as Row
} from './placed.js'

describe('places blocks', () => {
  it('places a single unit block', async () => {
    const fixture = new Block(1, 1)
    fixture.place(0, 0)
    assert.deepStrictEqual(
      fixture.report(),
      ['block', 0, 0, 1, 1]
    )
  })

  it('places a large block', async () => {
    const fixture = new Block(3, 4)
    fixture.place(0, 0)
    assert.deepStrictEqual(
      fixture.report(),
      ['block', 0, 0, 3, 4]
    )
  })

  it('places a row of two blocks', async () => {
    const fixture = new Row(
      new Block(1, 1),
      new Block(2, 4)
    )
    fixture.place(0, 0)
    assert.deepStrictEqual(
      fixture.report(),
      ['row', 0, 0, 3, 4,
        ['block', 0, 0, 1, 1],
        ['block', 1, 0, 3, 4]
      ]
    )
  })
})
```

```
> stjs@1.0.0 test /stjs
> mocha */test/test-*.js --grep "places blocks"

places blocks
✓ places a single unit block
✓ places a large block
✓ places a row of two blocks
✓ places a column of two blocks
✓ places a grid of rows of columns

5 passing (8ms)
```

## 11.3 我们如何渲染元素？

我们在方格纸上绘制了块，以便得出上述测试的预期答案。我们可以在软件中做类似的事情：创建一个由空格字符组成的“屏幕”，然后让每个块在正确的位置绘制自身。如果我们从树的根开始这样做，子块会覆盖其父块所做的标记，从而自动产生正确的外观（图 11.4）。（一个更

![](img/ef0b32257c91306664f4afb70f15ec6f_162_0.png)

高级版本的此方法称为 **Z缓冲**，它会跟踪每个像素的视觉深度，以便以三维方式绘制事物。）

我们模拟的屏幕只是一个字符的二维数组：

```
const makeScreen = (width, height) => {
  const screen = []
  for (let i = 0; i < height; i += 1) {
    screen.push(new Array(width).fill(' '))
  }
  return screen
}
```

我们将使用连续的小写字母来表示每个块，即根块将使用字母 a 绘制自身，而其子块将使用 b、c 等。

```
const draw = (screen, node, fill = null) => {
  fill = nextFill(fill)
  node.render(screen, fill)
  if ('children' in node) {
    node.children.forEach(child => {
      fill = draw(screen, child, fill)
    })
  }
  return fill
}

const nextFill = (fill) => {
  return (fill === null)
    ? 'a'
    : String.fromCharCode(fill.charCodeAt() + 1)
}
```

为了教导每种单元格如何渲染自身，我们需要从现有的每个类派生出一个新类，并为新类提供一个具有相同 **签名** 的 `render` 方法：

```
export class RenderedBlock extends PlacedBlock {
  render (screen, fill) {
    drawBlock(screen, this, fill)
  }
}
```

```
export class RenderedCol extends PlacedCol {
  render (screen, fill) {
    drawBlock(screen, this, fill)
  }
}
export class RenderedRow extends PlacedRow {
  render (screen, fill) {
    drawBlock(screen, this, fill)
  }
}
const drawBlock = (screen, node, fill) => {
  for (let ix = 0; ix < node.getWidth(); ix += 1) {
    for (let iy = 0; iy < node.getHeight(); iy += 1) {
      screen[node.y0 + iy][node.x0 + ix] = fill
    }
  }
}
```

这些 `render` 方法完全相同，因此我们让每个方法都调用一个执行实际工作的共享函数。如果我们要构建一个真正的布局引擎，更清晰的解决方案是回过头来创建一个名为 `Cell` 的类，带有这个 `render` 方法，然后从中派生出我们的 `Block`、`Row` 和 `Col` 类。一般来说，如果两个或多个类需要能够做某事，我们应该将该方法添加到它们的最低公共祖先中。

一旦我们有了渲染功能，更简单的测试就更容易阅读了，尽管我们仍然需要在纸上绘制事物来弄清楚复杂的测试：

```
it('renders a grid of rows of columns', async () => {
  const fixture = new Col(
    new Row(
      new Block(1, 2),
      new Block(3, 4)
    ),
    new Row(
      new Block(1, 2),
      new Block(3, 4),
      new Block(2, 3)
    )
  )
  fixture.place(0, 0)
  assert.deepStrictEqual(
    render(fixture),
    [
      'bdd',
      'bdd',
      'cdd',
      'cdd',
      'ehh',
      'ehh',
      'ehh',
      'ehh',
      'eig',
      'fig',
      'fig'
    ].join('\n')
  )
})
```





我们发现自己的测试难以理解，这表明我们应该做更多的测试。我们很容易得到错误的结果并说服自己它实际上是正确的；这种确认偏差在软件开发中非常常见。

## 11.4 如何让元素自动换行以适应？

浏览器与印刷页面之间最大的区别之一是，浏览器中的文本会随着窗口大小调整而自动换行。（如今的另一个区别是，印刷页面不会监视我们，尽管无疑有人正在为此努力。）

要为我们的布局引擎添加换行功能，假设我们固定了一行的宽度。如果子元素的总宽度大于行的宽度，布局引擎就需要让子元素换行。这假设列可以根据需要变得足够大，即我们可以垂直增长以弥补水平空间有限的不足。它还假设行的所有子元素都不宽于行的宽度；我们将在练习中探讨当它们不满足此条件时会发生什么。

我们的布局引擎通过转换树来管理换行。块的高度和宽度是固定的，所以它们保持不变。列也是如此，但由于它们可能有需要换行的子元素，表示列的类需要一个新方法：

```
export class WrappedBlock extends PlacedBlock {
  wrap () {
    return this
  }
}

export class WrappedCol extends PlacedCol {
  wrap () {
    const children = this.children.map(child => child.wrap())
    return new PlacedCol(...children)
  }
}
```

行承担所有繁重的工作。每个原始行都被替换为一个新行，该新行包含一个单列，其中有一个或多个行，每个行都是一行“换行单元格”（图 11.5）。当所有内容都能放在单行上时，这种替换是不必要的，但每次都编写执行此操作的代码是最简单的；我们将在练习中探讨如何使其更高效。

![](img/ef0b32257c91306664f4afb70f15ec6f_165_0.png)

图 11.5：通过引入新行和新列来换行。

我们新的可换行行的构造函数接受固定宽度，后跟子元素，并在被询问其大小时返回该固定宽度：

```
export class WrappedRow extends PlacedRow {
  constructor (width, ...children) {
    super(...children)
    assert(width >= 0,
      'Need non-negative width')
    this.width = width
  }

  getWidth () {
    return this.width
  }
}
```

换行将行的子元素放入桶中，然后将桶转换为一个由列组成的行，该列由行组成：

```
wrap () {
    const children = this.children.map(child => child.wrap())
    const rows = [ ]
    let currentRow = [ ]
    let currentX = 0

    children.forEach(child => {
        const childWidth = child.getWidth()
        if ((currentX + childWidth) <= this.width) {
            currentRow.push(child)
            currentX += childWidth
        } else {
            rows.push(currentRow)
            currentRow = [child]
            currentX = childWidth
        }
    })

    rows.push(currentRow)

    const newRows = rows.map(row => new PlacedRow(...row))
    const newCol = new PlacedCol(...newRows)
    return new PlacedRow(newCol)
}
```

我们再次带来所有先前的测试，并编写一些新测试来测试我们添加的功能：

```
it('wrap a row of two blocks that do not fit on one row', async () => {
    const fixture = new Row(
        3,
        new Block(2, 1),
        new Block(2, 1)
    )
    const wrapped = fixture.wrap()
    wrapped.place(0, 0)
    assert.deepStrictEqual(
      wrapped.report(),
      [
        ['row', 0, 0, 2, 2,
          ['col', 0, 0, 2, 2,
            ['row', 0, 0, 2, 1,
              ['block', 0, 0, 2, 1]
            ],
            ['row', 0, 1, 2, 2,
              ['block', 0, 1, 2, 2]
            ]
          ]
        ]
      ]
    )
  })
})
```

```
> stjs@0.1.0 test /u/stjs
> mocha #/test/test-*.js "-g" "wraps blocks"

wraps blocks
✓ wraps a single unit block
✓ wraps a large block
✓ wrap a row of two blocks that fit on one row
✓ wraps a column of two blocks
✓ wrap a grid of rows of columns that all fit on their row
✓ wraps a row of two blocks that do not fit on one row
✓ wrap multiple blocks that do not fit on one row

7 passing (10ms)
```

### 里氏替换原则

我们之所以能够像这样重用测试，是因为里氏替换原则，该原则指出，应该可以用派生类的对象替换程序中的对象而不会破坏任何东西。为了满足这一原则，新代码必须处理与旧代码相同的输入集，尽管它也可能能够处理更多输入。反之，其输出必须是旧代码所产生输出的子集，以便下游组件不会感到惊讶。以这种方式思考会导致一种称为“按契约设计”的方法论。

## 11.5 我们将支持哪个 CSS 子集？

终于到了为包含文本的页面设置样式的时候了。我们最终的 HTML 子集与之前一样，包含行、列和文本块。每个文本块有一行或多行文本；行数决定块的高度，最长行的长度决定其宽度。

行和列可以像真实 HTML 中一样具有 **属性**，每个属性必须有一个带引号的单个值。行不再采用固定宽度；相反，我们将使用我们的小型 CSS 子集来指定宽度。这三个类加起来只有 40 多行代码：

```
export class DomBlock extends WrappedBlock {
  constructor (lines) {
    super()
    this.lines = lines
    this.tag = 'text'
    this.rules = null
  }

  getWidth () {
    return Math.max(...this.lines.split('\n').map(line => line.length))
  }

  findRules (css) {
    this.rules = css.findRules(this)
  }
}

export class DomCol extends WrappedCol {
  constructor (attributes, ...children) {
    super(...children)
    this.attributes = attributes
    this.tag = 'col'
    this.rules = null
  }

  findRules (css) {
    this.rules = css.findRules(this)
    this.children.forEach(child => child.findRules(css))
  }
}

export class DomRow extends WrappedRow {
  constructor (attributes, ...children) {
    super(0, ...children)
    this.attributes = attributes
    this.tag = 'row'
    this.rules = null
  }

  findRules (css) {
    this.rules = css.findRules(this)
    this.children.forEach(child => child.findRules(css))
  }
}
```

我们将使用正则表达式来解析 HTML（尽管如我们在第 8 章中解释的，这是一种罪过⁷）。我们解析器的主体是：

```
import assert from 'assert'
import {
  DomBlock,
  DomCol,
  DomRow
} from './micro-dom.js'

const TEXT_AND_TAG = /(<[^>]*)(<[^>]*>)(.*)\/$/ms
const TAG_AND_ATTR = /<([^>]+)([^>]*)>/
const KEY_AND_VALUE = /\s*(\w+)="([^"]*)"\s*/g

const parseHTML = (text) => {
  const chunks = chunkify(text.trim())
  assert(isElement(chunks[0]),
    'Must have enclosing outer node')
  const node = makeNode(chunks[0])
  assert(remainder.length === 0,
    'Cannot have dangling content')
  return node
}

const chunkify = (text) => {
  const raw = []
  while (text) {
    const matches = text.match(TEXT_AND_TAG)
    if (!matches) {
      break
    }
    raw.push(matches[1])
    raw.push(matches[2])
    text = matches[3]
  }
  if (text) {
    raw.push(text)
  }
  const nonEmpty = raw.filter(chunk => (chunk.length > 0))
  return nonEmpty
}

const isElement = (chunk) => {
  return chunk && (chunk[0] === '<')
}

export default parseHTML
```

而完成大部分工作的两个函数是：

```
const makeNode = (chunks) => {
  assert(chunks.length > 0,
    'Cannot make nodes without chunks')

  if (!isElement(chunks[0])) {
    return [new DomBlock(chunks[0]), chunks.slice(1)]
  }

  const node = makeOpening(chunks[0])
  const closing = `</${node.tag}>`

  let remainder = chunks.slice(1)
  let child = null
  while (remainder && (remainder[0] !== closing)) {
    [child, remainder] = makeNode(remainder)
    node.children.push(child)
  }
}
```





```
assert(remainder && (remainder[0] === closing),
    'Node with tag ${node.tag} not closed')
    return [node, remainder.slice(1)]
}
```

和：

```
const makeOpening = (chunk) => {
    const outer = chunk.match(TAG_AND_ATTR)
    const tag = outer[1]
    const attributes = [...outer[2].trim().matchAll(KEY_AND_VALUE)]
        .reduce((obj, [all, key, value]) => {
        obj[key] = value
        return obj
    }, {})
    let Cls = null
    if (tag == 'col') {
    Cls = DomCol
    } else if (tag == 'row') {
    Cls = DomRow
    }
    assert(Cls !== null,
    'Unrecognized tag name ${tag}')
    return new Cls(attributes)
}
```

下一步是为 CSS 规则定义一个通用类，并为每种规则类型定义子类。从最高优先级到最低优先级，我们支持的三种规则类型分别通过 ID 识别特定节点、通过 class 属性识别节点类、通过元素名识别节点类型。我们通过给类编号的简单方法来跟踪哪些规则优先于哪些规则：

```
export class CssRule {
    constructor (order, selector, styles) {
    this.order = order
    this.selector = selector
    this.styles = styles
    }
}
```

ID 规则的查询选择器写作 #name，匹配类似 <tag id="name">...</tag> 的 HTML（其中 tag 为 row 或 col）：

```
export class IdRule extends CssRule {
    constructor(selector, styles) {
    assert(selector.startsWith('#') && (selector.length > 1),
        `ID rule ${selector} must start with # and have a selector`)
    super(IdRule.ORDER, selector.slice(1), styles)
    }
    match (node) {
    return ('attributes' in node) &&
        ('id' in node.attributes) &&
        (node.attributes.id === this.selector)
    }
}
IdRule.ORDER = 0
```

类规则的查询选择器写作 .kind，匹配类似 <tag class="kind">...</tag> 的 HTML。与真正的 CSS 不同，我们每个节点只允许一个类：

```
export class ClassRule extends CssRule {
    constructor(selector, styles) {
        assert(selector.startsWith('.') && (selector.length > 1),
        `Class rule ${selector} must start with . and have a selector`)
        super(ClassRule.ORDER, selector.slice(1), styles)
    }
    match (node) {
        return ('attributes' in node) &&
        (node.attributes.class === this.selector)
    }
}
ClassRule.ORDER = 1
```

最后，标签规则仅包含其适用的节点类型名称，不带任何标点符号：

```
export class TagRule extends CssRule {
    constructor(selector, styles) {
        super(TagRule.ORDER, selector, styles)
    }
    match (node) {
        return this.selector === node.tag
    }
}
TagRule.ORDER = 2
```

我们本可以构建另一个解析器来读取 CSS 的子集并将其转换为对象，但本章已经足够长，因此我们将以 JSON 形式编写规则：

```
{
    'row': { width: 20 },
    '.kind': { width: 5 },
    '#name': { height: 10 }
}
```

并构建一个将此表示形式转换为对象集合的类：

```
export class CssRuleSet {
    constructor(json, mergeDefaults = true) {
        this.rules = this.jsonToRules(json)
    }
    jsonToRules (json) {
        return Object.keys(json).map(selector => {
            assert(typeof selector === 'string' && (selector.length > 0),
            'Require non-empty string as selector')
            if (selector.startsWith('#')) {
                return new IdRule(selector, json[selector])
            }
            if (selector.startsWith('.')) {
                return new ClassRule(selector, json[selector])
            }
            return new TagRule(selector, json[selector])
        })
    }
    findRules (node) {
        const matches = this.rules.filter(rule => rule.match(node))
        const sorted = matches.sort((left, right) => left.order - right.order)
        return sorted
    }
}
```

我们的 CSS 规则集类还有一个方法，用于查找给定 DOM 节点的规则。该方法依赖于我们为类定义的优先级值，以便对其进行排序，从而找到最具体的规则。

以下是我们的最终测试集：

```
it('styles a tree of nodes with multiple rules', async () => {
  const html = [
    '<col id="name">',
    '<row class="kind"first\nsecond</col>',
    '<row class="fourth</col>',
    '</col>'
  ]

  const dom = parseHTML(html.join(''))
  const rules = new CssRuleSet({
    'kind': { height: 3 },
    '#name': { height: 5 },
    row: { width: 10 }
  })

  dom.findRules(rules)
  assert.deepStrictEqual(dom.rules, [
    new IdRule('#name', { height: 5 })
  ])
  assert.deepStrictEqual(dom.children[0].rules, [
    new ClassRule('.kind', { height: 3 }),
    new TagRule('row', { width: 10 })
  ])
  assert.deepStrictEqual(dom.children[1].rules, [
    new TagRule('row', { width: 10 })
  ])
})
```

如果我们继续开发，将重写单元格的 getWidth 和 getHeight 方法以关注样式。我们还需要决定如何处理未定义任何样式的单元格：使用默认值、将其标记为错误，或根据子节点的内容做出选择。我们将在练习中探讨这些可能性。

> **这一切的起点**
>
> 本章的主题是这本书成长的种子之一（另一个是第 20 章讨论的调试器）。与 CSS 斗争了几年之后，我开始思考它是否真的必须如此复杂。这个问题引出了其他问题，最终导致了这一切。寓意是，要小心你所祈求的。

## 11.6 练习

### 重构节点类

重构用于表示块、行和列的类，使其：

- 1. 它们都派生自一个共同的父类。
- 2. 所有共同行为都在该父类中定义（即使只是占位符方法）。

### 处理规则冲突

修改规则查找机制，以便如果定义了两个冲突规则，则后定义的规则优先。例如，如果 row.bold 有两个定义，则 CSS 的 JSON 表示中最后出现的那个获胜。

### 处理任意标签

修改现有代码以处理任意 HTML 元素。

- 1. 解析器应识别 <anyTag>...</anyTag>。
- 2. 不再为行和列分别定义类，而应只有一个 Node 类，其 tag 属性标识其类型。

### 回收节点

修改包装代码，以便仅在需要时才创建新行和新列。例如，如果宽度为 10 的行包含字符串“fits”的文本节点，则不会插入新行和新列。

### 渲染空白背景

修改渲染代码，以便仅显示块节点中的文本，即行和列中的空白区域渲染为空格。

### 文本裁剪

- 1. 修改包装和渲染代码，以便如果文本块过宽而可用空间不足，则多余字符被裁剪。例如，如果宽度为 5 的列包含一行“unfittable”，则仅显示“unfit”。
- 2. 扩展你的解决方案，根据需要在空格处换行，以避免裁剪。

### 双向渲染

修改现有软件，以便根据请求执行从左到右或从右到左的渲染。

### 等尺寸

修改现有代码以支持弹性列，即行中的所有列自动调整为相同宽度。如果列数不能被行宽整除，则尽可能从左到右均匀分配额外空间。

### 填充元素

修改现有代码，使其：

- 1. 作者可以为行和列元素定义 padding 属性。
- 2. 渲染节点时，在内容的四周各添加相应数量的空格。

例如，HTML <row>text</row> 将渲染为：

```
+-----+
|     |
| text|
|     |
+-----+
```

其中线条显示渲染的外边框。

### 绘制边框

修改现有代码，以便元素可以指定 border: true 或 border: false（后者为默认值）。如果元素的 border 属性为 true，则使用虚线边框绘制。例如，如果 row 的 border 属性为 true，则 <row>text</row> 将渲染为：

```
+-----+
| text|
|     |
+-----+
```

- 2. 扩展你的解决方案，以便如果两个相邻单元格都有边框，则只绘制一个边框。例如，如果 col 的 border 属性为 true，则：

```
<row><col>left</col><col>right</col></row>
```

将渲染为：

```
+-----+-----+
|left |right|
+-----+-----+
```




## Taylor & Francis
Taylor & Francis 集团
http://taylorandfrancis.com

# 12 文件插值器

Terms defined:
- 头文件
- 文学化编程
- 加载器
- 沙箱
- 搜索路径
- shell 变量

这些课程中的许多示例太长，无法在印刷页面的一个代码块中舒适地显示，因此我们需要一种方法将它们拆分开。作为一项实验，我们编写了一个自定义模块加载器，它读取包含特殊格式注释的源文件，然后在运行代码之前读取并插入这些注释中指定的文件（图 12.1）。现代编程语言不这样工作，但 C 和 C++ 使用头文件这样做，静态站点生成器（第 9 章）也这样做以共享 HTML 片段。

我们源文件中的特殊注释包含要放在显示版本中的文本以及加载时要包含的文件：

```
class Something {
  /** constructor + constructor.js **/
  ...
  /** a long method + long_method.js **/
  ...
  /** another method + another_method.js **/
}
```

我们让它工作起来了，但决定在这本书中采用不同的方法。绊脚石是样式检查工具 ESLint¹ 不知道如何处理我们的包含，因此我们要么修改它，要么构建自己的样式检查器。（我们实际上会在第 14 章这样做，但不会走得像 ESLint 那么远。）

尽管这是一条死路，但包含工具是展示 JavaScript 如何将源代码转换为可执行内容的好方法。我们在接下来的几章中需要能够做到这一点，所以我们不如现在就解决它。

## 12.1 我们如何动态评估 JavaScript？

我们希望按网页和印刷品中的原样显示文件，但在使用 import 加载时插入特殊注释中引用的文件。为此，我们需要了解 JavaScript 程序的生命周期。当我们请求一个文件时，Node² 读取文本，将其翻译成可运行的指令，并运行这些指令。我们可以随时使用名为 eval 的函数执行第二步和第三步，该函数将字符串作为输入，并将其作为程序的一部分来执行（图 12.2）。

![](img/ef0b32257c91306664f4afb70f15ec6f_176_0.png)

图 12.1：包含代码片段以创建可运行程序。

> > **这不是个好主意**
> 
> eval 是一个安全风险：任意代码可以做任意事情，因此如果我们获取用户输入的字符串并在不进行任何检查的情况下执行它，它可能会将我们的书签列表发送给世界各地的坏人，擦除我们的硬盘，或做代码能做的任何其他事情（几乎就是任何事情）。浏览器会尽最大努力在沙箱中运行代码以确保安全，但 Node 不会，因此由我们来（非常）小心。

要看 eval 的实际效果，让我们评估一个表达式：

```
console.log(eval('2 + 2'))
```

```
4
```

请注意，传给 eval 的输入不是 2 + 2，而是一个包含数字 2、一个空格、一个加号、另一个空格和另一个 2 的字符串。当我们调用 eval 时，它使用与 Node 用于我们的程序完全相同的解析器来翻译这个字符串，并立即运行结果。

我们可以通过动态构建字符串来使示例更有趣一些：

```
const x = 1
const y = 3
const z = 5
for (const name of ['x', 'y', 'z', 'oops']) {
  const expr = `${name} + 1`
  console.log(name, '+ 1 =', eval(expr))
}
```

文件中的程序
console.log( 'normal' )

内存中的字符串
"console.log( 'normal' )"

正常操作

内存中的指令
CREATE temp_01 STRING 'normal'
CREATE temp_02 LOOKUP 'console' 'log'
CALL temp_02 PARAMS temp_01 END

输出
normal

内存中的字符串
"eval(console.log( 'normal' ))"

使用 eval

内存中的指令
CREATE temp_01 STRING 'console.log( "normal" )'
CREATE temp_02 BUILTIN 'eval'
CALL temp_02 PARAMS temp_01 END

内存中的指令
CREATE temp_01 STRING 'normal'
CREATE temp_02 LOOKUP 'console' 'log'
CALL temp_02 PARAMS temp_01 END

输出
normal

图 12.2：eval 与正常翻译和执行的对比。

```
x + 1 = 2
y + 1 = 4
z + 1 = 6
undefined:1
oops + 1
-
ReferenceError: oops is not defined
    at eval (eval at <anonymous> \
    (/u/stsja/file-interpolator/eval_loop.js:7:30), <anonymous>:1:1:1)
    at /u/stsja/file-interpolator/eval-loop.js:7:30
    at ModuleJob.run (internal/modules/esm/module_job.js:152:23)
    at async Loader.import (internal/modules/esm/loader.js:166:24)
    at async Object.loadESM (internal/process/esm_loader.js:88:5)
```

循环第一次运行时，字符串是 'x + 1'；由于作用域中有一个名为 x 的变量，eval 执行加法并打印结果。变量 y 和 z 的情况也是如此，但当我们尝试评估字符串 'oops + 1' 时会出错，因为作用域中没有名为 oops 的变量。

eval 可以使用调用时作用域中的任何变量，但它定义的变量会怎样呢？这个示例创建了一个名为 x 的变量并运行 console.log 来显示它，但如输出所示，x 是 eval 调用的局部变量，就像函数内部创建的变量只在该函数调用期间存在一样：

```
const code = `
const x = 'hello'
console.log('x in eval is', x)
`
eval(code)
console.log('typeof x after eval', typeof x)
```

```
x in eval is hello
typeof x after eval undefined
```

但是，eval 可以像函数修改全局变量一样修改被评估文本之外定义的变量：

```
let x = "original"
eval("x = 'modified'")
console.log('x after eval is', x)
```

```
x after eval is modified
```

这意味着，如果我们给 eval 的文本修改了在文本之外定义的结构，那么该更改会超出 eval 调用的生命周期：

```
const seen = {}
for (const name of ['x', 'y', 'z']) {
  const expr = `seen["${name}"] = ${name}.toUpperCase()`
  eval(expr)
}
console.log(seen)
```

```
{ x: 'X', y: 'Y', z: 'Z' }
```

迄今为止的所有示例都评估了嵌入在程序本身中的字符串，但 eval 不在乎其输入来自哪里。让我们将执行修改的代码移动到 to-be-loaded.js：

```
// Modify a global structure defined by whoever loads us.
from_loaded_file = 'from loaded file'
```

这本身不起作用，因为未定义 Seen：

```
/usr/stjs/file-interpolator/to-be-loaded.js:3
Seen.from_loaded_file = 'from loaded file'
^
ReferenceError: Seen is not defined
at /usr/stjs/file-interpolator/to-be-loaded.js:3:1
at ModuleJob.run (internal/modules/esm/module_job.js:152:23)
at async Loader.import (internal/modules/esm/loader.js:166:24)
at async Object.loadESM (internal/process/esm_loader.js:68:5)
```

但是，如果我们在定义 Seen 之后读取文件并 eval 文本，它就会按我们想要的方式工作：

```
import fs from 'fs'

const Seen = {}

const filename = process.argv[2]
const content = fs.readFileSync(filename, 'utf-8')
console.log('before eval, Seen is', Seen)
eval(content)
console.log('after eval, Seen is', Seen)
```

```
node does-the-loading.js to-be-loaded.js
```

```
before eval, Seen is {}
after eval, Seen is { from_loaded_file: 'from loaded file' }
```

## 12.2 我们如何管理文件？

本书中的源文件足够小，我们不必担心重复读取它们，但我们希望在大型系统中或可能存在网络延迟时避免不必要的重复读取。通常的方法是使用我们在第 4 章中首次遇到的单例模式创建一个缓存。每当我们想要读取文件时，我们会检查它是否已在缓存中（图 12.3）。如果是，我们使用该副本；如果不是，我们读取它并使用文件路径作为查找键将其添加到缓存中。

我们可以只用几行代码编写一个简单的缓存：

```
import fs from 'fs'

class Cache {
  constructor () {
    this.loaded = new Map()
  }

  need (name) {
    if (this.loaded.has(name)) {
      console.log(`returning cached value for ${name}`)
      return this.loaded.get(name)
    }
    console.log(`loading ${name}`)
    const content = fs.readFileSync(name, 'utf-8')
    const result = eval(content)
    this.loaded.set(name, result)
    return result
  }
}

const cache = new Cache()

export default (name) => {
  return cache.need(name)
}
```

![](img/ef0b32257c91306664f4afb70f15ec6f_180_0.png)

图 12.3：使用单例模式实现已加载文件的缓存。

但是，由于我们使用 eval，无法依赖 export 来使内容对程序其余部分可用。相反，我们依赖于 eval 调用的结果是最后一个评估表达式的值这一事实。由于单独的变量名会评估为变量的值，我们可以创建一个函数，然后使用其名称从评估的文件中“导出”它：

```
// Define.
const report = (message) => {
  console.log(`report in import-01.js with message "${message}"`)
}

// Export .
report



![](img/ef0b32257c91306664f4afb70f15ec6f_181_0.png)

要测试我们的程序，我们使用`import`加载缓存的实现，然后使用它来加载和评估另一个文件。此示例期望该“其他文件”定义一个函数，我们调用该函数以显示一切正常：

```
import need from './need-simple.js'
const imported = need('./import-simple.js')
imported('called from test-simple.js')
```

```
node test-simple.js
```

## 12.3 我们如何查找文件？

我们示例中包含的每个文件都与包含它的文件位于同一目录中，但在 C/C++ 或页面模板系统中，我们可能在几个不同的位置包含某个特定文件。我们不希望将所有文件都放在一个目录中，因此需要一种方法来指定查找被包含文件的位置。

一种选择是使用相对路径，但另一种选择是给我们的程序一个要查找的目录列表。这称为**搜索路径**，许多程序都使用它，包括 Node 本身。按照惯例，在 Unix 上搜索路径写为用冒号分隔的目录列表，在 Windows 上使用分号。如果包含文件的路径以 `/.` 开头，我们在本地查找它；否则，我们按顺序遍历搜索路径中的目录，直到找到名称匹配的文件（图 12.4）。

> **那就是现状**
> 
> 上述段落中关于搜索路径的规则是一种惯例：多年前有人这样做，此后（几乎）所有人都模仿了它。我们可以用其他方式实现搜索路径，但与配置文件格式、变量命名惯例以及许多其他事物一样，世界最后需要的就是更多创新。

由于缓存负责查找文件，它也应该处理搜索路径。类的大纲保持不变：

```
import fs from 'fs'
import path from 'path'
```

```
class Cache {
  constructor () {
    this.loaded = new Map()
    this.constructSearchPath()
  }

  need (fileSpec) {
    if (this.loaded.has(fileSpec)) {
      console.log('returning cached value for ${fileSpec}')
      return this.loaded.get(fileSpec)
    }

    console.log('loading value for ${fileSpec}')
    const filePath = this.find(fileSpec)
    const content = fs.readFileSync(filePath, 'utf-8')
    const result = eval(content)
    this.loaded.set(fileSpec, result)
    return result
  }
}

const cache = new Cache()

export default (fileSpec) => {
  return cache.need(fileSpec)
}
```

要获取搜索路径，我们查找 shell 变量 NEED_PATH。（将 shell 变量名写为大写是另一种惯例。）如果 NEED_PATH 存在，我们按冒号将其拆分以创建目录列表：

```
constructSearchPath () {
  this.searchPath = []
  if ('NEED_PATH' in process.env) {
    this.searchPath = process.env.NEED_PATH
      .split(':')
      .filter(x => x.length > 0)
  }
}
```

当我们需要查找文件时，首先检查路径是否为本地路径。如果不是，我们按顺序尝试搜索路径中的目录：

```
constructSearchPath () {
  this.searchPath = []
  if ('NEED_PATH' in process.env) {
    this.searchPath = process.env.NEED_PATH
      .split(':')
      .filter(x => x.length > 0)
    }
}
```

要测试这一点，我们将要导入的文件放在名为 modules 的子目录中：

```
// Define.
const report = (message) => {
  console.log('in LEFT with message "${message}"')
}

// Export.
report
```

然后将执行导入的文件放在当前目录中：

```
import need from './need-path.js'
const imported = need('./imported-left.js')
imported('called from test-import-left.js')
```

我们现在需要设置变量 NEED_PATH。在 shell 中有多种方法可以做到这一点；如果我们只需要变量存在于单个命令中，最简单的方法是将其写为：

```
NAME=value command
```

在命令之前（同一行）。以下是使用 $PWD 获取当前工作目录的 shell 命令，用于运行我们的测试用例：

```
NEED_PATH=$PWD/modules/ node test-import-left.js
```

```
loading value for imported-left.js
trying /u/staj/file-interpolator/modules/imported-left.js for \
imported-left.js
in LEFT with message "called from test-import-left.js"
```

现在让我们在 modules 目录中创建第二个可导入文件：

```
// Define.
const report = (message) => {
  console.log('in RIGHT with message "${message}"')
}

// Export.
report
```

并加载它两次以检查缓存是否有效：

```
import need from './need-path.js'
const imported = need('./imported-right.js')
imported('called from test-import-right.js')

const alsoImported = need('./imported-right.js')
alsoImported('called from test-import-right.js')
```

```
loading value for imported-right.js
trying /u/staj/file-interpolator/modules/imported-right.js for \
imported-right.js
in RIGHT with message "called from test-import-right.js"
returning cached value for imported-right.js
in RIGHT with message "called from test-import-right.js"
```

一旦有了这些机制，插值文件就很简单了。我们修改 Cache.find 以返回目录和文件路径，然后添加一个 interpolate 方法来替换特殊注释：

```
class Cache {
  // ...
  return outer.replace(Cache.INTERPOLATE_PAT,
    (match, comment, filename) => {
      filename = filename.trim()
      const filePath = path.join(fileDir, filename)
      if (!fs.existsSync(filePath)) {
        throw new Error(`Cannot find ${filePath}`)
      }
      const inner = fs.readFileSync(filePath, 'utf-8')
      return inner
    }
  )
}
Cache.INTERPOLATE_PAT = /\/\*+(.+?)\*\//g
```

我们现在可以有一个如下文件：

```
class Example {
  constructor (msg) {
    this.constructorMessage = msg
  }
  //** top method + import-interpolate-topmethod.js **/
  //** bottom method + import-interpolate-bottommethod.js **/
}
Example
```

以及子文件如下：

```
topMethod (msg) {
  this.bottomMethod(`topMethod ${msg}`)
}
```

以及这个：

```
bottomMethod (msg) {
  console.log(`bottomMethod ${msg}`)
}
```

让我们测试一下：

```
node test-import-interpolate.js
```

```
(bottomMethod (topMethod called from test-import-interpolate.js))
```

当此程序运行时，其生命周期如下：

- 1. Node 开始运行 test-import-interpolate.js。
- 2. 它看到 need-interpolate 的导入，因此读取并评估该代码。
- 3. 这样做创建了一个单例缓存对象。
- 4. 程序随后调用 need('./import-interpolate.js')。
- 5. 这会检查缓存：没有，里面什么都没有。
- 6. 因此它加载 import-interpolate.js。
- 7. 它在文本中找到两个特殊格式的注释...
- 8. ...因此它加载每个注释描述的文件，并将文本插入到注释位置。
- 9. 现在它有了完整文本，调用 `eval`...
- 10. ...并将 `eval` 的结果（一个类）存储在缓存中。
- 11. 它还返回该类。
- 12. 然后我们创建该类的实例并调用其方法。

这有效，但正如我们在介绍中所说，我们决定不使用它，因为它与其他工具配合不佳。没有软件是孤立存在的；当我们评估设计时，我们总是要问它如何与我们拥有的其他一切契合。

## 12.5 我们改做了什么？

与插值文件片段不同，我们根据特殊格式的注释（如下面所示的 `<fragment>...</fragment>` 对）来提取或擦除常规 JavaScript 文件的部分内容。

```
class Example {
  constructor (name) {
    this.name = name
  }
}
// <fragment>
fragment (message) {
  console.log('$name: ${message}')
}
} // </fragment>
}
```

选择我们要显示的文件部分的代码是我们页面模板系统的一部分。每次构建此站点的 Web 版本时，它都会重新提取代码以供显示，这确保我们始终显示示例当前版本中的内容。但是，该系统不会自动更新代码的描述：如果我们写“它执行 X”，然后修改代码以执行 Y，我们的课程可能会不一致。文学编程被发明出来试图防止这种情况发生，但它从未真正流行起来——不幸的是，当今大多数自称“文学”的编程系统只实现了 Donald Knuth 原始愿景的一部分。

## 12.6 练习

### 安全问题

- 1. 编写一个函数 `loadAndRun`，它读取一个文件，对其进行评估，并返回结果。





- 2. 创建一个文件 `trust-me.js`，在被求值时打印 “nothing happening here”，但也会删除名为 `target` 的目录中的所有内容。
- 3. 使用 `mock-fs` 为此编写测试。

执行此练习时请小心。

### 加载函数

编写一个函数，读取包含单参数函数的文件，如下所示：

```javascript
addOne: (x) => x + 1
halve: (x) => x / 2
array: (x) => Array(x).fill(0)
```

并返回一个包含可调用函数的对象。

### 注册函数

编写一个函数，加载一个或多个包含函数定义的文件，如下所示：

```javascript
const double = (x) => {
  return 2 * x
}

EXPORTS.append(double)
```

并返回一个包含所有加载函数的列表。

### 缩进包含

修改文件包含系统，使包含内容的缩进量与包含注释相同。例如，如果包含文件为：

```javascript
const withLogging = (args) => {
  /** logging call + logging.js **/
}

withLogging
```

而被包含文件为：

```javascript
console.log('first message')
console.log('second message')
```

则结果将为：

```javascript
const withLogging = (args) => {
  console.log('first message')
  console.log('second message')
}

withLogging
```

即，包含的所有行都将缩进以匹配第一行。

4 https://www.npmjs.com/package/mock-fs

### 从子目录插值

修改文件插值器，以便可以使用相对路径从子目录中包含代码片段。

### 递归搜索包含

- 1. 修改文件插值器，使其递归搜索搜索路径上目录的所有子目录以查找包含内容。
- 2. 解释为什么这是一个坏主意。

### 定义变量

修改文件包含系统，以便用户可以传入一个包含名称-值对的 `Map`，并将这些值插值到正在加载的文件的文本中。要插值一个值，被包含的文件必须使用 `@@name@@`。

### 指定标记

修改文件包含系统，以便用户可以覆盖包含注释标记。例如，用户应能够指定使用 `/*!` 和 `*/` 来标记包含内容。（这通常用于需要显示包含标记而不将其解释的教程中。）

### 递归包含

修改文件插值器以支持递归包含，即处理正在被包含的文件中的包含标记。请务必检查无限包含的情况。

### 切片文件

编写一个函数，读取包含特殊格式注释的 JavaScript 源文件（如下所示），并提取指定部分。

```javascript
const toBeLeftOut = (args) => {
  console.log('this should not appear')
}

// <keepThis>
const toBeKept = (args) => {
  console.log('only this function should appear')
}
// </keepThis>
```

用户应能够指定任何想要的标签，如果该标签出现多次，则所有标记有该标签的部分都应被保留。（这是我们为本书采用的方法，而不是文件插值。）

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

# 模块加载器

已定义术语：绝对路径、别名、循环依赖、闭包、有向图、封装、立即调用函数表达式、内部函数、最近最少使用缓存、命名空间、插件架构。

第 12 章展示了如何使用 `eval` 动态加载代码。我们可以使用它来构建 JavaScript `require` 函数的自定义版本。我们的函数将源文件名作为参数，并返回该文件导出的内容。此类函数的关键要求是避免意外覆盖内容：如果我们只是 `eval` 一段代码，而它碰巧给名为 `x` 的变量赋值，那么程序中已有的任何名为 `x` 的内容都可能被覆盖。因此，我们需要一种方式来 **封装** 正在加载的内容。我们的方法基于 [Casciano2020]，其中还包含大量其他有用信息。

## 13.1 如何实现命名空间？

**命名空间**是程序中与其他命名空间隔离的一组名称集合。大多数现代语言将命名空间作为内置功能提供，以便程序员不会意外互相踩踏。JavaScript 不提供，因此我们必须自己实现。

我们可以使用 **闭包** 来实现这一点。每个函数都是一个命名空间：函数内部定义的变量与函数外部定义的变量不同（图 13.1）。如果我们在函数内部创建要管理的变量，然后在第一个函数内部定义另一个函数并返回该 **内部函数**，那么该内部函数将是唯一引用这些变量的内容。

```javascript
const outer = (amount) => {
    const inner = (value) => {
        return value + amount
    }
}

const adder = outer(5)
adder(10)
```

![](img/ef0b32257c91306664f4afb70f15ec6f_189_0.png)

图 13.1：使用闭包创建私有变量。

例如，让我们创建一个始终将相同字符串追加到其参数的函数：

```javascript
const createAppender = (suffix) => {
    const appender = (text) => {
        return text + suffix
    }
    return appender
}
```

```javascript
const exampleFunction = createAppender(' and that')
console.log(exampleFunction('this'))
console.log('suffix is ', suffix)
```

运行时，分配给参数 `suffix` 的值仍然存在，但只能由内部函数访问：

```
this and that
/w/stjs/module-loader/manual-namespacing.js:10
console.log('suffix is ', suffix)
~
ReferenceError: suffix is not defined
    at /w/stjs/module-loader/manual-namespacing.js:10:26
    at ModuleJob.run (internal/modules/esm/module_job.js:152:23)
    at async Loader.import (internal/modules/esm/loader.js:166:24)
    at async Object.loadESM (internal/process/esm_loader.js:68:5)
```

我们可以要求每个模块都定义一个类似这样的设置函数供用户调用，但得益于 eval，我们可以将文件内容包装在一个函数中并自动调用它。为此，我们将创建一个称为 **立即调用函数表达式**（IIFE）的东西。语法 `() => {...}` 定义一个函数。如果我们将定义放在括号中，然后紧跟另一对括号：

```javascript
(() => {...})()
```

我们就有了定义无参数函数并立即调用它的代码。我们可以使用此技巧在一步中实现与前面示例相同的效果：

```javascript
const contents = (() => {
  const privateValue = 'private value'
  const publicValue = 'public value'
  return { publicValue }
})()
console.log(`contents.publicValue is ${contents.publicValue}`)
console.log(`contents.privateValue is ${contents.privateValue}`)
```

```
contents.publicValue is public value
contents.privateValue is undefined
```

### 澄清解析器

原始定义周围的额外括号强制解析器按正确顺序求值；如果我们写：

```javascript
() => {...}()
```

那么 JavaScript 将其解释为函数定义后跟空表达式，而不是对刚刚定义的函数的立即调用。

| loader.js | source.js |
| :--- | :--- |
| 1 const loadModule = (filename) => { | module.exports = 'hello' |
| 2   const source = ...read file... | |
| 3   const result = {} | |
| 4   const fullText = `...` | |
| 5   eval(fullText) | |
|    return result.exports | |
| } | |

图 13.2：使用 IIFE 封装模块并获取其导出（第 1 部分）。

| variables | values |
| :--- | :--- |
| filename | "source.js" |
| source | "module.exports = 'hello'" |
| result | {} |
| fullText | ((module) => {module.exports = 'hello'})(result) |
| result | (exports: 'hello') |

图 13.3：使用 IIFE 封装模块并获取其导出（第 2 部分）。

## 13.2 如何加载模块？

我们希望正在加载的模块通过赋值给 module.exports 来导出名称，就像 require 所做的那样，因此我们需要提供一个名为 module 的对象并创建一个 IIFE。（我们将稍后处理模块加载其他模块的问题。）我们的 loadModule 函数接受文件名并返回新创建的模块对象；我们构建并 eval 的函数的参数必须称为 module，以便我们可以赋值给 module.exports。为了清晰起见，我们在 loadModule 中将传入的对象称为 result。

```javascript
import fs from 'fs'

const loadModule = (filename) => {
  const source = fs.readFileSync(filename, 'utf-8')
  const result = {}
  const fullText = `((module) => {${source}})(result)`
  console.log(`full text for eval:\n${fullText}\n`)
  eval(fullText)
  return result.exports
}

export default loadModule





图 13.2 和图 13.3 展示了我们迄今为止的加载器结构。我们可以使用这段代码进行测试：

```
const publicValue = 'public value'
const privateValue = 'private value'
const publicFunction = (caller) => {
  return `publicFunction called from ${caller}`
}

module.exports = { publicValue, publicFunction }
```

以及这个短程序来加载测试并检查其导出：

```
import loadModule from './../load-module-only.js'
const result = loadModule(process.argv[2])
console.log('result.publicValue is ${result.publicValue}')
console.log('result.privateValue is ${result.privateValue}')
console.log(result.publicFunction('main'))
```

```
node test-load-module-only.js small-module.js
```

完整文本用于 eval：
```
((module) => {const publicValue = 'public value'
const privateValue = 'private value'
const publicFunction = (caller) => {
  return `publicFunction called from ${caller}`
})
module.exports = { publicValue, publicFunction }
})(result)
result.publicValue is public value
result.privateValue is undefined
publicFunction called from main
```

## 13.3 我们需要处理循环依赖吗？

如果我们正在加载的代码加载了其他代码怎么办？我们可以将谁需要谁的网络可视化为有向图：如果 X 需要 Y，我们就从 X 画一条箭头到 Y。然而，与我们在第 10 章中遇到的有向无环图不同，这些图可以包含循环：如果 X 依赖于 Y，而 Y 直接或间接依赖于 X，我们就说存在循环依赖。这看起来可能毫无意义，但在插件架构中很容易出现：包含主程序的文件加载一个扩展，而该扩展调用定义在包含主程序的文件中的实用函数。

大多数编译型语言可以轻松处理循环依赖：它们将每个模块编译为低级指令，然后在运行任何内容之前链接这些指令以解析依赖关系（图 13.4）。但是，解释型语言通常在加载时运行代码，因此如果 X 正在加载 Y，而 Y 尝试调用 X，X 可能（完全）尚不存在。

![](img/ef0b32257c91306664f4afb70f15ec6f_193_0.png)

图 13.4：测试循环导入。

循环依赖在 Python¹ 中可以工作，但只能算是勉强。让我们创建两个名为 major.py 和 minor.py 的文件：

```python
### major.py

import minor

def top():
    print("top")
    minor.middle()

def bottom():
    print("bottom")

top()
```

```python
### minor.py

import major

def middle():
    print("middle")
    major.bottom()

major.bottom()
```

当我们从命令行运行 major.py 时，加载失败：

```
top
Traceback (most recent call last):
  File "major.py", line 3, in <module>
    import minor
  File "/u/stsj/module-loader/checking/minor.py", line 3, in <module>
    import major
  File "/u/stsj/module-loader/checking/major.py", line 12, in <module>
    top()
  File ".../stsj/module-loader/checking/major.py", line 7, in top
    minor.middle()
AttributeError: module 'minor' has no attribute 'middle'
```

但在交互式解释器中可以工作：

```
$ python
>>> import major
top
middle
bottom
```

JavaScript 中的等效测试也有两个文件：

```javascript
// major.js
// { const middle } = require('./minor')

const top = () => {
  console.log('top')
  middle()
}

const bottom = () => {
  console.log('bottom')
}

top()

module.exports = { top, bottom }
```

```javascript
// minor.js
const { bottom } = require('./major')

const middle = () => {
  console.log('middle')
  bottom()
}

module.exports = { middle }
```

它在命令行上失败：

```
top
middle
/u/stjs/module-loader/checking/minor.js:6
bottom()

TypeError: bottom is not a function
    at middle (/u/stjs/module-loader/checking/minor.js:6:3)
    at top (/u/stjs/module-loader/checking/major.js:6:3)
    at Object.<anonymous> (/u/stjs/module-loader/checking/major.js:13:1)
    at Module._compile (internal/modules/cjs/loader.js:1063:30)
    at Object.Module.extensions..js
(internal/modules/cjs/loader.js:1092:10)
    at Module.load (internal/modules/cjs/loader.js:928:32)
    at Function.Module._load (internal/modules/cjs/loader.js:769:14)
    at Function.executeUserEntryPoint [as runMain]
(internal/modules/run_main.js:72:12)
    at internal/main/run_main_module.js:17:47
```

在交互式解释器中也会失败（这更一致）：

```
$ node
> require('./major')
top
middle
/u/stjs/module-loader/checking/minor.js:6
bottom()

TypeError: bottom is not a function
    at middle (/u/stjs/module-loader/checking/minor.js:6:3)
    at Object.<anonymous> (/u/stjs/module-loader/checking/major.js:6:3)
    at Object.<anonymous> (/u/stjs/module-loader/checking/major.js:13:1)
    at Module._compile (internal/modules/cjs/loader.js:1063:30)
    at Object.Module.extensions..js
(internal/modules/cjs/loader.js:1092:10)
    at Module.load (internal/modules/cjs/loader.js:928:32)
    at Function.Module._load (internal/modules/cjs/loader.js:769:14)
    at Module.require (internal/modules/cjs/loader.js:952:19)
    at require (internal/modules/cjs/helpers.js:88:18)
    at [stdin]:1:1
```

因此，我们不会尝试处理循环依赖。但是，我们会检测它们并生成一条合理的错误消息。

> ### import 与 require
> 
> 循环依赖在 JavaScript 的 import 语法中可以工作，因为我们可以分析文件以确定谁需要什么，将所有内容加载到内存中，然后解析依赖关系。我们无法对基于 require 的代码这样做，因为有人可能会创建一个别名并通过该别名调用 require，或者对包含 require 调用的字符串求值。（当然，他们也可以对 import 的函数版本做这些事情。）

## 13.4 一个模块如何加载另一个模块？

虽然我们不会处理循环依赖，但模块确实需要能够加载其他模块。为了实现这一点，我们需要为模块提供一个名为 `require` 的函数，以便它在加载时调用。与第 12 章一样，这个函数会检查缓存，看看请求的文件是否已经加载。如果没有，它会加载并保存；无论如何，它都会返回结果。

我们的代码需要小心如何标识文件，以便能够检测使用不同名称的重复加载尝试。例如，假设 `major.js` 加载了 `subdir/first.js` 和 `subdir/second.js`。当 `subdir/second.js` 加载 `./first.js` 时，我们的系统需要意识到它已经有那个文件了，尽管路径看起来不同。我们将使用 **绝对路径** 作为缓存键，以便每个文件都有一个唯一且可预测的键。

为了减少混淆，我们将把我们的函数命名为 `need` 而不是 `require`。为了在模块加载时使缓存可用，我们将把它作为 `need` 的一个属性。（请记住，在 JavaScript 中，函数只是另一种对象；每个函数会自动获得几个属性，我们随时可以添加更多。）由于我们使用内置的 Map 类作为缓存，`need` 的完整实现只有 15 行长：

```
import path from 'path'
import loadModule from './load-module.js'
const need = (name) => {
  const absPath = path.resolve(name)
  if (!need.cache.has(absPath)) {
    const contents = loadModule(absPath, need)
    need.cache.set(absPath, contents)
  }
  return need.cache.get(absPath)
}
need.cache = new Map()
export default need
```

我们现在需要修改 LoadModule，使其将我们的函数 need 作为参数。（同样，为了清晰起见，我们的模块将调用 need('something.js') 而不是 require('something')。）让我们用同一个不需要其他任何东西的小模块进行测试，以确保我们没有弄坏任何东西：

```
import need from './need'
const small = need('./small-module.js')
console.log('small.publicValue is ${small.publicValue}')
console.log('small.privateValue is ${small.privateValue}')
console.log(small.publicFunction('main'))
```

完整文本用于 eval：
```
((module, need) => {
const publicValue = 'public value'

const privateValue = 'private value'

const publicFunction = (caller) => {
return `publicFunction called from ${caller}`
}

module.exports = { publicValue, publicFunction }
})(result, need)
small.publicValue is public value
small.privateValue is undefined
publicFunction called from main
```

如果我们用一个 *确实* 加载其他东西的模块进行测试呢？

```
import need from './need'
const small = need('./small-module.js')
const large = (caller) => {
console.log(`large from ${caller}`)
small.publicFunction(`${caller} to large`)
}
export default large
```

```
import need from './need.js'
const large = need('./large-module.js')
console.log(large('main'))
```

完整文本用于 eval：
```
((module, need) => {
import need from './need'
const small = need('./small-module.js')
```



```
const large = (caller) => {
  console.log('large from ${caller}')
  small.publicFunction('${caller} to large')
}

export default large

})(result, need)

undefined:2
import need from './need'
^^^^^^
SyntaxError: Cannot use import statement outside a module
at loadModule (/u/stjs/module-loader/load-module.js:8:8)
at need (/u/stjs/module-loader/need.js:8:22)
at /u/stjs/module-loader/test-need-large-module.js:3:15
at ModuleJob.run (internal/modules/esm/module_job.js:152:23)
at async Loader.import (internal/modules/esm/loader.js:166:24)
at async Object.loadESM (internal/process/esm_loader.js:68:5)
```

这行不通，因为 import 只能在程序的顶层使用，不能在函数内部使用。因此，我们的系统只能通过调用 need 来运行已加载的模块：

```
const small = need('./small-module.js')
const large = (caller) => {
  return small.publicFunction('large called from ${caller}')
}

module.exports = large
```

```
import need from './need.js'

const large = need('./large-needless.js')
console.log(large('main'))
```

用于 eval 的完整文本：

```
((module, need) => {
  const small = need('./small-module.js')

  const large = (caller) => {
    return small.publicFunction('large called from ${caller}')
  }

  module.exports = large

})(result, need)
```

用于 eval 的完整文本：

```
((module, need) => {
  const publicValue = 'public value'

  const privateValue = 'private value'

  const publicFunction = (caller) => {
    return `publicFunction called from ${caller}`
  }

  module.exports = { publicValue, publicFunction }
}))(result, need)
```

public 函数从 large 调用，large 从 main 调用

> > "它如此深奥以至于毫无意义"
> 
> 本章编写的程序比前几章中的大多数程序更难理解，因为它们非常抽象。通读它们，你很容易产生一切都在别处发生的感觉。程序员的工具常常也是如此：总是存在将程序中的东西与程序正在处理的东西混淆的风险。绘制数据结构图有帮助，练习闭包（编程中最强大的思想之一）也有帮助，但很多困难是无法消除的，所以如果你需要一段时间才能理解，请不要难过。

## 13.5 练习

### 使用闭包计数

编写一个函数 `makeCounter`，它返回一个函数，每次调用时生成从零开始的下一个整数。`makeCounter` 返回的每个函数必须独立计数，因此：

```
left = makeCounter()
right = makeCounter()
console.log('left ${left()}')
console.log('right ${right()}')
console.log('left ${left()}')
console.log('right ${right()}')
```

必须产生：

```
left 0
right 0
left 1
right 1
```

### 对象和命名空间

JavaScript 对象存储键值对，一个对象中的键与另一个对象中的键是分开的。为什么这不能提供与闭包相同级别的安全性？

### 测试模块加载

使用 Mocha 和 `mock-fs` 为 `need.js` 编写测试。

### 将 module 用作名称

如果我们在 `loadModule` 中定义变量 `module`，使其在调用 `eval` 时处于作用域内，而不是创建一个名为 `result` 的变量并将其传入，会发生什么：

```
const loadModule = (filename) => {
  const source = fs.readFileSync(filename , 'utf-8')
  const module = {}
  const fullText = `(() => {${source}})()`
  eval(fullText)
  return module.exports
}
```

### 实现搜索路径

向 `need.js` 添加搜索路径，以便如果在本地找不到模块，则会按顺序在搜索路径中的每个目录中查找。

### 使用设置函数

重写模块加载器，使每个模块都有一个名为 `setup` 的函数，必须在加载后调用它以创建其导出，而不是使用 `module.exports`。

### 加载时处理错误

- 1. 修改 `need.js`，以便在加载模块时抛出异常时能优雅地处理。
- 2. 使用 Mocha 为此编写单元测试。

### 重构循环依赖

假设 `main.js` 包含以下内容：

```
const PLUGINS = []

const plugin = require('./plugin')

const main = () => {
  PLUGINS.forEach(p => p())
}

const loadPlugin = (plugin) => {
  PLUGINS.push(plugin)
}

module.exports = {
  main,
  loadPlugin
}
```

而 `plugin.js` 包含以下内容：

```
const { loadPlugin } = require('./main')

const printMessage = () => {
  console.log('running plugin')
}

loadPlugin(printMessage)
```

重构此代码，使其能正确工作，同时仍使用 `require` 而不是 `import`。

### LRU 缓存

最近最少使用（LRU）**缓存**通过跟踪最近使用的 N 个项目来减少访问时间，同时限制内存使用量。例如，如果缓存大小为 3，并且对象按照第一列所示的顺序访问，则缓存内容将如第二列所示：

| 项目 | 操作 | 访问后的缓存 |
|---|---|---|
| A | 读取 A | [A] |
| A | 从缓存获取 A | [A] |
| B | 读取 B | [B, A] |
| A | 从缓存获取 A | [A, B] |
| C | 读取 C | [C, A, B] |
| D | 读取 D | [D, C, A] |
| B | 读取 B | [B, D, C] |

- 1. 实现一个函数 `cachedRead`，它以缓存条目数为参数，并返回一个函数，该函数使用 LRU 缓存来读取文件或返回缓存副本。

- 2. 修改 `cachedRead`，使缓存中的项目数量由它们的总大小决定，而不是由文件数量决定。

### 使函数重命名安全

我们对 `need` 的实现将缓存实现为函数本身的属性。

- 1. 这可能会出什么问题？（提示：考虑别名。）

- 2. 使用闭包修改实现以解决此问题。

# 14

样式检查器

定义的术语：抽象语法树、适配器模式、列优先存储、动态查找、生成器函数、内在复杂度、迭代器模式、代码检查工具、Markdown、行优先存储、遍历（树）

程序员关于格式化程序的最佳方式争论不休，但大家都同意最重要的是保持一致 [Binkeley2012; Johnson2019]。由于手动检查规则很乏味，大多数程序员使用工具将代码与各种规则进行比较并报告任何违规行为。执行此操作的程序通常被称为代码检查工具，以纪念早期的一个名为 lint 的 C 语言工具（因为它在源代码中查找冗余内容）。

本章我们将构建一个受 ESLint¹ 启发的简单代码检查工具，我们用它来检查本书中的代码。我们的工具将解析源代码以创建数据结构，然后遍历该数据结构并为程序的每个部分应用规则。它还将向我们介绍本书的一个关键思想，即源代码只是另一种数据。

¹https://eslint.org/
²https://standardjs.com/
³https://github.com/acornjs/acorn

> **不要定义自己的风格**
> 
> 正如世界不需要更多文件格式（第 8 章）一样，它也不需要更多编程风格，也不需要程序员之间关于是否应在花括号前加空格的更多争论。Standard JS² 可能并不完全符合你的要求，但采用它可以增加其他程序员一眼就能读懂你的代码的可能性。

## 14.1 如何解析 JavaScript 以创建 AST？

为算术或 JSON 等简单语言编写解析器相对容易。为像 JavaScript 这样复杂的语言编写解析器需要更多工作，因此我们将改用一个名为 Acorn³ 的解析器。Acorn 以包含源代码的字符串作为输入，并生成一个抽象语法树（AST），其节点存储有关程序内容的信息（图 14.1）。

AST 对程序而言，就像 DOM 对 HTML 而言：一种易于软件检查和操作的内存表示。

AST 可能非常复杂——例如，单个常量声明的 AST 的 JSON 表示长达 84 行：

```
import acorn from 'acorn'
const ast = acorn.parse('const x = 0', { locations: true })
console.log(JSON.stringify(ast, null, 2))
```

¹https://eslint.org/
²https://standardjs.com/
³https://github.com/acornjs/acorn





```
{
    "type": "Program",
    "start": 0,
    "end": 11,
    "loc": {
        "start": {
            "line": 1,
            "column": 0
        },
        "end": {
            ...
        }
    },
    "body": [
        {
            "value": 0,
            "raw": "0"
        }
    ],
    "kind": "const"
],
    "sourceType": "script"
}
```

![](img/ef0b32257c91306664f4afb70f15ec6f_202_0.png)

图 14.1: 简单程序的解析树。

Acorn 的输出采用 Esprima4 格式（之所以这样称呼，是因为它最初是由一个同名工具定义的）。该格式的规范非常详细，但我们通常可以通过检查来弄清楚我们需要的大部分内容。例如，下面是一个 15 行程序的输出：

```javascript
import acorn from 'acorn'

const program = 'const value = 2'
```

4https://esprima.org/

## 14.2 我们如何在 AST 中查找内容？

如果我们想在 AST 中查找函数、变量或其他任何内容，就需要遍历树，即依次访问每个节点。acorn-walk 库将为我们完成这项工作，使用我们在第 9 章中首次看到的访问者设计模式。如果我们提供一个作用于 Identifier 类型节点的函数，acorn-walk 每次找到标识符时都会调用该函数。我们可以使用其他选项来指示我们想要记录节点的位置（即行号），并将注释收集到名为 onComment 的数组中。我们的函数可以做任何我们想要的事情；为了演示目的，我们将把节点添加到名为 state 的数组中，并在最后一次性报告它们（图 14.2）。

5https://www.npmjs.com/package/acorn-walk

```javascript
import acorn from 'acorn'
import walk from 'acorn-walk'

const program = `// Constant
const value = 2
// Function
const double = (x) => {
  const y = 2 * x
  return y
}

// Main body
const result = double(value)
console.log(result)
`

const options = {
  locations: true,
  onComment: []
}

const ast = acorn.parse(program, options)

const state = []
walk.simple(ast, {
  Identifier: (node, state) => {
    state.push(node)
  },
}, null, state)

state.forEach(node => console.log(
  `identifier ${node.name} on line ${node.loc.start.line}`
))

const comments = options.onComment.map(
  node => node.loc.start.line
).join(', ')
console.log(`comments on lines ${comments}`)
```

标识符 x 在第 6 行
标识符 y 在第 7 行
标识符 double 在第 11 行
标识符 value 在第 11 行
标识符 result 在第 12 行
注释在第 1、4、10 行

### 实现方式不止一种

walk.simple 接受四个参数：

- 1. AST 的根节点，用作起点。
- 2. 包含用于处理各种节点的回调函数的对象。
- 3. 指定要使用的算法的另一个对象——我们将其设置为 null 以使用默认值，因为我们并不特别关心节点处理的顺序。
- 4. 我们希望传递给每个节点处理程序的内容，在我们的例子中是 state 数组。如果我们的节点处理函数不需要从一次调用到下一次调用传递任何额外数据，可以省略此参数；如果我们希望跨调用累积信息，则此参数充当访问者的内存。

访问者模式的任何通用实现都需要这四样东西，但如下面所示，我们可以以不同的方式实现它们。

![](img/ef0b32257c91306664f4afb70f15ec6f_205_0.png)

图 14.2: 遍历树以在每个节点上执行操作。

## 14.3 我们如何应用检查？

我们不仅想收集节点，还想根据一组规则检查它们的属性。一种方法是为每条规则调用一次 walk.simple，传递一个仅检查该规则的函数。另一种方法——也是我们将采用的方法——是编写一个通用函数来检查规则并记录不满足规则的任何节点，然后在我们的 Identifier 处理程序中为每条规则调用一次该函数。这看起来可能是额外的工作，但它确保所有规则检查器以相同的方式存储结果，这反过来意味着我们可以编写一个报告函数，并确信它能处理所有内容。

applyCheck 函数接受当前状态（我们正在其中累积规则违规）、标识此规则的标签（以便将其违规存储在一起）、节点，以及一个告知节点是否通过测试的逻辑值。如果节点未通过测试，我们确保 state 包含带有适当标签的列表，然后将此节点追加到其中。这种“按需创建存储空间”模式被广泛使用，但没有一个广为人知的名称。

```javascript
const applyCheck = (state, label, node, passes) => {
  if (passes) {
    if (!(label in state)) {
      state[label] = []
    }
    state[label].push(node)
  }
}
```

我们现在可以将对 applyCheck 的调用放在 Identifier 的处理程序中：

```javascript
const ast = acorn.parse(program, { locations: true })

const state = {}
walk.simple(ast, {
  Identifier: { node, state } => {
    applyCheck(state, 'name_length', node, node.name.length >= 4)
  }
}, null, state)

state.name_length.forEach(
  node => console.log(`${node.name} at line ${node.loc.start.line}`)
)
```

我们不能直接将 applyCheck 用作 Identifier 的处理程序，因为 walk.simple 不知道如何调用它。这是适配器设计模式的一个（非常简单）示例：我们编写一个函数或类，将我们想要调用的代码与即将调用它的已编写代码连接起来。

与之前相同示例程序的输出是：

x 在第 6 行
y 在第 7 行

练习将询问为什么参数 x 没有显示为违反我们“变量名称必须至少四个字符”规则的情况。

## 14.4 AST 遍历器如何工作？

AST 遍历器使用访问者模式，但它实际如何工作呢？我们可以通过定义一个带有方法的类来构建自己的遍历器，这些方法遍历树、根据节点类型采取行动，然后遍历该节点的子节点（如果有）。用户随后可以从此派生出自己的类，并重写他们感兴趣的一组操作方法。

我们的实现与 acorn-walk 之间的一个关键区别是，我们的方法不需要将 state 作为参数，因为它包含在它们所属的对象中。这简化了方法——少了一个参数——但这也意味着任何想要使用我们访问者的人都必须派生一个类，这比编写一个函数要复杂一些。这种权衡表明，管理状态是问题固有复杂性的一部分：我们可以移动它，但无法消除它。

我们的访问者与 acorn-walk 之间的另一个区别是，我们的类使用动态查找（一种内省形式）来在对象中查找与节点类型同名的方法。虽然我们通常使用 object.method 引用对象的特定方法，但我们也可以通过请求 object[name] 来查找它们，就像查找任何其他对象的任何其他属性一样。我们完成的类如下所示：

```javascript
class Walker {
  // Construct a new AST tree walker.
  constructor(ast) {
    this.ast = ast
  }
}

// Walk the tree.
walk (accumulator) {
  this.stack = []
  this.walk(this.ast, accumulator)
  return accumulator
}

// Act on node and then on children.
_walk (node, accumulator) {
  if (node && (typeof node === 'object') && ('type' in node)) {
    this._doNode(node, accumulator)
    this._doChildren(node, accumulator)
  }
}

// Handle a single node by lookup.
_doNode (node, accumulator) {
  if (node.type in this) {
    this[node.type](node, accumulator)
  }
}

// Recurse for anything interesting within the node.
_doChildren (node, accumulator) {
  this.stack.push(node)
  for (let key in node) {
    if (Array.isArray(node[key])) {
      node[key].forEach(child => {
        this._walk(child, accumulator)
      })
    } else if (typeof node[key] === 'object') {
      this._walk(node[key], accumulator)
    }
  }
  this.stack.pop(node)
}

// Is the current node a child of some other type of node?
_childOf (nodeTypes) {
  return this.stack &&
    nodeTypes.includes(this.stack.slice(-1)[0].type)
}
```

我们需要使用它的代码是：

```javascript
import acorn from 'acorn'

// Walk to accumulate variable and parameter definitions.
class VariableWalker extends Walker {
  Identifier (node, accumulator) {
    if (this._childOf(['ArrowFunctionExpression',
      'VariableDeclaration'])) {
      accumulator.push(node.name)
    }
  }
}
```





```javascript
// Test.
const program = 'const value = 2
const double = (x) => {
  const y = 2 * x
  return y
}
const result = double(value)
console.log(result)
.
const ast = acorn.parse(program, { locations: true })
const walker = new VariableWalker(ast)
const accumulator = []
walker.walk(accumulator)
console.log('definitions are', accumulator)
```

其输出为：

```
definitions are [ 'value', 'double', 'x', 'y', 'result' ]
```

我们认为，这种实现访问者模式的方法比依赖回调的方法更易于理解和扩展，但这可能只是我们背景和经验的反映。与代码风格一样，最重要的是保持一致性：如果我们在某处使用类来实现访问者模式，那么就应该在所有地方都这样实现。

## 14.5 AST 遍历器还可以如何工作？

解决此问题的第三种方法使用 **Iterator** 设计模式。与其将计算带到节点上，不如让迭代器返回结构中的元素以供处理（图 14.3）。一种思考方式是：访问者模式封装了递归，而迭代器将一切变成循环。

我们可以在 JavaScript 中使用 **生成器函数** 来实现迭代器模式。如果使用 `function *`（带星号）而不是 `function` 声明函数，则可以使用 `yield` 关键字返回值并暂停处理，以便稍后恢复。`yield` 的结果是一个包含值和标志的两部分结构，该标志显示处理是否完成：

```
function * threeWords () {
  yield 'first'
  yield 'second'
  yield 'third'
}

const gen = threeWords()
console.log(gen.next())
console.log(gen.next())
console.log(gen.next())
console.log(gen.next())
```

{ value: 'first', done: false }
{ value: 'second', done: false }
{ value: 'third', done: false }
{ value: undefined, done: true }

![](img/ef0b32257c91306664f4afb70f15ec6f_209_0.png)

图 14.3：使用迭代器模式在树中查找节点。

另一个示例，这个生成器接受一个字符串并逐个生成其元音：

```
function * getVowels (text) {
  for (const char of text) {
    if ('AEIOUaeiou'.includes(char)) {
      yield char
    }
  }
}

const test = 'this is a test'
const gen = getVowels(test)
let current = gen.next()
while (!current.done) {
  console.log(current.value)
  current = gen.next()
}
```

i
i
a
a

生成器函数并不会实际生成任何东西；相反，它创建一个对象，我们可以反复向其请求值。这使我们能够同时让多个生成器运行。

与使用 while 循环相比，使用 for...of 更为常见，它知道如何与生成器一起工作：

```
for (const vowel of getVowels(test)) {
    console.log(vowel)
}
```

最后，正如 `function *` 表示“这是一个生成器函数”，`yield *` 表示“逐个生成嵌套生成器的值”。我们可以使用它来遍历不规则结构，例如嵌套数组：

```
function * getNodes (here) {
    if (typeof here === 'string') {
        yield here
    } else if (Array.isArray(here)) {
        for (const child of here) {
            yield * getNodes(child)
        }
    } else {
        throw new Error('unknown type "${typeof here}"')
    }
}

const nested = ['first', ['second', 'third']]
for (const value of getNodes(nested)) {
    console.log(value)
}
```

让我们使用生成器来统计程序中各种类型表达式的数量。访问每个节点的生成器函数如下：

```
function * getNodes (node) {
    if (node && typeof node === 'object' && ('type' in node)) {
        yield node
        for (const key in node) {
            if (Array.isArray(node[key])) {
                for (const child of node[key]) {
                    yield * getNodes(child)
                }
            } else if (typeof node[key] === 'object') {
                yield * getNodes(node[key])
            }
        }
    }
}
```

使用它的程序如下：

```
const ast = acorn.parse(program, { locations: true })
const result = {}
for (const node of getNodes(ast)) {
    if (node.type == 'BinaryExpression') {
        if (node.operator in result) {
            result[node.operator] += 1
        } else {
            result[node.operator] = 1
        }
    }
}
}
console.log("counts are ", result)
```

counts are { '*': 2, '*': 1 }

生成器是解决许多棘手问题的简洁方案，但我们发现使用生成器检查变量标识符比使用基于类的访问者模式更困难，因为我们希望累积违规行为以便稍后报告。同样，这可能更多反映了我们的习惯，而非任何内在特性；与编码风格一样，最重要的是保持一致性。

## 14.6 我们还可以进行哪些分析？

作为最后一个示例，考虑在深层嵌套的类层次结构中跟踪哪些方法在哪里定义的问题。（此问题在本书后面的一些章节中出现：我们编写了如此多的类，为了教学目的而逐步扩展其前身，以至于我们失去了对定义位置的追踪。）要创建方法定义表，我们首先需要查找层次结构中最后一个类的祖先：

```
import assert from 'assert'
import acorn from 'acorn'
import fs from 'fs'
import path from 'path'
import walk from 'acorn-walk'

class FindAncestors {
  find (dirname, filename, className) {
    return this.traceAncestry(dirname, filename, className, [])
  }

  traceAncestry (dirname, filename, className, accum) {
    const fullPath = path.join(dirname, filename)
    const program = fs.readFileSync(fullPath, 'utf-8')
    const options = { locations: true, sourceType: 'module' }
    const ast = acorn.parse(program, options)
    const classDef = this.findClassDef(filename, ast, className)
    accum.push({ filename, className, classDef })
    const ancestorName = this.getAncestor(classDef)
    if (ancestorName == null) {
      return accum
    }
    const ancestorFile = this.findImport(filename, ast, ancestorName)
    return this.traceAncestry(dirname, ancestorFile, ancestorName, accum)
  }
}

export default FindAncestors
```

查找类定义是对我们已完成工作的简单扩展：

```javascript
findClassDef (filename, ast, className) {
  const state = []
  walk.simple(ast, {
    ClassDeclaration: (node, state) => {
      if ((node.id.type === 'Identifier') &&
          (node.id.name === className)) {
        state.push(node)
      }
    },
    null, state)
  assert(state.length === 1,
    `No definition for ${className} in ${filename}`)
  return state[0]
}
```

要测试此代码，我们从这三个短文件中的最后一个开始：

```javascript
class Upper {
  constructor () {
    this.name = 'upper'
  }

  report () {
    console.log(this.modify(this.name))
  }

  modify (text) {
    return text.toUpperCase()
  }
}

module.exports = Upper
```

```javascript
import Upper from './upper.js'

class Middle extends Upper {
  constructor () {
    super()
    this.range = 'middle'
  }

  modify (text) {
    return `** ${super.modify(text)} **`
  }
}

export default Middle
```

```javascript
import Middle from './middle.js'

class Lower extends Middle {
  report () {
    console.log(this.additional())
  }

  additional () {
    return 'lower'
  }
}
```

export default Lower

Lower in lower.js
Middle in ./middle.js
Upper in ./upper.js

好。我们可以恢复继承链。查找方法定义也很简单：

```
import FindAncestors from './find-ancestors.js'

class FindMethods extends FindAncestors {
  find (dirname, filename, className) {
    const classes = super.find(dirname, filename, className)
    classes.forEach(record => {
      record.methods = this.findMethods(record.classDef)
    })
    return classes
  }

  findMethods (classDef) {
    return classDef.body.body
      .filter(item => item.type == 'MethodDefinition')
      .map(item => {
        if (item.kind === 'constructor') {
          return 'constructor'
        } else if (item.kind === 'method') {
          return item.key.name
        } else {
          return null
        }
      })
      .filter(item => item !== null)
  }
}

export default FindMethods
```

最后，我们可以打印一个 **Markdown** 格式的表格，显示哪些方法在哪个类中定义：

| 方法 | Upper | Middle | Lower |
| ------ | ----- | ------ | ----- |
| additional | . | . | X |
| constructor | X | X | X |
| modify | X | X | . |
| report | X | . | X |

呈现效果如下：

| 方法 | Upper | Middle | Lower |
| :--- | :--- | :--- | :--- |
| additional | . | . | X |
| constructor | X | X | X |
| modify | X | X | . |
| report | X | . | X |

这在我们的玩具示例中可能似乎毫无意义，但当我们



查看类似于我们在第 19 章中将构建的虚拟机的东西，它有一个更复杂的方法定义表：

| 方法 | 基础 | 交互 | 测试 | 退出 |
| :--- | :--- | :--- | :--- | :--- |
| clear | . | X | . | . |
| constructor | X | X | X | . |
| exit | . | X | . | X |
| getCommand | . | X | . | . |
| handle | . | X | . | . |
| help | . | X | . | . |
| input | . | X | X | . |
| interact | . | X | . | . |
| list | . | X | . | . |
| message | X | . | X | . |
| next | . | X | . | . |
| print | . | X | . | . |
| run | . | X | . | . |
| setTester | . | . | X | . |
| setVM | X | . | . | . |
| stop | . | X | . | . |
| variables | . | X | . | . |

## 14.7 练习

### 函数长度

从 Walker 派生一个类，报告被检查代码中每个函数定义的行数。

### 表达式深度

从 Walker 派生一个类，报告源代码中每个顶层表达式的深度。例如，1 + 2 * 3 的深度为 2，而 max(1 + 2 + 3) 的深度为 3（函数调用一层，第一次加法一层，嵌套加法一层）。

### 向下和向上

修改 Walker，使用户可以指定在向下遍历树时在节点上执行一个操作，以及在向上遍历时执行另一个操作。（提示：要求用户在其类中指定 Nodename_downward 和/或 Nodename_upward 方法，然后在遍历树时使用字符串连接来构造方法名。）

### 跨文件汇总

创建一个名为 sniff.js 的命令行程序，用于检查任意数量源文件中的样式违规。传递给 sniff.js 的第一个命令行参数必须是一个 JavaScript 源文件，该文件导出一个名为 Check 的从 Walker 派生的类，以实现用户想要的检查。其他命令行参数必须是要检查的 JavaScript 源文件的名称：

```
node sniff.js my-check.js source-1.js source-2.js
```

### 查找断言

编写一个名为 find-assertions.js 的程序，查找所有对 assert 或 assert.something 的调用，并打印断言消息（如果有）。

### 查找缺失参数

- 1. 为什么在检查名称长度的示例中，参数 x 没有显示为规则违规？
- 2. 修改示例，使其显示。

### 查找嵌套索引

编写一个工具，查找使用嵌套索引的地方，即程序中包含类似 arr[table[i]] 的表达式的地方。

### 动态查找

- 1. 编写一个函数 dynamicExecution，它接受一个对象、方法名称以及零个或多个参数作为参数，并在该对象上调用该方法：

```
dynamicExecution(obj, 'meth', 1, 'a')
// same as obj.meth(1, 'a')
```

- 2. 这对什么不起作用？

### 生成器和数组

- 1. 编写一个生成器，它接受一个由数组组成的二维表，并按列主序返回值。
- 2. 编写另一个生成器，它接受类似的表，并按行主序返回值。

### 生成器和标识符

使用生成器重写检查标识符长度的工具。

![](img/ef0b32257c91306664f4afb70f15ec6f_216_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

已定义术语：字节码、代码覆盖率（测试中）、编译器、装饰器模式、宏、嵌套函数、计算机科学中的两个难题

我们从第 4 章就开始编写测试，但它们实际上检查了我们多少代码？找出这一点的一种方法是使用像 Istanbul¹ 这样的代码覆盖率工具，它在程序执行时监视程序，并跟踪哪些行已运行、哪些未运行。确保每行至少被测试一次并不能保证代码无错误，但任何未运行的代码都不应被信任。

我们的代码覆盖率工具将跟踪哪些函数已被调用、哪些未被调用。与其重写 Node² 来为我们跟踪这些，不如通过用 Acorn³ 解析代码、将所需指令插入 AST，然后将 AST 转回代码来修改函数本身。

> **简单通常并非如此**
> 
> 乍一看，使用正则表达式查找每个看起来像函数定义开头的行，并在每个后面插入一行来记录我们想要的信息，似乎简单得多。当然，如果有人有很多参数，可能会将函数头拆分为多行，而且注释或字符串中可能嵌入看起来像函数定义的内容。没过多久，我们的简单解决方案就会变成一个糟糕实现的、只解析 JavaScript 子集且无人理解的解析器。使用全功能解析器并处理 AST 几乎总是更少工作。

## 15.1 如何用另一个函数替换一个函数？

我们需要的第一件事是一种包装任意函数调用的方法。如果我们在 JavaScript 中声明一个带有 ...args 这样的参数的函数，调用中所有与常规参数不对齐的“额外”参数都会被塞入变量 args 中（图 15.1）。我们也可以通过将值放入变量并使用 func(...var) 来展开这些值来调用函数。args 和 vars 这两个名称没有什么特别之处：重要的是省略号 ...

我们可以使用 ...args 来捕获函数调用的所有参数，并将其转发给另一个函数。让我们先创建参数数量可变、运行完成或抛出异常的函数，然后运行它们以确保它们按我们想要的方式工作：

![](img/ef0b32257c91306664f4afb70f15ec6f_218_0.png)

### 图 15.1: 使用 ...args 捕获和展开参数。

```
let zero = () => console.log('zero')
let one = (first) => console.log(`one(${first})`)
let two = (first, second) => console.log(`two(${first}, ${second})`)

let error = () => {
  console.log('error')
  throw new Error('from error')
  console.log('should not reach this')
}

const runAll = (title) => {
  console.log(title)
  zero()
  one(1)
  two(1, 2)
  try {
    error()
  } catch (error) {
    console.log(`caught ${error} as expected`)
  }
}

runAll('first time')
```

我们现在可以编写一个函数，它将一个函数作为输入，并创建一个新函数来处理原始函数中的所有错误：

```
const replace = (func) => {
  return (...args) => {
    console.log('before')
    try {
      const result = func(...args)
      console.log('after')
      return result
    } catch (error) {
      console.log('error')
      throw error
    }
  }
}

zero = replace(zero)
one = replace(one)
two = replace(two)
error = replace(error)

runAll('second time')
```

让我们试一下：

```
first time
zero
one(1)
two(1, 2)
error
caught Error: from error as expected

second time
before
zero
after
before
one(1)
after
before
two(1, 2)
after
before
error
caught Error: from error as expected
```

这是 **装饰器** 设计模式的一个示例。装饰器是一种函数，其工作是以某种通用方式修改其他函数的行为。某些语言（如 Python*）内置了装饰器，我们可以像在这里所做的那样将其添加到大多数其他语言中。

## 15.2 如何生成 JavaScript？

我们可以使用装饰器将程序中的每个函数替换为一个跟踪是否被调用的函数，但手动将装饰器应用到每个函数会很乏味。我们真正想要的是一种自动为所有函数做到这一点的方法，为此我们需要解析和生成代码。

**其他方法**

实现我们想要的第三种方法是让系统将代码转换为可运行的指令，然后修改这些指令。这种方法通常用于 Java^5 等编译语言，其中编译器生成的字节码被保存在文件中以供运行。我们在这里无法这样做，因为 Node 在单个步骤中编译和运行代码。

我们的工具将使用 Acorn 解析 JavaScript 以创建 AST，修改 AST，然后使用名为 Escodegen^6 的库将 AST 转回 JavaScript。首先，让我们看看一个简单函数定义的 AST，它是 73 行格式化良好的 JSON。

```
import acorn from 'acorn'
```





```javascript
const text = 'const func = (param) => {
return param + 1
}';

const ast = acorn.parse(text, { sourceType: 'module' })
console.log(JSON.stringify(ast, null, 2))
```

```json
{
"type": "Program",
"start": 0,
"end": 46,
"body": [
{
"type": "VariableDeclaration",
"start": 0,
"end": 46,
"declarations": [
{
"type": "VariableDeclarator",
"start": 6,
"end": 46,
"id": {
"type": "Identifier",
"start": 6,
"end": 10,
"name": "func"
},
"init": {
"type": "ArrowFunctionExpression",
"start": 13,
"end": 46,
"id": null,
"expression": false,
"generator": false,
"async": false,
"params": [
{
"type": "Identifier",
"start": 14,
"end": 19,
"name": "param"
}
],
"body": {
"type": "BlockStatement",
"start": 24,
"end": 46,
"body": [
{
"type": "ReturnStatement",
"start": 28,
"end": 44,
"argument": {
"type": "BinaryExpression",
"start": 35,
"end": 44,
"left": {
"type": "Identifier",
"start": 35,
"end": 40,
"name": "param"
},
"end": 40,
}
}
]
}
}
]
}
}
]
}
}
```

```json
},
    "name": "param"
  },
  "operator": "==",
  "right": {
    "type": "Literal",
    "start": 43,
    "end": 44,
    "value": 1,
    "raw": "1"
  }
} } } } } } ],
  "kind": "const"
} ],
  "sourceType": "module"
}
```

After inspecting a few nodes, we can create some of our own and turn them into code. Here, for example, we have the JSON representation of the expression 40+2:

```javascript
import escodegen from 'escodegen';
const result = escodegen.generate({
  type: 'BinaryExpression',
  operator: '+',
  left: { type: 'Literal', value: 40 },
  right: { type: 'Literal', value: 2 }
});
console.log(result)
```

```
40 + 2
```

## 15.3 我们如何统计函数执行的次数？

Our tool will find all the function declaration nodes in the program and insert a node to increment an entry in a global variable called __counters. (Prefixing the name with two underscores doesn't guarantee that we won't accidentally clobber a variable in the user's program with the same name, but hopefully it makes that less likely.) Our test case is:

```javascript
const TEXT = `
const funcOuter = (param) => {
  return param + 1
}
const funcInner = (param) => {
  return param + 1
}
for (const i of [1, 3, 5]) {
  funcOuter(funcInner(i) + funcInner(i))
}
`
```

and the main function of our program is:

```javascript
const main = () => {
const ast = acorn.parse(TEXT, { sourceType: 'module' })

const allNodes = []
walk.simple(ast, {
VariableDeclarator: (node, state) => {
if (node.init.type === 'ArrowFunctionExpression') {
state.push(node)
}
}
}, null, allNodes)

const names = {}
allNodes.forEach(node => insertCounter(names, node))
console.log(initializeCounters(names))
console.log(escodegen.generate(ast))
console.log(reportCounters())
}
```

To insert a count we call insertCounter to record the function's name and modify the node:

```javascript
const insertCounter = (names, node) => {
const name = node.id.name
names[name] = 0

const body = node.init.body.body
const increment =
acorn.parse(`__counters['${name}'] += 1`, { sourceType: 'module' })
body.unshift(increment)
}
```

Notice how we don't try to build the nodes by hand, but instead construct the string we need, use Acorn to parse that, and use the result. Doing this saves us from embedding multiple lines of JSON in our program and also ensures that if a newer version of Acorn decides to generate a different AST, our program will do the right thing automatically. Finally, we need to add a couple of helper functions:

```javascript
const initializeCounters = (names) => {
const body = Object.keys(names).map(n => `'${n}': 0`).join(',\n')
return `const __counters = {\n${body}\n}`
}

const reportCounters = () => {
return 'console.log(__counters)'
}
```

and run it to make sure it all works:

```javascript
const __counters = {
'funcOuter': 0,
'funcInner': 0
};
const funcOuter = param => {
__counters['funcOuter'] += 1;
return param + 1;
};
const funcInner = param => {
__counters['funcInner'] += 1;
};
return param + 1;
for (const i of [
  1,
  3,
  5
]) {
  funcOuter(funcInner(i) + funcInner(i));
}
}
console.log(__counters)
```

### Too simple to be safe

Our simple approach to naming counters doesn't work if functions can have the same names, which they can if we use modules or nested functions. One solution would be to manufacture a label from the function's name and the line number in the source code; another would be to keep track of which functions are nested within which and concatenate their names to produce a unique key. Problems like this are why people say that naming things is one of the **two hard problems** in computer science.

## 15.4 How can we time function execution?

Now that we have a way to insert code into functions we can use it to do many other things. For example, we can find out how long it takes functions to run by wrapping them up in code that records the start and end time of each call. As before, we find the nodes of interest and decorate them, then stitch the result together with a bit of bookkeeping.

```javascript
const timeFunc = (text) => {
  const ast = acorn.parse(text, { sourceType: 'module' })
  const allNodes = gatherNodes(ast)
  allNodes.forEach(node => wrapFuncDef(node))
  return
    initializeCounters(allNodes),
    escodegen.generate(ast),
    reportCounters()
  ].join('\n')
}
```

Gathering nodes is straightforward:

```javascript
const gatherNodes = (ast) => {
  const allNodes = []
  walk.simple(ast, {
    VariableDeclarator: (node, state) => {
      if (node.init && node.init.type === 'ArrowFunctionExpression') {
        state.push(node)
      }
    },
    null, allNodes)
  return allNodes
}
```

as is wrapping the function definition:

```javascript
const wrapFuncDef = (originalAst) => {
 const name = originalAst.id.name
 const wrapper = makeWrapperAst(name)
 wrapper.init.body.body[0].declarations[0].init = originalAst.init
 originalAst.init = wrapper.init
}
```

The only big difference is how we make the wrapper function. We create it with a placeholder for the original function so that we have a spot in the AST to insert the actual code:

```javascript
const timeFunc = (text) => {
 const ast = acorn.parse(text, { sourceType: 'module' })
 const allNodes = gatherNodes(ast)
 allNodes.forEach((node) => wrapFuncDef(node))
 return [
   initializeCounters(allNodes),
   escodegen.generate(ast),
   reportCounters()
 ].join('\n')
 }
```

Let's run one last test:

```javascript
const __counters = {
 'assignment': 0,
 'readFile': 0
 }
 const assignment = (...originalArgs) => {
 const originalFunc = range => {
 for (let i = 0; i < range; i += 1) {
 j = i;
 }
 };
 const startTime = Date.now();
 try {
 const result = originalFunc(...originalArgs);
 const endTime = Date.now();
 __counters['assignment'] += endTime - startTime;
 return result;
 } catch (error) {
 const endTime = Date.now();
 __counters['assignment'] += endTime - startTime;
 throw error;
 }
 };
 const readFile = (...originalArgs) => {
 const originalFunc = (range, filename) => {
 for (let i = 0; i < range; i += 1) {
 fs.readFileSync(filename, 'utf-8');
 }
 };
 const startTime = Date.now();
 try {
 const result = originalFunc(...originalArgs);
 const endTime = Date.now();
 __counters['readFile'] += endTime - startTime;
 return result;
 } catch (error) {
 const endTime = Date.now();
 __counters['readFile'] += endTime - startTime;
 throw error;
 }
};
const numLoops = 100000;
assignment(numLoops);
readFile(numLoops, 'index.md');
console.log(__counters)
```

```
{ assignment: 1, readFile: 3879 }
```

Source-to-source translation is widely used in JavaScript: tools like Babel^7 use it to transform modern features like async and await (Chapter 3) into code that older browsers can understand. The technique is so powerful that it is built into languages like Scheme, which allow programmers to add new syntax to the language by defining macros. Depending on how carefully they are used, macros can make programs elegant, incomprehensible, or both.

## 15.5 Exercises

### JSON to JavaScript

Write a tool that uses Escodegen^8 to translate simple expressions written in JSON into runnable JavaScript. For example, the tool should translate:

```json
["+", 3, ["*", 5, "a"]]
```

into:

```javascript
3 + (5 * a)
```

### JavaScript to HTML

Write a function that takes nested JavaScript function calls for generating HTML like this:

```javascript
div(h1('title'), p('explanation'))
```

and turns them into HTML like this:

```html
<div><h1>title</h1><p>explanation</p></div>
```

### Handling modules

Modify the code that counts the number of times a function is called to handle functions with the same name from different modules.





### 调用跟踪

编写一个装饰器，它以函数为参数，并返回一个新函数，该新函数的行为完全相同，只不过它会记录是谁调用了它。

- 1. 程序包含一个栈，装饰后的函数在被调用时将其名称压入栈中，在退出时将其名称弹出栈。
- 2. 每次调用函数时，它都会向数组添加一条记录，以记录其名称和栈顶的名称（即最近被调用的装饰函数）。

### 经典函数定义计数

修改代码生成器，以处理使用`function`关键字声明的函数以及使用`=>`声明的函数。

### 记录输入文件大小

- 1. 编写一个程序，将所有对`fs.readFileSync`的调用替换为对`readFileSyncCount`的调用。
- 2. 编写函数`readFileSyncCount`，使用`fs.readFileSync`读取并返回文件，同时记录文件名和字节大小。
- 3. 编写第三个函数`reportInputFileSizes`，报告读取了哪些文件以及它们的大小。
- 4. 使用Mocha和`mock-fs`为这些函数编写测试。

### 检查参数类型

编写一个工具，修改函数以在运行时检查其参数的类型。

- 1. 每个函数都被替换为一个函数，该函数将其所有参数连同函数名称一起传递给`checkArgs`，然后继续执行函数的原始操作。
- 2. 第一次为特定函数调用`checkArgs`时，它会记录其参数的实际类型。
- 3. 在后续调用中，它会检查参数类型是否与第一次调用匹配，如果不匹配则抛出异常。

### 二维数组

函数`make2D`接受一个行长度和一个或多个值，并从这些值创建一个二维数组。

```
make2D(2, 'a', 'b', 'c', 'd')
// produces [['a', 'b'], ['c', 'd']]
```

编写一个函数，在代码中查找对`make2D`的调用并将其替换为内联数组的数组。该函数只需适用于具有固定行长度的调用，即它*不*需要处理`make2D(N, 'a', 'b')`。

### 从 require 到 import

编写一个函数，在代码中查找对`require`的简单调用并将其替换为对`import`的调用。该函数只需处理最简单的情况；例如，如果输入是：

```
const name = require('module')
```

则输出为：

```
import name from 'module'
```

### 移除空构造函数

编写一个函数，从类定义中移除空构造函数。例如，如果输入是：

```
class Example {
  constructor () {
  }

  someMethod () {
    console.log('some method')
  }
}
```

则输出应为：

```
class Example {
  someMethod () {
    console.log('some method')
  }
}
```

![](img/ef0b32257c91306664f4afb70f15ec6f_228_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 16 文档生成器

定义的术语：accumulator、block comment、deprecation、doc comment、line comment、slug

许多程序员认为，如果文档与代码靠近，他们更有可能编写文档并保持其更新。从代码中提取特殊格式的注释并将其转换为文档的工具自20世纪80年代以来就已存在；许多工具用于JavaScript，包括JSDoc和ESDoc。本章将利用第15章中关于解析源代码的知识，构建我们自己的简单文档生成器。

## 16.1 我们如何提取文档注释？

我们将再次使用Acorn来解析源文件。这次我们将使用解析器的onComment选项，给它一个数组来填充。目前我们不打算将解析生成的AST赋值给变量，因为我们只关心注释：

```
import fs from 'fs'
import acorn from 'acorn'

const text = fs.readFileSync(process.argv[2], 'utf-8')
const options = {
  sourceType: 'module',
  locations: true,
  onComment: []
}

acorn.parse(text, options)
console.log(JSON.stringify(options.onComment, null, 2))
```

```
// double-slash comment
/* slash-star comment */
```

```
[
  {
    "type": "Line",
    "value": "// double-slash comment",
    "start": 0,
    "end": 23,
    "loc": {
      "start": {
        "line": 1,
        "column": 0
      },
      "end": {
        "line": 1,
        "column": 23
      }
    }
  },
  {
    "type": "Block",
    "value": "/* slash-star comment */",
    "start": 24,
    "end": 48,
    "loc": {
      "start": {
        "line": 2,
        "column": 0
      },
      "end": {
        "line": 2,
        "column": 24
      }
    }
  }
]
```

1https://jsdoc.app/
2https://esdoc.org/
3https://github.com/acornjs/acorn

这里的信息比我们需要的多，所以让我们精简提取的JSON：

```
import fs from 'fs'
import acorn from 'acorn'

const text = fs.readFileSync(process.argv[2], 'utf-8')
const options = {
    sourceType: 'module',
    locations: true,
    onComment: []
}

acorn.parse(text, options)
const subset = options.onComment.map(entry => {
    return {
        type: entry.type,
        value: entry.value,
        start: entry.loc.start.line,
        end: entry.loc.end.line
    }
})
console.log(JSON.stringify(subset, null, 2))
```

```
node extract-comments-subset.js two-kinds-of-comment.js
```

```
[
    {
        "type": "Line",
        "value": "// double-slash comment",
        "start": 1,
        "end": 1
    },
    {
        "type": "Block",
        "value": "/* slash-star comment */",
        "start": 2,
        "end": 2
    }
]
```

![](img/ef0b32257c91306664f4afb70f15ec6f_231_0.png)

图16.1：行注释和块注释如何被区分和表示。

Acorn区分两种注释（图16.1）。**行注释**不能跨多行；如果一个行注释紧随另一个之后，Acorn会报告两个注释：

```
// multi-line double-slash comment
```

```
node extract-comments-subset.js multi-line-double-slash-comment.js
```

```
[
  {
    "type": "Line",
    "value": "",
    "start": 1,
    "end": 1
  },
  {
    "type": "Line",
    "value": " multi-line double-slash comment",
    "start": 2,
    "end": 2
  },
  {
    "type": "Line",
    "value": "",
    "start": 3,
    "end": 3
  }
]
```

另一方面，**块注释**可以跨任意数量的行。我们不需要在每行前加上`*`，但大多数人出于可读性考虑都会这样做：

```
/*
 * multi-line slash-star comment
*/
```

```
node extract-comments-subset.js multi-line-slash-star-comment.js
```

```
[
  {
    "type": "Block",
    "value": "\n * multi-line slash-star comment\n ",
    "start": 1,
    "end": 3
  }
]
```

按照惯例，我们使用以/**开头的块注释作为文档注释。解析器将前两个字符识别为“注释开始”，因此提取文本中的第一个字符是*：

```
/**
 * doc comment
 */
```

```
[
  {
    "type": "Block",
    "value": "/*\n * doc comment\n ",
    "start": 1,
    "end": 3
  }
]
```

## 16.2 我们将尝试处理什么输入？

我们将使用Markdown⁴来格式化文档。函数定义的文档注释如下所示：

```
/**
 * # Demonstrate documentation generator.
 */

import util from './util-plain'

/**
 * # 'main': Main driver.
 *
 * const main = () => {
 *   // Parse arguments.
 *   // Process input stream.
 * }
 */
/**
 * # 'parseArgs': Parse command line.
 * * - 'args' (`string[]`): arguments to parse.
 * * - 'defaults' (`Object`): default values.
 */
```

/**
 * Returns: program configuration object.
 */
const parseArgs = (args, defaults) => {
  // body would go here
}

/**
 * `process`: Transform data.
 * - `input` ('stream'): where to read.
 * - `output` ('stream'): where to write.
 * - `op` ('class'): what to do.
 *   Use BaseProcessor unless told otherwise.
 */
const process = (input, output, op = util.BaseProcessor) => {
  // body would go here
}

而类定义的文档注释如下所示：

```
/**
 * Utilities to demonstrate doc generator.
 */
/**
 * `BaseProcessor`: General outline.
 */
class BaseProcessor {
  /**
   * `constructor`: Build processor.
   */
  constructor () {
    // body would go here
  }
}

/**
 * `run`: Pass input to output.
 * - `input` ('stream'): where to read.
 * - `output` ('stream'): where to write.
 */
run (input, output) {
  // body would go here
}
}
export default BaseProcessor
```

目前的文档注释令人不悦：它们重复了代码中的函数和方法名称，我们必须自己创建标题，并且必须记住使用反引号来格式化代码。一旦基本工具运行起来，我们将修复其中一些问题。

做到这一点的下一步是将Markdown翻译成HTML。JavaScript中有许多Markdown解析器；在尝试了几个之后，我们决定使用`markdown-it`以及`markdown-it-anchor`扩展，该扩展为标题创建HTML锚点。主程序从所有输入文件中获取所有文档注释，将Markdown转换为HTML，并显示结果：

5https://markdown-it.github.io/
6https://www.npmjs.com/package/markdown-it-anchor




const STYLE = 'width: 40rem; padding-left: 0.5rem; border: solid;'
const HEAD = `<html><body style="${STYLE}">`
const FOOT = '</body></html>'

const main = () => {
  const allComments = getAllComments(process.argv.slice(2))
  const md = new MarkdownIt({ html: true })
  md.use(MarkdownItAnchor, { level: 1, slugify: slugify })
  const html = md.render(allComments)
  console.log(HEAD)
  console.log(html)
  console.log(FOOT)
}

const getAllComments = (allFilenames) => {
  return allFilenames
    .map(filename => {
      const comments = extractComments(filename)
      return { filename, comments }
    })
    .map(({ filename, comments }) => {
      return comments.map(comment => removePrefix(comment))
    })
    .map(({ filename, comments }) => {
      const combined = comments
        .map(comment => comment.stripped)
        .join('\n\n')
      return `${filename}\n\n${combined}`
    })
    .join('\n\n')
}

const extractComments = (filename) => {
  const text = fs.readFileSync(filename, 'utf-8')
  const options = {
    sourceType: 'module',
    onComment: [],
  }
  acorn.parse(text, options)
  const subset = options.onComment
    .filter(entry => entry.type === 'Block')
    .map(entry => {
      return {
        type: entry.type,
        value: entry.value,
        start: entry.start,
        end: entry.end,
      }
    })
  return subset
}

## 

去除前缀 * 字符的关键在于将文本拆分为行，删除行首的空格和星号，然后将行重新组合：

```js
const removePrefix = (comment) => {
  comment.stripped = comment.value
    .split('\n')
    .slice(0, -1)
    .map(line => line.replace(/^ *\/\*+ *\*/, ''))
    .map(line => line.replace(/\*+$/, ''))
    .join('\n')
  return comment
}
```

这个文件中还缺少一样东西（因为我们将在后续版本中使用它），即 slugify 函数。slug 是一段用于标识标题或网页的短字符串；这个名称源自报刊时代，当时 slug 是用于在制作过程中标识文章的短名称。我们的 slugify 函数会从标题中去除不必要的字符，添加连字符，并通常使其成为你可能在 URL 中看到的形式：

```js
const slugify = (text) => {
  return encodeURIComponent(
    text
    .replace(/[^\w\s]/g, '')
    .trim()
    .toLowerCase()
    .replace(/[\s\W]+/g, '-')
    .replace(/^-|-$/g, '')
  )
}
export default slugify
```

让我们运行这个生成器，看看它生成了什么（图 16.3 和图 16.2）：

```
node process-plain.js example-plain.js util-plain.js
```

```html
<html><body style="width: 40rem; padding-left: 0.5rem; border: solid;">
<h1 id="exampleplain">example-plain.js</h1>
<h1 id="describe">Demonstrate documentation generator.</h1>
<h2 id="main">main driver.</h2>
<h2 id="parseargs">Parse command line.</h2>
<ul>
<li><code>args</code>: arguments to parse.</li>
<li><code>defaults</code>: default values.</li>
</ul>
<p>Returns: program configuration object.</p>
<h2 id="process">process data.</h2>
<ul>
<li><code>input</code>: where to read.</li>
<li><code>output</code>: where to write.</li>
<li><code>opts</code>: what to do.</li>
</ul>
Use <code>BaseProcessor</code> unless otherwise noted.
<ul>
<li id="utilplain">util-plain.js</li>
<h1 id="utilities">Utilities to demonstrate doc generator.</h1>
<h2 id="baseprocessor">BaseProcessor class.</h2>
<h3 id="constructor">Build processor.</h3>
<h3 id="run">Pass input to output.</h3>
</ul>
</body></html>
```

![](img/ef0b32257c91306664f4afb70f15ec6f_236_0.png)

图 16.2：代码中的注释如何映射到 HTML 文档中。

```html
<li><code>input</code> <code>stream</code>: where to read.</li>
<li><code>output</code> <code>stream</code>: where to write.</li>
</ul>
</body></html>
```

它可以工作，但每个文件都有两个 h1 标题（文件名和标题注释），锚点 ID 难以阅读，也没有交叉引用，等等。一些视觉问题可以通过 CSS 解决，我们可以更改输入格式以使处理更容易，只要这也能让编写更容易即可。但是，任何写了两遍的东西最终都会在某个地方出错，因此我们的首要任务是消除重复。

## 16.3 如何避免重复名称？

如果注释是文件中的第一个内容，我们希望将其用作标题文本；这样可以省去在注释中编写显式的一级标题。对于其他每个注释，我们可以从紧随文档注释之后的行上的节点中提取函数或方法的名称。这样我们就可以编写更整洁的注释：

```
/**
 * Overall file header.
 */
/**
 * Double the input.
 */
const double = (x) => 2 * x
/**
 * Triple the input.
```

![](img/ef0b32257c91306664f4afb70f15ec6f_237_0.png)

图 16.3：文档生成器生成的页面。

```
/*
function triple (x) {
  return 3 * x
}

/**
 * Define a class.
 */
class Example {
  /**
   * Method description.
   */
  someMethod () {
  }
}
```

要从紧随文档注释之后的节点中提取并显示信息，我们必须找到所有块注释，记录每个注释的最后一行，然后搜索 AST 以找到位于任何这些尾随注释行之后的行上的节点。（目前我们假设注释与类或函数开始之间没有空行。）主程序像往常一样查找注释，创建一个包含我们要查找的行号的集合，然后搜索我们想要的节点：

```js
const main = () => {
  const options = {
    sourceType: 'module',
    locations: true,
    onComment: []
  }
  const text = fs.readFileSync(process.argv[2], 'utf-8')
  const ast = acorn.parse(text, options)
  const comments = options.onComment
    .filter(entry => entry.type === 'Block')
    .map(entry => {
      return {
        value: entry.value,
        start: entry.loc.start.line,
        end: entry.loc.end.line
      }
    })
  const targets = new Set(comments.map(comment => comment.end + 1))
  const nodes = []
  findFollowing(ast, targets, nodes)
  console.log(nodes.map(node => condense(node)))
}
```

递归搜索也很简单——我们在找到匹配项时从目标集中删除行号，并将节点添加到累加器中：

```js
const findFollowing = (node, targets, accum) => {
    if ((!node) || (typeof node !== 'object') || (!( 'type' in node))) {
        return
    }

    if (targets.has(node.loc.start.line)) {
        accum.push(node)
        targets.delete(node.loc.start.line)
    }

    for (const key in node) {
        if (Array.isArray(node[key])) {
            node[key].forEach(child => findFollowing(child, targets, accum))
        } else if (typeof node[key] === 'object') {
            findFollowing(node[key], targets, accum)
        }
    }
}
```

最后，我们使用一个名为 condense 的函数从 AST 中获取我们想要的名称：

```js
const condense = (node) => {
    const result = {
        type: node.type,
        start: node.loc.start.line
    }

    switch (node.type) {
        case 'VariableDeclaration':
            result.name = node.declarations[0].id.name
            break
        case 'FunctionDeclaration':
            result.name = node.id.name
            break
        case 'ClassDeclaration':
            result.name = node.id.name
            break
        case 'MethodDefinition':
            result.name = node.key.name
            break
        default:
            assert.fail(`Unknown node type ${node.type}`)
            break
    }

    return result
}
```

我们需要这个，因为使用：

```
const name = function() {
}
```

与使用：

```
function name() {
}
```

当我们在测试用例上运行此代码时，我们得到：

```
[
  { type: 'VariableDeclaration', start: 8, name: 'double' },
  { type: 'FunctionDeclaration', start: 13, name: 'triple' },
  { type: 'ClassDeclaration', start: 20, name: 'Example' },
  { type: 'MethodDefinition', start: 24, name: 'someMethod' }
]
```

我们可以使用它来创建更好的输出（图 16.4）：

```js
import MarkdownIt from 'markdown-it'
import MarkdownAnchor from 'markdown-it-anchor'

import getComments from './get-comments.js'
import getDefinitions from './get-definitions.js'
import fillIn from './fill-in.js'
import slugify from './slugify.js'

const STYLE = 'width: 40rem; padding-left: 0.5rem; border: solid;'
const HEAD = `<html><body style="${STYLE}">`
const FOOT = '</body></html>'

const main = () => {
  const filenames = process.argv.slice(2)
  const allComments = getComments(filenames)
  const allDefinitions = getDefinitions(filenames)
  const combined = []
  for (const [filename, comments] of allComments) {
    const definitions = allDefinitions.get(filename)
    combined.push(fillIn(filename, comments, definitions))
  }
  const md = new MarkdownIt({ html: true })
    .use(MarkdownAnchor, { level: 1, slugify: slugify })
  const html = md.render(combined.join('\n\n'))
  console.log(HEAD)
  console.log(html)
  console.log(FOOT)
}

main()
```

```html
<html><body style="width: 40rem; padding-left: 0.5rem; border: solid;">
<h1 id="fillinheadersinput">fill-in-headers-input.js</h1>
<p>Demonstrate documentation generator.</p>
<h2 id="main">main</h2>
<p>Main driver.</p>
<h2 id="parseargs">parseArgs</h2>
<p>Parse command-line arguments.</p>
</ul>
</body></html>
```




![](img/ef0b32257c91306664f4afb70f15ec6f_240_0.png)

图 16.4: 生成文档时填写标题。

```
<li><code>args</code> <code>string []</code>: arguments to parse.</li>
<li><code>defaults</code> <code>Object</code>: default values.</li>
</ul>
<blockquote>
<p>Program configuration object.</p>
<blockquote>
<p>BaseProcessor</p>
<h2>Base processing class.</h2>
<p>constructor</p>
<h3 id="constructor">constructor</h3>
<p>Build base processor.</p>
<h3 id="run">run</h3>
<p>Pass input to output.</p>
<ul>
<li><code>input</code> <code>stream</code>: where to read.</li>
<li><code>output</code> <code>stream</code>: where to write.</li>
</ul>
</blockquote>
</body></html>
```

## 16.4 代码即数据

我们有一段时间没有明确提出这个观点了，所以在这里重申：代码只是另一种数据，我们可以像处理其他任何数据一样处理它。将代码解析为 AST 与将 HTML 解析为 DOM 没有区别；在这两种情况下，我们只是将人们易于编写的文本表示转换为程序易于操作的数据结构。从该数据中提取内容以创建报告，与从医院数据库中提取数字以报告月度疫苗接种率没有区别。

将代码视为数据使我们能够用单个命令完成常规编程任务，从而为我们留出更多时间思考那些（尚无法）自动化的任务。这是工具驱动软件工程方法的基础；正如数学家阿尔弗雷德·诺斯·怀特海曾经写道：“文明的进步在于扩大我们可以无需思考即可执行的重要操作的数量。”

## 16.5 练习

### 构建索引

修改文档生成器，以生成所有找到的类和方法的字母索引。索引条目应为指向相应项目文档的超链接。

### 记录异常

扩展文档生成器，以允许人们记录函数抛出的异常。

### 弃用警告

为文档生成器添加一个功能，允许作者将函数和方法标记为 *弃用*（即，表示虽然它们仍然存在，但不应使用，因为它们正在被逐步淘汰）。

### 用法示例

增强文档生成器，使得如果文档注释中出现水平分隔线 ---，则其后的文本将被排版为用法示例。（文档注释可能包含多个用法示例。）

### 单元测试

使用 Mocha 为文档生成器编写单元测试。

### 函数摘要

修改文档生成器，使得函数内部使用 /* 的行注释在该函数的文档中格式化为项目符号列表。

### 交叉引用

修改文档生成器，使得一个类或函数的文档可以包含指向其他类或函数的 Markdown 链接。

### 数据类型

修改文档生成器，以允许作者以与 JSDoc⁷ 相同的方式定义新数据类型。

### 内联参数文档

某些文档生成器将参数的文档放在与参数同一行上：

```
/**
 * Transform data.
 */
function process(
    input,  /* {stream} where to read */
    output, /* {stream} where to write */
    op      /* {Operation} what to do */
) {
} // body would go here
```

修改文档生成器以处理此情况。

### 测试即文档

Python 的 doctest⁸ 库允许程序员将单元测试作为文档嵌入到他们的程序中。编写一个工具，该工具：

- 1. 查找以块注释开头的函数。
- 2. 从这些块注释中提取代码和输出，并将其转换为断言。

例如，给定以下输入：

```
const findIncreasing = (values) => {
/**
 * > findIncreasing([1])
 * [ 1 ]
 * > findIncreasing([1])
 * [1]
 * > findIncreasing([1, 2])
 * [1, 2]
 * > findIncreasing([2, 1])
 * [2]
 */
}
```

该工具将生成：

```
assert.deepStrictEqual(findIncreasing([1]), [1])
assert.deepStrictEqual(findIncreasing([1]), [1])
assert.deepStrictEqual(findIncreasing([1, 2]), [1, 2])
assert.deepStrictEqual(findIncreasing([2, 1]), [2])
```

# 模块打包器

定义的术语：入口点，模块打包器，传递闭包

JavaScript 是 25 年前匆匆设计的，用于使网页具有交互性。没有人意识到它会变得如此流行，因此它不包括大型程序所需的功能支持。其中一项功能是将一组源文件转换为单个文件的方法，以便浏览器可以通过一个请求加载所需内容。

模块打包器查找应用程序依赖的所有文件，并将它们合并为一个可加载的文件（图 17.1）。加载此文件效率更高：字节数相同，但只需一个网络请求。（有关此为何重要的提醒，请参见表 2.1。）打包文件还会测试依赖项是否实际解析，以便应用程序至少有机会运行。

打包需要一个入口点，即开始搜索依赖项的位置。在此基础上，它会查找所有依赖项，将它们合并为一个文件，并确保加载后它们能够正确地相互查找。下面的各节将逐一介绍这些步骤。

## 17.1 我们将使用什么作为测试用例？

我们的第一个测试用例是一个不需要任何内容的单文件：

```
const main = () => {
 console.log('in main')
}
module.exports = main
```

in main

对于第二个测试，main.js 要求 other.js：

```
const other = require('./other')
const main = () => {
 console.log(other('main'))
}
module.exports = main
```

而 other.js 不需要任何内容：

```
const other = require('./other')
const main = () => {
 console.log(other('main'))
}
module.exports = main
```

![](img/ef0b32257c91306664f4afb70f15ec6f_244_0.png)

图 17.1: 将多个模块合并为一个。

我们期望的输出是：

```
other called from main
```

> **为什么使用 require？**
>
> 我们的测试用例使用旧式的 `require` 函数，并将需要在模块外可见的内容分配给 `module.exports`，而不是使用 `import` 和 `export`。我们曾尝试使用后者编写本章，但一直在绊倒，不知道我们是在谈论 Node 模块加载器中的 `import` 还是我们正在构建的 `import`。在构建编程工具时，这种混淆很常见；我们希望像我们这样拆分术语能有所帮助。

我们的第三个测试用例在多个目录中有多个包含，如图 17.2 所示：

- ./main 要求以下所有四个文件。
- ./top-left 不需要任何内容。
- ./top-right 要求 top-left 和 bottom-right。
- ./subdir/bottom-left 也要求 top-left 和 bottom-right。
- ./subdir/bottom-right 不需要任何内容。

主程序是：

![](img/ef0b32257c91306664f4afb70f15ec6f_245_0.png)

```
// main.js
const topLeft = require('./top-left')
const topRight = require('./top-right')
const bottomLeft = require('./subdir/bottom-left')
const bottomRight = require('./subdir/bottom-right')

const main = () => {
  const functions = [topLeft, topRight, bottomLeft, bottomRight]
  functions.forEach(func => {
    console.log(`${func('main')}`)
  })
}

module.exports = main
```

其他四个文件使用 require 和 module.exports 来获取所需内容。我们期望的输出是：

```
topLeft from main
topRight from main with topLeft from topRight and bottomRight from \
topRight
bottomLeft from main with topLeft from bottomLeft and bottomRight from \
bottomLeft
bottomRight from main
```

我们不处理循环依赖，因为 require 本身也不处理（第 13 章）。

## 17.2 我们如何查找依赖项？

要获取一个源文件的所有依赖项，我们解析它并提取所有对 require 的调用。基于我们对 Acorn¹ 的了解，执行此操作的代码相对简单：

```
import acorn from 'acorn'
import fs from 'fs'
import walk from 'acorn-walk'

const getRequires = (filename) => {
  const entryPointFile = filename
  const text = fs.readFileSync(entryPointFile, 'utf-8')
  const ast = acorn.parse(text)
  const requires = []
```

[^1]: https://github.com/acornjs/acorn





```
walk.simple(ast, {
  CallExpression: (node, state) => {
    if ((node.callee.type === 'Identifier') &&
        (node.callee.name === 'require')) {
      state.push(node.arguments[0].value)
    }
  },
  null, requires)
}

export default getRequires
```

```
import getRequires from './get-requires.js'

const result = getRequires(process.argv[2])
console.log(result)
```

```
node test-get-requires.js simple/main.js
```

```
[ './other' ]
```

### 一个无法解决的问题

上面显示的依赖查找器对于合理的 JavaScript 程序能给出正确答案，但并非所有 JavaScript 都是合理的。假设有人为 require 创建了一个别名，并使用该别名来加载其他文件：

```
const req = require
const weWillMissThis = req('./other-file')
```

我们可以尝试追踪变量赋值来捕捉这类情况，但有人仍然可以通过编写如下代码来欺骗我们：

```
const clever = eval('require')
const weWillMissThisToo = clever('./other-file')
```

除了运行代码来查看它的行为之外，这个问题没有通用的解决方案。如果你想了解原因，并了解计算机历史上的一个关键时刻，我们强烈推荐 [Petzold2008]。

为了获取 bundle 所需的所有依赖项，我们需要找到入口点依赖项的传递闭包，即依赖项的依赖项，如此递归下去。我们用于此目的的算法使用两个集合：pending，包含我们尚未查看的内容；seen，包含我们已查看的内容（图 17.3）。pending 最初包含入口点文件，seen 最初为空。我们不断从 pending 中取出项目，直到它为空。如果当前内容已经在 seen 中，则不做任何操作；否则，我们获取其依赖项，并将它们添加到 seen 或 pending 中。

查找依赖项的复杂之处在于，我们可以使用不同的名称加载同一内容，例如从 main 加载 ./subdir/bottom-left，而从 ./subdir/bottom-right 加载 ./bottom-left。与第 13 章中的模块加载器一样，我们使用绝对路径作为唯一标识符。我们的代码也因 JavaScript 的 Set 类没有 Array.pop 的等效方法而变得复杂，因此我们实际上将 pending 项目的“集合”维护为一个列表。生成的代码如下：

![](img/ef0b32257c91306664f4afb70f15ec6f_247_0.png)

```
import path from 'path'

import getRequires from './get-requires.js'

const transitiveClosure = (entryPointPath) => {
  const pending = [path.resolve(entryPointPath)]
  const filenames = new Set()
  while (pending.length > 0) {
    const candidate = path.resolve(pending.pop())
    if (filenames.has(candidate)) {
      continue
    }

    filenames.add(candidate)
    const candidateDir = path.dirname(candidate)
    getRequires(candidate)
      .map(raw => path.resolve(path.join(candidateDir, `'${raw}.js'`)))
      .filter(cooked => !filenames.has(cooked))
      .forEach(cooked => pending.push(cooked))
  }

  return [...filenames]
}

export default transitiveClosure
```

```
import transitiveClosure from './transitive-closure-only.js'

const result = transitiveClosure(process.argv[2])
console.log(JSON.stringify(result, null, 2))
```

```
node test-transitive-closure-only.js full.main.js
```

```
[
  "/a/stjs/module-bundler/full/main.js",
  "/a/stjs/module-bundler/full/subdir/bottom-right.js",
  "/a/stjs/module-bundler/full/subdir/bottom-left.js",
  "/a/stjs/module-bundler/full/top-left.js",
  "/a/stjs/module-bundler/full/top-right.js"
]
```

这行得通，但它没有跟踪文件中所需名称到绝对路径的映射，因此当 bundle 中的某个文件尝试访问某内容时，我们可能不知道它想要什么。修复方法是修改传递闭包，以构建并返回一个两级结构。主键是被要求的文件的绝对路径，而子键是它们在加载内容时引用的路径（图 17.4）。

添加此功能使我们的传递闭包代码从 23 行增加到 28 行：

![](img/ef0b32257c91306664f4afb70f15ec6f_248_0.png)

图 17.4: 用于将名称映射到绝对路径的数据结构。

```
import path from 'path'
import getRequires from './get-requires.js'

const transitiveClosure = (entryPointPath) => {
  const mapping = {}
  const pending = [path.resolve(entryPointPath)]
  const filenames = new Set()
  while (pending.length > 0) {
    const candidate = path.resolve(pending.pop())
    if (filenames.has(candidate)) {
      continue
    }
    filenames.add(candidate)
    mapping[candidate] = {}
    const candidateDir = path.dirname(candidate)
    getRequires(candidate)
      .map(raw => {
        mapping[candidate][raw] =
          path.resolve(path.join(candidateDir, `${raw}.js`))
      })
      .filter(cooked => cooked !== null)
      .forEach(cooked => pending.push(cooked))
  }
  return mapping
}

export default transitiveClosure
```

```
import transitiveClosure from './transitive-closure.js'

const result = transitiveClosure(process.argv[2])
console.log(JSON.stringify(result, null, 2))
```

```
node test-transitive-closure.js full/main.js
```

```
{
  "./stjs/module-bundler/full/main.js": {
    "./top-left": "./stjs/module-bundler/full/top-left.js",
    "./top-right": "./stjs/module-bundler/full/top-right.js",
    "./subdir/bottom-left": "./stjs/module-bundler/full/subdir/bottom-left.js",
    "./subdir/bottom-right": "./stjs/module-bundler/full/subdir/bottom-right.js"
  },
  "./stjs/module-bundler/full/subdir/bottom-right.js": {
    "./stjs/module-bundler/full/subdir/bottom-left.js": {},
    "./top-left": "./stjs/module-bundler/full/top-left.js",
    "./bottom-left": "./stjs/module-bundler/full/subdir/bottom-right.js"
  },
  "./stjs/module-bundler/full/top-left.js": {},
  "./stjs/module-bundler/full/top-right.js": {
    "./top-left": "./stjs/module-bundler/full/top-left.js",
    "./subdir/bottom-right": "./stjs/module-bundler/full/subdir/bottom-right.js"
  }
}
```

然而，真正的代价是数据结构的额外复杂性：花了好几次尝试才做对，而且对于下一个人来说，理解起来会比原始代码更困难。如果我们能直接在源代码中绘制图表，理解和维护会容易一些，但只要我们坚持将程序存储在打孔卡兼容的格式中（即，作为文本行），这将始终是一个梦想。

## 17.3 如何安全地将多个文件合并为一个？

我们现在需要将找到的文件合并为一个，同时保持每个文件在其自己的命名空间中。我们使用第 13 章中使用的相同方法：将源代码包装在 IIFE 中，为该 IIFE 提供一个要填充的 module 对象以及一个 `require` 实现，以解决 *bundle 内部* 的依赖项。例如，假设我们有这个文件：

```
const main = () => {
  console.log('in main')
}

module.exports = main
```

包装后的版本将如下所示：

```
const wrapper = (module, require) => {
  const main = () => {
    console.log('in main')
  }
  module.exports = main
}
```

我们可以这样测试它：

```
const wrapper = (module, require) => {
  const main = () => {
    console.log('in main')
  }
  module.exports = main
}

const require = (name) => null
const temp = {}
wrapper(temp, require)
temp.exports()
```

```
in main
```

我们需要对多个文件这样做，因此我们将把这些 IIFE 放在一个查找表中，该表使用文件的绝对路径作为其键。我们还将加载包装在一个函数中，以免不小心踩到别人的地盘：

```
import fs from 'fs'
import path from 'path'

const HEAD = 'const initialize = (creators) => {'

const TAIL = '
}

const combineFiles = (allFilenames) => {
  const body = allFilenames
    .map(filename => {
      const key = path.resolve(filename)
      const source = fs.readFileSync(filename, 'utf-8')
      const func = `(module, require) => {${source}}`
      const entry = `creators.set('${key}',\n${func})`
      return `\n${key}\n${entry}\n`
    })
    .join('\n\n')
  const func = `${HEAD}\n${body}\n${TAIL}`
  return func
}

export default combineFiles
```

拆解来看，HEAD 中的代码创建一个无参数函数，而 TAIL 中的代码从该函数返回查找表。中间，combineFiles 为每个文件向查找表添加一个条目（图 17.5）。

我们可以在两个文件的情况下测试这是否有效：

```
import combineFiles from './combine-files.js'
console.log(combineFiles(process.argv.slice(2)))
```





![](img/ef0b32257c91306664f4afb70f15ec6f_251_0.png)

图 17.5: 将片段和模块组装以创建包。

```
const initialize = (creators) => {
// /u/stjs/stjs/module-bundler/simple/main.js
creators.set('/u/stjs/stjs/module-bundler/simple/main.js',
  (module, require) => {
    const other = require('./other')
    console.log(other)
  }
})

const main = () => {
  console.log('main')
}

module.exports = main
}
// /u/stjs/stjs/module-bundler/simple/other.js
creators.set('/u/stjs/stjs/module-bundler/simple/other.js',
  (module, require) => {
    const other = (caller) => {
      return `other called from ${caller}`
    }
    module.exports = other
  }
})
```

然后加载结果并调用 initialize：

```
Map(2) {
  '/u/stjs/module-bundler/simple/main.js' => [Function (anonymous)],
  '/u/stjs/module-bundler/simple/other.js' => [Function (anonymous)]
}
```

## 17.4 文件如何互相访问？

迄今为止我们构建的代码并未创建我们的导出；相反，它构建了一个可创建我们所请求内容的函数查找表。具体来说，我们有：

- 从绝对文件名到创建模块导出的函数的查找表；
- 从导入者的绝对文件名到存储所需文件按原文写出的名称及其绝对文件名的对的查找表；以及

![](img/ef0b32257c91306664f4afb70f15ec6f_252_0.png)

- 一个入口点。

要将其转化为我们想要的内容，我们必须查找与入口点关联的函数并运行它，向其传递一个空模块对象和下面将描述的 `require` 函数，然后获取它添加到该模块对象中的 `exports`。我们对 `require` 的替代只允许接受一个参数（因为 JavaScript 的 `require` 只接受一个参数）。然而，它实际上需要四样东西：用户 `require` 调用的参数、发出调用的文件的绝对路径，以及上面描述的两个查找表。这两个表不能是全局变量，因为可能存在名称冲突：无论我们将它们命名为什么，用户可能已经给一个变量取了相同的名字。

如同在第 13 章中一样，我们使用闭包来解决这个问题。结果可能是本书中最难理解的代码，因为它有许多抽象层级。首先，我们编写一个函数，接受两个表作为参数，并返回一个接受标识该模块的绝对路径的函数。当该函数被调用时，它会创建并返回一个接受模块内局部路径并返回导出的函数。这些包装层中的每一层都为我们记住更多信息（图 17.6），但我们不会假装追踪起来很容易。

我们还需要第三种结构：一个用于已加载模块的缓存。将所有内容组合在一起，我们有：

```
import fs from 'fs'
import path from 'path'

import transitiveClosure from './transitive-closure.js'

const HEAD = 'const creators = new Map()'
const cache = new Map()

const makeRequire = (absPath) => {
    return (localPath) => {
        const actualKey = translate[absPath][localPath]
        if (!cache.has(actualKey)) {
            const m = {}
            creators.get(actualKey)(m)
            cache.set(actualKey, m.exports)
        }
        return cache.get(actualKey)
    }
}

const initialize = (creators) => {
```

```
const TAIL = `
initialize(creators)
`

const makeProof = (entryPoint) => `
const start = creators.get('${entryPoint}')
const m = {}
start(m)
m.exports()
`

const createBundle = (entryPoint) => {
  entryPoint = path.resolve(entryPoint)
  const table = transitiveClosure(entryPoint)
  const translate = `const translate = ${JSON.stringify(table, null, 2)}`
  const creators = Object.keys(table).map(filename => makeCreator(filename))
  return `
${translate},
${HEAD},
...${creators},
${TAIL},
${proof.join('\n')}
`
}

const makeCreator = (filename) => {
  const key = path.resolve(filename)
  const source = fs.readFileSync(filename, 'utf-8')
  const func = `(module, require = ${makeRequire(`${key}`)}) => { ${source} }`
  const entry = `creators.set('${key}', ${func})`
  return `// ${key}\n${entry}\n`
}

export default createBundle
```

这段代码难以阅读，因为我们必须区分输出中正在打印的内容与当前正在执行的内容，并且因为为了安全地捕获变量所需的嵌套层级。做到这一点所花费的时间，比我们迄今所见的任何内容（除了第 3 章中的 Promise）每行完成代码的时间都要多。然而，这全都是内在复杂性：任何做 `require` 所做之事的东西都将同样复杂。

为了证明我们的代码有效，我们将查找第一个文件中的函数 `main` 并调用它。（如果我们在浏览器中加载，我们会将导出捕获到变量中以供以后使用。）首先，我们创建打包文件：

```
echo '
test -create-bundle.js single/main.js >> bundle-single.js
```

```
const translate = {
  "/u/stjs/stjs/module-bundler/single/main.js": {}
}
const creators = new Map()
const cache = new Map()
```

```
const makeRequire = (absPath) => {
  return (localPath) => {
    const actualKey = translate[absPath][localPath]
    if (!cache.has(actualKey)) {
      const m = {}
      creators.get(actualKey)(m)
      cache.set(actualKey, m.exports)
    }
    return cache.get(actualKey)
  }
}

const initialize = (creators) => {
  // /u/stjs/stjs/module-bundler/single/main.js
  creators.set('/u/stjs/stjs/module-bundler/single/main.js',
    (module, require) => {
      require = makeRequire('/u/stjs/stjs/module-bundler/single/main.js')
      const main = () => {
        console.log('in main')
      }
      module.exports = main
    }
  )
}

initialize(creators)

const start = creators.get('/u/stjs/stjs/module-bundler/single/main.js')
const m = {}
start(m)
m.exports()
```

然后我们运行它：

```
in main
```

为了打印一行花费了大量工作，但我们构建的内容应该也适用于其他文件。

带有 main 和 other 的两文件情况有效：

```
const translate = {
  '/u/stjs/stjs/module-bundler/simple/main.js': {
    './other': '/u/stjs/stjs/module-bundler/simple/other.js'
  },
  '/u/stjs/stjs/module-bundler/simple/other.js': {}
}

const creators = new Map()
const cache = new Map()

const makeRequire = (absPath) => {
  return (localPath) => {
    const actualKey = translate[absPath][localPath]
    if (!cache.has(actualKey)) {
      const m = {}
      creators.get(actualKey)(m)
      cache.set(actualKey, m.exports)
    }
    return cache.get(actualKey)
  }
}
```

```
const initialize = (creators) => {
  // /u/stjs/stjs/module-bundler/simple/main.js
  creators.set('/u/stjs/stjs/module-bundler/simple/main.js',
    (module, require) => {
      const other = require('./other')
      const main = () => {
        console.log(other('main'))
      }
      module.exports = main
    }
  )
}
// /u/stjs/stjs/module-bundler/simple/other.js
creators.set('/u/stjs/stjs/module-bundler/simple/other.js',
  (module, require) => {
    const other = (caller) => {
      return `other called from ${caller}`
    }
    module.exports = other
  }
)
initialize(creators)

const start = creators.get('/u/stjs/stjs/module-bundler/simple/main.js')
const m = {}
start(m)
m.exports()
```

```
other called from main
```

以及我们最复杂的带有 main 和另外四个文件的测试也有效：

```
topLeft from main
topRight from main with topLeft from topRight and bottomRight from \
topRight
bottomLeft from main with topLeft from bottomLeft and bottomRight from \
bottomLeft
bottomRight from main
```

## 17.5 练习

### 使用测试驱动开发

假设我们想要压缩文件备份系统（第 5 章）中存储的文件，而不是原样复制它们。在添加此功能之前，你会编写哪些测试，以确保实现后能正确工作？

### 查找导入依赖

修改依赖查找器，使其使用 `import` 语句而不是 `require` 调用。

### 使用哈希跟踪文件

修改依赖查找器，通过哈希文件而不是依赖路径来跟踪文件，以便如果同一个文件从两个位置被 require，只加载一份副本。

### 使用异步文件操作

修改依赖查找器，使用 `async` 和 `await` 而不是同步文件操作。

### 单元测试传递闭包

使用 Mocha 和 `mock-fs` 为查找文件需求传递闭包的工具编写单元测试。（不要在模拟文件系统中解析 JavaScript 文件，而是让每个文件仅包含其依赖的文件名列表。）

### 导出多个函数

为模块打包器创建测试用例，其中文件导出多个函数，并修复这些测试用例发现的模块打包器中的任何错误。

### 检查完整性

编写一个函数，检查传递闭包例程返回的数据结构的完整性，即确保每个交叉引用都能正确解析。

### 记录模块加载

- 1. 编写一个名为 `logLoad` 的函数，接受模块名作为参数，并使用 `console.error` 打印一条消息，表明该模块已加载。
- 2. 修改打包生成器，插入对该函数的调用，以在实际加载模块时报告。

### 追踪执行

追踪在完整打包中调用 `main` 函数时所调用的每个函数的执行。





## 使捆绑包更易读

修改捆绑包创建器，使其输出更易读，例如，通过添加注释和缩进。（这对计算机无关紧要，但有助于调试。）

![](img/ef0b32257c91306664f4afb70f15ec6f_258_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

### 18 包管理器

*定义的术语：向后兼容，组合爆炸，启发式，清单，补丁，修剪，SAT求解器，评分函数，种子，语义化版本*

如果无法安装软件，构建软件就没有意义。受综合TeX归档网络CTAN*的启发，大多数语言现在都有一个在线归档，开发者可以从中下载包。每个包通常有一个名称和一个或多个版本；每个版本可能有一个依赖项列表，包可以为每个依赖项指定一个版本或版本范围。

下载文件需要一些超出本书范围的Web编程，而将这些文件安装到正确位置则使用第2章的系统编程技能。我们缺少的部分是一种方法，用于确定要安装哪些不同包的具体版本，以创建一致的设置。如果包A和B需要不同版本的C，那么可能无法一起使用A和B。另一方面，如果每个包都需要C的一个版本范围，并且这些范围重叠，我们可能能够找到一个可行的组合——至少，在尝试安装包D和E之前是这样。

我们*可以*为每个包单独安装其依赖项；磁盘空间不会成为太大障碍，但将数十份相同包的副本加载到浏览器中会减慢应用程序速度。因此，本章探讨如何找到可行的安装方案或证明不存在这样的方案。它部分基于Maël Nison的这个教程*。

> **可满足性**
> 
> 我们试图做的是为每个包找到一个版本，使得断言“P与其所有依赖项兼容”对每个包P都为真。用于此目的的通用工具称为**SAT求解器**，因为它们确定是否存在某个值的赋值使该断言成立（即使其为真）。在一般情况下，找到解决方案可能非常困难，因此大多数SAT求解器使用启发式方法来尝试减少工作量。

## 18.1 什么是语义化版本？

大多数软件项目使用*语义化版本*进行软件发布。每个版本号由三个整数X.Y.Z组成，其中X是主版本号，Y是次版本号，Z是*补丁*号。（完整规范⁴允许更多字段，但我们将在本教程中忽略它们。）

1https://www.ctan.org/
2https://classic.yarnpkg.com/blog/2017/07/11/lets-dev-a-package-manager/
3https://arcanis.github.io/
4https://semver.org/

![](img/ef0b32257c91306664f4afb70f15ec6f_260_0.png)

图18.1：查找允许的包版本组合。

包的作者每次发生导致包与先前版本不兼容的更改时，都会递增其主版本号。例如，如果他们向函数添加一个必需参数，那么为旧版本构建的代码在新版本中将失败或表现不可预测。当新功能是向后兼容的时（即，它不会破坏任何现有代码），会递增次版本号；而补丁号则用于不添加任何新功能的向后兼容错误修复。

指定项目依赖项的表示法很像算术：>= 1.2.3表示“1.2.3及以后的任何版本”，< 4表示“4之前的任何版本”，1.0 - 3.1表示“指定范围内的任何版本（包括补丁）”。请注意，版本2.1大于版本1.99：无论次版本号变得多大，它都不会像分钟累加成小时或月份累加成年那样溢出到主版本号。

为语义化版本标识符编写几个简单的比较并不难，但正确处理所有不同情况几乎和正确处理日期和时间一样棘手，因此我们将依赖semver模块。semver.valid('1.2.3')检查1.2.3是否是有效的版本标识符，而semver.satisfies('2.2', '1.0 - 3.1')检查其第一个参数是否与其第二个参数指定的范围兼容。

## 18.2 如何找到一致的包集合？

想象我们需要的每个包都表示为多维网格上的一个轴，其版本作为刻度（图18.1）。网格上的每个点都是包版本的一个可能组合。我们可以使用包版本的约束来阻挡网格的区域；完成后剩下的任何点都代表合法的组合。

例如，假设我们有表18.1中显示的需求集。有18种可能的配置（X有2种，Y有3种，Z有3种），但其中16种被各种不兼容性排除。在剩下的两种可能性中，X/2 + Y/3 + Z/3严格大于X/2 + Y/2 + Z/2，因此我们可能会选择前者（表18.2）。如果最终出现A/1 + B/2与A/2 + B/1的情况，我们需要添加打破平局的规则。

> **可重现性**
> 
> 无论你构建什么类型的软件，给定的一组输入都应该始终产生相同的输出；如果不是，测试将更加困难（或不可能）
> > [Taschuk2017]。可能没有充分理由偏好某一组互相兼容的包而非另一组，但包管理器仍应每次以相同的方式解决歧义。这可能不是每个人想要的，但至少他们会因为同样的原因在任何地方都感到不满。这就是为什么NPM同时拥有`package.json`和`package-lock.json`文件：前者由用户编写，指定他们*想要*什么，而后者由包管理器创建，指定他们*得到了*什么。如果你想为了调试目的重现他人的设置，你应该安装后者文件中描述的内容。

| 包 | 需要 |
|---|---|
| X/1 | Y/1-2 |
| X/1 | Z/1 |
| X/2 | Y/2-3 |
| X/2 | Z/1-2 |
| Y/1 | Z/2 |
| Y/2 | Z/2-3 |
| Y/3 | Z/3 |
| Z/1 | |
| Z/2 | |
| Z/3 | |

表18.1：示例包依赖项。

| X | Y | Z | 排除 |
|---|---|---|---|
| 1 | 1 | 1 | Y/1 - Z/1 |
| 1 | 1 | 2 | X/1 - Z/2 |
| 1 | 1 | 3 | X/1 - Z/3 |
| 1 | 2 | 1 | Y/2 - Z/1 |
| 1 | 2 | 2 | X/1 - Z/2 |
| 1 | 2 | 3 | X/1 - Z/3 |
| 1 | 3 | 1 | X/1 - Y/3 |
| 1 | 3 | 2 | X/1 - Y/3 |
| 1 | 3 | 3 | X/1 - Y/3 |
| 2 | 1 | 1 | X/2 - Y/1 |
| 2 | 1 | 2 | X/2 - Y/1 |
| 2 | 1 | 3 | X/2 - Y/1 |
| 2 | 2 | 1 | Y/2 - Z/1 |
| 2 | 2 | 2 | |
| 2 | 2 | 3 | X/2 - Z/3 |
| 2 | 3 | 1 | Y/3 - Z/1 |
| 2 | 3 | 2 | Y/3 - Z/2 |
| 2 | 3 | 3 | X/2 - Z/3 |

表18.2：示例包依赖项的结果。

要构建表18.1，我们找到所有包及其所有依赖项的传递闭包。然后我们选择两个包并创建它们有效对的列表。选择第三个包，我们划掉无法满足的对，留下合法组合的三元组。我们重复此过程，直到表中包含所有包。

在最坏的情况下，此过程将产生**组合爆炸式的可能性**。智能算法会尝试以一种顺序将包加入混合中，以尽量减少每个阶段的新可能性数量，或者创建对，然后将它们组合以创建对的对，依此类推。我们的算法会更简单（因此也更慢），但说明了关键思想。

## 18.3 如何满足约束？

为了避免与解析器打交道，我们的程序读取描述问题的JSON数据结构；真正的包管理器将读取相关包的**清单**并构建类似的数据结构。为了可读性，我们将坚持使用单个数字的版本号，并将此作为我们的第一个测试用例：

```
{
  "x": {
    "1": {
      "y": [ "1" ]
    },
    "2": {
      "y": [ "2" ]
    }
  },
  "y": {
    "1": { },
    "2": { }
  }
}
```

> **注释**
> 
> 如果你曾经设计一种数据格式，请包含一种标准方法让人们添加注释，因为他们总是想要这样做。YAML有这个，但JSON和CSV没有。

要检查特定版本的包组合是否与清单兼容，我们依次将每个包添加到活动列表中并查找违规情况。如果没有更多包可添加且我们没有发现违规情况，那么我们拥有的必须是合法配置。

```
import configStr from './config-str.js'

const sweep = (manifest) => {
  const names = Object.keys(manifest)
  const result = []
  recurse(manifest, names, {}, result)
}

const recurse = (manifest, names, config, result) => {
  if (names.length == 0) {
    if (allows(manifest, config)) {
      result.push({ ...config })
    }
  }
}
```



} else {
 const next = names[0]
 const rest = names.slice(1)
 for (const version in manifest[next]) {
 config[next] = version
 recurse(manifest, rest, config, result)
 }
 }
 }
export default sweep

寻找配置的最简单方法是遍历所有可能性。为了调试目的，我们的函数在运行过程中会打印出各种可能性：

```
const allows = (manifest, config) => {
 for (const {leftN, leftV} of Object.entries(config)) {
 const requirements = manifest[leftN][leftV]
 for (const {rightN, rightV} of Object.entries(requirements)) {
 if (!(rightVAll.includes(config[rightN]))) {
 const title = configStr(config)
 const missing = config[rightN]
 console.log(`${title} § ${leftN}/${leftV} ${rightN}/${missing}`)
 return false
 }
 }
 }
 console.log(configStr(config))
 return true
}
```

如果我们在前面展示的两个软件包示例上运行此程序，将得到以下输出：

```
node driver.js ./sweep.js double-chained.json
```

```
{(X: Y:1):
{(X: Y:1) Ø X/1 Y/2
{(X: Y:2) Ø X/2 Y/1
{(X: Y:2)}
{X:2 Y:3 Z:1} Ø Y/3 Z/1
{X:2 Y:3 Z:2} Ø Y/3 Z/2
{X:2 Y:3 Z:3} Ø X/2 Z/3
```

当我们在三个软件包示例上运行它时，将得到以下结果：

```
node driver.js ./sweep.js triple.json
```

```
{(X: Y: Y: Z:1) Ø Y/1 Z/1
{(X: Y: Y: Z:2) Ø X/1 Z/2
{(X: Y: Y: Z:3) Ø X/1 Z/3
{(X: Y: Y: Z:1) Ø Y/2 Z/1
{(X: Y: Y: Z:2) Ø X/1 Z/2
{(X: Y: Y: Z:3) Ø X/1 Z/3
{(X: Y: Y: Z:1) Ø Y/3 Z/1
{(X: Y: Y: Z:2) Ø X/1 Z/2
{(X: Y: Y: Z:3) Ø X/1 Z/3
{(X: Y: Y: Z:1) Ø Y/1 Z/1
{(X: Y: Y: Z:2) Ø X/2 Y/1
{(X: Y: Y: Z:3) Ø X/2 Y/1
{(X: Y: Y: Z:1) Ø Y/2 Z/1
{(X: Y: Y: Z:2) Ø X/2 Y/1
{(X: Y: Y: Z:3) Ø X/2 Y/1
{(X: Y: Y: Z:1) Ø Y/3 Z/1
{(X: Y: Y: Z:2) Ø X/2 Y/1
{(X: Y: Y: Z:3) Ø X/2 Y/1
```

这可行，但它做了大量不必要的工作。如果按导致排除的情况对输出进行排序，就会发现 17 个排除项中有 9 个是对先前已知问题的重复发现（表 18.3）。

| 排除项 | X | Y | Z |
| :--- | :--- | :--- | :--- |
| X/1 - Y/3 | 1 | 3 | 1 |
| ... | 1 | 3 | 2 |
| ... | 1 | 3 | 3 |
| X/1 - Z/2 | 1 | 1 | 2 |
| ... | 1 | 2 | 2 |
| X/1 - Z/3 | 1 | 1 | 3 |
| ... | 1 | 2 | 3 |
| X/2 - Y/1 | 2 | 1 | 1 |
| ... | 2 | 1 | 2 |
| ... | 2 | 1 | 3 |
| X/2 - Z/3 | 2 | 2 | 3 |
| ... | 2 | 3 | 3 |
| Y/1 - Z/1 | 1 | 1 | 1 |
| Y/2 - Z/1 | 1 | 2 | 1 |
| ... | 2 | 2 | 1 |
| Y/3 - Z/1 | 2 | 3 | 1 |
| ... | 2 | 3 | 2 |
| ... | 2 | 2 | 2 |

表 18.3：软件包排除项。

## 18.4 如何减少工作量？

我们可以在遍历过程中对搜索树进行剪枝，从而提高效率（图 18.2）。毕竟，如果已知 X 和 Y 不兼容，就没有必要再检查 Z 了。

此版本的程序会收集可能的解决方案并在最后显示它们。只有在目前发现的部分解决方案看起来良好时，才会继续检查：

```
import configStr from './config-str.js'

const prune = (manifest) => {
  const names = Object.keys(manifest)
  const result = []
  recurse(manifest, names, {}, result)
  for (const config of result) {
    console.log(configStr(config))
  }
}

const recurse = (manifest, names, config, result) => {
  if (names.length === 0) {
    result.push({ ...config })
  }
```

![](img/ef0b32257c91306664f4afb70f15ec6f_265_0.png)

### 图 18.2：通过剪枝搜索树来减少工作量。

```
} else {
const next = names[0]
const rest = names.slice(1)
for (const version in manifest[next]) {
config[next] = version
if (compatible(manifest, config)) {
recurse(manifest, rest, config, result)
}
delete config[next]
}
}
}

const report = (config, leftN, leftV, rightN, rightV) => {
const title = configStr(config)
console.log(`=${title} @{${leftN}} ${leftV} ${rightN} ${rightV}`)
}
export default prune
```

compatible 函数用于检查添加某项内容后是否仍能保持一致的配置：

```
const compatible = (manifest, config) => {
for (const [leftN, leftV] of Object.entries(config)) {
const leftR = manifest[leftN][leftV]
for (const [rightN, rightV] of Object.entries(config)) {
if ((rightN in leftR) && (leftR[rightN].includes(rightV))) {
return false
}
}
}
rightN = manifest[rightN][rightV]
if ((leftN in rightR) && ((rightR[leftN].includes(leftV)))) {
report(config, leftN, leftV, rightN, rightV)
return false
}
}
return true
}
```

边检查边进行，使我们从 18 个完整解决方案减少到 11 个。其中一个可行，两个不完整——它们代表了 6 个我们无需完成的可能完整解决方案：

```
{(X: 1 Y: 1 Z: 1) Ø Y/1 Z/1
(X: 1 Y: 1 Z: 2) Ø X/1 Z/2
(X: 1 Y: 1 Z: 3) Ø X/1 Z/3
(X: 1 Y: 2 Z: 1) Ø Y/2 Z/1
(X: 1 Y: 2 Z: 2) Ø X/1 Z/2
(X: 1 Y: 2 Z: 3) Ø X/1 Z/3
(X: 1 Y: 3 Z: 1) Ø Y/3 Z/1
(X: 1 Y: 3 Z: 2) Ø X/2 Z/1
(X: 2 Y: 1 Z: 1) Ø Y/1 Z/1
(X: 2 Y: 1 Z: 2) Ø X/2 Z/1
(X: 2 Y: 1 Z: 3) Ø X/2 Z/3
(X: 2 Y: 2 Z: 1) Ø Y/3 Z/2
(X: 2 Y: 2 Z: 2) Ø X/2 Z/3
(X: 2 Y: 2 Z: 3) Ø X/2 Z/3
(X: 2 Y: 2 Z: 2)}
```

另一种看待工作量的方式是查看搜索步骤的数量。完整搜索共有 18×3 = 54 个步骤。剪枝后剩下 (12×3) + (2×2) = 40 个步骤，因此我们大约消除了 1/4 的工作量。

如果我们反向搜索会怎样？

```
import configStr from './config-str.js';

// [reverse]
const reverse = (manifest) => {
  const names = Object.keys(manifest)
  names.reverse()
  const result = {}
  manifest.forEach((name, i) => {
    for (const config of result) {
      console.log(configStr(config))
    }
  })
}
// [/reverse]

const recurse = (manifest, names, config, result) => {
  if (names.length === 0) {
    result.push({ ...config })
  } else {
    const next = names[0]
    const rest = names.slice(1)
    for (const version in manifest[next]) {
      config[next] = version
      if (compatible(manifest, config)) {
        recurse(manifest, rest, config, result)
      }
      delete config[next]
    }
  }
}

const compatible = (manifest, config) => {
  for (const [leftN, leftV] of Object.entries(config)) {
    const leftR = manifest[leftN][leftV]
    for (const [rightN, rightV] of Object.entries(config)) {
      if ((rightN in leftR) && ((leftR[rightN].includes(rightV)))) {
        report(config, leftN, leftV, rightN, rightV)
        return false
      }
    }
  }
  const rightR = manifest[rightN][rightV]
  if ((leftN in rightR) && ((rightR[leftN].includes(leftV)))) {
    report(config, leftN, leftV, rightN, rightV)
    return false
  }
}
return true
}

const report = (config, leftN, leftV, rightN, rightV) => {
  const title = configStr(config)
  console.log(`@${title} @ ${leftN}/${leftV} ${rightN}/${rightV}`)
}

export default reverse
```

```
{Z:1 Y:1} @ Z/1 Y/1
{Z:1 Y:2} @ Z/1 Y/2
{Z:1 Y:3} @ Z/1 Y/3
{Z:2 Y:1 X:1} @ Z/2 X/1
{Z:2 Y:1 X:2} @ Y/1 X/2
{Z:2 Y:2 X:1} @ Z/2 X/1
{Z:2 Y:2 X:2} @ Z/2 X/1
{Z:3 Y:1} @ Z/3 Y/1
{Z:3 Y:2 X:1} @ Z/3 X/1
{Z:3 Y:2 X:2} @ Z/3 X/2
{Z:3 Y:3 X:1} @ Z/3 X/1
{Z:3 Y:3 X:2} @ Z/3 X/2
{Z:2 Y:2 X:2}
```

现在我们有 (8×3) + (5×2) = 34 个步骤，即大约消除了 1/3 的工作量。这可能看起来差别不大，但如果以同样的速度深入五层，工作量就会减半。搜索树有很多 **启发式** 方法；没有一种能保证在每种情况下都能提供更好的性能，但大多数方法在大多数情况下都能提供更好的性能。

> ### 研究的用途
> 
> SAT 求解器就像正则表达式库和随机数生成器一样：创建既快速又正确的求解器需要耗费多代人的心血。许多计算机科学研究者将职业生涯奉献给像这样高度专业化的主题。这些辩论对局外人来说往往显得深奥，大多数想法最终都证明是死胡同，但即使是对基础工具的微小改进，也可能产生深远的影响。

## 18.5 练习

### 比较语义化版本

编写一个函数，接受一个语义化版本说明符数组，并将其按升序排序。请记住，2.1 大于 1.99。

### 解析语义化版本

使用第 8 章的技术，为语义化版本规范的一个子集编写一个解析器⁶。

### 使用评分函数

许多不同的软件包版本组合可以相互兼容。决定实际安装哪个组合的一种方法是创建一个评分函数，用于衡量特定组合的优劣。例如，一个函数可以衡量两个版本之间的“距离”：

```
const score = (X, Y) => {
if (X.major != Y.major) {
return 100 * abs(X.major - Y.major)
} else if (X.minor != Y.minor) {
return 10 * abs(X.minor - Y.minor)
} else {
return abs(X.patch - Y.patch)
}
}
```

- 1. 实现此函数的可用版本，并使用它来衡量求解器找到的软件包集合与包含每个软件包最新版本的集合之间的总距离。

- 2. 解释为什么这实际上并未解决原始问题。

### 使用完整的语义化版本

修改约束求解器，以使用完整的语义化版本，而不是单个数字。

### 定期发布

某些软件包按照固定周期发布新版本，例如，版本 2021.1 发布于 2021 年 3 月 1 日，版本 2021.2 发布于同年 9 月 1 日，版本 2022.1 发布于次年 3 月 1 日，以此类推。

- 1. 这如何使软件包管理变得更容易？

- 2. 这如何使软件包管理变得更加困难？

⁶https://semver.org/





### 编写单元测试

使用 Mocha 为约束求解器编写单元测试。

### 生成测试夹具

编写一个函数，为约束求解器创建测试夹具：

- 1. 其第一个参数是一个对象，其键为（虚拟）包名，其值为整数，表示要在测试集中包含的该包的版本数，例如 {'left': 3, 'middle': 2, 'right': 15}。其第二个参数是随机数生成的种子。

- 2. 它生成一个有效配置，例如 {'left': 2, 'middle': 2, 'right': 9}。（这是为了确保至少有一个可安装的包集。）

- 3. 然后它在包之间生成随机约束。（这些约束可能会也可能不会导致其他可安装的组合。）完成此操作后，它会添加约束，以便包含前一步中的有效配置。

### 优先搜索最少的

重写约束求解器，使其先检查可用版本最少的包来搜索包。这能减少本章中小示例所需的工作量吗？这会增加较大示例所需的工作量吗？

### 使用生成器

重写约束求解器以使用生成器。

### 使用排除项

- 1. 修改约束求解器，使其使用包排除列表而不是包要求列表，即，其输入告诉它 Red 包的 1.2 版本无法与 Green 包的 3.1 和 3.2 版本一起工作（这意味着 Red 1.2 可以与 Green 的任何其他版本一起工作）。

- 2. 解释为什么包管理器不是这样构建的。

![](img/ef0b32257c91306664f4afb70f15ec6f_270_0.png)

Taylor & Francis Group
http://taylorandfrancis.com

# 19 虚拟机

定义的术语：应用二进制接口，汇编器，汇编代码，位运算，反汇编器，指令指针，指令集，标签（内存地址），操作码，寄存器，虚拟机，字（内存）

计算机不会直接执行 JavaScript。相反，每个处理器都有自己的指令集，编译器将高级语言翻译成这些指令。编译器通常使用一种称为汇编代码的中间表示，它为指令提供名称而不是数字。为了更多地了解 JavaScript 实际如何运行，我们将模拟一个带有少量内存的非常简单的处理器。如果你想深入了解，可以参阅 Bob Nystrom 的《Crafting Interpreters》。你可能也会喜欢 Human Resource Machine，它要求你使用几乎和我们一样简单的处理器来解决难度逐渐增加的谜题。

## 19.1 我们的虚拟机架构是什么？

我们的虚拟机有三个部分，如图 19.1 所示，适用于由 110 条指令组成的程序：

- 1. 一个指令指针（IP），它保存要执行的下一条指令的内存地址。它会自动初始化为指向地址 0，即每个程序必须开始的地方。此规则是我们虚拟机应用二进制接口（ABI）的一部分。

- 2. 四个名为 R0 到 R3 的寄存器，指令可以直接访问。我们的 VM 中没有内存到内存的操作：一切都在寄存器中或通过寄存器进行。

- 3. 256 个字的内存，每个可以存储一个值。程序及其数据都位于这个单一内存块中；我们选择 256 的大小，以便每个地址都能放入一个字节中。

我们 VM 的指令长度为 3 字节。操作码占用一个字节，每条指令可选地包含一个或两个单字节操作数。每个操作数是寄存器标识符、常量或地址（即标识内存中位置的常量）；由于常量必须适合一个字节，我们可以直接表示的最大数字是 256。表 19.1 使用字母 r、c 和 a 表示指令格式，其中 r 表示寄存器标识符，c 表示常量，a 表示地址。

1 http://journal.stuffwithstuff.com/
2 https://craftinginterpreters.com/
3 https://tomorrowcorporation.com/humanresourcemachine

![](img/ef0b32257c91306664f4afb70f15ec6f_272_0.png)

图 19.1：虚拟机架构。

| 指令 | 代码 | 格式 | 操作 | 示例 | 等价 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| hlt | 1 | -- | 停止程序 | hlt | process.exit(0) |
| ldc | 2 | rc | 加载立即数 | ldc R0 123 | R0 := 123 |
| ldr | 3 | rr | 加载寄存器 | ldr R0 R1 | R0 := RAM[R1] |
| cpy | 4 | rr | 复制寄存器 | cpy R0 R1 | R0 := R1 |
| str | 5 | rr | 存储寄存器 | str R0 R1 | RAM[R1] := R0 |
| add | 6 | rr | 加 | add R0 R1 | R0 := R0 + R1 |
| sub | 7 | rr | 减 | sub R0 R1 | R0 := R0 - R1 |
| beq | 8 | ra | 相等时分支 | beq R0 123 | if (R0 == 0) PC := 123 |
| bne | 9 | ra | 不相等时分支 | bne R0 123 | if (R0 != 0) PC := 123 |
| prr | 10 | r- | 打印寄存器 | prr R0 | console.log(R0) |
| prm | 11 | r- | 打印内存 | prm R0 | console.log(RAM[R0]) |

表 19.1：虚拟机操作码。

我们将 VM 的架构细节放在一个可由其他组件共享的文件中：

```
const OPS = {
  hlt: { code: 1, fmt: '--' }, // Halt program
  ldc: { code: 2, fmt: 'rc' }, // Load immediate
  ldr: { code: 3, fmt: 'rr' }, // Load register
  cpy: { code: 4, fmt: 'rr' }, // Copy register
  str: { code: 5, fmt: 'rr' }, // Store register
  add: { code: 6, fmt: 'rr' }, // Add
  sub: { code: 7, fmt: 'rr' }, // Subtract
  beq: { code: 8, fmt: 'ra' }, // Branch if equal
  bne: { code: 9, fmt: 'ra' }, // Branch if not equal
  prr: { code: 10, fmt: 'r-' }, // Print register
  prm: { code: 11, fmt: 'r-' }, // Print memory
}

const OP_MASK = 0xff // select a single byte
const OP_SHIFT = 8 // shift up by one byte
const OP_WIDTH = 6 // op width in characters when printing
```

```
const NUM_REG = 4   // number of registers
const RAM_LEN = 256 // number of words in RAM
export {
  OPS,
  OP_MASK,
  OP_SHIFT,
  OP_WIDTH,
  NUM_REG,
  RAM_LEN
}
```

虽然这种设计模式没有名称，但将定义系统的所有常量放在一个文件中而不是分散在多个文件中，使它们更容易找到，并确保一致性。

## 19.2 如何执行这些指令？

与前几章一样，我们将通常应写成一个整体的类拆分为几个部分以便讲解。我们首先定义一个带有指令指针、一些寄存器和一些内存以及输出提示符的类：

```
import assert from 'assert'

import {
  OP_MASK,
  OP_SHIFT,
  NUM_REG,
  RAM_LEN
} from './architecture.js'

const COLUMNS = 4
const DIGITS = 8

class VirtualMachineBase {
  constructor () {
    this.ip = 0
    this.reg = Array(NUM_REG)
    this.ram = Array(RAM_LEN)
    this.prompt = '>>'
  }
}

export default VirtualMachineBase
```

程序只是一组表示指令的数字。要加载一个程序，我们将这些数字复制到内存中并重置指令指针和寄存器：

```
initialize (program) {
  assert(program.length <= this.ram.length,
    'Program is too long for memory.')
  for (let i = 0; i < this.ram.length; i += 1) {
    if (i < program.length) {
      this.ram[i] = program[i]
    } else {
        this.ram[i] = 0
    }
  }
  this.ip = 0
  this.reg.fill(0)
}
```

为了处理下一条指令，VM 获取指令指针当前引用的内存值，并将指令指针移动一个地址。然后它使用位运算从指令中提取操作码和操作数（图 19.2）：

```
fetch () {
    assert((0 <= this.ip) && (this.ip < RAM_LEN),
        'Program counter ${this.ip} out of range 0..${RAM_LEN}')
    let instruction = this.ram[this.ip]
    this.ip += 1
    const op = instruction & OP_MASK
    instruction >>= OP_SHIFT
    const arg0 = instruction & OP_MASK
    instruction >>= OP_SHIFT
    const arg1 = instruction & OP_MASK
    return [op, arg0, arg1]
}
```

![](img/ef0b32257c91306664f4afb70f15ec6f_274_0.png)

图 19.2：使用位运算解包指令。

**半真实的**

无论指令是否有操作数，我们总是解包两个操作数，因为这是硬件实现会做的事情。我们还在 VM 中包含了断言，以模拟真实硬件包含检测非法指令和越界内存地址的逻辑的方式。

下一步是用一个具有 run 方法的类扩展我们的基类。顾名思义，这通过获取指令并执行它们来运行程序，直到被告知停止：

```
import assert from 'assert'
import {
    OPS
} from './architecture.js'
import VirtualMachineBase from './vm-base.js'
```



class VirtualMachine extends VirtualMachineBase {
  run () {
    let running = true
    while (running) {
      const [op, arg0, arg1] = this.fetch()
      switch (op) {
        case OPS.hlt.code:
          running = false
          break

        case OPS.ldc.code:
          this.assertIsRegister(arg0, op)
          this.reg[arg0] = arg1
          break

        default:
          assert(false, `Unknown op ${op}`)
          break
      }
    }
  }

  assertIsRegister (reg) {
    assert(0 <= reg && reg < this.reg.length,
      `Invalid register ${reg}`)
  }

  assertIsAddress (addr) {
    assert(0 <= addr && addr < this.ram.length,
      `Invalid register ${addr}`)
  }
}

export default VirtualMachine

有些指令非常相似，因此我们这里只看三个。第一个将一个寄存器的值存储在另一个寄存器所持有的地址中：

```
case OPS.str.code:
  this.assertIsRegister(arg0, op)
  this.assertIsRegister(arg1, op)
  this.assertIsAddress(this.reg[arg1], op)
  this.ram[this.reg[arg1]] = this.reg[arg0]
  break
```

前三行检查操作是否合法；第四行使用一个寄存器中的值作为地址，这就是为什么它有嵌套数组索引。

将一个寄存器中的值加到另一个寄存器中的值更简单：

```
case OPS.add.code:
  this.assertIsRegister(arg0, op)
  this.assertIsRegister(arg1, op)
  this.reg[arg0] += this.reg[arg1]
  break
```

如果寄存器中的值为零，则跳转到固定地址也是如此：

```
case OPS.beq.code:
  this.assertIsRegister(arg0, op)
  this.assertIsAddress(arg1, op)
  if (this.reg[arg0] == 0) {
      this.ip = arg1
  }
  break
```

## 19.3 汇编程序长什么样？

我们可以手动计算数值操作码，事实上最初的程序员就是这样做的。但是，使用汇编器要容易得多，汇编器只是一个小型编译器，用于一种非常接近实际机器指令的语言。

我们汇编语言中的每条命令都与VM中的一条指令对应。下面是一个汇编语言程序，用于打印R1中存储的值，然后停止：

```
### Print initial contents of R1.
prr R1
hlt
```

它的数值表示是：

```
00010a
000001
```

汇编语言具有一个指令集没有的东西，即地址上的标签。标签loop不占用任何空间；相反，它告诉汇编器为下一条指令的地址命名，以便我们可以在跳转指令中将该地址称为@loop。例如，这个程序打印从0到2的数字（图19.3）：

```
### Count up to 3.
### - R0: loop index.
### - R1: loop limit.
ldc R0 0
ldc R1 3
loop:
prr R0
ldc R2 1
add R0 R2
cpy R2 R1
sub R2 R0
bne R2 @loop
hlt
```

```
000002
030102
00000a
010202
020006
010204
020207
020007
020209
000001
```

让我们跟踪这个程序的执行（图19.4）：

![](img/ef0b32257c91306664f4afb70f15ec6f_277_0.png)

图19.3：从0计数到2的汇编语言程序流程图。

- 1. R0保存当前循环索引。
- 2. R1保存循环的上限（在此例中为3）。
- 3. 循环打印R0的值（一条指令）。
- 4. 程序将1加到R0。这需要两条指令，因为我们只能进行寄存器到寄存器的加法。
- 5. 它检查是否应该再次循环，这需要三条指令。
- 6. 如果程序不跳回，它将停止。

汇编器的实现反映了汇编语言的简单性。主方法获取有趣的行，查找标签的地址，并将每个剩余行转换为一条指令：

```
assemble (lines) {
  lines = this.cleanLines(lines)
  const labels = this.findLabels(lines)
  const instructions = lines.filter(line => !this.isLabel(line))
  const compiled = instructions.map(instr => this.compile(instr, labels))
  const program = this.instructionsToText(compiled)
  return program
}

cleanLines (lines) {
  return lines
    .map(line => line.trim())
    .filter(line => line.length > 0)
    .filter(line => !this.isComment(line))
}
```

| PC | 指令 | 值 1 | 值 2 | 值 3 | 注释 |
|----|------|------|------|------|------|
| 0 | ldc R0 0 | 0/-/- | 3/-/- | | 打印 0 |
| 1 | ldc R1 3 | | | | 打印 1 |
| 2 | prr R0 | | | | 打印 2 |
| 3 | ldc R2 1 | 1/3/- | 1/3/- | 3/3/- | |
| 4 | add R0 R2 | 2/3/- | 2/3/- | 3/3/- | |
| 5 | cpy R2 R1 | 3/3/- | 3/3/- | 3/3/- | |
| 6 | sub R2 R0 | | | | |
| 7 | bne R2 2 | 跳转 2 | 跳转 2 | 不跳转 | |
| 8 | hlt | | | | 停止 |

图19.4：跟踪简单计数程序的寄存器和内存值。

```
isComment (line) {
    return line.startsWith('#')
}
```

要查找标签，我们逐行检查，要么保存标签，要么递增当前地址（因为标签不占用空间）：

```
findLabels (lines) {
    const result = []
    let index = 0
    lines.forEach(line => {
        if (this.isLabel(line)) {
            const label = line.slice(0, -1)
            assert(!(label in result),
                `Duplicate label ${label}`)
            result[label] = index
        } else {
            index += 1
        }
    })
    return result
}
isLabel (line) {
    return line.endsWith(':')
}
```

要编译单条指令，我们将行拆分为标记，查找操作数的格式，并将它们打包成一个值：

```
compile (instruction, labels) {
    const [op, ...args] = instruction.split(/\s+/)
    assert(op in OPS,
        `Unknown operation ${op}`)
    let result = 0
    let numOps = 0
    switch (op.fmt) {
        case '-':
            result = this.combine(
                OPS[op].code
            )
        break
        case 'r':
            result = this.combine(
                this.register(args[0]),
                OPS[op].code
            )
            break
        case 'rr':
            result = this.combine(
                this.register(args[1]),
                this.register(args[0]),
                OPS[op].code
            )
            break
        case 'rw':
            result = this.combine(
                this.value(args[1], labels),
                this.register(args[0]),
                OPS[op].code
            )
            break
        default:
            assert(false,
                `Unknown instruction format ${OPS[op].fmt}`)
        }
        return result
    }
```

将操作码和操作数组合成一个值是虚拟机解包操作的逆过程：

```
combine (...args) {
            assert(args.length > 0,
                'Cannot combine no arguments ')
            let result = 0
            for (const a of args) {
                result <<= OP_SHIFT
                result |= a
            }
            return result
        }
```

最后，我们需要一些实用函数：

```
instructionsToText (program) {
        return program.map(op => op.toString(16).padStart(OP_WIDTH, '0'))
    }

    register (token) {
        assert(token[0] == 'R',
            `Register '${token}' does not start with 'R'`)
        const r = parseInt(token.slice(1))
        assert((0 <= r) && (r < NUM_REG),
            `illegal register ${token}`)
        return r
    }

    value (token, labels) {
        if (token[0] == '0') {
            return parseInt(token)
        }
        const labelName = token.slice(1)
        assert(labelName in labels,
            `Unknown label ${token}.`)
        return labels[labelName]
    }
```

让我们尝试汇编一个程序并显示其输出、寄存器和内存中有趣的内容。作为测试，这个程序计数到三：

```
### Count up to 3.
### R0: Loop index.
### R1: loop limit.
ldc R0 0
ldc R1 3
loop:
prr R0
ldc R2 1
add R0 R2
add R2 R1
cpy R2 R0
sub R2 R0
brnz R2 loop
hlt
```

```
>> 0
>> 1
>> 2
R0 = 3
R1 = 3
R2 = 0
R3 = 0
0: 00000002 00030102 0000000a 00010202
4: 00020006 00010204 00000207 00020209
8: 00000001 00000000 00000000 00000000
```

## 19.4 我们如何存储数据？

当每个值都需要一个唯一名称时，编写有趣的程序非常乏味。一旦我们有了像数组这样的集合，就可以做更多的事情，所以让我们将这些添加到我们的汇编器中。我们不需要对虚拟机做任何更改，虚拟机不关心我们是将一堆数字视为个体还是数组的元素，但我们确实需要一种创建数组并引用它们的方法。

我们将在程序末尾为数组分配存储空间，使用单独一行上的.data来标记数据部分的开始，然后使用label: number来给区域命名并分配一些存储空间（图19.5）。

此增强只需要对汇编器进行少量更改。首先，我们需要将行拆分为指令和数据分配：

```
assemble = (lines) {
lines = this.cleanLines(lines)
const [toCompile, toAllocate] = this.splitAllocations(lines)
const labels = this.findLabels(lines)
const instructions = toCompile.filter(line => !this.isLabel(line))
const baseOfData = instructions.length
this.addAllocations(baseOfData, labels, toAllocate)
const compiled = instructions.map(instr => this.compile(instr, labels))
```



```
const program = this.instructionsToText(compiled)
return program
}
```

```
splitAllocations (lines) {
const split = lines.indexOf(DIVIDER)
if (split === -1) {
return [lines, []]
} else {
return [lines.slice(0, split), lines.slice(split + 1)]
}
}
```

![](img/ef0b32257c91306664f4afb70f15ec6f_281_0.png)

图 19.5：在虚拟机中为数组分配存储空间。

其次，我们需要找出每个分配的位置，并相应地创建标签：

```
addAllocations (baseOfData, labels, toAllocate) {
toAllocate.forEach(alloc => {
const fields = alloc.split(':').map(a => a.trim())
assert(fields.length === 2,
`Invalid allocation definition: ${alloc}`)
const [label, numWordsText] = fields
assert(!(label in labels),
`Duplicate label "${label}" in data allocation`)
const numWords = parseInt(numWordsText)
assert((baseOfData + numWords) < RAM_LEN,
`Allocation "${label}" requires too much memory`)
labels[label] = baseOfData
baseOfData += numWords
})
}
```

就这些：编译或执行都不需要其他更改。为了测试它，让我们用 0 到 3 的数字填充一个数组：

```
### Count up to 3.
### - R0: loop index.
### - R1: loop limit.
### - R2: array index.
### - R3: temporary.
### - R3: temporary.
ldc R0, 3
ldc R1, 3
ldc R2 @Array
loop:
str R0 R2
ldc R3 1
add R0 R3
add R2 R3
cpy R3 R1
sub R3 R0
brn R3 @loop
hlt
.data
.array: 10
```

```
R0 = 3
R1 = 3
R2 = 14
R3 = 0

0: 00000002 00003102 000b0202 00020005
4: 00010302 00030006 00030206 00010304
8: 00000307 00030309 00000001 00000000
c: 00000001 00000002 00000000 00000000
```

> **它实际如何工作？**
> 
> 我们的虚拟机只是另一个程序。如果你想知道当指令最终遇到硬件时会发生什么，以及电气电路如何执行算术运算、做出决策并与世界通信，[Patterson2017]包含你想了解的一切及更多内容。

## 19.5 练习

### 交换值

编写一个汇编语言程序，交换 R1 和 R2 中的值，而不影响其他寄存器中的值。

### 反转数组

编写一个汇编语言程序，起始为：

- 一个字中的数组基地址
- 下一个字中的数组长度 N
  紧随其后的 N 个值
并原地反转数组。

### 递增和递减

- 1. 添加 inc 和 dec 指令，分别将寄存器的值加一和减一。
- 2. 重写示例以使用这些指令。它们使程序短了多少？更易读多少？

### 使用长地址

- 1. 修改虚拟机，使 ldr 和 str 指令包含 16 位地址而非 8 位地址，并将虚拟机内存增加到 64K 字以匹配。
- 2. 这如何使指令解释复杂化？

### 对字符串进行操作

C 编程语言将字符串存储为以包含零的字节终止的非零字节。

- 1. 编写一个程序，起始为 R1 中的字符串基地址，并以相同寄存器中的字符串长度（不包括终止符）结束。
- 2. 编写一个程序，起始为 R1 中的字符串基地址和 R2 中其他内存块的基地址，并将字符串复制到该新位置（包括终止符）。
- 3. 如果在每种情况下缺少终止符，会发生什么？

### 调用和返回

- 1. 向虚拟机添加另一个名为 SP（“栈指针”）的寄存器，它会自动初始化为内存中的最后一个地址。
- 2. 添加一条名为 psh（“push”的缩写）的指令，它将寄存器中的值复制到 SP 存储的地址，然后将 SP 减一。
- 3. 添加一条名为 pop（“pop”的缩写）的指令，它将 SP 加一，然后将该地址的值复制到寄存器中。
- 4. 使用这些指令，编写一个子程序，对数组中的每个值求 2x+1。

### 反汇编指令

反汇编器将机器指令转换为汇编代码。为我们的虚拟机使用的指令集编写一个反汇编器。（由于地址的标签不存储在机器指令中，反汇编器通常生成类似 @L001 和 @L002 的标签。）

### 链接多个文件

- 1. 修改汇编器以处理 `.include filename` 指令。

- 2. 你修改后的汇编器如何处理重复的标签名称？它如何防止无限包含（即，`A.as` 包含 `B.as`，而 `B.as` 又再次包含 `A.as`）？

### 提供系统调用

修改虚拟机，以便开发者可以向其添加“系统调用”。

- 1. 启动时，虚拟机加载名为 `syscalls.js` 的文件中定义的函数数组。

- 2. `sys` 指令接受一个一字节常量参数。它查找相应的函数，并用 R0-R3 的值作为参数调用它，将结果放入 R0。

### 单元测试

- 1. 为汇编器编写单元测试。

- 2. 一旦它们工作正常，为虚拟机编写单元测试。

# 20

调试器

定义的术语：断点，源映射，制表符补全，监视点

我们终于来到了另一个激发本书编写的话题：调试器如何工作？调试器与版本控制一样是程序员生活的一部分，但教授得少得多（部分原因，我们认为，是因为为它们创建作业问题更困难）。在本章中，我们将构建一个简单的单步调试器，并展示一种测试交互式应用程序的方法（第 4 章）。

## 20.1 我们的起点是什么？

我们希望调试比第 19 章的汇编代码更高级的语言，但我们不想编写解析器或与第 14 章的 AST 搏斗。作为一种折中方案，我们将程序表示为 JSON 数据结构，其元素形式为 `[Command ...args]`。如果我们的程序的 JavaScript 版本是：

```
const a = [-3, -5, -1, 0, -2, 1, 3, 1]
const b = Array()
let largest = a[0]
let i = 0
while (i < length(a)) {
  if (a[i] > largest) {
    b.push(a[i])
  }
  i += 1
}
i = 0
while (i < length(b)) {
  console.log(b[i])
  i += 1
}
```

那么 JSON 表示是：

```
[
  ["defA", "a", ["data", -3, -5, -1, 0, -2, 1, 3, 1]],
  ["defA", "b", ["data"]],
  ["defV", "largest", ["getA", "a", ["num", 0]]],
  ["defV", "i", ["num", 0]],
  ["loop", ["i", ["getV", "i"], ["len", "a"]],
    [["test", ["get", "getA", "a", ["getV", "i"]], ["getV", "largest"]],
     [["setV", "largest", ["getA", "a", ["getV", "i"]], ["append", "b", ["getV", "largest"]]]],
    ],
    [["setV", "i", ["add", ["getV", "i"], ["num", 1]]]
    ]
  ],
  ["setV", "i", ["num", 0]],
  ["loop", ["i", ["getV", "i"]], ["len", "b"]],
  ["print", ["getA", "b", ["getV", "i"]]],
  ["setV", "i", ["add", ["getV", "i"], ["num", 1]]]
]
```

我们的虚拟机结构与第 19 章中的一样。一个真实系统会解析程序以创建 JSON，然后将 JSON 翻译成汇编代码，再汇编以创建机器指令。同样，为了保持简单，我们将通过删除注释和空行，然后通过查找命令名称并调用该方法来执行程序：

```
import assert from 'assert'

class VirtualMachineBase {
  constructor (program) {
    this.program = this.compile(program)
    this.prefix = '=>'
  }

  compile (lines) {
    const text = lines
      .map(line => line.trim())
      .filter(line => (line.length > 0) && !line.startsWith('//'))
      .join('\n')

    return JSON.parse(text)
  }

  run () {
    this.env = {}
    this.runAll(this.program)
  }

  runAll (commands) {
    commands.forEach(command => this.exec(command))
  }

  exec (command) {
    const [op, ...args] = command
    assert(op in this,
      `Unknown op '${op}'`)
    return this[op](args)
  }
}

export default VirtualMachineBase
```

请记住，函数和方法只是另一种数据，因此如果对象有一个名为 "meth" 的方法，表达式 this["meth"] 会查找它，this["meth"](args) 会调用它。如果 "meth" 存储在名为 name 的变量中，那么 this[name](args) 将做完全相同的事情。

我们虚拟机中用于定义带初始值的新变量的方法如下：

```
defV (args) {
  this.checkOp('defV', 2, args)
  const [name, value] = args
  this.env[name] = this.exec(value)
}
```



而用于相加两个值的那个则如下所示：

```
add (args) {
    this.checkOp('add', 2, args)
    const left = this.exec(args[0])
    const right = this.exec(args[1])
    return left + right
}
```

运行 while 循环如下：

```
loop (args) {
    this.checkBody('loop', 1, args)
    const body = args.slice(1)
    while (this.exec(args[0])) {
        this.runAll(body)
    }
}
```

而检查变量名是否指向一个数组则如下：

```
checkArray (op, name) {
    this.checkName(op, name)
    const array = this.env(name)
    assert(Array.isArray(array),
        `Variable "${name}" used in "${op}" is not array`)
}
```

其他操作与此类似。

## 20.2 我们如何制作跟踪调试器？

调试器接下来需要的是一个源映射（source map），用于记录每条指令来自源文件的哪个位置。由于 JSON 是 JavaScript 的子集，我们可以通过使用 Acorn¹ 解析程序来获取行号。不过，那样的话我们就得从 AST 中提取本示例所需的信息。由于本章应当讲的是调试而非解析，我们反而会采取“作弊”方式，手动为每条有趣的语句添加行号，使得程序如下所示：

```
[
    ["defA", "a", ["data", -3, -5, -1, 0, -2, 1, 3, 11]],
    [2, "defA", "b", ["data"]],
    [3, "defV", "largest", ["getV", "a", ["num", 0]]],
    [4, "append", "b", ["getV", "largest"]],
    [5, "defV", "i", ["num", 0]],
    [6, "loop", "lt", ["getV", "i"]],
    [7, "test", ["gt", ["getV", "a", ["getV", "i"]], ["getV", "largest"]]],
    [8, "setV", "largest", ["getV", "a", ["getV", "i"]]],
    [9, "append", "b", ["getV", "largest"]],
    [11, "setV", "i", ["add", ["getV", "i"], ["num", 1]]],
    [13, "setV", "i", ["num", 0]],
    [14, "loop", "lt", ["getV", "i"], ["len", "b"]],
    [15, "print", ["getA", "b", ["getV", "i"]]],
    [16, "setV", "i", ["add", ["getV", "i"], ["num", 1]]]
]
```

基于此构建源映射很简单；目前，我们只需修改 `exec` 以忽略行号：

```
import assert from 'assert'
import VirtualMachineBase from './vm.base.js'
class VirtualMachineSourceMap extends VirtualMachineBase {
  compile (lines) {
    const original = super.compile(lines)
    this.sourceMap = {}
    const result = original.map(command => this.transform(command))
    return result
  }

  transform (node) {
    if (!Array.isArray(node)) {
      return node
    }
    if (node.length === 0) {
      return []
    }
    const [first, ...rest] = node
    if (typeof first === 'number') {
      return [first, null, ...rest.map(arg => this.transform(arg))]
    }
    const [op, ...args] = rest
    this.sourceMap[first] = [op, first, ...args.map(arg => this.transform(arg))]
    return this.sourceMap[first]
  }

  exec (command) {
    const [op, lineNum, ...args] = command
    assert(op in this,
      `Unknown op ${op}()`)
    return this[op](args)
  }
}
export default VirtualMachineSourceMap
```

### 这其实不算作弊

我们说过手动添加行号是作弊，但其实并非如此。我们真正做的是推迟问题，直到确定需要解决它为止。如果我们的方法笨拙，或者因为未预见到的设计方面而彻底失败，那么以“正确”方式处理行号也就没有意义了。软件设计的一条好原则是：先处理你最不确定的事情，用临时代码代替你认为最终需要的东西。

![](img/ef0b32257c91306664f4afb70f15ec6f_289_0.png)

图 20.1: 相互依赖对象的两步初始化。

下一步是修改 VM 的 `exec` 方法，使其为每个重要操作执行一个回调函数（“重要”意味着“我们费心记录了其行号”）。由于我们不确定调试器将需要什么，因此我们将当前变量集合的环境、行号以及正在执行的操作传递给这个回调：

```
import assert from 'assert'

import VirtualMachineSourceMap from './vm-source-map.js'

class VirtualMachineCallback extends VirtualMachineSourceMap {
  constructor (program, dbg) {
    super (program)
    this.dbg = dbg
    this.dbg.setVM(this)
  }

  exec (command) {
    const [op, lineNum, ...args] = command
    this.dbg.handle(this.env, lineNum, op)
    assert (op in this, `Unknown op ${op}()`)
    return this[op](args, lineNum)
  }

  message (prefix, val) {
    this.dbg.message(`${prefix} ${val}`)
  }
}

export default VirtualMachineCallback
```

我们还修改了 VM 的构造函数，以记录调试器并向其提供对虚拟机的引用（图 20.1）。我们必须显式连接这两个对象，因为每个对象都需要对另一个对象的引用，但其中一个必须先被创建。“A 获取 B 然后 B 告诉 A 关于它自身”是一种常见模式；我们将在练习中探讨其他管理方式。

要运行程序，我们创建一个调试器对象并将其传递给 VM 的构造函数：

```
import assert from 'assert'

import readSource from './read-source.js'

const main = () => {
    assert(process.argv.length === 5,
        'Usage: run debugger.js ./vm ./debugger input|-')
    const VM = require(process.argv[2])
    const Debugger = require(process.argv[3])
    const inFile = process.argv[4]
    const lines = readSource(inFile)
    const dbg = new Debugger()
    const vm = new VM(lines, dbg)
    vm.run()
}

main()
```

一个简单的调试器只会在语句运行时跟踪有趣的语句：

```
import DebuggerBase from './debugger-base.js'

class DebuggerTrace extends DebuggerBase {
    handle (env, lineNum, op) {
        if (lineNum !== null) {
            console.log(`${lineNum} / ${op}: ${JSON.stringify(env)}`)
        }
    }
}

export default DebuggerTrace
```

让我们在一个对数组中的数字求和的程序上试一下：

```
// const a = [-5, 1, 3]
// const total = 0
// let i = 0
// while (i < length(a)) {
//     total += a[i]
//     i += 1
// }
// console.log(total)

[
    [1, "defA", "a", ["data", -5, 1, 3]],
    [2, "defV", "total", ["num", 0]],
    [3, "defV", "i", ["num", 0]],
    [4, "loop", "lt", ["getV", "i"], ["len", "a"]],
    [5, "setV", "total",
        ["add", ["getV", "total"], ["getA", "a", ["getV", "i"]]]
    ],
    [8, "setV", "i", ["add", ["getV", "i"], ["num", 1]]],
    [10, "print", ["getV", "total"]]
]
```

```
1 / defA: {"a":[-5,1,3]}
2 / defV: {"a":[-5,1,3],"total":0}
4 / defV: {"a":[-5,1,3],"total":0,"i":0}
5 / setV: {"a":[-5,1,3],"total":0,"i":0}
5 / setV: {"a":[-5,1,3],"total":-5,"i":0}
8 / setV: {"a":[-5,1,3],"total":-5,"i":1}
5 / setV: {"a":[-5,1,3],"total":-5,"i":1}
8 / setV: {"a":[-5,1,3],"total":-4,"i":1}
5 / setV: { "a":[-5,1,3],"total":-4,"i":2}
8 / setV: { "a":[-5,1,3],"total":-1,"i":2}
10 / print: { "a":[-5,1,3],"total":-1,"i":3}
>> -1
```

## 20.3 我们如何使调试器交互式？

目前为止我们构建的只是一个始终启用的打印语句。要将其变成交互式调试器，我们将使用 prompt-sync 模块来管理用户输入，并使用以下命令集：

- ? 或 help 列出命令。
- clear # 清除指定行号的断点。
- list 列出行号和断点。
- next 前进一行。
- print name 在断点处显示变量。
- run 运行至下一个断点。
- stop # 在指定行号处中断。
- variables 列出所有变量名。
- exit 立即退出。

当虚拟机调用调试器时，调试器首先检查自己是否位于某个行号上。如果不是，它将控制权交还给 VM。否则，如果我们正在单步执行或该行是断点，调试器将接管。其总体结构如下：

```
import prompt from 'prompt-sync'

import DebuggerBase from './debugger-base.js'

const PROMPT_OPTIONS = { sigint: true }

class DebuggerInteractive extends DebuggerBase {
  constructor () {
    super()
    this.singleStep = true
    this.breakpoints = new Set()
    this.lookup = {
      '?': 'help',
      c: 'clear',
      l: 'list',
      n: 'next',
      p: 'print',
      r: 'run',
      s: 'stop',
      v: 'variables',
    }
```

2https://www.npmjs.com/package/prompt-sync





```
x: 'exit'
}
}
handle (env, lineNum, op) {
if (lineNum === null) {
return
}
if (this.singleStep) {
this.singleStep = false
this.interact(env, lineNum, op)
} else if (this.breakpoints.has(lineNum)) {
this.interact(env, lineNum, op)
}
}
export default DebuggerInteractive
```

它通过查找命令并调用相应的方法与用户交互，就像虚拟机所做的那样：

```
interact (env, lineNum, op) {
let interacting = true
while (interacting) {
const command = this.getCommand(env, lineNum, op)
if (command.length === 0) {
continue
}
const [cmd, ...args] = command
if (cmd in this) {
interacting = this[cmd](env, lineNum, op, args)
} else if (cmd in this.lookup) {
interacting = this[this.lookup[cmd]](env, lineNum, op, args)
} else {
this.message(`unknown command ${command} (use '?' for help)`)
}
}
}
getCommand (env, lineNum, op) {
const options = Object.keys(this.lookup).sort().join('')
const display = [`${lineNum} ${options}`]
return this.input(display)
.map(s => s.trim())
.filter(s => s.length > 0)
}
input (display) {
return prompt(PROMPT_OPTIONS)(display)
}
```

### 边学边做

我们最初没有将输入和输出放在可覆盖的方法中，但后来意识到需要这样做才能使调试器可测试。与其回头重写，不如在这里直接完成。

有了这种结构，命令处理程序就非常简单了。例如，这个方法将我们移动到下一行：

```
next (env, lineNum, op, args) {
  this.singleStep = true
  return false
}
```

而这个方法打印变量的值：

```
print (env, lineNum, op, args) {
  if (args.length === 1) {
    this.message('{pprint} requires one variable name')
  } else if (!(args[0] in env)) {
    this.message(`unknown variable name ${args[0]}`)
  } else {
    this.message(JSON.stringify(env[args[0]]))
  }
  return true
}
```

不过，使用一段时间后，我们意识到需要更改循环方法的签名。我们希望每次运行循环时都能停止，并需要知道当前位置。我们在基类中没有考虑到这一点，也不想修改每个方法，因此我们利用JavaScript忽略传递给方法的任何额外参数这一事实：

```
import VirtualMachineCallback from './vm-callback.js'

class VirtualMachineInteractive extends VirtualMachineCallback {
  loop (args, lineNum) {
    this.checkBody('loop', 1, args)
    const body = args[0]
    this.checkBody('loop', 1, args)
    this.loopNum = args[0]
    this.dbg.handle(this.env, lineNum, 'loop')
    this.runAll(body)
  }
}

export default VirtualMachineInteractive
```

这很粗糙，但有效；我们将在练习中整理它。

## 20.4 如何测试交互式应用程序？

我们如何测试像调试器这样的交互式应用程序？答案是：“通过使其非交互式。”像过去30年来的许多工具一样，我们的方法基于一个名为

![](img/ef0b32257c91306664f4afb70f15ec6f_294_0.png)

图 20.2: 替换输入和输出以测试交互式应用程序。

called Expect³。我们的库将被测试应用程序的输入和输出函数替换为回调，然后在被要求时提供输入，在给出输出时检查输出（图 20.2）。

结果如下：

```
describe('interactive debugger', () => {
  it('runs and prints', (done) => {
    setup('print-0.json')
    .get('{ !cljnprvx }')
    .send('>')
    .get('>> 0')
    .run()
    done()
  })

  it('breaks and resumes', (done) => {
    setup('print-3.json')
    .get('{ !cljnprvx }')
    .send('> 3')
    .get('{ !cljnprvx }')
    .send('>')
    .get('>> 0')
    .get('>> 1')
    .get('{ 3 cljnprvx }')
    .send('>')
    .run()
    done()
  })
}
```

我们的Expect类可能很短，但因为太抽象而难以理解：

```
import assert from 'assert'

class Expect {
  constructor (subject, start) {
    this.start = start
    this.steps = []
    subject.setTester(this)
  }

  send (text) {
    this.steps.push({ op: 'toSystem', arg: text })
    return this
  }

  get (text) {
    this.steps.push({ op: 'fromSystem', arg: text })
    return this
  }

  run () {
    this.start()
    assert.strictEqual(this.steps.length, 0,
        'Extra steps at end of test!')
  }

  toSystem () {
    return this.next('toSystem')
  }

  fromSystem (actual) {
    const expected = this.next('fromSystem')
    assert.strictEqual(expected, actual,
        `Expected "${expected}" got "${actual}"`)
  }

  next (kind) {
    assert(this.steps.length > 0,
        'Unexpected end of steps')
    assert.strictEqual(this.steps[0].op, kind,
        `Expected ${kind}, got "${this.steps[0].op}"`)
    const text = this.steps[0].arg
    this.steps = this.steps.slice(1)
    return text
  }
}

export default Expect
```

逐段说明：

- subject 是被测试的对象。
- start 是启动系统运行的回调。它将控制权交给 subject，subject 随后为输入和输出回调到测试框架。
- get 和 send 存储要提供给 subject 的内容以及要与其输出进行比对的内容。两个方法都返回 this，以便我们可以链式调用。
- run 启动系统，并在测试完成时检查所有预期的交互是否都已用完。
- toSystem 和 fromSystem 使用 next 获取下一个测试记录，检查其类型，并返回字符串。

让我们修改调试器以使用测试器，请记住提示符也算作输出（是的，我们在第一个版本中忘记了这一点）：

```
import DebuggerInteractive from './debugger-interactive.js'

class DebuggerTest extends DebuggerInteractive {
  constructor () {
    super()
    this.tester = null
  }

  setTester (tester) {
    this.tester = tester
  }

  input (display) {
    this.tester.fromSystem(display)
    return this.tester.toSystem()
  }

  message (m) {
    this.tester.fromSystem(m)
  }
}

export default DebuggerTest
```

同样，由于初始化顺序的问题，我们无法将测试器作为构造函数参数传递，因此我们编写一个 `setup` 函数来确保一切连接正确：

```
import Expect from '../expect.js'
import VM from '../vm-interactive.js'
import Debugger from './debugger-test.js'
import readSource from '../read-source.js'

const setup = (filename) => {
  const lines = readSource(path.join('debugger/test', filename))
  const dbg = new Debugger()
  const vm = new VM(lines, dbg)
  return new Expect(dbg, () => vm.run())
}
```

让我们尝试运行我们的测试：

```
npm run test -- -g 'interactive debugger'
```

```
> stjs@0.1.0 test /stjs
> mocha "* /test/test-*.js" -g "interactive debugger"

interactive debugger
✓ runs and prints
```

这有效——或者说，真的有效吗？为什么只显示了一个测试，摘要没有出现吗？

经过一番调查，我们意识到调试器的 `exit` 命令在模拟程序结束时会调用 `process.exit`，因此包括虚拟机、调试器和测试框架在内的整个程序会立即停止，在包含测试的 promise 运行之前。

我们可以通过修改调试器回调来返回是否应继续执行的指示，然后修改虚拟机以关注该标志来修复这个问题。但是，

当我们有深层嵌套的 `exec` 调用时，这种方法会变得非常复杂，这在循环和条件语句中会发生。

更好的替代方案是使用异常进行控制流。我们可以将自己的异常定义为一个空类：它不需要任何数据，因为我们只是用它来获取一个类型对象：

```
class HaltException {
}

export default HaltException
```

接下来，我们修改调试器，在被要求退出时抛出此异常：

```
import HaltException from './halt-exception.js'
import DebuggerTest from './debugger-test.js'

class DebuggerExit extends DebuggerTest {
  exit (env, lineNum, op, args) {
    throw new HaltException()
  }
}

export default DebuggerExit
```

最后，我们修改虚拟机，以便在抛出此异常时干净地结束，但重新抛出任何其他类型的异常：

```
import HaltException from './halt-exception.js'
import VirtualMachineInteractive from './vm-interactive.js'

class VirtualMachineExit extends VirtualMachineInteractive {
  run () {
    this.env = {}
    try {
      this.runAll(this.program)
    } catch (exc) {
      if (exc instanceof HaltException) {
        return
      }
      throw exc
    }
  }
}

export default VirtualMachineExit
```

有了这些更改，我们终于能够测试我们的交互式调试器了：

```
npm run test -- -g 'exitable debugger'
```

```
> stjs@0.1.0 test /stjs
> mocha */test/test-*.js -g "exitable debugger"

 exitable debugger
   ✓ runs and prints
   ✓ breaks and resumes

 2 passing (7ms)
```



## 20.5 练习

### 实现制表符补全

阅读 prompt-sync 的文档，然后为调试器实现制表符补全。

### 运行时修改变量

添加一个 set 命令，用于将运行程序中的变量值设置为新值。如何处理设置数组元素？

### 使输出更易读

修改跟踪调试器，使循环和条件语句内部的语句缩进，以便更易读。

### 更好的循环

我们处理循环的方案比较粗糙；请修复它。

### 使用标志继续执行

修改调试器和虚拟机，在执行应当结束时使用“继续执行”标志，而不是抛出异常。哪种方法更易于理解？哪种方法在未来更易于扩展？

### 行号编写

编写一个工具，接受不带语句编号的 JSON 程序表示，并生成一个为调试目的对所有“有趣”语句进行编号的表示。使用您认为最有用的“有趣”定义。

### 再次循环

实现一个“下一次循环迭代”命令，运行程序直到它到达当前循环下一次迭代中的当前位置。

### 查找对象

与其让某些对象在其他对象中调用 setXYZ 方法，不如使用查找表来处理相互依赖，这是常见做法：

- 每个对象在其构造函数中初始化调用 table.set(name, this)。
- 只要对象 A 需要对象 B 的实例，它就调用 table.lookup('B')。它不会将结果存储在成员变量中。

修改虚拟机和调试器以使用此模式。

### 监视变量变化

修改调试器和虚拟机，以实现监视点，每当变量值发生变化时即暂停程序。

### 将 JSON 翻译为汇编代码

编写一个工具，将 JSON 程序表示翻译为第 19 章的汇编代码。为简化问题，增加寄存器数量，以便在进行算术运算时始终有存储空间用于中间结果。

![](img/ef0b32257c91306664f4afb70f15ec6f_300_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 结论

自从我们在第 2 章列出目录内容以来，我们已经走得很远了。将文件保存到版本控制中，确保代码符合样式规则，对其进行调试并将其打包（希望按此顺序）——程序员每天都在做这些事情，我们希望了解它们的工作原理能帮助您做得更好。

我们也希望您的旅程不会止步于此。如果您想为本书添加一章，或将其翻译成另一种编程语言、人类语言或两者兼有，您的帮助将受到热烈欢迎：有关更多信息，请参见第 1 章的介绍和附录 C 中的贡献者指南。

> 我们塑造工具，随后工具塑造我们。
> — 马歇尔·麦克卢汉

![](img/ef0b32257c91306664f4afb70f15ec6f_302_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# 许可

所有书面材料均根据知识共享 - 署名 - 非商业性 4.0 国际许可协议 (CC-BY-NC-4.0) 提供，而软件则根据希波克拉底许可协议提供。

# 写作

这是对许可协议的人类可读摘要（并非替代品）。如需查看该许可协议的完整法律文本，请参见 https://creativecommons.org/licenses/by-nc/4.0/legalcode。本网站所有内容均根据知识共享署名 - 非商业性 4.0 许可协议提供。您可以自由：

- 共享 — 以任何媒介或格式复制和重新分发材料
- 改编 — 混合、转换并基于材料进行创作

只要您遵守许可条款，许可方就不能撤销这些自由。在以下条件下：

- 署名 — 您必须给予适当署名，提供许可协议链接，并指明是否进行了修改。您可以以任何合理的方式这样做，但不得以暗示许可方认可您或您的使用的方式。
- 非商业性 — 您不得将材料用于商业目的。
- 无附加限制 — 您不得应用法律条款或技术措施，从法律上限制他人做任何许可协议允许的事情。

# 通知：

对于材料中属于公共领域的元素，或您的使用受适用例外或限制允许的元素，您无需遵守许可协议。不提供任何担保。许可协议可能不会为您的预期用途提供所有必要的权限。例如，其他权利（如公开权、隐私权或人格权）可能会限制您使用材料的方式。

# 软件

许可方特此通过本许可（“许可”），免费向任何获得本软件及相关文档文件副本（“软件”）的人或实体（“被许可人”）授予许可，可以无限制地处置软件，包括但不限于使用、复制、修改、合并、发布、分发、再许可和/或出售软件副本的权利，并允许获得软件的人也这样做，但须遵守以下条件：

- 上述版权声明和本许可或在希波克拉底许可网站上发布的后续版本，应包含在软件的所有副本或实质性部分中。被许可人可以选择遵循本许可上述编号版本的条款和条件，或希波克拉底许可网站上发布的任何后续版本。

- 遵守人权法律和人权原则：

  1. 人权法律。软件不得由任何人或实体用于任何违反保护人类、公民、劳动、隐私、政治、环境、安全、经济、正当程序或类似权利的适用法律、法规或规则的系统、活动或其他用途（“人权法律”）。当多个司法管辖区的人权法律适用于软件的使用时，适用对受损个人或群体最具保护性的人权法律。

  2. 人权原则。建议被许可人查阅联合国《世界人权宣言》和联合国全球契约中规定的公认国际人权原则（“人权原则”）。许可方明确意图是所有软件使用均应符合人权原则。如果许可方收到通知或以其他方式得知涉及被许可人使用软件的任何人权原则的所谓违规行为，许可方可自行酌情且无义务（i）（a）通知被许可人该指控，并（b）允许被许可人自通知之日起 90 天内就（i）（a）向许可方调查并回应该指控，以及（ii）（a）在（i）（a）项下通知之日起 90 天或许可方根据（i）（b）项的回应（以较早者为准）之后，通知被许可人许可终止，并（b）允许被许可人自（ii）（a）项下通知之日起额外 90 天内停止使用软件。

  3. 赔偿。被许可人应使许可方免受并就因被许可人不遵守本许可或违反人权法律或人权原则而使用软件而产生的或与之相关的各种损失、损害、责任、不足、索赔、行动、判决、和解、利息、奖励、罚款、费用或开支（包括许可方合理的律师费）向许可方进行赔偿并使其免受损害。

- 可执行性：如果本许可的任何部分或条款被有管辖权的法院认定为无效、非法或不可执行，则该无效、非法或不可执行性不得影响本许可的任何其他条款或条款，也不得使该条款或条款在任何其他司法管辖区无效或不可执行。在确定任何条款或条款无效、非法或不可执行后，在适用法律允许的范围内，法院可以修改本许可，以尽可能接近各方的原始意图。章节标题仅供方便之用，不旨在影响本许可的解释或适用。任何将歧义解释为不利于起草方的解释规则在解释本许可时不适用。本许可中的语言应按其公平含义解释，而不应严格有利于或不利于任何一方。





软件按“原样”提供，不提供任何形式的明示或暗示担保，包括但不限于对适销性、特定用途适用性和非侵权性的担保。在任何情况下，作者或版权持有人均不对任何索赔、损害或其他责任负责，无论是合同诉讼、侵权行为还是其他情况，均源于软件、使用软件或其他与软件相关的交易。

*希波克拉底许可证是一种伦理源代码许可证⁵。*

![](img/ef0b32257c91306664f4afb70f15ec6f_306_0.png)

## Taylor & Francis

Taylor & Francis 集团

http://taylorandfrancis.com

# 行为准则

为营造开放、友好的环境，我们作为贡献者和维护者承诺，无论年龄、体型、残疾、族裔、性别认同和表达、经验水平、教育程度、社会经济地位、国籍、个人外貌、种族、宗教或性取向和性别认同如何，都致力于让每个人在我们的项目和社区中参与都不受骚扰。

### 我们的标准

有助于营造积极环境的行为示例包括：

- 使用友好且包容的语言，
- 尊重不同的观点和经验，
- 优雅地接受建设性批评，
- 关注社区的最佳利益，以及
- 对其他社区成员表示同理心。

参与者不可接受的行为示例包括：

- 使用性暗示语言或图像以及不受欢迎的性关注或追求，
- 搅局、侮辱/贬损性评论以及人身或政治攻击，
- 公开或私下骚扰，
- 未经明确许可发布他人私人信息，例如实际地址或电子地址，以及
- 在专业环境中可能被合理视为不当的其他行为

### 我们的责任

项目维护者负责澄清可接受行为的标准，并应针对任何不可接受行为的实例采取适当且公平的纠正措施。

项目维护者有权利和责任删除、编辑或拒绝与本行为准则不一致的评论、提交、代码、wiki编辑、问题及其他贡献，或因其认为不当、威胁、冒犯或有害的其他行为而暂时或永久禁止任何贡献者。

### 范围

本行为准则既适用于项目空间内部，也适用于个人代表项目或其社区时的公共空间。代表项目或社区的示例包括使用官方项目电子邮件地址、通过官方社交媒体账号发帖，或在线上或线下活动中担任指定代表。项目对代表的定义可由项目维护者进一步界定和澄清。

### 执行

滥用、骚扰或其他不可接受行为的实例可通过电子邮件向项目团队举报。所有投诉都将被审查和调查，并将根据情况作出被认为必要且适当的回应。项目团队有义务对事件举报人保密。具体执行政策的进一步细节可能会单独发布。

不诚信地遵循或执行行为准则的项目维护者可能会面临项目领导层其他成员决定的暂时或永久后果。

### 归属

本行为准则改编自贡献者公约¹ 1.4 版本。

### 贡献

非常欢迎贡献；请通过电子邮件或在此网站上提交问题与我们联系。所有贡献者都必须遵守我们的行为准则。

### 决策

本项目使用玛莎规则¹进行共识决策：

- 在每次会议之前，任何愿意的人都可以通过在GitHub仓库中标记为“proposal”的问题来赞助提案。人们必须在会议前至少24小时提交提案，以便在该次会议上被考虑，并且必须包括：
  - 一行摘要（问题的主题行）
  - 提案的全文
  - 所需的任何背景信息
  - 优缺点
  - 可能的替代方案

- 如果一半或以上的投票成员出席，则会议达到法定人数。

- 一旦某人赞助了提案，他们就对其负责。除非赞助人或其代表出席，否则小组不得讨论或对该问题进行投票。赞助人还负责向小组展示该项目。

- 赞助人展示提案后，在任何讨论之前，会对提案进行“感觉”投票：
  - 谁喜欢该提案？
  - 谁可以接受该提案？
  - 谁对该提案感到不舒服？

- 如果每个人都喜欢或可以接受该提案，则立即通过。

- 如果小组大多数人对该提案感到不舒服，则推迟，由赞助人进一步修订。

- 否则，感到不舒服的成员可以简要陈述他们的反对意见。然后由主持人设定一个计时器进行简短讨论。10分钟后或当没有人有更多内容要补充时（以先发生者为准），主持人就“是否应在提出的反对意见下实施此决定？”这一问题发起是或否的投票。如果多数人投票“同意”，则实施该提案。否则，提案将退回给赞助人进行进一步工作。

¹https://journals.sagepub.com/doi/10.1177/088610998600100206

### 格式

本材料使用Ivy²及一些自定义扩展。在根目录下运行`make`以获取可用命令列表。其中一些依赖于`./bin/`目录中的脚本。请参阅我们的Git仓库³以获取最新说明。

# 参考文献

- [Binckley2012] Dave Binckley, Marcia Davis, Dawn Lawrie, Jonathan I. Maletic, Christopher Morrell, and Bonita Sharif. “标识符样式对努力和理解的影响.” In: ESE 18.2 (2012). DOI: 10.1007/s10664-012-9201-4.
- [Brand1995] Stewart Brand. 建筑如何学习：建成后发生了什么. Penguin USA, 1995. ISBN: 978-0140139969.
- [Brown2016] Amy Brown 和 Michael DiBernardo, 编. 500行或更少：经验丰富的程序员解决有趣的问题. Lulu, 2016. ISBN: 978-1329987127.
- [Brown2011] Amy Brown 和 Greg Wilson, 编. 开源应用架构：优雅、演进与一些大胆的技巧. Lulu, 2011. ISBN: 978-1257638017.
- [Brown2012] Amy Brown 和 Greg Wilson, 编. 开源应用架构：结构、规模与更多大胆的技巧. Lulu, 2012. ISBN: 978-0201103427.
- [Casciano2020] Mario Casciaro 和 Luciano Mammino. Node.js 设计模式. Packt, 2020. ISBN: 978-1839214110.
- [Conery2021] Rob Conery. 冒充者手册：自学开发者的计算机科学入门. Independently published, 2021. ISBN: 978-8708185266.
- [Davis2018] Ashley Davis. 使用JavaScript进行数据整理. Manning, 2018. ISBN: 978-1617294846.
- [Feathers2004] Michael C. Feathers. 与遗留代码高效协作. Prentice-Hall, 2004. ISBN: 978-0131177055.
- [Fucci2017] Davide Fucci, Hakan Erdogmus, Burak Turhan, Markku Oivo, and Natalia Juristo. “测试驱动开发过程解剖：测试优先还是测试后置真的重要吗？” In: TSE 43.7 (2017年7月). DOI: 10.1109/tse.2016.2616877.
- [Fucci2016] Davide Fucci, Giuseppe Scanniello, Simone Romano, Martin Shepperd, Boyce Sigweni, Fernando Uyaguari, Burak Turhan, Natalia Juristo, and Markku Oivo. “使用多站点盲分析方法对测试驱动开发效果的外部复制.” In: Proc. ESEM’16. ACM Press, 2016. DOI: 10.1145/2961111.2962592.
- [Gregg2010] Brendan Gregg. 系统性能：企业与云. Pearson, 2020. ISBN: 978-0136820154.
- [Johnson2019] John Johnson, Sergio Lubo, Nishitha Yedla, Jairo Aponte, and Bonita Sharif. “评估理解过程中源代码可读性的实证研究”. In: Proc. ICSME’19. 2019. DOI: 10.1109/ICSME.2019.00085.
- [Kernighan1983] Brian W. Kernighan and Rob Pike. Unix 编程环境. Prentice-Hall, 1983. ISBN: 978-0139376818.





# E

# 术语表

[Kernighan1979] Brian W. Kernighan 和 P. J. Plauger. *《编程风格之道》*. McGraw-Hill, 1979. ISBN: 978-0070342071.

[Kernighan1981] Brian W. Kernighan 和 P. J. Plauger. *《Pascal中的软件工具》*. Addison-Wesley Professional, 1981. ISBN: 978-0201103427.

[Kernighan1988] Brian W. Kernighan 和 Dennis M. Ritchie. *《C程序设计语言》*. Prentice-Hall, 1988. ISBN: 978-0131103627.

[Kohavi2020] Ron Kohavi, Diane Tang, 和 Ya Xu. *《可信的在线受控实验：A/B测试实用指南》*. Cambridge University Press, 2020. ISBN: 978-1108724265.

[Meszaros2007] Gerard Meszaros. *《xUnit测试模式：重构测试代码》*. Addison-Wesley, 2007. ISBN: 978-0131495050.

[Oram2007] Andy Oram 和 Greg Wilson, 编. *《优雅代码：大师如何思考》*. O'Reilly, 2007. ISBN: 978-0596510046.

[Osmani2017] Addy Osmani. *《学习JavaScript设计模式》*, 2017. URL: https://addyosmani.com/resources/essentialjsdesignpatterns/book/.

[Patterson2017] David A. Patterson 和 John L. Hennessy. *《计算机组成与设计：硬件/软件接口》*. Morgan Kaufmann, 2017. ISBN: 978-0128122754.

[Petre2016] Marian Petre 和 André van der Hoek. *《软件设计解码：专家的66种思考方式》*. MIT Press, 2016. ISBN: 978-0262035187.

[Petzold2008] Charles Petzold. *《带注释的图灵》*. Wiley, 2008. ISBN: 978-0470229057.

[Schon1984] Donald A. Schon. *《反思性实践者：专业人士如何在行动中思考》*. Basic Books, 1984. ISBN: 978-0465068784.

[Smith2011] Peter Smith. *《软件构建系统：原理与实践》*. Addison-Wesley Professional, 2011. ISBN: 978-0134185965.

[Taschuk2017] Morgan Taschuk 和 Greg Wilson. “使研究软件更健壮的十条简单规则”. 在: *PLoS计算生物学* 13.4 (2017年4月). doi: 10.1371/journal.pcbi.1005412.

[Tudose2020] Catalin Tudose. *《JUnit实战》*. Manning, 2020. ISBN: 978-1617297045.

**绝对误差**: 观测值与正确值之差的绝对值。绝对误差通常不如相对误差有用。

**绝对路径**: 无论在哪里求值都指向文件系统中同一位置的路径。绝对路径相当于地理中的纬度和经度。

**抽象方法**: 在面向对象编程中，已定义但未实现的方法。程序员会在父类中定义抽象方法，以指定子类必须提供的操作。

**抽象语法树 (AST)**: 一种深度嵌套的数据结构（或树），用于表示程序的结构。例如，AST 可能有一个表示 while 循环的节点，其一个子节点表示循环条件，另一个表示循环体。

**偶然复杂度**: 由糟糕的设计选择引入的额外（可避免）复杂度。该术语与内在复杂度相对。

**累加器**: 用于收集和/或组合多个值的变量。例如，如果程序通过将数组中的所有值添加到名为 result 的变量来求和，那么 result 就是累加器。

**实际结果 (测试)**: 在测试中运行代码生成的值。如果它与预期结果匹配，则测试通过；如果两者不同，则测试失败。

**适配器模式**: 一种设计模式，通过重新排列参数、提供额外值或执行其他工作，使一个函数可以被另一个函数调用。

**别名**: 对同一对象的第二个或后续引用。别名很有用，但会增加读者的认知负担，读者需要记住所有这些名称都指向同一事物。

**匿名函数**: 未分配名称的函数。匿名函数通常非常简短，并且通常在使用处定义，例如作为回调。在 Python 中，这些称为 lambda 函数，并通过使用 lambda 保留字创建。

**应用程序二进制接口 (ABI)**: 软件在特定类型的机器上运行所必须具有的低级布局。

**应用程序编程接口 (API)**: 由软件库或 Web 服务提供的一组其他软件可以调用的函数。

**参数**: 调用函数时传递给函数的值。

**ASCII**: 一种将西欧语言中常用字符表示为 7 位或 8 位整数的标准方法，现在在很大程度上已被 Unicode 取代。

**汇编器**: 将汇编代码编写的软件翻译成机器指令的编译器。

**汇编代码**: 一种低级编程语言，其语句与特定处理器的实际指令集紧密对应。

**断言**: 程序中某一点必须为真的布尔表达式。断言可能内置于语言中（例如 Python 的 assert 语句），或作为函数提供（例如 Node 的 assert 库）。

**关联数组**: 参见字典。

**异步**: 不同时间发生的事情。在编程中，异步操作是独立于另一个操作运行，或在一个时间开始并在另一个时间结束的操作。

**属性**: 与对象关联的名称-值对，用于存储关于对象的元数据，例如数组的维度。

**自动变量**: 在构建规则中自动赋值的变量。例如，Make 会自动将规则目标的名称分配给自动变量 $@。编写模式规则时经常使用自动变量。

**向后兼容**: 系统的一种属性，使其能够与旧版系统或为该系统设计的输入进行互操作。

**裸对象**: 不是任何特定类的实例的对象。

**基类**: 在面向对象编程中，其他类从中派生的类。

**二进制**: 一种可能具有两种状态之一的系统，通常表示为 0 和 1 或 true 和 false。

**位**: 单个二进制数字（0 或 1）。

**位运算**: 操作内存中单个位的运算。常见的位运算包括 and、or、not 和 xor。

**块注释**: 跨越多行的注释。块注释可能用特殊的开始和结束符号标记，例如 C 及其后代语言中的 /* 和 */，或者每行可能带有像 # 这样的标记。

**布尔值**: 与可以具有 true 或 false 逻辑值的变量或数据类型相关。以 19 世纪数学家 George Boole 命名。

**广度优先**: 通过逐层探索嵌套数据结构（例如 **树**）的所有节点，然后进入下一层，以此类推；或者通过检查每个可能解决方案的第一步，然后尝试每个解决方案的下一步来探索问题。

**断点**: 调试器的指令，指示程序到达特定点（例如特定行）时暂停执行。

**错误**: 软件中缺失或不希望的 **功能**。

**构建管理器**: 一种跟踪文件之间依赖关系并运行命令以更新过期文件的程序。构建管理器最初是为了仅 **编译** 程序中已更改的部分而发明的，但现在常用于实现工作流，其中图表依赖于结果文件，而结果文件又依赖于原始数据文件或配置文件。

**构建配方**: **构建规则**中描述如何更新过期内容的部分。

**构建规则**: 针对 **构建管理器**的规范，描述某些文件如何依赖于其他文件以及如果这些文件过期该怎么办。

**构建目标**: **构建规则**将在它们相对于依赖项过期时更新的文件。

**字节码**: 旨在由 **解释器** 高效执行的一组指令。

**缓存**: 存储数据副本以便未来请求能更快得到满足的东西。计算机中的 CPU 使用硬件缓存来保存最近访问的值；许多程序依赖软件缓存来减少网络流量和延迟。弄清楚缓存中的内容何时过期并应被替换是计算机科学中的 **计算机科学中的两个难题** 之一。

**缓存**: 将某些数据的副本保存在本地 **缓存** 中，以便未来访问更快。

**调用栈**: 存储有关正在执行的活动子程序信息的数据结构。

**回调函数**: 传递给另一个函数 B 的函数 A，以便 B 在稍后的某个时间点调用它。回调可以 **同步** 使用，例如在像 **映射** 这样的泛型函数中，它为集合中的每个元素调用一次回调函数；也可以 **异步** 使用，例如 **客户端** 在收到对 **请求** 的 **响应** 时运行回调。

**层叠样式表 (CSS)**: 控制 HTML 外观的一种方法。CSS 通常用于指定字体、颜色和布局。

**捕获 (异常)**: 处理由 **异常** 表示的错误或其他意外事件。

**责任链模式**: 一种 **设计模式**，其中每个 **对象** 要么处理请求，要么将其传递给另一个对象。





- **字符编码**：规定字符如何存储为字节的规范。当今最常用的编码是 UTF-8。

- **子节点（在树中）**：树中位于另一个节点下方的节点（称为**父节点**）。

- **子类**：在面向对象编程中，从另一个类派生出的类（称为**父类**）。

- **循环依赖**：X 依赖于 Y 且 Y 依赖于 X 的情况，无论是直接还是间接。如果存在循环依赖，则**依赖图**不是无环的。

- **类**：在面向对象编程中，一种将数据和操作（称为**方法**）相结合的结构。程序随后使用**构造函数**创建具有这些属性和方法的**对象**。程序员通常将通用或可复用的行为放在**父类**中，将更详细或更具体的行为放在**子类**中。

- **客户端**：一种程序，例如 web 浏览器，它从**服务器**获取数据并将其显示给用户或与用户交互。该术语更广泛地用于指任何向另一个程序 B 发出请求的程序 A。一个程序既可以是客户端也可以是服务器。

- **闭包**：在同一**作用域**中定义的一组变量，其存在在该作用域结束后仍被保留。

- **代码覆盖率（在测试中）**：运行测试时，**库**或程序中被执行的比例。这通常以代码行的百分比来报告。

- **认知负载**：完成一组同时任务所需的工作内存量。

- **冲突**：程序试图将两个项目存储在内存中同一位置的情况。例如，当**哈希函数**为两个不同的项目生成相同的**哈希码**时，就会发生冲突。

- **列优先存储**：将二维数组的每一列作为一个内存块存储，以便同一行中的元素相距较远。

- **组合爆炸**：当必须搜索一组项目的所有可能组合时，问题规模或求解所需时间出现的指数级增长。

- **逗号分隔值（CSV）**：一种用于表格数据的文本格式，其中每个**记录**为一行，字段由逗号分隔。存在许多微小变体，特别是关于**字符串**引用的变体。

- **命令行参数**：运行命令行程序时给定的文件名或控制标志。

- **命令行界面（CLI）**：一种仅依赖文本进行命令和输出的用户界面，通常在**shell**中运行。

- **注释**：脚本中编写的文本，不被视为要运行的代码，而是描述代码正在做什么的文本。这些通常是简短的注释，通常以 # 开头（在许多编程语言中）。

- **编译**：将文本源转换为另一种形式。编译语言中的程序被翻译为计算机可运行的机器指令，而 Markdown 通常被翻译为 HTML 以供显示。

- **编译语言**：最初，指 C 或 Fortran 等被翻译为机器指令以供执行的语言。Java 等语言在执行前也会被编译，但编译为字节码而非机器指令，而 JavaScript 等解释型语言则在运行时即时编译为字节码。

- **编译器**：一种将用某些语言编写的程序翻译为机器指令或字节码的应用程序。

- **确认偏误**：某人倾向于寻找自己是正确的证据，而不是搜索自己可能是错误的原因的倾向。

- **控制台**：用户可以在其中输入命令的计算机终端，或模拟此类设备的程序，例如 shell。

- **构造函数**：创建特定类对象的函数。

- **协调世界时（UTC）**：定义所有其他时间的标准时间。UTC 是经度 0° 的时间，不进行夏令时调整。时间戳通常以 UTC 报告，以便无论计算机位于哪个时区，它们都相同。

- **极端情况**：即**边界情况**。

- **耦合**：两个类、模块或其他软件组件之间交互的程度。如果系统的组件是松散耦合的，对其中一个的更改不太可能影响其他组件。如果它们是紧密耦合的，那么任何更改都需要其他地方的更改，这会使维护和演变变得复杂。

- **加密哈希函数**：对于任何输入都会产生看似随机值的哈希函数。

- **当前工作目录**：程序运行所在的文件夹或目录位置。程序执行的任何操作都相对于此目录。

- **环（在图中）**：图中从一个节点返回自身的一组链接。

- **数据帧**：一种用于在内存中存储表格数据的二维数据结构。行表示记录，列表示字段。

- **数据迁移**：将数据从一个位置或格式移动到另一个位置或格式。该术语指将数据从旧格式翻译为新格式。

- **装饰器模式**：一种设计模式，其中函数在其初始定义后为另一个函数或类添加额外功能。装饰器是 Python 的一项特性，也可以在大多数其他语言中实现。

- **防御性编程**：一组编程实践，假设会发生错误并对其进行报告或纠正，例如插入**断言**来报告永远不应该发生的情况。

- **依赖**：参见**先决条件**。

- **依赖图**：一个**有向图**，显示事物如何相互依赖，例如由**构建管理器**更新的文件。如果依赖图不是**无环图**，则无法解析依赖关系。

- **弃用**：指示虽然函数、方法或类存在，但不再推荐使用（例如，因为它将在未来版本中被逐步淘汰）。

- **深度优先**：一种搜索算法，在转到下一个可能性之前，会探索一种可能性直到其结论。

- **派生类**：在**面向对象编程**中，是**基类**的直接或间接扩展的类。

- **契约式设计**：一种软件设计风格，其中函数指定运行前必须为真的**前置条件**以及返回时保证为真的**后置条件**。然后可以用一个具有较弱前置条件（即接受更广泛的输入集）和/或较强后置条件（即产生更小范围的输出）的函数来替换它，而不会破坏其他任何东西。

- **设计模式**：软件设计中反复出现的模式，足够具体值得命名，但又不至于具体到可以由**库**提供单一最佳实现。

- **解构赋值**：从数据结构中解包值并将其分配给多个变量的单个语句。

- **字典**：一种允许按值查找项目的数据结构，有时称为**关联数组**。字典通常使用**哈希表**实现。

- **有向无环图（DAG）**：一个不包含任何环的**有向图**（即，无法通过跟随边从一个**节点**到达其自身）。

- **有向图**：其**边**具有方向的图。

- **目录**：**文件系统**中包含对其他结构（例如文件和其他目录）的引用的结构。

- **反汇编器**：将机器指令翻译为**汇编代码**或其他高级语言的程序。

- **文档注释**：文档注释（“doc comment”的简称）是一种特殊格式的注释，包含嵌入在代码本身中的关于一段代码的文档。

- **文档对象模型（DOM）**：**HTML** 和 **XML** 的标准内存表示。每个**元素**都作为带有一组命名**属性**的**树**中的**节点**存储；包含的元素是**子节点**。

- **驱动程序**：运行其他程序的程序，或程序中驱动所有其他函数的函数。

- **动态加载**：在程序已经运行时将**模块**导入程序内存的过程。大多数解释型语言使用动态加载，并提供工具，以便程序可以动态查找和加载模块来配置自身。

- **动态查找**：在程序运行时按名称查找**对象**的函数或属性的过程。例如，程序可能不使用 `obj.name` 获取对象的特定属性，而是使用 `obj[someVariable]`，其中 `someVariable` 可能保存 `"name"` 或其他属性名。

- **动态作用域**：在查找时查看**调用栈**上当前内容以查找变量值的过程。几乎所有编程语言都改用**词法作用域**，因为它更可预测。

- **贪婪匹配**：尽可能早地匹配尽可能多的内容。

- **简单模式**：从游戏中借用的术语，指以简化或移除障碍或困难的方式做某事，通常用于练习目的。

- **边**：**图**中两个**节点**之间的连接。边可能带有关联数据，例如名称或距离。

- **边界情况**：仅在不寻常情况下或当系统被推向极限时才出现的问题；有时也称为**极端情况**。面向广泛使用的程序必须处理边界情况，但这样做会使它们复杂得多。

- **元素**：**HTML** 或 **XML** 文档中的一个命名组件。元素通常写作 `<name>...</name>`，其中 "..." 表示元素的内容。元素通常具有**属性**。

- **封装**：将数据存储在某种结构中，以便仅通过该结构访问。

- **入口点**：程序开始执行的位置。

- **环境**：存储一组变量名及其引用值的结构。

- **错误（在测试中）**：当**单元测试**本身而非被测系统出现问题时发出的信号。在这种情况下，我们不知道系统的正确性方面的任何信息。

- **错误处理**：程序用于检测和纠正错误的操作。示例包括打印消息，如果找不到用户指定的配置，则使用默认配置。





### 事件循环
用于管理程序中并发活动的一种机制。任务表示为队列中的项；事件循环反复从队列头部取出一项并运行它，将其生成的任何其他任务添加到队列尾部以便稍后运行。

### 异常
存储程序中错误或其他异常事件信息的对象。程序的一部分会创建并**引发异常**以表明发生了意外情况；另一部分会**捕获它**。

### 异常处理器
在**异常**被**捕获**后处理它的一段代码，例如，记录消息、重试失败的操作或执行替代操作。

### 预期结果（测试）
软件以某种方式测试时应产生的值，或其应使系统保持的状态。

### 探索式编程
一种软件开发方法，在编写软件的过程中需求会出现或发生变化，通常是对早期运行结果的响应。

### 导出
使某物在**模块**之外可见，以便程序的其他部分可以**导入**它。在大多数语言中，模块必须显式导出内容，以试图避免**名称冲突**。

### 测试失败
如果**实际结果**与**预期结果**不匹配，则测试失败。

### 特性（软件中）
软件中经过有意设计或构建的某个方面。Bug 是一种不希望的特性。

### 字段
包含单个值的**记录**的组成部分。数据库**表**中的每条记录都有相同的字段。

### 文件扩展名
文件名的最后一部分，通常紧跟在‘.’符号之后。文件扩展名通常用于指示文件中的内容类型，尽管不能保证这是正确的。

### 文件系统
**操作系统**中管理文件存储和检索的部分。也用于指所有这些文件和目录，或其存储的特定方式（例如，“Unix 文件系统”）。

### 过滤器
作为动词，根据记录包含的值选择一组**记录**（即表格的行）。作为名词，一种命令行程序，它从文件或**标准输入**读取文本行，对其执行某些操作（例如过滤），并写入文件或**标准输出**。

### 有限状态机（FSM）
一种计算的理论模型，由有向图组成，其节点表示计算的状态，其弧显示如何从一个状态移动到另一个状态。每个**正则表达式**都对应一个有限状态机。

### 固定宽度（字符串）
一组长度相同的字符串。数据库通常使用固定宽度字符串来使存储和访问更高效；短字符串会填充到所需长度，长字符串会被截断。

### 测试夹具
运行测试的对象，例如被测试函数的参数或正在处理的文件。

### 流畅接口
一种面向对象编程风格，其中方法返回对象，以便可以立即调用其他方法。

### 文件夹
目录的另一个术语。

### 垃圾回收
识别已分配但不再使用的内存并将其回收以供重新使用的过程。

### 生成器函数
当返回值时其状态会自动保存的函数，以便下次调用时可以从该点重新开始执行。生成器函数的一个用例是生成可由 for 循环处理的值流。

### 泛型函数
一组目的相似的函数，每个函数作用于不同类的数据。

### 全局变量
定义在任何特定函数或包命名空间之外的变量，因此对所有函数可见。

### 通配符扩展
使用简化形式的正则表达式指定一组文件名，例如 *.dat 表示“所有名称以 .dat 结尾的文件”。该名称源自“global”。

### 图
显示数据的图表或图形，或者节点通过边相互连接的数据结构。

### 贪心算法
一种尽可能早地消耗尽可能多输入的算法。

### 处理程序
负责处理特定事件的回调函数，例如用户单击按钮或从文件接收新数据。

### 哈希码
由哈希函数生成的值。良好的哈希码具有与随机数相同的特性，以减少冲突的频率。

### 哈希函数
将任意数据转换为固定大小的位数组或键的函数。哈希函数用于确定数据应存储在哈希表中的位置。

### 哈希表
一种数据结构，为传递给它的每个值计算一个伪随机键（位置）并将值存储在该位置。哈希表支持对任意数据进行快速查找。这需要以额外内存为代价，因为哈希表必须始终大于需要存储的信息量，以避免数据冲突的可能性，即哈希函数为两个不同的值返回相同的键。

### 头文件
在 C 和 C++ 中，定义常量和函数签名但不包含可运行代码的文件。头文件告诉包含文件在其他文件中定义了什么，以便编译器可以生成正确的代码。

### 异构
包含混合数据类型。例如，JavaScript 中的数组可以包含数字、字符串和其他类型值的混合体。

### 启发式
一种不能保证产生所需结果的规则或准则，但通常有效。

### 同构
包含单一数据类型。例如，**向量**必须是同构的：其值必须全部是数值、逻辑值等。

### HTTP 请求
从**客户端**使用**HTTP 协议**发送到**服务器**以请求数据的消息。请求通常请求网页、图像或其他数据。

### HTTP 响应
从**服务器**使用**HTTP 协议**发送到**客户端**以响应**请求**的回复。响应通常包含网页、图像或数据。

### 超文本标记语言（HTML）
用于网页的标准标记语言。HTML 在内存中使用**DOM**（文档对象模型）表示。

### 超文本传输协议（HTTP）
万维网上数据传输的标准协议。HTTP 定义了**请求**和**响应**的格式、标准错误代码的含义以及其他功能。

### 惯用法
以与流利或母语使用者相同的方式使用语言。如果程序使用语言的方式与熟练程序员使用的方式相同，则称为惯用法。

### 立即调用的函数表达式（IIFE）
在定义点立即调用一次的函数。IIFE 通常用于创建**作用域**以隐藏某些函数或变量定义。

### 不可变
创建后无法更改的数据。不可变数据更易于思考，特别是当数据结构在多个任务之间共享时，但可能导致更高的内存需求。

### 导入
将**模块**中的内容导入程序以供使用。在大多数语言中，程序只能导入模块显式**导出**的内容。

### 索引（数据库中）
数据库中用于加速某些条目搜索的辅助数据结构。索引增加内存和磁盘需求，但减少搜索时间。

### 内部函数
定义在另一个（外部）函数内部的函数。创建并返回内部函数是创建**闭包**的一种方法。

### 实例
特定类的对象。

### 指令指针
处理器中存储下一条要执行的指令地址的特殊**寄存器**。

### 指令集
特定处理器可以直接执行的基本操作。





- **解释型语言：** 一种高级语言，不会由计算机直接执行，而是由**解释器**运行，该解释器会即时将程序指令翻译成机器命令。

- **解释器：** 其作用是运行用高级**解释型语言**编写的程序的程序。解释器可以交互式运行，也可以执行保存在文件中的命令。

- **内在复杂性：** 任何解决方案都必须处理的问题中固有的不可避免的复杂性。该术语与**偶然复杂性**相对。

- **自省：** 程序在运行时检查自身；常见示例包括确定泛型对象的特定类，或在事先未知对象字段的情况下获取对象的字段。

- **ISO日期格式：** 格式化日期的国际标准。虽然完整标准较为复杂，但最常见的形式是 YYYY-MM-DD，即四位年份、两位月份和两位日期，由连字符分隔。

- **迭代器模式：** 一种设计模式，其中临时对象或生成器函数依次从集合中生成每个值以供处理。该模式隐藏了不同数据结构之间的差异，以便一切都可以使用循环进行处理。

- **JavaScript对象表示法（JSON）：** 一种通过在**列表**和**键/值**结构中组合数字和字符串等基本值来表示数据的方式。该缩写代表“JavaScript对象表示法”；与XML等定义更明确的标准不同，它不受注释语法或定义**架构**方式的限制。

- **连接：** 合并两个**表**的操作，通常是将一个表中的**键**与另一个表中的键进行匹配。

- **键：** 一个字段或字段组合，其值在**表**或数据集中唯一标识一个**记录**。键常用于选择特定记录以及在**连接**中使用。

- **标签（内存地址）：** 编写**汇编代码**时赋予内存特定位置的人类可读名称。

- **布局引擎：** 决定页面上文本、图像和其他元素位置的软件组件。

- **惰性匹配：** 在仍能找到有效匹配的前提下，匹配尽可能少的内容。

- **最近最少使用缓存（LRU缓存）：** 一种丢弃最近未使用的项目以限制内存需求的缓存。

- **词法作用域：** 根据程序的文本结构查找与名称关联的值。大多数编程语言使用词法作用域而不是**动态作用域**，因为后者不太可预测。

- **库：** 可安装的软件集合，也常称为**模块**或**包**。

- **生命周期：** 某事物被允许或需要经历的步骤。**对象**的生命周期从其**构造**开始，经过其可以或必须执行的操作，直到被销毁。

- **行注释：** 程序中跨越单行一部分的**注释**，与可能跨越多行的**块注释**相对。

- **链接（程序）：** 将分别**编译**的模块合并为单个可运行程序。

- **代码检查工具：** 检查软件中常见问题的程序，例如违反缩进规则或变量命名约定。该名称来自其首个同类工具，名为lint。

- **里氏替换原则：** 一种设计规则，指出应该可以用派生类的对象替换程序中的对象而不破坏程序。**按契约设计**旨在强制执行此规则。

- **列表：** 可以包含许多不同（**异构**）类型值的向量。

- **字面量：** 程序中固定值的表示，例如数字123的数字123或包含这三个字母的字符串的字符"abc"。

- **文学化编程：** 一种将散文和代码混合的编程范式，使解释和说明并排显示。

- **加载器：** 其作用是将包含可运行代码的文件读入内存，并使该代码可供调用程序使用的函数。

- **局部变量：** 在函数内部定义且仅在该函数内可见的变量。

- **日志消息：** 程序运行时写入文件的状态报告或错误消息。

- **循环体：** 循环执行的语句或语句组。

- **松耦合：** 如果软件系统中的组件相对独立，即其中任何一个可以更改或替换而无需更改其他组件，则称它们为松耦合。

- **宏：** 原为“宏指令”的缩写，是一条指令，用于在使用前将程序中的部分文本翻译成其他文本。

- **Makefile（构建文件）：** 原始**构建管理器**的配置文件。

- **清单：** 指定一组完整库或其他软件组件的精确版本的列表。

- **Markdown：** 一种具有简单语法的**标记语言**，旨在取代**HTML**。

- **标记语言：** 用于注释文本以定义其含义或显示方式的一组规则。标记通常不显示，而是控制底层文本的解释或显示方式。**Markdown** 和 **HTML** 是网页中广泛使用的标记语言。

- **方法：** 处理特定类对象的**泛型函数**的实现。

- **方法链：** 一种面向对象编程风格，其中对象的方法将该对象作为结果返回，以便可以立即调用另一个方法，例如 obj.a().b().c()。

- **模拟对象：** 对程序部分的简化替换，其行为易于控制和预测。模拟对象用于**单元测试**中以模拟数据库、Web服务和其他复杂系统。

- **模块：** 可重用的软件**包**，也常称为**库**。

- **模块打包工具：** 查找一组源文件的所有依赖项并将它们合并为单个可加载文件的程序。

- **多线程：** 能够同时执行多个操作。多线程程序通常比**单线程**程序更高效，但也更难理解和调试。

- **名称冲突：** 当程序中两个或多个同名事物同时处于活动状态时产生的歧义。大多数语言使用**命名空间**来防止此类冲突。

- **命名空间：** 程序中与其他命名空间隔离存在的一组名称。程序中的每个函数、对象、**类**或**模块**通常都有自己的命名空间，以便程序一部分对"X"的引用不会意外指向程序另一部分中名为"X"的事物。作用域是一个不同但相关的概念。

- **嵌套函数：** 在另一个函数内部定义的函数。

- **节点：** 由**边**连接到其他节点的**图**的元素。节点通常关联有数据，例如名称或权重。

- **非阻塞执行：** 允许程序在操作进行期间继续运行。例如，许多系统对文件I/O支持非阻塞执行，以便程序在等待数据从文件系统读取或写入时（通常比CPU慢得多）可以继续执行工作。

- **对象：** 在**面向对象编程**中，包含**类**特定实例数据的结构。对象能够执行的操作由类的**方法**定义。

- **面向对象编程（OOP）：** 一种编程风格，其中函数和数据绑定在**对象**中，对象仅通过定义明确的接口相互交互。

- **离一错误：** 编程中的常见错误，程序引用结构中的元素i时应引用元素i–1或i+1，或处理N个元素时应处理N–1或N+1个元素。

- **操作码：** 处理器可执行的特定指令的数值代码。

- **开闭原则：** 一种设计规则，指出软件应对扩展开放、对修改关闭，即可以在不重写现有代码的情况下扩展功能。

- **操作系统：** 为其运行的任何硬件提供标准接口的程序。理论上，任何仅与操作系统交互的程序都应该在运行该操作系统的任何计算机上运行。

- **包：** 可分发和重用的代码、数据和文档的集合。在某些语言中也称为库或模块。

- **填充（字符串）：** 向字符串添加额外字符以使其达到所需长度。

- **参数：** 函数定义中指定的变量，在调用函数时赋予值。

- **父节点（树中）：** 树中位于另一个节点（称为子节点）之上的节点。树中除根节点外的每个节点都有一个父节点。

- **父类：** 在面向对象编程中，派生子类（称为子类）的类。

- **解析器：** 将某事物的文本表示翻译成数据结构的软件组件。例如，YAML解析器读取缩进文本并生成嵌套列表和对象。

- **通过（测试）：** 如果实际结果与预期结果匹配，则测试通过。

- **补丁：** 包含一组对一组文件更改的单个文件，由指示每个单独更改应用位置的标记分隔。

- **路径（文件系统中）：** 指定文件系统中位置的字符串。在Unix中，路径中的目录使用 / 连接。

- **模式规则：** 描述如何更新名称与模式匹配的任何文件的通用构建规则。模式规则通常使用自动变量来表示实际文件名。

- **管道：** 将一个计算的输出用作下一个计算的输入，或负责数据传输的两个计算之间的连接。管道由Unix shell推广，现在用于许多不同的编程语言和系统。

- **管道（Unix shell中）：** 用于将一个命令的输出作为下一个命令输入的 |。





### plugin architecture
一种应用程序设计风格，主程序加载并运行小型独立模块，这些模块承担大部分工作。

### polymorphism
同一接口的多种不同实现。如果一组函数或对象是多态的，它们可以互换调用。

### post-condition
函数成功运行后保证为真的内容。后置条件通常表达为**断言**，这些断言保证函数的结果为真。

### pre-condition
函数运行前必须为真的内容，以便其正确工作。前置条件通常表达为**断言**，这些断言必须为函数的输入为真，以便其成功运行。

### precedence
操作的优先级。例如，乘法的优先级高于加法，所以 `a+b*c` 读作“`a` 与 `b` 和 `c` 的乘积之和”。

### prerequisite
**构建目标**依赖的内容。

### process
操作系统对运行中程序的表示。进程通常包含一些内存、运行它的用户身份以及一组打开文件的连接。

### promise
表示延迟或**异步**计算结果的一种方式。Promise 是一个最终将被计算的值的占位符；在值可用之前尝试读取该值会阻塞，而在计算完成后尝试读取则像正常读取一样。

### promisification
在 JavaScript 中，将回调函数包装在 **Promise** 中以实现统一异步执行的行为。

### protocol
任何指定两个软件组件如何交互的标准。像 **HTTP** 这样的网络协议定义了 **客户端** 和 **服务器** 在万维网上交换的消息；**面向对象**程序通常为不同类的 **对象** 之间的交互定义协议。

### prune
从树中移除分支和节点，或在搜索整体解时排除部分完整的解，以减少工作量。

### pseudo-random number
以可重复方式生成、足以欺骗观察者的、类似宇宙真正随机性的值。

### pseudo-random number generator (PRNG)
可以生成**伪随机数**的函数。

### query selector
指定一组 **DOM** 节点的模式。查询选择器在 **CSS** 中用于指定规则应用的元素，或由 JavaScript 程序用于操作网页。

### query string
**URL** 中问号 ? 之后的部分，用于以名称-值对形式指定 **HTTP 请求** 的额外参数。

### race condition
结果取决于两个或多个并发操作执行顺序的情况。

### raise (an exception)
通过创建 **异常** 并将其交给 **错误处理** 系统，来信号程序中发生了意外或不寻常的事情，该系统随后尝试在程序中找到一个会 **捕获** 它的点。

### read-eval-print loop (REPL)
一种交互式程序，读取用户输入的命令，执行它，打印结果，然后耐心等待下一个命令。REPL 常用于探索新想法或调试。

### record
一组一起存储的相关值。记录可以表示为 **元组** 或 **表** 中的一行；在后一种情况下，表中的每条记录都有相同的 **字段**。

### register
处理器中内置的一小块内存（通常长度为一个 **字**），操作可以直接引用它。

### regular expression
用于匹配文本的模式，以文本本身编写。正则表达式有时被称为 "regexp"、"regex" 或 "RE"，是处理文本的强大工具。

### relational database
将信息组织成 **表** 的数据库，每个表都有一组固定的命名字段（显示为列）和可变数量的 **记录**（显示为行）。

### relative error
实际值与正确值之差的绝对值除以正确值。例如，如果实际值为 9，正确值为 10，则相对误差为 0.1。相对误差通常比 **绝对误差** 更有用。

### relative path
相对于某个其他位置（如 **当前工作目录**）解释的路径。相对路径相当于使用 "直走" 和 "左转" 等术语给出方向。

### root (in a tree)
树中所有其他节点都是其直接或间接 **子节点** 的 **节点**，或等价地说，树中唯一没有 **父节点** 的节点。

### row-major storage
将二维数组的每一行作为一个内存块存储，使得同一列的元素相距较远。

### runnable documentation
关于代码的可执行语句，用于检查其正确性，例如 **断言** 或 **类型声明**。

### sandbox
与生产系统分离的测试环境，或出于安全原因只允许执行受限操作集的环境。

### SAT solver
一个库或应用程序，用于确定是否存在对一组 **布尔** 变量的真假赋值，使表达式为真（即满足该表达式）。

### schema
数据集格式的规范，包括每个表的名称、格式和内容。

### scope
程序中可以看到和使用定义的部分。

### scope creep
项目启动后项目目标缓慢但稳定的增长。

### scoring function
衡量或估计问题解决方案好坏的函数。

### search path
程序用于查找某物的目录列表。例如，Unix shell 在尝试查找给定名称的程序时，使用存储在 PATH 变量中的搜索路径。

### seed
用于初始化伪随机数生成器的值。

### semantic versioning
用于标识软件发布的标准。在版本标识符 major.minor.patch 中，当新版本软件与旧版本不兼容时 major 会更改，当向现有版本添加新功能时 minor 会更改，当修复小错误时 patch 会更改。

### server
通常是一个程序，如数据库管理器或 Web 服务器，在请求时向客户端提供数据。

### SHA-1 hash
一种产生 160 位输出的加密哈希函数。

### shell
一种命令行界面，允许用户与操作系统交互，例如 Bash（用于 Unix 和 MacOS）或 PowerShell（用于 Windows）。

### shell variable
在 Unix shell 中设置和使用的变量。常用的 Shell 变量包括 HOME（用户的主目录）和 PATH（它们的搜索路径）。

### side effect
函数运行时所做的、在函数结束后可见的更改，例如修改全局变量或写入文件。副作用使程序更难让人理解，因为这些效果在调用函数的程序位置不一定清晰。

### signature
描述函数或一组函数调用接口的参数集（带有类型或含义）。具有相同签名的两个函数可以互换调用。

### single-threaded
一种程序执行模型，一次只能发生一件事。单线程执行更容易让人理解，但比多线程执行效率低。

### singleton
只有一个元素的集合，或只有一个实例的类。

### Singleton pattern
一种设计模式，创建单例对象来管理某些资源或服务，如数据库或缓存。在面向对象编程中，该模式通常通过某种方式隐藏类的构造函数来实现，使其只能被调用一次。

### slug
页面 URL 中唯一标识它的缩写部分。在示例 https://www.mysite.com/category/post-name 中，缩略名是 post-name。

### source map
用于将一段代码翻译回原始源代码行的表。

### sparse matrix
大多数值为零（或某个其他值）的矩阵。程序通常不会存储许多相同值的副本，而是使用一种只存储“有趣”值的特殊数据结构。

### SQL
用于为关系数据库编写查询的语言。该术语最初是 Structured Query Language 的缩写。

### stack frame
调用栈中记录对特定函数单次调用详细信息的部分。

### stale (in build)
相对于前提条件过时。构建管理器的工作是查找并更新过时的内容。

### standard error
进程的预定义通信通道，通常用于报告错误。

### standard input
进程的预定义通信通道，通常用于从键盘或管道中的前一个进程读取输入。

### standard output
进程的预定义通信通道，通常用于将输出发送到屏幕或管道中的下一个进程。

### static site generator
从模板和内容创建 HTML 页面的软件工具。

### stream
数据的顺序流，例如通过网络连接到达的位或从文件读取的字节。

### streaming API
以块处理数据而不需要一次性全部放入内存的 API。流式 API 通常需要为“数据开始”、“下一块”和“数据结束”等事件提供处理程序。

### string
程序中的一段文本。该术语是 “character string” 的缩写。

### string interpolation
将对应于指定值的文本插入字符串的过程，通常用于使输出易于人类阅读。

### synchronous
同时发生。在编程中，同步操作是必须同时运行或同时完成的操作。

### tab completion
大多数 REPL、Shell 和编程环境实现的一种技术。





按下TAB键时可补全命令、变量名、文件名或其他文本的编辑器。

**表:** 关系数据库或数据框中的一组记录。

**带标签数据:** 一种以两部分结构存储数据的技术，其中一部分标识类型，另一部分存储构成值的位。

**模板方法模式:** 一种设计模式，父类通过调用子类必须实现的抽象方法来定义操作的总体序列。每个子类的行为大致相同，但实现步骤不同。

**测试桩:** 为测试其他程序或一组函数而编写的程序，通常用于衡量其性能。

**测试运行器:** 查找并运行软件测试并报告其结果的程序。

**测试对象:** 被测试的事物，有时也称为被测系统（SUT）。

**测试驱动开发（TDD）:** 一种编程实践，在添加新功能或修复错误之前编写测试，以明确目标。

**抛出（异常）:** 引发异常的另一种说法。

**紧密耦合:** 如果软件系统中的组件相互依赖彼此的内部实现，以至于一个被修改时其他组件也必须随之修改，则这些组件被认为是紧密耦合的。

**检查时间/使用时间（ToCToU）:** 一种竞争条件，进程检查某事物的状态然后对其进行操作，但另一个进程可能在检查和操作之间更改该状态。

**时间戳:** 显示某事物创建或访问时间的数字标识符。时间戳应使用ISO日期格式以确保可移植性。

**标记:** 解析器不可分割的文本单元，例如变量名或数字。究竟什么构成标记取决于语言。

**拓扑顺序:** 图中节点的任意一种排序，该排序尊重边的方向，即如果存在从节点A到节点B的边，则在排序中A排在B之前。特定图可能有多种拓扑排序。

**传递闭包:** 图中从起始节点可直接或间接到达的所有节点的集合。

**树:** 除根节点外每个节点恰有一个父节点的图。

**元组:** 具有固定数量部分的值，例如红绿蓝颜色规范中的三个颜色分量。

**图灵机:** 一种理论计算模型，根据固定规则表操作无限磁带上的符号。任何可以表示为算法的计算都可以由图灵机完成。

**计算机科学中的两个难题:** 指Phil Karlton的一句名言：“计算机科学中只有两个难题——缓存失效和命名事物。”许多变体作为玩笑添加了第三个难题，例如离-by-one错误。

**类型声明:** 程序中声明变量或值具有特定数据类型的语句。Java等语言要求所有变量都有类型声明；在TypeScript和Python中是可选的，在纯JavaScript中不允许。

**Unicode:** 为数千个字符和符号定义数字代码的标准。Unicode不定义这些数字如何存储；那是由UTF-8等标准完成的。

**统一资源定位符（URL）:** 万维网上的唯一地址。URL最初用于标识网页，但也可能表示数据集或数据库查询，特别是当它们包含查询字符串时。

**单元测试:** 对软件的一个函数或功能进行测试，并产生通过、失败或错误结果的测试。

**UTF-8:** 一种在内存中存储表示Unicode字符的数字代码的方式，与旧的ASCII标准向后兼容。

**向量:** 值序列，通常为同质类型。

**版本控制系统:** 用于管理软件开发过程中所做更改的系统。

**虚拟机:** 假装是计算机的程序。这听起来可能有点多余，但虚拟机创建和启动速度快，且在虚拟机内所做的更改包含在该虚拟机内，因此我们可以安装新软件包或运行完全不同的操作系统而不影响底层计算机。

**访问者模式:** 一种设计模式，将要执行的操作依次应用于数据结构的每个元素。通常通过拥有一个生成器“访问者”来实现，它知道如何访问结构的元素，并为每个元素提供一个要调用的函数或方法，从而执行特定操作。

**遍历（树）:** 按某种顺序访问树中每个节点，通常是深度优先或广度优先。

**监视点:** 调试器的指令，指示其在变量（或更一般地，表达式）的值发生变化时暂停执行。

**格式良好:** 遵循正式语法规则的文本被认为是格式良好的。

**字（内存）:** 特定处理器最自然地使用的内存单位。虽然字节的大小固定为8位，但字的长度可能是16、32或64位，具体取决于处理器。

**XML:** 一组用于定义类HTML标签并使用它们来格式化文档（通常是数据）的规则。XML在2000年代初很流行，但其复杂性导致许多程序员改用JSON。

**YAML:** “YAML不是标记语言”的缩写，一种使用缩进而非JSON的括号和逗号来表示嵌套数据的方式。YAML常用于配置文件以及为各种Markdown文档风格定义参数。

**Z缓冲:** 一种绘图方法，跟踪每个像素“下方”内容的深度，以便显示最靠近观察者的内容。

![](img/ef0b32257c91306664f4afb70f15ec6f_334_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

- 抽象语法树, 191, 207, 219, 275
- 累加器模式, 228
- Acorn, 191, 207, 212, 219, 235, 257, 277
- 实际结果（单元测试中）, 41
- 适配器模式, 196
- 算法
  - 贪心算法, 93
- 别名
  - 导入期间, 185
- 匿名函数, 12
- ANTLR, 107
- API, 10, 24
- 应用程序二进制接口, 261
- Armstrong, Tavish, 4
- 数组实现, 270
- Array.filter, 14
- Array.forEach, 23
- Array.reduce, 135
- ArrayBuffer, 76
- 汇编, 266
- 汇编代码, 261, 275
- 断言
  - 作为可运行文档, 138
  - 在单元测试中, 41
- 赋值
  - 解构, 16
- 异步关键字 async, 34
- 异步执行, 7
- 自动变量（构建中）, 136
- await关键字, 34
- Babel, 215
- 向后兼容性, 250
- Babel, 127
- 裸对象, 118
- 将方法绑定到对象, 28
- 位运算, 264
- 块注释, 221
- Brown, Amy, 4
- Brubeck, Matt, 145
- 构建
  - 自动变量, 136
  - 时钟同步, 133
  - 依赖, 128
  - 哈希码, 133
  - 模式规则, 137
  - 配方, 128
  - 规则, 136
  - 过期, 128
  - 时间戳, 133
- 构建管理器, 127
- 构建目标, 128
- C, 127, 165, 191
- C++, 165
- 缓存
  - 计算值, 147
  - 模块, 44
  - 已加载文件的缓存, 169, 185
- 调用栈
  - 环境, 113
  - 栈帧, 113
- 回调函数, 7
  - 约定, 10
- 调用方模块, 45
- 继承链, 203
- 责任链模式, 97
- 字符编码, 32
  - UTF-8, 32
- 循环依赖, 182
- 时钟同步（构建中）, 133
- 闭包, 179
- 代码
  - 作为数据, 12, 230
  - 代码覆盖率, 207
  - 编码风格
    - 一致性的重要性, 191
    - linter, 191
- 认知负载, 9, 123
- 冲突（哈希中）, 54
- 列优先存储顺序, 70
- 组合爆炸, 252
- 命令行参数, 8
- 注释
  - 块, 221
  - 文档, 222
  - 行, 221
- 编译型语言, 127
- 链接, 127
- 全面TeX归档网络, 249
- 确认偏误, 154
- console.log, 9
- const声明
  - 优点, 9
- Cook, Mary Rose, 53
- 坐标系, 145
- 耦合, 91
- 加密哈希函数, 53
- CSS, 157, 226
  - 困难, 161
- DAG, 128
- 数据框, 69
- DataForge, 69
- 调试器, 275
  - 源映射, 277
- 装饰器模式, 209
- 依赖（构建中）, 128
- 深度优先搜索, 85
- 按契约设计, 156
- 设计模式
  - 累加器, 228
  - 适配器, 196
  - 责任链, 97
  - 装饰器, 209
  - 迭代器, 198
  - 单例, 43, 169
  - 模板方法, 130, 142
  - 访问者, 114, 129, 193
- 解构赋值, 16
- DiBernardo, Mike, 4
- 有向无环图, 182
- 有向无环图（DAG）, 128
- 有向图, 182
- 文档注释, 222
- 文档对象模型, 83, 191
- DOM, 83, 111
- 动态加载, 46
- 动态查找, 196
- 动态作用域, 113
- 贪婪匹配, 93
- EJS, 111
- 封装, 179
- 入口点（模块）, 233
- 环境（用于存储变量）, 113
- 错误（单元测试中）, 41
- Escodegen, 209
- ESdoc, 219
- ESLint, 165, 191
- Esprima格式, 192
- eval
  - 不安全性, 166
- 事件处理程序
  - 流式API, 55
- 事件循环, 23
- 异常
  - 用于控制流, 287
  - 处理程序, 42
  - 在Promise中, 27
  - 抛出, 41
  - 与await一起使用, 37
- 执行
  - 异步, 7
  - 事件循环, 23
  - 非阻塞, 24
  - 单线程, 9
  - 流式, 55
- Expect, 284
- 预期结果（单元测试中）, 41
- 实验, 69
- 测试桩, 73
- 探索性编程, 41
- 失败（单元测试中）, 41
- 文件系统操作, 7
- 有限状态机
  - 与正则表达式的对应关系, 108
- 固定装置（单元测试中）, 41
- 流畅接口, 27
- fs.stat, 19
- 函数
  - 匿名, 12
  - 内部, 179
  - 嵌套, 213
- 函数签名, 152
- 生成器函数, 198
- Git, 53
- GitHub Pages, 111
- 通配符匹配, 13
  - 过滤结果, 13
- 贪心算法, 93




# 索引

- 哈希码，53
  - 在构建中，133
  - SHA-1，54

- 哈希函数，53

- 头文件
  - 在 C 和 C++ 中，165
  - 静态站点生成器，165

- 辅助函数，57, 212

- 异构存储，70

- 同构存储，70

- 霍夫，Mike，145

- HTML5 规范，112

- 哈芬，Trey，23

- 人力资源机器，261

- 立即调用的函数表达式，180, 239

- 不可变数据，70

- 导入
  - 别名，185

- 导入模块，8

- 导入与 require，8, 234

- 内部函数，179

- 指令指针，261

- 指令集，261

- 解释型语言，127

- 内在复杂性，196, 243

- 自省
  - 在单元测试中，41
  - 方法的，196

- 伊斯坦布尔，207

- 迭代器模式，198
  - 生成器函数，198

- 杰克，127

- Java，8, 127, 209

- JavaScript
  - 仓促设计，233

- Jekyll，111

- Jest，41

- JSON，219

- 克尼汉，Brian，83, 87

- 克努斯，Donald，175

- 标签（在地址上），266

- 语言
  - 编译型，127
  - 解释型，127

- 布局引擎，145

- 词法作用域，113

- 生命周期
  - 文件插值的，174
  - 单元测试的，47

- 行注释，221

- 链接（编译型语言），127

- linter，191

- 里氏替换原则，156

- 字面量（在解析中），100

- 文学化编程，175

- 宏，215

- Make，127

- 清单（包的），252

- Markdown，203, 222
  - 解析器，223

- 匹配
  - 贪婪的，93

- 方法链，27

- Mocha，41, 60, 87, 102, 147
  - afterEach，62
  - beforeEach，62

- 模拟对象
  - 用于测试，61

- 模块
  - 入口点，233

- 模块打包工具，233

- 模块加载器，165

- 互相引用，279

- 命名空间，179

- 嵌套函数，213

- 尼松，Maël，249

- 节点，83

- 非阻塞执行，24

- 尼斯特罗姆，Bob，261

- 操作码，261

- 开闭原则，97

- 运算符优先级
  - 实现，107

- 奥拉姆，Andy，4

- 包清单，252

- Pandas，69

- 解析器，99
  - 检查并合并，104
  - 事后压缩策略，104
  - 不编写的理由，99
  - 调度场算法，107

- 通过（在单元测试中），41

- 补丁号，249

- 模式规则（在构建中），137

- PHP，111

- 插件架构，182

- 多态（在软件设计中），91

- process.argv，8

- 编程风格
  - 流畅接口，27

- Promise
  - 作为回调的替代，23
  - 自动创建，35
  - 行为，26
  - catch，27
  - reject，26
  - resolve，26
  - then，27

- Promise.all，32

- 协议
  - API 作为，10, 24
  - 用于单元测试，62

- 剪枝（搜索树），254

- Python，8, 69, 183, 209

- 查询选择器，159

- 查询选择器（用于 HTML），83

- R，69

- 竞态条件，59
  - 检查时间/使用时间，59

- 配方（在构建中），128

- 数据回收，71

- 寄存器（在计算机中），261

- 正则表达式，83

- 拒绝 Promise，26

- require
  - 缓存模块，44
  - require 与 import，8, 234

- 解析 Promise，26

- 行主序存储顺序，70

- 规则（在构建中），136

- 可运行文档（断言作为），138

- 沙箱（用于安全执行），166

- SAT 求解器，249, 257

- 可满足性，249

- 作用域
  - 变量定义的，17
  - 蔓延
    - 编写课程时，87

- 作用域规则
  - 动态，113
  - 词法，113

- 搜索
  - 深度优先，85

- 搜索路径，171

- Shell 变量，172

- 语义化版本控制，249
  - 补丁号，249

- setImmediate，25

- setTimeout，24

- SHA-1 哈希码，54

- Shell 变量（用于存储搜索路径），172

- 调度场算法，107

- 副作用
  - 用于模块注册，46

- 签名
  - 函数的，152

- sin
  - 使用正则表达式解析 HTML，108

- 单线程执行，9

- 单例模式，43, 169

- 别名（唯一标识符），225

- 软件设计
  - 裸对象，118
  - 耦合，91
  - 推迟问题，278
  - 按契约设计，156
  - 驱动，129
  - 封装，179
  - 泛型函数，195
  - 里氏替换原则，156
  - 开闭原则，97
  - 插件架构，182
  - 多态，91
  - 可测试性，65

- 源映射，277

- 展开
  - 函数参数，207

- SQL，69

- 栈帧，113

- 过期（在构建中），128

- Standard JS，191

- 静态站点生成器，111
  - 头文件，165

- 存储
  - 异构，70
  - 同构，70

- 存储顺序
  - 列主序，70
  - 行主序，70

- 流式 API，55
  - 事件处理程序，55

- 字符串插值，15

- 标记数据结构，76

- 目标
  - 构建，128

- TDD，87

- 模板方法模式，130, 142

- 测试框架，73

- 测试运行器，47

- 测试对象（在单元测试中），41

- 测试驱动开发，87

- 可测试性
  - 作为设计准则，65

- tidyverse，69

- 检查时间/使用时间，59

- 时间戳
  - 在构建中，133

- 标记（在解析中），100

- 拓扑顺序，128

- 传递闭包，236, 251

- 图灵机，108

- 计算机科学中的两个难题，213

- 单元测试
  - 实际结果，41
  - 错误，41
  - 预期结果，41
  - 失败，41
  - 测试夹具，41
  - 交互式应用程序，283
  - 生命周期，47
  - 通过，41
  - 要求，41
  - 测试运行器，47
  - 测试对象，41
  - 使用模拟对象，61

- 多伦多大学，3

- UTF-8，32

- 变量定义
  - 作用域，17

- 版本控制系统，53

- Git，53

- 虚拟机，261, 276
  - 操作码，261

- 访问者模式，114, 129, 193

- 遍历树，193

- 怀特海，Alfred North，231

- 威尔逊，Greg，3

- Wolfram Alpha，54
