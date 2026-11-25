# Rails 测试处方：保持你的应用程序健康





![](img/b5d1ad26fb7b499c4df4d2a46566437c_0_0.png)


![](img/b5d1ad26fb7b499c4df4d2a46566437c_0_1.png)

## 读者对 *Rails 测试处方* 的评价

> 这是一本必备之书，适合那些刚接触测试且所在团队认为“我们没有时间进行测试”的人，也适合希望完善测试技能的资深开发者。如果您想编写更好的代码、自信地部署并加速团队的速度，您应该阅读这本书！

- **约翰·麦卡弗雷**  
  Rails 开发者/项目经理，  
  Railsperformance.blogspot.com

> *Rails 测试处方* 对专业人士日常用于测试 Rails 应用的工具和技术进行了细致入微且客观公正的概述。无论您是从未编写过单一测试，还是已经编写过成千上万个测试，这都是任何 Rails 开发者的必读之作。

- **大卫·切利姆斯基**  
  高级软件工程师，DRW Trading

> *Rails 测试处方* 是任何有兴趣提高 Rails 应用测试水平的人的绝佳资源。新读者将发现许多有用的指南，而资深读者将发现许多鲜为人知的技巧和窍门。

- **尼克·高捷**  
  开发者，SmartLogic Solutions

> 如果您熟悉使用 Rails，但尚未有为其编写测试的经验，这本书是快速掌握用于测试驱动开发的最成功工具的绝佳资源。

- **亚当·威廉斯**  
  (@aiwilliams)

诺埃尔为各种测试问题提供了精彩的处方集合。无论您是初出茅庐的实习生，还是高度专业化的外科医生，这本书都将为您提供改善测试健康所需的信息。

**克里斯托弗·雷丁格**  
负责人，Relevance, Inc.

在 Rails 世界中，测试是理所当然的，但如果您刚开始学习该框架，繁多的选择可能会令人望而生畏。诺埃尔对测试 Rails 应用程序的选项和技术进行了扎实的概述，这将帮助您避开一些最初的盲区。如果您正在进入 Ruby on Rails 的世界，我建议您随手备一本 *Rails 测试处方*。

**科里·海恩斯**  
软件匠人



## 第一部分

## 在 Rails 中开始测试

## 第1章

## 自动化开发者测试的目标

### 1.1 测试寓言

想象两名程序员正在处理同一项任务。两人技能相当，都是迷人而讨人喜欢的人，都有动力尽快完成高质量的工作。这项任务并非微不足道，但也并非异常复杂；为了讨论方便，我们假设它是基于新用户在网站上注册并输入相关信息的行为。

第一位开发者，我们称他为Ernie，¹ 说道：“这很简单，我以前做过。我不需要写测试。”五分钟后，Ernie就有了一个可供验证的工作方法。

我们的第二位开发者，当然名叫Bert。Bert说：“我需要写一些测试。”² Bert开始编写测试，五分钟后，他有了一个对新功能的稳健测试。再花五分钟，Bert也有了一个可供验证的工作方法。因为这是一个寓言，我们将假设Ernie对自动化测试过敏，而Bert同样厌恶在浏览器中手动运行应用程序。

到此为止，你无疑期待我说，尽管Bert花更多时间编写方法，但Bert编写的代码更可能正确、健壮且易于维护。这是事实。

- 1. 因为那是他的名字。
- 2. 实际上，如果Bert真正热衷于敏捷开发，他可能会问：“我要和谁结对编程？”但那是另一天的问题了。

但我也要说，Bert很可能会在Ernie之前完成。

让我们再观察一下我们的程序员。Ernie有五分钟的领先优势，但两人都需要验证自己的工作。Ernie需要在浏览器中测试；我们说过该任务要求用户登录。假设Ernie花一分钟设置任务并在开发环境中运行操作。Bert通过运行测试来验证——这大约需要十秒钟。（记住，Bert只需运行一个测试，而不是整个测试套件。）

假设每位开发者需要尝试三次才能做对。由于运行测试比在浏览器中验证更快，Bert每次尝试都能节省一点时间。验证代码三次后，Bert只落后Ernie两分半钟。³

此时，任务完成，两人都去吃午饭了（Bert吃卷饼，Ernie吃鸡蛋沙拉三明治，谢谢你问）。午饭后，他们开始下一项任务，这是第一项任务的一个特例。Bert的大部分测试设置已经就绪，所以编写测试只花了他两分钟。然而，即使在又经过三轮尝试让代码正确运行后，Bert的情况仍然不容乐观。他仍然落后Ernie整整两分钟。

再跟我走一步，我们就要说到重点了。Ernie和Bert都是认真的程序员，他们想通过一点重构来清理代码。现在Ernie麻烦了。每次他尝试重构时，都要花两分钟验证两项任务，但Bert的测试套件仍然只需要大约十秒钟。在再次尝试三次才把重构做对之后，Bert完成了整件事，并比Ernie早三分半钟提交了代码。⁴

我的故事显然被简化了，但让我们花点时间谈谈我没有假设的事情。我没有假设Bert在任务上花费的实际时间更少，也没有假设测试会帮助Bert更容易地发现错误——尽管我认为这确实是事实。⁵

3. 稍微照顾一下现实，让我们假设两人在认为自己完成后，都需要在浏览器中最后验证一次。由于两人都需要这样做，这对任何人都不是优势。

4. Bert随后赶上了回家的火车，度过了一个愉快的夜晚。Ernie刚好错过了火车，遇到了突如其来的暴雨，总的来说度过了一个痛苦的夜晚。要是他运行过测试就好了….

5. 当然，我也没有假设Bert需要去应用程序的其他部分追查一个坏掉的测试。

这里的主要观点是，将代码作为自动化测试运行多次验证，通常比始终手动检查更快。而且随着代码变得更加复杂，这一优势只会增加。

拥有准确的测试有许多有益的副作用。你会拥有设计更好的代码，并且对其更有信心。但最重要的好处是，如果你做好测试，你会注意到你的工作速度更快了。起初你可能看不出来，但在一个运行良好的测试驱动项目中，你会注意到更少的错误，并且存在的错误更容易找到。你会注意到添加新功能和修改现有功能变得更容易了。就我而言，唯一有效的代码质量指标是，随着时间的推移，发现错误和添加新行为有多容易。

当然，事情并不总是这样。测试本身可能有bug。环境问题可能意味着在测试环境中有效的东西在开发环境中无效。代码更改会破坏测试。向已有代码添加测试是一件麻烦的事。像任何其他编程工具一样，测试也有很多方法会让你自己感到痛苦。

### 1.2 你是谁？

这本书的目标是向你展示如何在构建Rails应用程序时应用测试驱动的过程。我会向你展示有哪些可用资源，并试图让你了解什么样的工具最适合在什么情况下使用。尽管如此，工具会更迭，所以我真正希望的是，你读完本书后能致力于通过TDD或BDD过程的小步骤来编写更好的代码这一理念。

关于你，我有一些假设。

我假设你已经熟悉Ruby和Rails，不需要本书来解释如何创建Rails应用程序本身。

我没有假设你对Rails中使用的测试框架或测试工具有任何特定的熟悉程度。如果你有熟悉度，可能会发现一些早期章节有些冗余。但是，如果你尝试过使用测试框架但感到沮丧，并认为它们不有效，我推荐第3章，*编写你的第一个测试*，第42页，以及第4章，*Rails风格的TDD*，第61页，因为它们会引导你完成一小段Rails功能的TDD过程。





在本书的过程中，我们将介绍可用于编写测试的工具，并从构建应用程序的角度讨论如何使它们有用。这是 Rails，所以我自然有自己的看法，但所有工具都有相同的目标：帮助你编写出色的应用程序，做出色的事情，并且还能按时回家。

### 1.3 先写测试的力量

使用测试驱动开发（TDD）取得成功的方法是信任这个过程。经典过程如下：

- 1. 创建一个测试。测试应该简短，并且只测试代码中的一件事。测试的结果应该是测试失败。
- 2. 确保测试失败。在编写代码之前验证测试失败，有助于确保测试确实按预期工作。
- 3. 编写能够使测试通过的最简单代码。暂时不必担心代码质量。不要超前思考。有时，只需编写足够的代码来消除当前错误。
- 4. 重构。在测试通过后。清理重复代码。优化。设计就发生在这里，所以不要跳过此步。最后记得运行测试，以确保你没有改变任何行为。

重复直到完成。至少在纸面上，这将确保你的代码始终尽可能简单，并且始终完全被测试覆盖。我们将在本书剩余的大部分内容中讨论步骤 1 的细节以及如何使用 Rails 工具编写有用的测试。

如果你使用这个过程，你会发现它改变了你编写代码的结构。你不断将代码与测试对齐这一简单事实，导致代码由许多小方法组成，每个方法只做一件事。这些方法倾向于松耦合且副作用最小。

事实上，设计良好的代码的标志是小方法，它们只做一件事，松耦合，并且副作用最小。我曾经认为这只是一种幸运的巧合，但现在我认为这是与测试同步构建代码的直接副作用。实际上，测试充当整个代码库的通用客户端，指导所有代码在各部分之间进行清晰交互，因为

### 历史的平行

一本 Rails 书如果没有一个关于富兰克林·罗斯福的好故事，那还算什么书，对吧？

有一个广为流传且可能是杜撰的故事，关于 FDR 与一群推动改革议程的活动人士会面——该群体究竟想要什么似乎已湮没在历史长河中。

不管怎样，会议结束时，FDR 据说对他们说：“我同意你们的观点。我想这么做；现在去逼我这么做吧。”

暂且不论这句话作为政治观点是否合理；作为测试驱动开发的座右铭，它再合适不过。你的需求决定了你的应用程序想要做什么。你的测试让应用程序去做。

测试作为第三方中介，必须介入代码的所有部分才能发挥作用。

这个理论解释了为什么先写代码会导致编写测试时感到如此痛苦，即使你只是稍等片刻才开始写测试。当测试先于代码编写，或者与代码紧密交织地编写时，测试驱动代码的结构，并使代码具有良好的高内聚/低耦合结构。当测试在后面编写时，它们必须符合现有代码，而令人惊讶的是，未经测试编写的代码会多么轻松快速地转向低内聚高耦合的形式，这些形式更难以通过测试覆盖。如果你编写单元测试的唯一经验是在初始代码写好很久之后才进行，那么这种经验很可能非常痛苦。不要让这让你远离 TDD 方法；使用 TDD 编写的测试和代码大不相同。

### 1.4 TDD 有什么用？

这种测试风格的主要目的是，开发者为自己编写测试，以改进代码的结构。也就是说，TDD 是一种软件开发技术，而不是一个完整的测试计划。（不要相信我，去问 Kent Beck，他是 TDD 作为概念的主要推动者，并在最近的一次播客中说过：“正确性是副作用。”）⁶

自动化开发者测试是展示程序按开发者所想运行的绝佳方式，但它们是展示开发者所想即程序实际应做之事的糟糕方式。当开发者的假设完全错误时，“但是测试通过了！”不太可能让客户感到安心。⁷

自动化开发者测试不能替代与用户或客户进行的*验收测试*（后者本身可以通过类似 Cucumber 的工具部分自动化），也不能替代某种 QA 阶段，即用户或测试人员对实际程序进行猛烈攻击，试图找出漏洞。

然而，这个目标可能被过度追求。你有时会看到反对测试驱动开发的论调，大致如下：“测试的目的是验证我的程序是正确的。我永远无法以 100% 的确定性证明这一点。因此，测试没有价值。”（RSpec 和行为驱动开发部分就是为了对抗这种态度而创建的。）最终，不过，测试对编码有很多积极的好处，甚至超出了验证本身。

防止回归通常被视为测试驱动开发过程的首要好处之一。如果你指望我出于怄气而表示反对，那你就失望了。在任何人在笔记本电脑之外看到之前就能消除回归，是严格测试长期加速开发的关键方式之一。当然，要使其发挥最佳效果，你需要好的测试。

你可能听到的关于自动化测试的另一个常见好处是，它们为记录你的程序提供了一种替代方法。本质上，测试提供了程序行为的详细功能规范。

这是理论。说到测试作为文档的经验，我的经验褒贬不一。尽管如此，将此作为一个目标牢记在心仍然有用，而且大多数使测试作为文档效果更好的事情，也会让测试本身效果更好。

要使你的测试作为文档有效，重点在于为测试提供描述性名称，保持测试简短，并重构出通用的设置和断言部分。重构的文档优势在于从测试本身中移除杂乱内容——当一个测试有大量零散的设置和断言时，读者可能难以专注于重要的功能部分。此外，提取公共功能后，更容易关注每个测试中不同的部分。

在测试环境中，空白页面问题几乎完全不存在。我总能想到程序需要做的某件事，所以我为它编写一个测试。当你采用先写测试的方式工作时，编写各个部分的实际顺序并不那么重要。一旦写完一个测试，通往下一个测试的路径通常就很清晰，如此循环往复。

6. http://twit.tv/floss87。很好的采访，推荐。

7. 他说，这是基于痛苦的经历......

### 1.5 当 TDD 需要一些帮助时

测试驱动开发非常有帮助，但它本身无法解决你所有的开发问题。有些领域开发者测试不适用或效果不佳。

我已经提到过一种情况——开发者测试不太擅长判断应用程序是否按照需求正确运行。严格的 TDD 不太擅长验收测试。不过，确实有一些自动化工具试图解决验收测试问题。在 Rails 社区中，最突出的是 Cucumber；参见第 15 章，*使用 Cucumber 进行验收测试*，第 235 页。Cucumber 可以与 TDD 集成——你会看到这被称为外向测试，或者看到缩写 ATDD（验收测试驱动设计）。这是一种完全有效且有用的测试范式，但它是经典 TDD 过程的扩展。

测试你的应用程序假设你知道正确答案。虽然有时你会有明确的需求或正确输出的权威来源，但其他时候你不知道程序到底需要做什么。在这种探索模式下，TDD 的好处较少，因为如果你不知道要对程序做出什么断言，就很难编写测试。这通常发生在初始开发期间或概念验证期间。我在视图测试中经常处于这种位置——在视图显示出来之前，我不知道该测试什么。

在经典的极限编程术语中，这种编程被称为*尖刺*，例如，“我不知道我们是否能使用 Twitter API 完成所需的工作；让我们花一天时间为它做一个尖刺。”在尖刺模式下工作时，通常不使用 TDD，但也预期



在 spike 期间编写的代码不会用于生产环境；它只是一个概念验证。

在进行视图测试，或在其他非 spike 情况下，当我不太确定要测试什么输出时，我倾向于进入“测试后置”模式，即先写代码，但以 TDD 大小的小块来写，然后立即编写测试。只要我在测试和代码之间频繁切换，足以获得代码和测试相互影响设计的好处，这种方法就有效。

TDD 并非验证应用程序的完整方案。我们已经讨论过验收测试，但事实也是，TDD 在编写的单元测试数量上往往较为单薄。一方面，严格的 TDD 流程永远不会编写你预期会通过的测试。不过，在实践中，我经常这样做。有时我在代码中看到并创建了一个抽象，但仍然有有效的测试用例需要编写。特别是，即使我认为代码中已经涵盖了潜在的错误条件，我也经常会为这些条件编写代码。这是一种平衡，因为创建太多不驱动代码更改的测试用例会失去部分 TDD 的好处。保持平衡的一种方法是在开始编写测试之前列出测试用例——这样你就能记住覆盖所有有趣的用例。

而且，嘿，有些事情就是很难。特别是，你的应用程序中有些部分将高度依赖于外部代码，以至于很难将它们隔离出来进行单元测试。第 7 章，_使用模拟对象_，第 101 页中描述的模拟对象，可以是绕过此问题的一种方法。但肯定存在一些情况，测试此类功能的成本高于测试的价值。要明确地说，我不认为这是常见情况，但假装从不存在测试成本过高的情况是错误的。

### 1.6 接下来...

本书分为六个部分。

第一部分，你目前正处于其中，是 Rails 测试入门。下一章，第 2 章，_Rails 测试基础_，第 24 页，涵盖了你在 Ruby 和 Rails 中开始进行单元测试所需了解的内容，包括 Test::Unit、测试驱动设计以及 Ruby 测试的基本工作流。接下来的两章，第 3 章，_编写你的第一个测试_，第 42 页，和第 4 章，_Rails 风格的 TDD_，第 61 页，介绍了使用 TDD 实现的基本 Rails 功能的教程或演练。

## 座右铭

- 对程序逻辑的任何更改都应由失败的测试驱动。
- 测试应尽可能靠近相关代码。
- 如果未经过测试，那就是坏的。
- 测试应有助于长期发展。长期从明天开始，或者也许是午饭后。
- 在它工作之前，任务未完成。
- 测试也是代码；也要重构它们。
- 从编写测试开始修复 bug。

第二部分关于应用程序数据。你的大多数 Rails 测试将涵盖模型代码，在第 5 章，*使用 Rails 单元测试测试模型*，第 72 页中讨论。你通常需要示例数据来运行测试，第 6 章，*使用固定数据和工厂创建模型测试数据*，第 81 页，介绍了管理测试数据的两种最常见方法。不过，有时你只需要完全绕过正常行为，第 7 章，*使用模拟对象*，第 101 页，介绍了在测试中根据需要替换正常程序行为的标准方法。

模型是你代码的后台，第三部分讨论测试应用程序面向用户的部分。在第 8 章，*使用功能测试测试控制器*，第 128 页中，我们将讨论测试控制器的标准 Rails 方式，而第 9 章，*测试视图*，第 139 页，讨论视图测试。越来越多的前端代码包括 Ajax 和 JavaScript，在第 10 章，*测试 JavaScript 和 Ajax*，第 155 页中讨论，该章介绍了用于 JavaScript 测试的 Jasmine 框架。

本书后半部分主要关于核心 Rails 测试的扩展。第四部分涵盖两个最大的扩展。Shoulda 在第 11 章，*使用 Shoulda 和上下文编写更清晰的测试*，第 169 页中介绍，而 RSpec 在第 12 章，*RSpec*，第 186 页中得到介绍。

第五部分涵盖集成测试和验收测试，用于测试整个应用程序栈。首先，Rails 核心集成测试在第 13 章，*使用集成测试测试工作流*，第 215 页中介绍。Webrat 和 Capybara 是为集成测试提供更多清晰度和强大功能的工具，它们在第 14 章，*使用 Webrat 和 Capybara 编写更好的集成测试*，第 224 页中有专门章节。Cucumber 已成为验收测试的非常流行的工具，第 15 章，*使用 Cucumber 进行验收测试*，第 235 页，详细介绍了它。

最后一部分关于评估你的测试。测试最常见的客观度量是代码覆盖率，你将在第 16 章，*使用 Rcov 测量测试覆盖率*，第 258 页中阅读相关内容。不过，覆盖率并不是测试风格的全部，第 17 章，*超越覆盖率：什么构成好的测试？*，第 270 页，讨论了高度成功测试的另外五个习惯。向现有应用程序添加测试有其自身的挑战，在第 18 章，*测试旧版应用程序*，第 282 页中讨论。最后，让测试运行得更快总是件好事，第 19 章，*性能测试和性能改进*，第 298 页，涵盖了许多不同的策略。

准备好了？我也是。

### 1.7 致谢

在过去两年致力于这个项目的过程中，我得到了许多人的指导和支持。希望我没有遗漏任何人。

当这还只是一个 DIY 项目时，几位早期读者提供了有用的评论，包括 Paul Barry、Anthony Caliendo、Brian Dillard、Sean Hussey、John McCaffrey、Matt Polito 和 Christopher Redinger。Alan Choyna 和 David DiGioia 帮助支持了原始的 Rails Prescriptions 网站。Alice Toth 提供了原始网站设计。Dana Jones 在书籍早期做了许多非常有价值的编辑更正。

Brian Hogan 是第一个建议这本书可能适合 Pragmatic 出版的人。Gregg Pollack 是第二个，Gregg 在官方 Rails 博客上关于这个项目的善意之言是我真正提交它所需的推动力。

我在 Pragmatic 合作过的每个人都非常出色。Dave Thomas 和 Andy Hunt 对本书早期章节说了一些好话，这非常鼓舞人心。我非常怀疑 Dave Thomas 是否记得 2007 年在芝加哥 Rails Edge 上我向他自我介绍的事情，但即使在那时，他也很鼓舞人心。Susannah Pfalzer 是我在 Pragmatic 接触的第一个人，她在指导过渡方面提供了很大帮助。相关地说，David Chelimsky 也对这本关于测试的“另一本”芝加哥 Pragmatic 图书提供了很大帮助和友善。

Colleen Toporek 是本书在 Pragmatic 的编辑，她出色地让我保持在正轨上，并使本书的文本清晰一致。独自写书时，很容易认为不需要编辑；感谢 Colleen 提醒我一位优秀的编辑有多么重要。校对由 Kim Wimpett 完成，索引由 Potomac Indexing LLC 制作，排版由 Steve Peter 完成。

Optiva 是一个非常好的地方，能有机会与如此多才华横溢的人合作并从中获得见解，这对我和这本书都有好处。特别感谢 Dave Hoover，他在我面试时的结对编程会议帮助我确信 Optiva 是我应该待的地方。

本手稿的技术审阅者包括 Trevor Burnham、Paul Butcher、Nick Gauthier、Brian Hogan、Dana Jones、Mike Mangino、John McCaffrey、Michael Nissner 和 Christopher Redinger。感谢他们的反馈，也感谢所有花时间在 Pragmatic 网站提交勘误表的人。

出于枯燥的技术原因，我百分之百确定 Matt Polito 是第一个从 Pragmatic 网站购买这本书的人，这太棒了。感谢 Matt、Ray Hightower 以及 Chicago Ruby 的其他组织者，给了我机会向现场观众展示其中一些材料。

这本书是一款商业产品，建立在那些构建精彩事物并免费向世界展示的开发者的时间和慷慨之上。感谢你们所有人，人数太多无法一一列举，你们极大地丰富了我们所有人的职业生涯。

我的家人一路以来非常支持和鼓励我。我的父母 Donna 和 Donnie 始终是我最大的粉丝。我的孩子 Emma 和 Elliot 聪明、幽默且了不起。名单上最后一位，但在我生命中第一位的是 Erin。我希望在任何事情上都能像你在所有事情上一样出色。感谢你的爱、友谊和微笑。





## 第 2 章

### Rails 测试基础

让我们从最基础的地方开始。对于 Rails 测试，基础就是构成 Rails 核心所提供测试设施的工具、约定和实践集合。Rails 基本测试功能由标准 Ruby 库 Test::Unit，加上 Rails 用于在项目中放置测试、向测试添加数据以及运行测试的标准机制组成。

本章将介绍构建 Rails 测试的所有基本功能。打好这个基础后，我们将在第 3 章 *编写你的第一个测试*（第 42 页）中，在 Rails 测试驱动开发流程中使用这些功能。

### 2.1  测试是什么？

单个测试是 Rails 测试中最基本的单元。在 Rails 中定义单个测试有两种方式，它们在功能上是等价的。在旧式风格中，任何名称以 test_ 开头的方法都被视为测试：

```ruby
def test_that_a_new_user_has_a_valid_name
  # test logic here
end
```

在较新的风格中（Rails 2.2 及更高版本），可以使用 test() 方法采用更具声明性的语法：

```ruby
test "that a new user has a valid name" do
  # test logic here
end
```

### 总会有一些版本混淆

关于我们讨论的不同软件版本，简短的回答是：默认情况下，使用 Rails 3.0.x、Test::Unit 1.3 和 Ruby 1.8.7（以及后来的 RSpec 2.x）。在 Rails 2.x 有实质性差异的地方，我会加以说明。在大部分情况下，Ruby 1.8.7 和 1.9.2 之间的差异不会对本书中的代码产生显著影响。

我们正在处理三个独立的实体，它们都正在主版本之间过渡。Rails 正在 2.x 版本流和 3.x 版本之间迁移。Ruby 语言版本 1.9.x 即将到来，而 Test::Unit 的最近一个分支让 1.3 和 2.0 版本在野外并存。

为了更具吸引力，Ruby 1.9.2 使用了一个名为 minitest 的不同默认测试库，它大多是 Test::Unit 1.3 更小、更快的替代品。然而，Ruby 1.9.2 保留了一个名为 Test::Unit 的模块，作为 minitest 的包装器，用于向后兼容。

就 Rails 而言，它消除了 minitest 和 Test::Unit 1.3 之间的差异，并在两者之上添加了自己的功能。就我们的目的而言，我们不需要担心这种差异，为了尽量减少混淆（恐怕太晚了？），我将继续将该库称为 Test::Unit。由于我大胆地假设你正在编写 Rails 应用程序，我不会纠结于 Rails 中和 Test::Unit 中的差异。Test::Unit 2.0 目前似乎没有多少拥护者，所以我将忽略它。

幕后，这两种定义将导致执行相同的测试。<sup>1</sup>

1. 一位 beta 读者指出，在测试名称中使用非 ASCII 字符可能会导致在某些环境中测试被忽略。

你不能只是把一个测试方法随便塞进任何类里。你编写的测试需要定义在 Test::Unit::TestCase 的子类中。Rails 提供了一个名为 ActiveSupport::TestCase 的通用子类。你会将 ActiveSupport::TestCase 用作任何 Rails 测试的父类。Rails 还为测试控制器和集成测试定义了 ActiveSupport::TestCase 的自己的子类。

### 2.2  测试中包含什么？

你想要的任何内容，后面跟一些断言。

在 Rails 内部进行测试时，整个 Rails 环境会在测试启动时自动加载，因此你的 Rails 应用程序的任何部分以及任何所需的插件或 gem 都可用。通常，特定的测试类与特定的应用程序类相关联，该测试类中的测试用于验证匹配应用程序类的行为。这是良好的实践，并由 Rails 中 Test::Unit 的结构强制执行。如果你发现自己在测试与测试绑定的类之外的功能，你可能应该重新考虑你的方法。

在每个测试中，你通常想要做四件事：

- 设置测试所需的数据。作为一般规则，为每个测试创建尽可能少的数据对象——这会让测试运行得更快。如果你发现自己创建了大量对象，这通常是一个迹象，表明你没有测试足够小的单元。

- 执行触发被测行为的操作。例如，在 Rails 控制器测试中，这通常是对控制器动作的调用。在模型测试中，这是对被测模型方法的调用。

- 执行一个或多个断言，以验证上一步触发的行为是否产生了预期的结果。这通常涉及对操作后系统状态进行断言，尽管另一种测试风格（将在第 7 章 *使用模拟对象*（第 101 页）中更详细地讨论）会在被测方法被调用时对应用程序的行为进行断言。无论哪种情况，这都是一个你需要小心做好的步骤——编写不当的断言可能会导致一个无法准确反映系统行为的测试。当行为正常工作时测试失败是不好的，但当底层行为已损坏时测试却通过则更糟。

- 拆卸在下一个测试运行前需要移除的任何数据结构。在 Rails 中，这一步很少需要，因为大部分主要的维护工作（例如重置数据库状态）都由框架处理。然而，有些测试工具需要一个拆卸语句，以保持每个单独的测试良好独立。

设置、拆卸和断言都从测试框架获得一些特殊结构。让我们先谈谈断言。原生的 Test::Unit 定义了大约二十种不同的方法，用于断言特定状态的存在或不存在。从程序员的角度来看，这些方法中最简单的是普通的 assert() 方法，它接受一个布尔参数。如果参数为 true，断言通过；如果参数为 false，断言失败，当前测试在该点停止执行。通常，你会将一个求值为布尔值的表达式作为 assert() 的参数，如下例所示，验证男人的腿应该有多长：

```ruby
test "ask abe the length of a man's legs" do
  @user = User.new
  assert (User.leg.length == "long enough to reach the ground")
end
```

我在这里提一次，你可以将其应用到接下来几页讨论的所有断言中：assert() 和所有其他 Test::Unit 断言方法都接受一个可选的最后参数，即失败时显示的字符串消息。在大多数情况下，默认消息和生成的堆栈跟踪足以诊断失败，因此很少使用消息。

从用户角度来看，最简单的方法是 assert()，但在 Test::Unit 代码内部，几乎所有东西都是建立在 assert_block() 之上的，它接受一个无参数块，如果块求值为 true 则通过。

```ruby
test "ask abe the length of a man's legs" do
  @user = User.new
  assert_block { @user.leg.length == "long enough to reach the ground" }
end
```

最常用的断言是 assert_equal()，它接受两个参数：预期值和实际计算值。如果两个参数使用 Ruby 的 == 运算符相等，则该方法通过。

```ruby
test "ask abe the length of a man's legs" do
  @user = User.new
  assert_equal "long enough to reach the ground", @user.leg.length
end
```

虽然参数的顺序在功能上无关紧要，但失败时你收到的错误消息假设第一个参数是预期值，第二个参数是实际计算值。混淆两者会在你试图追踪失败测试时造成混淆。你可以使用相反的方法 assert_not_equal() 来否定此断言。

这些是最常用的断言，但 Test::Unit 还定义了少数其他断言。所有这些都接受一个可选的消息作为最后一个参数，我省略了它，因为我不希望你使用它。让我们分组来看：

- `assert_in_delta(expected, actual, delta)`
  
  类似于 `assert_equal()`，但用于浮点数。如果两个浮点数在彼此的 delta 值范围内，则通过。

- `assert_instance_of(klass, object)`
  `assert_kind_of(klass, object)`
  
  如果对象和类具有方法名称所暗示的关系，则通过。

- `assert_match(pattern, string)`
  `assert_no_match(pattern, string)`
  
  类似于 `assert_equal()`，但用于正则表达式。

- `assert_operator(left, operator, right)`
  
  我实际上从未在野外见过这个。如果左对象和右对象具有运算符所陈述的关系，则通过，例如 `assert_operator 6, <, 10`。使用 `send()` 将运算符发送到左操作数。

- `assert_nil(object)`
  `assert_not_nil(object)`
  
  冒被视为吹毛求疵的风险，这两个断言实际上应该不言而喻。

- `assert_raise(*args, &block)`
  `assert_nothing_raised(*args, &block)`
  
  正向方法的参数是一个异常类，如果关联的代码块引发该异常，则断言通过。负向方法如果代码块不引发异常则通过。负向方法不关心引发的是什么类型的异常。

- `assert_same(expected, actual)`
  `assert_not_same(expected, actual)`
  
  类似于 `assert_equal()`，但用于实际对象相等性。





- `assert_respond_to(object, method)`
  如果 `object.respond_to?(method)` 为 true，则通过。

- `assert_send(array)`
  一个非常奇怪的方法，它接受形如 `[receiver, method, argument_list]` 的数组，如果代码片段 `receiver.method(argument_list)` 为 true，则通过。

- `assert_throws(symbol, &block)`
  `assert_nothing_thrown(&block)`
  类似于 `assert_raise`，但针对 Ruby 很少使用的 catch/throw 机制。

### 2.3 安装和拆卸

让我们来看一对测试。具体的功能现在不重要；我们关心的是测试的结构：

```
test "a user should be able to see an update within the project" do
  fred = User.new(:name => "Fred")
  barney = User.new(:name => "Barney")
  project = Project.new(:name => "Project Runway")
  project.users << fred
  project.users << barney
  barney.create_status_report("I'm writing a test")
  assert_equal("I'm writing a test", fred.project_statuses[0].text)
end
```

```
test "a user should not be able to see from a different project" do
  fred = User.new(:name => "Fred")
  barney = User.new(:name => "Barney")
  project = Project.new(:name => "Project Runway")
  other = Project.new(:name => "Project Other")
  project.users << fred
  other.users << barney
  barney.create_status_report("I'm writing a test")
  assert_equal(0, fred.project_statuses.count)
end
```

这些测试共享一些通用代码。通用设置只有几行，但真实的测试集可能会有更多重复。你发现有问题的第一个信号是，设置代码可能已从一个测试复制粘贴到下一个测试。复制粘贴多行代码几乎总是一个提示，至少要考虑你在做什么，看看是否存在可以重构的共性。

使用 Test::Unit 管理重复设置的经典方法是将通用代码移动到 setup() 方法中，测试框架会在每个测试之前自动调用它：

```
def setup
  @fred = User.new(:name => "Fred")
  @barney = User.new(:name => "Barney")
  @project = Project.new(:name => "Project Runway")
  @project.users << fred
end

test "a user should be able to see an update from a friend" do
  @project.users << @barney
  @barney.update_status("I'm writing a test")
  assert_equal("I'm writing a test", @fred.project_statuses[0].text)
end

test "a user should not be able to see an update from a non-friend" do
  other = Project.new(:name => "Project Other")
  other.users << @barney
  @barney.update_status("I'm writing a test")
  assert_equal(0, @fred.project_statuses.count)
end
```

将通用设置代码移动到 setup() 方法可以解决几个问题。setup() 代码会在每个测试之前自动执行，保证每个测试在相同的环境中运行。此外，将设置移出测试方法，既能更容易地编写每个单独的测试，也能更容易地遵循每个测试的独特目的。关于 setup 方法是否真的更清晰，存在一些争议；也有一种观点认为，将任何内容移入 setup 方法会使测试更难以跟踪。一般来说，如果设置变得太复杂，你就会开始遇到问题——但在大多数模型和控制器测试中，你可以将通用设置保持得足够简单以保持清晰。

随着时间的推移，setup() 方法（如同任何初始化器一样）可能会变得杂乱，里面塞满了多个独立的小型设置。别忘了，在“不要重复你自己”的标语下方，还有一个标语写着“一个方法应该只做一件事”（缩写 AMSDEOT 远不如 DRY 朗朗上口）。² 一个混乱的 setup 方法违反了 AMSDEOT 原则。

2. 我也是 CAPITROAE 的大粉丝：“复制粘贴是万恶之源。”

Rails 2.2 为此带来了缓解，它将设置代码转换为块声明，类似于控制器中 before_filter() 的处理方式。在 Rails 2.2 中，你可以使用 setup() 调用来声明在设置期间运行的方法，并在测试类或 test/test_helper.rb 中放置类似这样的内容：

```
setup :setup_users
```

```
def setup_users
  @fred = User.new(:name => "Fred")
  @barney = User.new(:name => "Barney")
end
```

这尤其好的一点是——与 before 过滤器一样——你可以有多个设置块或方法，它们都会在每个测试之前执行：

```
setup :create_fred
setup :create_barney
```

```
def create_fred
  @fred = User.new(:name => "Fred")
end
```

```
def create_barney
  @barney = User.new(:name => "Barney")
end
```

设置方法按声明顺序执行。test/test_helper.rb 文件中的 setup() 调用总是会在实际测试文件中的任何方法之前声明并执行。你也可以将设置定义为一个块：

```
setup do
  User.create(:name => "Fred")
  User.create(:name => "Barney")
end
```

不过，在 Rails 2 中不推荐这样做，因为块内部是在类上下文中求值的——你可以初始化全局或类设置，但无法创建测试可访问的实例变量。在 Rails 3 中，块是在实例上下文中求值的。

有一种类似的机制来控制测试结束时的情况。teardown() 方法的声明规则与 setup() 相同：

```
teardown :reset_globals

def reset_globals
  #whatever
end
```

由于 Rails 在测试中处理数据库数据的回滚，在 Rails 测试中使用 teardown 并不常见。通常你会用它来重置 Rails 外部的第三方工具。例如，某些模拟对象包（如 FlexMock）要求在 teardown 时调用一个方法来重置对象状态。

你最终可能会在多个控制器或单元测试之间共享一个或多个基本设置方法。如果设置方法开始挤占 `test_helper.rb` 文件，你可以创建一个 `test/setup_methods.rb` 文件，其中包含一个模块，包含所有设置方法：

```ruby
module SetupMethods
  def setup_users
    fred = User.new(:name => "Fred")
    barney = User.new(:name => "Barney")
  end

  # put more setup methods here
end
```

然后测试类可以包含该模块，并将任何相关方法声明为设置：

```ruby
class UserTest < ActiveSupport::TestCase

  include SetupMethods
  setup :setup_users

  test "my test" do
  end
end
```

包含和 setup 调用也可以放在 `test/test_helper.rb` 文件中。

### 2.4 在 Rails 中可以测试什么？

测试 Rails 应用程序时，Rails 根据被测试的类指定了测试的默认位置。所有 Rails 测试都放在应用程序的 test 目录中。Rails 假设控制器和模型与其测试文件之间存在一致的关系。这使得知道将新测试放在哪里变得容易，并使外部工具（如 autotest，参见第 19.3 节，*使用 Autotest*，第 309 页）能够在应用程序文件更改时知道运行哪些测试。你可以在下一页的图 2.1 中看到 Rails 应用程序的 app 目录及其关联的测试目录。

![](img/b5d1ad26fb7b499c4df4d2a46566437c_32_0.png)

图 2.1：目录比较

Rails 模型的测试位于 test/unit 目录中。每个测试都以其模型命名，因此按照惯例，测试文件 test/unit/user_test.rb 包含类 UserTest，并预期涵盖 app/models/user.rb 中的 Rails 模型文件。在 Rails 2.0 及更高版本中，单元测试是 Rails ActiveSupport 类 ActiveSupport::TestCase 的子类，而该类又是 Ruby 标准库类 Test::Unit::TestCase 的子类。当你使用 Rails 生成器创建模型时，相关的单元测试类也会为你创建。

功能测试和 Rails 控制器也有类似的关系。Rails 控制器的测试位于 test/functional 目录中。文件 app/controllers/users_controller.rb 包含类 UsersController。该类的测试位于 test/functional/users_controller_test.rb，测试类名为 UsersControllerTest。在当前版本的 Rails 中，所有控制器测试都是 Rails 类 ActionController::TestCase 的子类，而该类又是与模型使用的同一 ActiveSupport::TestCase 的子类。每当你使用包含控制器的三四个标准 Rails 生成器之一创建控制器时，都会为你创建一个关联的功能测试文件。（在 Rails 2.3 及更高版本中，还会为帮助程序模块创建测试文件，并存储在 test/unit/helpers 中。）

Rails 还会创建一个名为 test/test_helper.rb 的文件，其中包含所有测试共有的功能和设置。此文件被



由任何 Rails 测试文件。³ 提供的文件会重新打开类 ActiveSupport::TestCase，以便你添加自己的方法，这些方法随后可供所有测试使用。通常，这涉及初始化和拆卸、复杂的数据设置以及复杂的断言。本书的其他章节将更详细地介绍这些可能性。

³ 不过，并非自动：Rails 将 require 语句放在其生成的文件顶部。如果你创建自己的文件，需要自己添加该语句。

标准 Rails 工具箱中还有另外两种测试。第一种，*集成测试*，或许是 Rails 测试中最被忽视的功能。从设计上讲，集成测试用于测试跨多个操作或控制器的事件序列。然而，它们不容易映射到各种测试优先方法论，Rails 开发者往往会忽略它们。这很不幸，因为集成测试是验证应用程序中复杂交互的好方法，同时也能确保控制器测试中没有遗漏。集成测试使用 Rails 生成器 script/generate integration_test 创建，不会被任何其他 Rails 生成器自动创建。集成测试将在第 13 章 *使用集成测试测试工作流*（第 215 页）中更详细地讨论。

*性能测试*与其他自动化测试类型不同。它们并非旨在验证程序的正确性；相反，它们提供关于测试期间调用的操作的分析信息。本质上，性能测试是 ruby-prof 分析器的包装器，但如果你曾尝试让 ruby-prof 工作起来，你会感激这种帮助。性能测试使用 Rails 生成器 script/generate performance_test 创建，不会被其他 Rails 生成器自动创建。与其他 Rails 测试（功能测试、单元测试和集成测试）不同，性能测试不会被 Rails 测试运行器自动运行。我们将在第 19 章 *性能测试与性能改进*（第 298 页）中进一步讨论性能测试。

### 2.5 测试运行时会发生什么？

每次在 Rails 中运行测试任务时，都会执行以下步骤。你可以在下一页的图 2.2 中看到完整的工作流。

![](img/b5d1ad26fb7b499c4df4d2a46566437c_34_0.png)

### 图 2.2：测试流程

测试数据库（由 config/database.yml 文件中符号 test 对应的条目确定）中的所有数据将被清除。⁴

4. 如果你通过命令行 rake 任务运行测试，Rails 会自动应用任何待处理的迁移。如果你通过其他方法（例如 IDE）运行，可能需要自己将待处理的迁移应用到测试环境中。

根据正在运行的测试任务，会生成一个符合任务条件的测试文件列表。例如，仅运行 rake test:functionals 任务会生成 test/functionals 中所有测试文件的列表，且不包含其他文件。

创建测试文件列表后，每个测试文件会逐一加载。与其他 Ruby 文件一样，加载文件会导致任何模块或类级别的代码被解释。虽然在测试文件中有类级别的初始化非常罕见，但你有时会在文件中除了测试类本身之外还有其他类（例如，专用的模拟对象类）。

加载文件后，会识别文件中的所有测试方法。在 Rails 2.2 之前的版本中，测试方法是测试类中以 `test_` 开头的任何方法。在 Rails 2.2 及更高版本中，添加了一个额外的测试方法，允许你使用更自然的块语法（test "should pass this" do end）创建测试。像 Shoulda 这样的测试插件也提供了不同的定义测试的方式。

对于测试框架识别的每个测试方法，都会执行该测试方法。但是，执行不仅仅是运行测试方法本身——测试框架还会在测试方法之前执行设置代码，在测试方法之后执行拆卸代码。

运行单个测试方法的步骤如下：

- 1. 重置夹具数据。默认情况下，夹具每个测试套件加载一次，每个实际测试在数据库事务中运行。每个测试方法结束时，事务会回滚，允许下一个测试以干净的状态继续。有关夹具加载的更多详细信息，请参阅第 6.2 节 _加载夹具数据_（第 84 页）。

- 2. 运行任何定义的设置块。在 Rails 2.2 之前的版本中，每个测试用例只有一个设置方法。在 Rails 2.2 及更高版本中，可以声明多个设置方法。请注意，设置块可以位于实际测试类中，也可以位于任何父类或包含的模块中。有关更多详细信息，请参阅第 2.3 节 _设置和拆卸_（第 29 页）。

- 3. 运行实际的测试方法。当遇到运行时错误或失败的断言时，方法执行结束。如果两者都没有发生，则测试方法通过。耶！

- 4. 运行所有拆卸块。拆卸块的声明方式与设置块类似。

- 5. 回滚或删除夹具，如步骤 1 中所述。每个测试的结果会传回给测试运行器，以便在运行测试的控制台或 IDE 窗口中显示。通常，失败和错误会返回代码中出错点的堆栈跟踪。

### 2.6 运行 Rails 测试

Rails 提供了几个命令来运行全部或部分测试套件。

最常用的测试是 Rake 默认测试任务，可以通过 rake test 或简单地 rake 调用。默认任务组合了三个子任务，可以分别作为 rake test:functionals、rake `test:units` 和 `rake test:integration` 单独调用。这些任务中的每一个都会运行适当目录中匹配模式 `*_test.rb` 的任何文件。命令行输出大致如下：

```
$ rake
(in /Users/noel/Projects/huddle) /System/Library/Frameworks/
Ruby.framework/Versions/1.8/usr/bin/ruby -Ilib:test
"/Library/Ruby/Gems/1.8/gems/rake-0.8.3/lib/rake/rake_test_loader.rb"
<ALL TESTS>
Loaded suite /Library/Ruby/Gems/1.8/gems/rake-0.8.3/lib/rake/
rake_test_loader
Started
.....EE....E.........................E.E........................
Finished in 2.138619 seconds.
```

每个成功的测试方法都用一个点表示。如果测试触发实际异常或错误，则用 E 表示；如果测试仅导致测试内部的断言失败，则用 F 表示。运行结束后，每个错误和失败都会有一条消息和一个堆栈跟踪。

Rails 提供了两个有用但常被忽略的便捷任务，用于测试你当前正在处理的文件。任务 `rake test:recent` 会查找过去十分钟内更改的任何控制器或模型文件，并运行关联的功能测试或单元测试。任务 `rake test:uncommitted` 同样适用于自上次提交到源代码控制仓库以来更改的任何控制器或模型文件。你必须使用 Subversion 或 Git 才能利用未提交任务。

要运行性能测试，请使用 `rake test:benchmark` 或 `rake test:profile`。这两种测试类型主要在其呈现的输出上有所不同。*基准测试*对每次性能运行输出大约五个简单值，包括总耗时和内存使用量。首次运行时，每个测试还会生成一个用于输出值的 CSV 文件。后续基准测试运行会将值追加到 CSV 文件中，从而方便地可视化随时间变化的性能变化。

*分析测试*根据测试执行所在的方法拆分每个测试的计时数据，并返回每个方法中花费的时间量，以便尝试确定应用程序瓶颈所在。分析测试的输出可以是方法及其数据的列表，也可以是关联每个方法与调用它的方法和被它调用的方法的调用图。





所有插件的测试都可以使用 `rake test:plugins` 运行。单个测试文件也可以直接从命令行调用来运行，例如 `ruby test/unit/user_test.rb`。（在较新版本的 Rails 中，您可能需要调整 Ruby 加载路径，以便测试文件开头的 `require test_helper` 行能找到测试辅助文件。）

如果您使用的是 Eclipse 或 NetBeans 之类的 IDE，IDE 应该提供在 IDE 内部运行测试的命令——通常，这要么是在控制台窗口中运行 `rake` 命令行（NetBeans），要么是调用一个自定义测试运行器，它本质上做同样的事情但界面更漂亮（Eclipse, RubyMine）。IDE 还应该有运行单个测试文件或单个测试方法的命令。

### 2.7 更多信息：将数据放入测试

通常，要正确测试一个功能，需要创建数据来构建有意义的测试设置。报告功能可能最好使用多个不同的数据项进行测试，这些数据项填充报告中的不同列。或者，社交网络功能可能需要创建多个用户，并进行各种关系排列组合，以便进行适当的测试。

有多种方法可以方便地为测试创建示例数据。Rails 核心提供了一个名为 *fixtures* 的易于使用（尽管有些受限）的功能。泛泛地说，fixture 是多个测试用作基线的任何预定义数据集。Rails 中的 fixtures 是在测试中定义和使用已知数据的核心机制。具体来说，每个 ActiveRecord 模型都在 `test/fixtures` 中获得一组关联的 fixture 数据，其中数据对象可以以 YAML 格式指定。

Rails fixtures 为您提供一个一致的、可能复杂的数据集，该数据集在每个测试之前自动创建。虽然 fixtures 从 Rails 开始就是其一部分，但大多数时候我选择使用其他采用工厂模式生成示例数据的工具。虽然 fixtures 确实有很强的局限性，而工厂创建方法更灵活、通常也更轻量，但我们这里将专注于 fixtures，因为它们易于使用且是 Rails 核心的一部分。您将在第 6 章，*使用 Fixtures 和 Factories 创建模型测试数据* 的第 81 页找到更多关于为什么 fixture 数据较少使用以及改用什么工具的讨论。

`test/fixtures` 目录预期为每个 ActiveRecord 模型包含一个 YAML 文件。因此，`app/models/user.rb` 附加到 `test/fixtures/user.yml`。当创建模型时，Rails 生成器会自动创建 fixture 文件。如果您手动创建 ActiveRecord 模型，还需要创建关联的 YAML 文件。反之亦然：如果您删除 ActiveRecord 文件，需要删除 YAML 文件。否则，您将无法运行测试，因为 Rails 会尝试将 fixture 数据加载到缺失 ActiveRecord 类的测试数据库中。放置在 fixture 文件中的数据会在每个测试之前自动加载到测试数据库中。

Rails fixtures 使用 YAML 描述，YAML 具有严格的嵌套格式；在顶层，每个单独的模型都有一个名称，后跟冒号。之后，该模型的数据以 Python 风格缩进。每一行以键开头，后跟冒号，后跟值，如下所示：

下载 huddle/test/fixtures/projects.yml

```yaml
huddle:
  name: Huddle Project
```

要开始一个新模型，请将缩进退回到左边缘，然后再次以模型名称开始。那些顶层名称，例如前文件中的 `huddle`，在 Rails 中除了作为测试环境中特定 fixture 的标识符之外，没有特别含义。YAML 文件中的键必须是该模型数据库表中的列（这意味着它们不能像调用 `new()` 或 `create()` 时那样是 Ruby 代码中的任意方法）。

一旦此代码位于 YAML 文件中，就会从中生成一个对象，在每个测试之前加载到数据库中，并且默认情况下可以在任何测试中通过方法调用 `projects(:huddle)` 在任何地方访问。

以下是我们将在后面示例中使用的状态报告类的一些示例 fixture 数据：

下载 huddle/test/fixtures/status_reports.yml

```yaml
ben_tue:
  project: huddle
  user: ben
  yesterday: Worked on Huddle UI
  today: Doing some testing
  status_date: 2009-01-06
ben_wed:
  project: huddle
  user: ben
  yesterday: Did Some Testing
  today: More Testing
  status_date: 2009-01-07
```

5. fixture 数据也可以使用 `rake db:load:fixtures` 任务加载到开发数据库中。

6. 当然，YAML 语法还有更多内容，但这里无需超出基础部分。

7. 好吧……这比那稍微复杂一些。有关更多信息，请参见第 6.2 节，加载 Fixture 数据，第 84 页。

关于 fixtures 有几点需要注意。我们不需要为每个 fixture 指定 id；Rails 会自动为我们生成一个。另外，当我说所有键都必须是数据库列时，那并不完全正确；它们也可以是关联。如果键是关联，则值表示相关表中 fixture 的名称（或一对多关系中 fixture 名称的逗号分隔列表）。如果我们在 YAML 文件中指定 id，则巧妙的自动关联功能将不起作用。另外，如您在这里所见，日期会自动从字符串表示转换。

Rails 将 fixture 文件解释为 ERb，因此您可以利用 Ruby 的全部功能来循环或动态生成数据。另外，在将 YAML 数据复制粘贴到文本文件时，请记住 YAML 文件需要特定的空白布局：取消缩进的 fixture 名称需要位于行的最左列。为 fixture 指定有意义的名称；以后会有帮助。（Rails 的默认名称很难搞清楚，真是麻烦。）

虽然 fixtures 有许多优点——它们始终可用，相对容易设置，并且在所有测试中保持一致——但它们也可能有点脆弱。例如，如果您正在测试报告功能，您期望的结果对 fixtures 中数据的组成高度敏感。这种依赖性可能会造成至少两个严重问题。首先，如果 fixtures 中有大量数据，您正在测试的结果很容易变得晦涩难懂且难以验证。其次，如果有人向 fixture 添加更多数据，很容易破坏所有报告测试——这有点扫兴。因此，已经开发出许多 fixture 的替代方案，使为单个测试定义特定测试数据变得更加容易。我们将在第 6.4 节，使用 Factories 修复 Fixtures，第 86 页介绍这些方案。

8. 所有这些花哨的 id 映射是 Rails 2.0 及更高版本的功能。以前，我们必须手动跟踪 id 值——对于多对多连接表来说，这完全是一场噩梦。

### 2.8 超越基础

Test::Unit 和 Rails 结合提供了一组通用的测试工具，任何 Rails 应用程序都始终可用。如果您使用过其他框架，尤其是几年前的框架，可能会记得将一组测试设置为测试用例和测试套件总是有些麻烦。在 Rails 中并非如此，其设计目标是减少不必要的工作重复，尤其是在创建测试时。Rails 提供了定义测试的标准方式、每个测试的标准位置、向测试添加数据的方法，以及以不同组合运行测试的简便方式。

掌握了 Rails 测试基本核心的这份介绍后，是时候看一个更详细的示例了。在接下来的两章中，我们将采用测试驱动的方法，对一个几乎全新的 Rails 应用程序添加新功能。

## 第 3 章

### 编写您的第一个测试

您有一个问题。您是一个分布在多个地点的开发团队的团队领导。作为一个敏捷开发团队，您的项目有每日站会，有时称为 *scrum*，每个人都会简要描述他们昨天做了什么，今天计划做什么，以及是否有任何事情阻碍他们完成工作。

但是，由于您的团队在地理上分布广泛，您需要通过电子邮件进行这些 scrum。这并非最糟糕的事情，但它确实会导致烦人的电子邮件线程，我认为我们都可以通过一点 Web 应用程序魔法做得更好。让我们创建一个名为 Huddle 的应用程序，它将支持输入和查看这些每日状态消息。

由于您是一名希望使用测试驱动方法的 Rails 开发人员，您首先应该问的是：“我测试什么？”测试驱动开发人员通过编写测试来启动应用程序。本着这种精神，我们将通过编写大量测试来开始 Rails 测试之旅。具体来说，我们将逐步介绍 Huddle 应用程序的前几个测试驱动功能周期，让您体验使用 Rails 进行测试驱动开发（TDD）的感觉。

我们将采用实践方法，逐步介绍如何编写您的第一个测试。我们将讨论“测试优先”的工作实践如何改进开发，但更重要的是，我们将展示以测试驱动风格工作是什么样子。本章使用核心 Rails 中可用的测试工具，并将限于常见的 Rails 任务，例如创建和提交 Web 表单。在本章结束时，您应该对 TDD 开发有良好的了解





> ### 关于最佳实践的一句话
>
> 本节存在一种张力：既要让 Rails 测试入门尽可能简单清晰，又要按照我认为的最佳实践来呈现测试。特别是，我许多常规的测试实践依赖于第三方工具，而这些工具我们不会在本演示中介绍。
>
> 在本章中，我决定专注于让测试尽可能容易解释，同时仍然使用良好的编码实践，并包含了一些关于改进可能来自何处的讨论。我们将在本书后面再次回顾编码风格和实践注意事项。

这在 Rails 中有效，你将准备好在本书其余部分探索第三方工具和更详细的主题。

附录 A（第 321 页）包含了我们开始使用的骨架应用程序的创建步骤——包括初始设置、创建 Rails 脚手架、添加 Devise 用于用户身份验证，以及应用程序所需但与本教程无关的其他内容。如果你想从同一位置开始，本章的代码示例可供下载，网址为 http://www.pragprog.com/titles/rftest/source_code。本应用程序的代码是针对 Rails 3.0.1 编写和测试的。

我们将以相当严格的测试驱动风格来做这件事，这意味着除了响应失败的测试外，不会向应用程序添加新逻辑。我们对视图代码会宽容一些。我们假设你对标准 Rails 概念有基本了解；换句话说，你不需要知道什么是控制器。目前，我们还将限制自己使用核心 Rails 提供的测试工具。本书后面，我们将花大量时间介绍第三方工具，特别是在第 11 章《使用 Shoulda 和 Contexts 编写更干净的测试》（第 169 页）和第 12 章《RSpec》（第 186 页）。但为了保持简单，我们将从原生核心 Rails 开始。

- 与 Rails 2.3.x 的显著差异将被指出。

### 3.1 第一个测试优先

首先要问的问题是，“我测试什么？”答案来自你的需求。如果没有对程序应该做什么的某种概念，就很难编写用代码描述该行为的测试。

你的需求的形式和正式程度将取决于你的项目的需求。在这种情况下，你就是你自己的客户，而且这是一个相当小的项目，本书中没有空间进行军事级别的精确度。因此，应用程序中前三个故事的非正式列表看起来大致如下：

- 用户是项目的一部分。用户可以为该项目输入他的 Scrum 状态。
- 为了添加可测试的约束，假设用户的状态报告包含昨天的状态和今天的预期工作，并且用户必须在这两项中至少包含一项文本。
- 项目成员可以查看状态报告的时间线。这个将在第 4 章 *TDD，Rails 风格*（第 61 页）中介绍。

在本教程的其余部分，我们将逐一处理这些故事。每当我们添加或更改应用程序的逻辑时，我们都会编写一个测试。第一个测试的确切起点并不重要（尽管对你要去的地方有一些概念是有帮助的）：你可以从程序中任何可以客观指定的需求或功能开始。

Huddle 的起点是需要一个作为项目一部分创建的状态报告。报告应正确设置所有值，包括日期。因为我认为此功能的代码可能在 StatusReportsController 中，我将把此功能的测试放在 test/functional/status_reports_controller_test.rb 中。

```ruby
test "creation of status report with data" do
  assert_difference("StatusReport.count", 1) do
    post :create, :status_report => {
      :project_id => projects(:one).to_param,
      :user_id => users(:one).to_param,
      :yesterday => "I did stuff",
      :today => "I'll do stuff"
    }
    actual = assigns(:status_report)
    assert_equal(projects(:one).id, actual.project_id)
    assert_equal(users(:one).id, actual.user_id)
    assert_equal(Date.today.to_s(:db), actual.status_date.to_s(:db))
    assert_redirected_to status_report_path(actual)
  end
end
```

让我们详细了解一下这个测试。

第 3 行模拟对 StatusReportsController 的 create 动作进行 post 调用。此调用的第二个参数模拟调用的 URL 参数——实际上，你正在设置将在动作中使用的 params 哈希。作为该哈希的一部分，该调用引用 users(:one)，这是一个 fixture，即可用于测试的已知示例数据集。这个特定的 fixture 集是在附录 A（第 321 页）中创建的，它定义了作为 users(:one) 访问的数据对象。第 2.7 节《更多信息：将数据放入测试中》（第 38 页）有关于 fixture 的更多详细信息。

回到测试本身，从第 2 行开始到第 8 行结束的块使用 assert_difference() 方法来断言，块结束时数据库中的 StatusReport 对象比开始时多一个。更直白地说，该方法断言已创建一个新的 StatusReport 实例。

第 9 行使用 Rails 测试框架的 assigns() 方法，允许访问被测试控制器中设置的实例变量——在此例中，是控制器变量 @status_report，它应该是新创建的实例。你不需要在 assigns() 的参数中使用 @ 符号。

从第 10 行开始，有三行断言将项目、用户和状态日期添加到新创建的对象中。² 第 13 行断言控制器调用的结果是重定向到新创建的 StatusReport 的显示页面。

尽管人们肯定会对这个测试的风格和结构吹毛求疵，但它是对所需功能的基本、直接的测试。这是我愿意在单个测试中拥有的最大复杂度。在某些情况下，测试中所需的数据量或验证量表明需要将一些复杂性重构到 *设置方法* 或 *自定义断言方法* 中。

与其从控制器测试开始，不如从测试模型行为开始。模型测试可能更接近将要编写的代码，因为良好的 Rails 风格将复杂性放在模型中。然而，我有时发现，通过控制器开始测试时，更容易指定所需结果。另一个选择是从基于集成或 Cucumber 的验收测试开始（在第 15 章 *使用 Cucumber 进行验收测试*（第 235 页）中有更详细的描述）。

2. 如果在午夜前的恰当时刻运行此测试，它将失败，因为代码运行期间日期已更改。第 6.11 节 *管理日期和时间数据*（第 95 页）更详细地讨论了绕过此问题的方法。

我们正在测试 `status_date`，因为我们知道需要新代码来将该属性添加到对象中，并且我们正在测试项目和用户对象的存在，因为需求需要在模型之间建立关系。我们不测试 `today` 和 `yesterday` 文本，因为那是核心 ActiveRecord 的一部分——我们可以测试它，但这将是多余的。测试中的冗余并不总是坏事，但目前它是不必要的。

我经常使用一种测试风格，将每个单独的测试限制为单个断言，因此可能会将此测试分成四个共享公共设置的不同测试。这种每个测试一个断言的风格的优点是，每个断言可以单独通过或失败。按目前编写的方式，第一个失败会阻止其余测试运行。尽管断言应该独立是一个好观点，但在这种情况下，当相似的断言被分组时，更容易遵循测试的意图。另外，在第三方工具的少许帮助下，单个断言测试更容易编写。在第 11.7 节《单行编写工具》（第 183 页）中，我们将看到一些使编写单个断言测试更容易的工具。

当我们运行测试时，会出现一个错误。错误的堆栈跟踪如下：

```
1) Error:
test_creation_of_status_report_with_data(StatusReportsControllerTest):
ArgumentError: wrong number of arguments (1 for 0)
/test/functional/status_reports_controller_test.rb:58:in `to_s'
/test/functional/status_reports_controller_test.rb:58:in
`test_creation_of_status_report_with_data'
```

出错的行是 `assert_equal(Date.today.to_s(:db), actual_status_date.to_s(:db))`，严格来说，错误消息表明 `to_s`（将对象转换为字符串）被错误数量的参数调用：(1 for 0)，这意味着该方法被调用了一个参数，但期望零个参数。

此错误消息在技术上是正确的，但具有误导性。真正的错误是 `actual_status_date` 是 nil 而不是今天的 `Date`。该错误表现为“参数数量错误”，因为测试将两个日期都转换为字符串。对于大多数类，方法 `to_s` 不接受参数，但 Rails ActiveSupport 为 `Date` 重写了该方法，带有一个可选的 format 参数。由于我们的测试结果是 nil 值而不是 `Date`，额外的参数会导致错误。³

3. 你可能会问，为什么要转换为字符串？因为如果两个值都是字符串，你会得到更易读的错误消息。




另外，请注意测试中的 user 和 project 部分已经通过。这是 Rails 的一项功能。在 script/generate 命令行中使用 user:references（确切的设置命令列在附录 A，第 321 页），Rails 会自动将 belongs_to 关联添加到 StatusReport 类。稍后我们将看到，它不会向另一个方向添加关系。

现在让我们使测试通过。经典流程建议做可能起作用的最简单的事情。只需消除眼前的错误或失败是个好主意，即使我们怀疑测试中还有进一步的错误。这样做可以保持测试/代码周期短暂，并防止代码变得不必要地复杂。

要通过测试失败，请在 app/controllers/status_reports_controller.rb 的 create() 方法开头附近添加一行，使该方法如下开始：

```
def create
  @status_report = StatusReport.new(params[:status_report])
  @status_report.status_date = Date.today        # ==> the new line
  ## the rest of the method as before
end
```

### 3.2 第一个重构

我们修复了眼前的问题，测试通过了。现在进入重构步骤。这里没什么可重构的，但我们有一个细节可以调整：最好不要在控制器中设置 status_date。良好的 Rails 实践会尽可能将复杂度从控制器移到模型中。一方面，将代码放在模型中往往能减少多个控制器动作使用同一功能时的重复。另一方面，模型中的代码更容易测试。

通常，我们在重构期间不会编写测试，只是使用现有测试来验证行为未发生变化。但是，当将代码从一个层（控制器）移动到另一个层（模型）时，在新类中创建测试会有所帮助。特别是在这里，因为我们的新行为会略有不同，我们希望每次保存报告时都能自动设置 status_date。

单元测试放在 test/unit/status_report_test.rb 中：

```
test "saving a status report saves the status date" do
  actual = StatusReport.new
  actual.save
  assert_equal(Date.today.to_s, actual.status_date.to_s)
end
```

测试失败。如前一脚注所述，在第 4 行中，我们比较的是字符串字面量对象，而不是日期。

要通过测试，我们向 `StatusReport` 类添加一个 `before_save()` 回调：

```ruby
class StatusReport < ActiveRecord::Base
  belongs_to :project
  belongs_to :user

  before_save :set_status_date

  def set_status_date
    self.status_date = Date.today
  end
end
```

现在测试通过了。但还有一件事需要担心——如果在保存报告之前已经设置了 `status_date`，则应使用原始日期。按照当前代码，每次编辑模型时 `status_date` 都会更改。在 TDD 流程中，我们通过测试暴露错误来迫使自己做出该代码更改。具体做法如下，在 `test/unit/status_report_test.rb` 中：

```ruby
  test "saving a status report that has a date doesn't override" do
1   actual = StatusReport.new(:status_date => 10.days.ago.to_date)
2   actual.save
3   actual.reload
4   assert_equal(10.days.ago.to_date.to_s, actual.status_date.to_s)
5 end
```

第 2 行和第 5 行中的 `to_date()` 方法用于在 `10.days.ago`（一个 Ruby `DateTime` 对象）和 `status_date`（一个 Ruby `Date` 对象）之间进行转换。如果没有该转换，在第 5 行字符串格式不匹配时会出现错误。

第 4 行中的 `reload()` 调用迫使 `ActiveRecord` 从数据库重新检索记录。`ActiveRecord` 不会阻止数据库记录有多个活动对象指向它。在这种情况下，控制器从数据库创建一个新实例并保存该实例，而不触碰为测试创建的实际变量。结果是，数据库版本在保存时已将 `status_date` 类型转换为 `Date`，但内存中的活动版本尚未获得该更改。

一般来说，重新加载任何正在测试和保存的对象是个好主意。这最常见于控制器测试，你可能在设置期间创建一个对象，然后在控制器动作期间创建另一个由同一数据库记录支持的对象。在这种情况下，测试中持有的对象不会反映控制器动作期间对数据库所做的更改，导致你花上好几个小时试图弄清楚为什么测试失败。重新加载将允许测试中的对象查看对象创建后对数据库所做的更改。

使新测试通过的一种方法是对模型做出这个非常微小的更改：

```ruby
def set_status_date
  self.status_date = Date.today if status_date.nil?
end
```

现在是可怕的部分：从控制器中删除更改状态的那一行，并确保测试再次通过。这涉及删除我们几秒钟前刚刚添加到控制器的那行代码。

删除该行只需一秒钟，然后我们可以重新运行 rake 来验证测试是否仍然通过。

### 3.3 更多验证

在查看状态报告模型时，我们还可以覆盖最初三个要求中的另一个，即用户必须在 yesterday 和 today 框中至少输入一个文本的要求。回到 test/unit/status_report_test.rb：

```ruby
test "a report with both blank is not valid" do
  actual = StatusReport.new(:today => "", :yesterday => "")
  assert !actual.valid?
end
```

通过此测试的最简单方法是在 app/models/status_report.rb 中放置以下代码行：

```ruby
validates_presence_of :yesterday, :today
```

太好了！有了这行代码，一切都会很美好。没有什么会出错。（配上不祥的音乐。）让我们运行 rake：

```
1) Failure:
test_saving_a_status_report_saves_the_status_date(StatusReportTest)
[/test/unit/status_report_test.rb:9]:
<"2009-08-26"> expected but was
<"">.

2) Error:
test_saving_with_a_date_doesn't_override(StatusReportTest):
ActiveRecord::RecordNotFound: Couldn't find StatusReport without an ID
/test/unit/status_report_test.rb:17:in `test_saving_with_a_date_doesn't_override'
```

什么？嗯，你可能已经明白了，但添加验证会在其他测试中引起问题。4 具体来说，由其他测试创建且未设置任何文本字段的状态报告现在保存失败，因为它们无效。诚然，这很烦人，因为这并非代码中的真正回归：浏览器中的实际代码可能仍然工作正常。更确切地说，构成有效 StatusReport 的定义发生了变化，现在绊倒了使用数据不够健壮的旧测试。

修复失败的测试很简单。要修复 test/unit/status_report_test.rb 中的两个测试，请将参数 (:today => "t", :yesterday => "y") 添加到每个 StatusReport.new() 方法调用中，得到如下内容：

```
Download huddle/test/unit/status_report_test.rb
Line 1
test "saving a status report saves the status date" do
 actual = StatusReport.new(:today => "t", :yesterday => "y")
 actual.save
 assert_equal(Date.today.to_s, actual.status_date.to_s)
 end

test "saving with a date doesn't override" do
 actual = StatusReport.new(:status_date => 10.days.ago.to_date,
 :today => "t", :yesterday => "y")
 actual.save
 actual.reload
 assert_equal(10.days.ago.to_date.to_s, actual.status_date.to_s)
 end
```

这在报告中放入了足够的数据以使测试通过——我们不需要关心数据实际是什么。对于 Rails 2.x，需要在 test/functional/status_reports_controller_test.rb 中做类似更改：

```
Download huddle/test/functional/status_reports_controller_test.rb
test "should create status report" do
 assert_difference('StatusReport.count') do
 post :create, :status_report => { :today => "t", :yesterday => "y" }
 end
 assert_redirected_to status_report_path(assigns(:status_report))
 end
```

4. 在 Rails 2.x 中，你还会在 StatusReportTest 的 create 动作测试中遇到测试失败，原因是生成的测试行为存在差异。在 Rails 3 中，该动作会根据 fixture 数据传递默认值，因此验证有效。在 Rails 2 中，生成的测试会向控制器传递一个空哈希。




现在，所有测试又都通过了。坦率地说，这正是让人对测试产生反感的事情：有时候，回头去修改那些旧测试似乎是一大堆琐碎工作。嗯，确实如此。有几种方法可以减少这种烦恼，同时保留测试优先带来的好处。

一个有用的技巧是保持编写测试和编写代码之间非常紧密的循环，并频繁运行测试套件（理想情况下，我们会使用 autotest 或类似的持续测试执行工具连续运行它，第 19.3 节，使用 Autotest，第 309 页）。循环越紧密，每次来回编写的代码行数越少，就越容易发现和追踪这些结构性测试问题。

其次，更具体地针对这类验证问题，使用某种工厂工具或通用设置方法来生成结构良好的默认数据，可以更轻松地使数据与不断变化的有效性定义保持同步。关于该主题的更多内容在第 6.4 节，使用工厂修复固件，第 86 页。

无论如何，修复旧数据是个干扰项：我们有一个更大的问题。记住，我们希望只有当今天和昨天都为空白时，状态才无效。我们需要编写几个后续测试来确认我们没有走得太远。测试放在 test/unit/status_report_test.rb 中。

```
Download huddle/test/unit/status_report_test.rb
```

```
test "a report with yesterday blank is valid" do
  actual = StatusReport.new(:today => "today", :yesterday => "")
  assert actual.valid?
end
```

```
test "a report with today blank is valid" do
  actual = StatusReport.new(:today => "", :yesterday => "yesterday")
  assert actual.valid?
end
```

哎呀。

```
1) Failure:
test_a_test_with_today_blank_is_valid(StatusReportTest)
[/test/unit/status_report_test.rb:36]:
<false> is not true.

2) Failure:
test_a_test_with_yesterday_blank_is_valid(StatusReportTest)
[/test/unit/status_report_test.rb:31]:
<false> is not true.
```

此时，我们想转向自定义验证，因为 Rails 提供的验证函数不能完全满足我们的需求。

将 app/models/status_report.rb 中的验证行替换为以下对普通 validate() 的调用及其关联方法：

```
Download huddle/app/models/status_report.rb

validate :validate_has_at_least_one_status
def validate_has_at_least_one_status
  if today.blank? && yesterday.blank?
    errors[:base] << "Must have at least one status set"
  end
end
```

我们又回到了通过状态。5 顺便说一句，这是本章中我们看到的第一个在 Rails 3 和 Rails 2 之间不同的代码行。前面的是 Rails 3 的写法。在 Rails 2 中，错误是通过 errors.add_to_base() 方法调用添加的。

关于测试什么以及何时测试，这里有几点说明：

- 这里的一般情况非常重要。始终尝试从两边测试边界。如果你在测试管理员应该看到某个链接，你也需要测试普通用户看不到它。只有当你的测试从两边覆盖需求边界时，才能对你的应用程序给出准确的图景。

- 虽然我们不需要专门测试 Rails 验证方法，但我们确实需要验证模型对象在某个状态下是无效的这种运行时行为。在严格的 TDD 过程中，正是有效性测试促使我们最初添加 Rails 验证方法。

- 是否回头添加控制器测试来验证无效对象的行为是一个悬而未决的问题。作为常规做法，我们使用模拟对象在控制器脚手架中插入一个通用测试来覆盖一般失败情况（在第 7 章，使用模拟对象，第 101 页中有详细说明），这意味着我们不需要为每一种可能的模型失败类型都回头测试控制器行为，当然，除非每个特定的失败实际上都规定了不同的控制器行为。

5. 一位早期的审稿人指出，这实际上可以使用核心 Rails 验证来完成，即一对带有 if 选项的 validates_presence_of 调用。

现在，这可能看起来是一大堆工作，因为我们以极其详细的方式经历了每一步。但实际上，每个这样的测试周期都非常快——对于像这样的相对简单的测试，在五到十五分钟范围内。

### 3.4 安全现在！

让我们来看看 Huddle 的登录和安全模型，它们使用 Devise gem。Devise 有自己的一套测试，所以我们不需要为登录和登出的基本行为编写测试。我们确实需要编写测试来覆盖应用程序特定安全模型的部分内容，即谁可以查看和编辑哪些不同的东西。假设我们的身份验证要求如下：

- 用户必须登录才能查看或创建状态报告。
- 用户必须始终选择一个当前项目。目前，任何用户都可以查看和创建任何项目上的状态报告。将用户分配给项目以后可能会发生，也可能不会。目前，我们不关心。
- 用户只能编辑自己的报告。同样，以后可能会有管理员功能，也可能没有；我们到时候再处理。

要在整个应用程序中强制执行 Devise 登录，我们需要在 ApplicationController 中添加以下内容。稍微偏离常规程序，我们将先在代码中实现强制登录。

```
Download huddle/app/controllers/application_controller.rb
before_filter :authenticate_user!
```

为什么不先做测试？这是因为大部分功能已经由 Devise 测试过了，而且身份验证模型非常基础且应用范围广泛。如果和当登录模型变得更复杂时（例如，如果有不需要登录的公开报告），我们就会开始添加一些测试。

尽管没有添加任何新测试，仅仅添加登录要求就突然导致大量测试失败。运行 rake，单元测试通过，但控制器测试……嗯：

```
15 tests, 0 assertions, 0 failures, 15 errors
```

测试失败全都归因于登录要求：每个控制器测试现在都被重定向到登录页面。我们希望所有测试都在活跃登录的上下文中进行。

为了让 Devise 与我们的测试配合良好，我们需要做两件事。首先，我们需要将以下行添加到 test/test_helper.rb 文件的底部。请注意，这位于测试助手文件中已定义的 ActiveSupport::TestCase 类 _外部_。

```
class ActionController::TestCase
  include Devise::TestHelpers
end
```

然后，在同一文件的 ActiveSupport::TestCase 声明体中，添加以下方法：

```
def login_as_one
  sign_in(users(:one))
end
```

在需要登录的两个控制器测试中（即 ProjectsControllerTest 和 StatusReportsControllerTest），将以下行放在类声明顶部的测试类内部：

- setup :login_as_one

这是我们第一次使用 Rails 2.2 及更高版本中实现的 setup/teardown 机制；你可以在第 2.5 节，测试运行时会发生什么？，第 34 页中更详细地了解该机制。login_as_one() 方法在控制器中的每个单独测试之前被调用，使用 Devise 提供的伪造用户登录机制。Setups 按声明顺序调用，这就是为什么我们不能只将此 setup 行放在测试助手中并只声明一次。如果我们尝试这样做，login_as_one() 方法会在实际控制器测试类的 setup 之前被调用。由于控制器测试 setup 尚未被调用，用于测试的 session 对象尚未创建，login_as_one() 方法会导致错误。

Devise 机制很简单。对 login_as_one() 的调用直接调用 Devise 的 sign_in()，它模拟一个假用户登录。

设置就绪后，测试再次通过。





### 3.5 应用安全

既然现在要求用户登录，创建状态报告的表单就不应该再将 `user_id` 作为表单条目，因为当前登录用户被假定为创建者。同样，虽然我们尚未指定设置机制，但 `project_id` 始终是一个隐式的当前项目，也不需要在表单中指定。这引导我们进行一个新测试……嗯，实际上是对现有测试的编辑。在 `test_helper.rb` 中，添加以下辅助方法以在测试会话中设置当前项目：

```ruby
# Download huddle3/test/test_helper.rb

def set_current_project(symbol)
  @request.session[:project_id] = projects(symbol).id
end
```

然后修改先前编写的状态报告测试，从几页前编写的测试中移除项目和用户：

```ruby
# Download huddle3/test/unit/nd/status_reports_controller_test.rb

test "creation of status report with data" do
  set_current_project(:one)
  assert_difference('StatusReport.count', 1) do
    post :create, :status_report => {
      :yesterday => "I did stuff",
      :today => "I'll do stuff"
    }
  end

  actual = assigns(:status_report)
  assert_equal(projects(:one).id, actual.project_id)
  assert_equal(users(:one).id, actual.user_id)
  assert_equal(Date.today.to_s(:db), actual.status_date.to_s(:db))
  assert_redirected_to status_report_path(actual)
end
```

第一个代码片段中创建的测试辅助方法（如前面第2行所示）在测试会话中设置当前项目；目前，我们不关心没有UI方式来设置当前项目。

现在，本书这一部分的初稿实际上将其作为一个单独的测试提出；作为一般规则，除非代码的某些更改实际上破坏了现有测试，否则编辑现有测试不是个好主意。但在这种情况下，原始测试的行为确实很危险，必须更改——我们根本不希望承认表单中的 `user_id`，以防止恶意用户以你的好名义发布恶意内容。因此，我们编辑现有测试。

### 3.6 惩罚恶棍

是时候惩罚那些试图通过在表单提交中输入他人 user_id 来绕过网站的作恶者了。目前，基于前面的代码，提交的 ID 被忽略，而是使用实际登录的用户。但为什么不踢出任何试图伪造 user_id 的用户呢？status_reports_controller_test.rb 中的测试如下所示：

```ruby
# Download huddle3/test/functional/status_reports_controller_test.rb

test "redirect and logout if the user tries to snipe a user id" do
  noel = User.create!({:email => "railsrecipscrip...@gmail.com",
                       :password => "banana", :password_confirmation => "banana"})
  set_current_project(:one)
  assert_no_difference("StatusReport.count") do
    post :create, :status_report => {
      :user_id => noel.id,
      :yesterday => "I did stuff",
      :today => "I'll do stuff"
    }
  end
  assert_nil session[:user_id]
  assert_redirected_to(new_user_session_path)
end
```

这个测试与前一个测试有几处不同。在第7行，我们将新创建用户的 user_id 添加到了参数中。在第5行，我们明确测试 StatusReport.count 不会改变——即不会创建新报告。最后，第11行和第12行断言用户被登出并弹回登录页面。

该测试目前有几处会失败（尽管从长远来看将其保留为一个测试是合理的）。最好一次修复一处。第一个失败是 assert_no_difference() 调用，因此我们需要阻止新对象的创建。

第一次尝试有两个问题。首先，它很丑陋。其次，它不起作用：

```ruby
def create
  if params[:status_report][:user_id].nil? ||
     (params[:status_report][:user_id] == current_user.id)
    params[:status_report].merge!(:user_id => current_user.id,
      :project_id => current_project.id)
    @status_report = StatusReport.new(params[:status_report])
  end
  respond_to do |format|
    if @status_report && @status_report.save
      flash[:notice] = 'StatusReport was successfully created.'
      format.html { redirect_to(@status_report) }
      format.xml  { render :xml => @status_report, :status => :created,
        :location => @status_report }
    else
      format.html { render :action => "new" }
      format.xml { render :xml => @status_report.errors,
        :status => :unprocessable_entity }
    end
  end
end
```

在第2-6行，我们试图仅在存在用户 ID 时创建对象；如果 ID 与当前用户不同，则对象的存在是第9行保存测试的前提。

它不起作用，因为在失败情况下，代码尝试渲染 new 动作，而这假设了 @status_report 的存在。我们可以尝试在第16行将其改为重定向，但那是条死胡同，我们很快就得放弃。让我们尝试一个更通用的解决方案：

```ruby
def create
  if params[:status_report][:user_id] &&
     params[:status_report][:user_id] != current_user.id
    sign_out(current_user)
    redirect_to new_user_session_path
    return
  end
  params[:status_report].merge!({ :user_id => current_user.id,
    :project_id => current_project.id })
  @status_report = StatusReport.new(params[:status_report])
  respond_to do |format|
    if @status_report.save
      flash[:notice] = 'StatusReport was successfully created.'
      format.html { redirect_to(@status_report) }
      format.xml { render :xml => @status_report, :status => :created,
        :location => @status_report }
    else
      format.html { render :action => "new" }
      format.xml { render :xml => @status_report.errors,
        :status => :unprocessable_entity }
    end
  end
end
```

现在所有测试都通过了。第2行的 if 语句拦截无效表单，登出和重定向发生在那里，第6行的 return 防止进一步处理。

将其变成一个更通用的方法会很好——问题是，如果我们只是将初始 if 语句转换为辅助方法，return 语句仍然需要在实际的控制器动作中。如果不这样做，动作将继续处理，我们会得到双重渲染错误。

这是一个解决方案：方法的通用部分放在 ApplicationController 中。它对当前用户的 ID 执行相同的测试，如果不匹配则执行登出和重定向，并返回 true。

```ruby
def redirect_if_not_current_user(user_id)
  if user_id && user_id != current_user.id
    sign_out(current_user)
    redirect_to new_user_session_path
    return true
  end
  false
end
```

控制器方法现在需要获取该结果并用它来停止自身处理。

```ruby
# Download huddle3/app/controllers/status_reports_controller.rb

def create
  redirect_if_not_current_user(params[:status_report][:user_id]) and return
  params[:status_report].merge!(:user_id => current_user.id,
                                :project_id => current_project.id)
  @status_report = StatusReport.new(params[:status_report])

  respond_to do |format|
    if @status_report.save
      format.html { redirect_to(@status_report,
                                :notice => 'Status report was successfully created.') }
      format.xml  { render :xml => @status_report, :status => :created,
                                :location => @status_report }
    else
      format.html { render :action => "new" }
      format.xml { render :xml => @status_report.errors,
                                :status => :unprocessable_entity }
    end
  end
end
```

关键在于第2行：它调用通用方法，如果结果为 true 则返回。那个版本最易读，即使有点像 Perl。我们也可以尝试以下方法：

```ruby
return if redirect_if_not_current_user(params[:status_report][:user_id])
```

或者：

```ruby
if redirect_if_not_current_user(params[:status_report][:user_id])
  return
end
```

或者，我们可以尝试在控制器顶部使用 `before_filter`：

```ruby
before_filter :redirect_if_not_current_user, :only => [:create]
```

在这种情况下，`create()` 方法中不需要任何内容，但辅助方法需要以几种方式更改。首先，返回值需要翻转：如果发生重定向则返回 `false` 以停止进一步处理，如果用户正常则返回 `true`。其次，过滤器方法不能接受参数，因此从 `params[:status_report][:user_id]` 的提取需要在过滤器方法本身中进行。

经过该重构后，测试再次通过。

安全测试通常物有所值——安全测试相对容易编写，因为在许多情况下，我们只是测试重定向到登录页面或关键数据未显示。诀窍是



富有创造力，并尝试想出有人可能会用来提交数据以让我们的应用程序困惑的所有古怪方式。

### 3.7 路线图

本章中，我们启动了一个新的 Rails 应用程序，并使用测试驱动开发编写了该应用程序的前几个功能。我们向控制器添加了功能，将其移动到模型中，并更严格地验证了模型。我们还测试并添加了身份验证逻辑。

不过，我们还没有完整浏览 Rails 核心 TDD 流程。在下一章中，我们将探讨视图逻辑，并展示如何在 Rails 中使用 TDD 从头到尾创建一个功能。

## 第 4 章

## TDD，Rails 风格

既然我们已经掌握了一些成功的测试/代码/重构循环，我们将通过一个更复杂的 TDD 示例，这次向应用程序添加显示逻辑。在这个示例中，我们将在控制器、模型和视图之间逐层级联我们的测试。

### 4.1 现在来写视图测试

我们已经测试了一些模型逻辑和一些控制器逻辑，但为了完成初始数据录入功能，我们仍然需要编写两个视图测试。我们希望验证生成的表单确实包含 create() 方法所期望的字段名——这个小小的漏洞是问题在原本严密的 Rails TDD 流程中溜走的最简单方式之一。然后让我们测试项目显示页面是否确实显示了该项目的状态报告时间线。

测试视图逻辑与测试模型或控制器逻辑略有不同。它更具印象性，精确度较低。测试视图时，重要的是要牢记指定应用程序逻辑这一更大的目标，而不要花费大量时间试图让视图测试变得极其完整和正确。编写详细但对测试套件覆盖率贡献不大的视图测试很容易，而且这些测试一旦网页设计师对 HTML 代码稍加挑剔就容易出错。

### 让流行文化引用为你所用

这可能是我在这本书中给出的最荒谬的建议，但当我为具有某种关系的用户创建测试数据时，我发现给这些用户起一些有参考意义的名字很有价值——例如，Fred 和 Barney、Homer 和 Marge，或者 Lois 和 Clark。这个简单的技巧有助于在脑海中理清各种测试数据之间预期的关系。显然，你可能会过度使用，而且团队中总会有人不了解这个引用。这听起来很傻，但至少，当你查看代码时，它会不时让你会心一笑。

这些问题在第 9 章 *测试视图* 第 139 页中有更完整的介绍，但在我们着手进行两组视图测试时，这里有三个需要牢记的提示。

- 尽可能将视图逻辑移至辅助方法中。在核心 Rails 设置中，单独测试一个辅助方法比单独测试一个视图局部模板要容易得多（尽管如果你使用 RSpec，可以直接测试视图局部模板——更多内容请参见第 12 章 *RSpec* 第 186 页）。另一方面，将视图代码从 HTML/ERb 移到 Ruby 方法中，可能会导致纯网页设计团队手持火把和干草叉来找你麻烦。所以要小心。

- 请记住，视图测试的目的是让开发者验证应用程序逻辑的正确性。自动化视图测试（在 Rails 中，实际上根本无法）不能替代亲自浏览网站并检查事物是否对齐且外观良好。

- 在 *语义* 层面进行测试，而不是显示层面。为视图的元素大方地分配 DOM ID 和类，并测试这些元素的存在，而不是实际文本。显然，有局限性；有时实际文本至关重要。但 DOM ID 测试的优势在于，每当内容团队更新文本或设计师更改 CSS 样式时，它都不会出错。

我们的第一个视图测试将仅验证表单元素是否按我们想要的方式实际存在，这意味着控制器将自动添加的属性不应该出现在表单中。在核心 Rails 测试结构中，此测试与控制器一起放在 `test/functional/status_reports_controller_test.rb` 中：

```ruby
# Download 'huddle3/test/functional/status_reports_controller_test.rb'
test "new form has expected elements" do
  get :new
  assert_select "form#new_status_report[action=/status_reports]" do
    assert_select "#status_report_project", :count => 0
    assert_select "#status_report_user", :count => 0
    assert_select "textarea#status_report_today"
    assert_select "textarea#status_report_yesterday"
    assert_select "#status_report_status_date_1", :count => 0
  end
end
```

这是一个相当直接的视图测试，它在第 2 行模拟对新状态报告表单的 GET 请求，然后使用 assert_select() 来验证调用输出的几个特性。assert_select() 方法有大约七十一种不同的选项，所有这些都在第 9 章 *测试视图* 第 139 页中被详细介绍。目前，需要记住的基本点是，assert_select() 的第一个参数是类似 CSS 的选择器，其余参数是关于输出中与选择器匹配的元素的断言。¹ 就我们的目的而言，最有用的选项是 :text，它可以是字符串或正则表达式。如果指定了此选项，将检查与选择器匹配的标签的内部内容，看是否有任何内容与参数匹配。第二个最有用的选项是 :count，它是视图中与选择器匹配的元素数量。如果未指定 :count，则预期至少有一个匹配项。如果指定了 :count 和 :text，则 :count 是同时匹配选择器和文本的项目数量。

¹ assert_select() 的一个方便功能是它会解析 HTML 标记，如果 HTML 格式不正确（例如，缺少结束标签），它会发出警告。

你还可以使用块嵌套 assert_select() 调用；此步骤增加了额外的约束，即块内的断言必须全部在与外部 assert_select() 匹配的标签主体内为真。此约束也可以在单个 assert_select() 调用中使用复合选择器（如 `ul > li`）来描述。在前面的测试中，外部 assert_select() 匹配一个表单标签，其 ID 和 action 按照 Rails 约定是我们为新表单动作所期望的。所有其他 assert_select() 调用都验证该表单标签内的元素。具体来说，我们正在测试不会有任何类型的项目、用户或日期标签，并且会有针对昨天和今天状态报告字段的文本区域输入标签。

关于这些测试的确切结构可能会有各种争论。我们选择根据 DOM ID 测试表单字段，因为 Rails 对 ID 和标签的 name 字段有统一的模式。对我来说，DOM ID 与 `assert_select()` 语法配合得稍微好一些。² 不过，一个不了解 Rails 约定的程序员可能会导致错误而不使此视图测试失败。尽管如此，追查视图可能出错的每一种方式将耗尽我们所有的精力，永无止境：尽量将视图测试限制在可能是错误或回归来源的事物上。

2. 另一种方法是说这些测试应该直接跟踪 name，例如 `assert_select 'textarea[name = ?]', 'status_report[today]'`。

通过测试非常简单：只需删除项目、用户和日期的表单元素即可。然而，与模型测试不同，即使测试通过，此视图也绝不适合用于生产应用程序。你需要样式；Rails 脚手架 HTML 并非最佳——诸如此类的事情。. . .

从服务器端逻辑的有限角度来看，此时该功能基本完成，但无论我们认为测试有多完整，都必须进入浏览器进行测试。测试很棒，但如果代码在浏览器中无法工作，用户不会在意我们的代码覆盖率。编写测试可以最大限度地减少我们在浏览器中循环的时间，但自动化测试绝不意味着我们可以停止使用浏览器。

但在本教程世界中，让我们继续介绍 Huddle 中整个项目的显示功能。到目前为止，我们已经介绍了 Rails TDD 的主要功能，并测试了模型、控制器和视图，但我们只是孤立地测试了它们。为了结束本次演练，让我们处理一个稍大的功能片段，并展示在构建应用程序的完整切片时，你如何在代码和测试之间，以及在不同类型的测试之间来回切换。

### 4.2 测试项目视图：测试级联

在 Huddle 中，项目页面应该显示该项目的状态报告时间线。此功能至少需要一个控制器和一个视图





开始测试，之后我们可能会使用一些模型测试。我们需要一些状态报告数据来进行这个测试，而且我们尚未讨论过测试夹具。为了让这些测试能够运行，我们首先需要将一些示例数据放入测试中，然后使用这些数据来指定应用程序的行为。

### 测试视图

要测试视图，我们需要一些夹具数据。将以下内容添加到 test/fixtures/projects.yml 以创建一些项目：

```
Download huddle3/test/fixtures/projects.yml
huddle:
  name: Huddle Project
```

我们还需要一些状态报告，放在 test/fixtures/status_reports.yml 中。

```
Download huddle3/test/fixtures/status_reports.yml
one_tue:
  project: huddle
  user: one
  yesterday: Worked on Huddle UI
  today: Doing some testing
  status_date: 2009-01-06

one_wed:
  project: huddle
  user: one
  yesterday: Did Some Testing
  today: More Testing
  status_date: 2009-01-07
```

```
Download huddle3/test/fixtures/status_reports.yml
two_tue:
  project: huddle
  user: two
  yesterday: set up huddle schema
  today: pair programming with one
  status_date: 2009-01-06

two_wed:
  project: huddle
  user: two
  yesterday: sick
  today: trying to pair again
  status_date: 2009-01-07
```

我们可以使用这些夹具数据开始测试。show() 控制器方法应该收集该项目的报告并按日期分组。

将以下内容放入 test/functional/projects_controller_test.rb：

```ruby
Download huddle3/test/functional/projects_controller_test.rb
test "project timeline index should be sorted correctly" do
  set_current_projects(:huddle)
  get :show, :id => projects(:huddle).id
  expected_keys = assigns(:reports).keys.sort.map { |d| d.to_s(:db) }
  assert_equal(["2009-01-06", "2009-01-07"], expected_keys)
  assert_equal(
    [status_reports(:one_tue).id, status_reports(:two_tue).id,
     assigns(:reports)[Date.parse("2009-01-06")].map(&:id)])
end
```

在第 4-5 行，这断言了一个名为 @reports 的对象被创建，其键是找到的报告的日期。第 6-8 行断言每个键包含其报告，并按用户名排序（严格来说，是用户的电子邮件——我们尚未在用户模型中使用名称字段）。

当然，这个测试会失败，因为 assigns(reports) 是 nil。

转到控制器本身，我们将赋值操作推迟到模型中。在 app/controllers/projects_controller.rb 中：

```ruby
Download huddle3/app/controllers/projects_controller.rb
def show
  @project = Project.find(params[:id])
  @reports = @project.reports.grouped_by_day
  respond_to do |format|
    format.html # show.html.erb
    format.xml { render :xml => @project }
  end
end
```

这意味着我们现在需要在 test/unit/project_test.rb 中编写一个模型测试：

```ruby
Download huddle3/test/unit/project_test.rb
test "should be able to retrieve projects based on day" do
  actual = projects(:huddle).reports.grouped_by_day
  expected_keys = actual.keys.sort.map { |d| d.to_s(:db) }
  assert_equal(["2009-01-06", "2009-01-07"], expected_keys)
  assert_equal([
    status_reports(:one_tue).id, status_reports(:two_tue).id,
    actual[Date.parse("2009-01-06")].map(&:id)])
end
```

这直接复制了我们刚刚放入控制器测试中的代码，这引发了一个问题：我们是否需要同时编写控制器测试和模型测试。模型测试很重要，因为它更接近实际实现，也是编写错误情况测试的最简单地方。控制器测试仅增加了一条信息，即模型方法确实被控制器调用——严格来说，控制器测试不需要重新验证模型逻辑。如果需要，你可以从控制器测试中删除模型特定的断言。这是控制器中使用模拟对象调用的经典位置，这将防止控制器测试依赖于模型中的特定代码。模拟对象本身是一个庞大的主题，在第 7 章“使用模拟对象”（第 101 页）中有更详细的介绍。就目前而言，重复的测试不是问题。

- 3. 另一个选择是使用集成测试或 Cucumber 验收测试来替代控制器测试。
- 4. 像 Shoulda 这样的框架可以为关联提供简单的一行测试——在这种情况下，添加这一行可能是值得的。

无论如何，通过这个测试需要一些代码。在 app/models/project.rb 中：

```ruby
has_many :status_reports

def grouped_by_day
  status_reports.by_user_name.group_by(&:status_date)
end
```

此前，这个模型是空白的：我们在这里添加了 has_many 行，因为通过测试需要它。请注意，我们不需要单独测试 has_many 的作用——这本身就是 Rails 框架的一部分。当我们开始为该模型的功能编写测试时，关联行的需求立即显现出来。

实际方法使用了 Rails ActiveSupport 的 group_by()，它返回我们想要的哈希结构。by_user_name 将是 StatusReport 内部的一个命名作用域，用于根据用户的登录名对报告进行排序。在处理这个方法时，很明显这个命名作用域会足够复杂，需要有自己的测试。在 test/unit/status_report_test.rb 中：

```ruby
test "by user name should sort as expected" do
  reports = StatusReport.by_user_name
  expected = reports.map { |r| r.user.email }
  assert_equal ["one@one.com", "one@one.com",
                "two@two.com", "two@two.com"], expected
end
```

你之所以这样做，是因为命名作用域跨越了关联。对于简单的作用域，可能不值得费这个劲，因为该功能大部分由 Rails 覆盖，并且现有测试也很容易覆盖。基本上，如果你担心自己可能写不对作用域，才可能会编写这个测试。

这里有两个重叠的问题：何时测试框架提供的功能，以及何时测试仅由其他已测试方法调用的私有或从属方法。准则是：只有当应用程序的逻辑发生变化时，才需要编写新测试。例如，如果我们从一个已经过测试的较大方法中重构出一个较小的方法，我们就不需要针对较小的方法编写专门的测试——它只是对已测试逻辑的重构。如果从属方法后来增加了额外的逻辑，我们就需要为该方法编写测试。如果在较小的方法中发现了 bug，那么它应该立即拥有测试。

`app/models/status_report.rb` 中的作用域如下所示：

```ruby
Download huddle3/app/models/status_report.rb
scope :by_user_name, :include => "user",
  :order => "users.email ASC",
  :conditions => "user_id IS NOT NULL"
```

所有测试都通过了。

这是我第一次编写这段代码时实际遵循的顺序：控制器测试、Project 模型测试、Project 模型实现（检查后，一行代码直接写出）、作用域测试，然后是作用域代码（中间关于如何管理用户表有些犹豫不决）。这可能不完全符合测试优先的原则，但在整个过程中，我从未在测试/代码两侧的一边编写超过大约五行代码而不跳到另一边，也从未超过一两分钟不运行测试套件。

这就是 TDD 成功的关键。在代码和测试之间保持紧密的反馈循环：永远不要让其中一方领先太多。

- 5. 在 Rails 2.x 中，该代码将以 `named_scope` 而不是 `scope` 开头。在 Rails 3 中，这也可以写成普通的类查找方法，因为 Rails 3 的 ActiveRecord 组件可以像命名作用域一样组合。

现在我们需要一个真正的视图测试来验证进入视图层的内容是否合理。回到 test/functional/projects_controller_test.rb：

```ruby
Download huddle3/test/functional/projects_controller_test.rb

test "index should display project timeline" do
  set_current_project(:huddle)
  get :show, :id => projects(:huddle).id
  assert_select "div[id ^= day]", :count => 2
  assert_select "div#2009-01-06_day" do
    assert_select "div[id ^= report]", :count => 2
    assert_select "div#?", dom_id(status_reports(:one_tue))
    assert_select "div#?", dom_id(status_reports(:two_tue))
  end
  assert_select "div#2009-01-07_day" do
    assert_select "div[id ^= report]", :count => 2
    assert_select "div#?", dom_id(status_reports(:one_wed))
    assert_select "div#?", dom_id(status_reports(:two_wed))
  end
end
```

继续着眼于视图层的语义级测试的思路，这个测试检查每个日期是否有一个 div 标签，并且该标签内部是否为每个状态报告有一个 div 标签。即使加入 div 可能也过于具体——这些可能是表格行或其他内容。计数测试是为了防止出现比预期更多的内容，而仅测试已知标签的存在无法捕捉到这一点。在此例中，我们还在测试是否正好有两天的报告，并且每天有两个报告。这是为了与我们刚刚设置的夹具数据相匹配，并快速展示夹具的一个弱点——对夹具数据的更改可能会破坏此测试。

此外，为了使其工作，请在 test/test_helper.rb 的类定义中添加这一行：

```ruby
Download huddle3/test/test_helper.rb

include ActionController::RecordIdentifier
```

这使我们可以在测试中使用 dom_id() 方法，这很方便。

- 6. 在 Rails 2.x 中，使用 `include ActionView::Helpers::RecordIdentificationHelper` 这一行来包含模块。





姑且不论视图代码有无数种方式能通过这项测试的字面要求却违背其精神，通过测试的视图的基本结构如下，位于 `app/views/projects/show.html.erb`：

```erb
<h2>Status Reports for <%= @project.name %></h2>
<% @reports.each do |date| %>
  <div id="<%= date.to_s(:db) %>">
    <h3>Reports for <%= date.to_s(:long) %></h3>
    <% @reports[date].each do |report| %>
      <div id="<%= dom_id(report) %>">
        Yesterday I: <%= report.yesterday %>
        Today I will: <%= report.today %>
      </div>
    <% end %>
  </div>
<% end %>
```

这为每个日期提供了一个 div，并为每个单独的报告提供了一个嵌套 div。

### 4.3 目前为止，一切顺利

到此为止，我们已经完成了 Rails 测试驱动开发的初步概览。你应该能够向 Rails 应用程序添加测试；使用测试夹具数据；测试你的控制器、模型和视图；并了解 TDD 快速测试/代码反馈循环在实践中是如何工作的。

本书其余部分根据被测试的应用程序部分进行划分。第二部分涉及测试 ActiveRecord 模型、通过测试夹具和工厂将数据导入测试，以及其他与数据相关的主题。第三部分讨论测试控制器、视图和辅助方法，每个部分都有一些特殊机制来简化此过程。

主要的第三方测试框架 Shoulda 和 RSpec 在第四部分中讨论，而第五部分涵盖集成测试，既包括使用 Rails 本身，也包括使用 Webrat 和 Cucumber 等外部工具。最后，第六部分讨论如何评估和改进你的测试，包括使用覆盖率测试、管理性能和故障排除。

## 第二部分

## 测试应用程序数据

## 第 5 章

### 使用 Rails 单元测试测试模型

典型 Rails 应用程序中绝大多数数据都是通过连接到 SQL 数据库的 ActiveRecord 对象来访问的。这些对象使用 *模型测试* 进行测试。模型测试（Rails 核心称之为 *单元测试*）是 Rails 测试功能中最基本的层级，也就是说，它们最接近 Ruby 的 `Test::Unit`，也是控制器和视图测试结构所建立的基础。Rails 中的模型测试就是 `Test::Unit` 加上在测试夹具中设置数据的能力；用于描述设置、拆卸和测试的块语法；以及几个额外的断言方法。你编写的模型测试放在 `test/unit` 目录中。<sup>1</sup> 我们从模型测试开始探索 Rails 堆栈，因为模型测试对 Rails 特定功能的依赖最少，通常也是开始测试应用程序最容易的地方。稍后，我们将继续进行控制器测试、视图测试、集成测试和其他 Rails 工具。

### 5.1 模型测试中可用的内容

Rails 模型测试是 `ActiveSupport::TestCase` 的子类，而后者是核心 Ruby `Test::Unit::TestCase` 的子类。模型测试还混合了一些来自 Rails 核心的模块以提供额外功能。总而言之，以下功能被添加到 Ruby 单元测试中，使其成为 Rails 模型测试（如我们在第 8 章 *使用功能测试测试控制器*，第 128 页中将看到，控制器测试有更多添加内容）：

- 在每个测试之前从测试夹具加载数据的能力。
- 受 Shoulda 和 RSpec 启发的测试语法：`test "do something" do`。
- 多个设置和拆卸块语法，详见第 2.3 节 *设置和拆卸*，第 29 页。
- `assert_difference()` 和 `assert_no_difference()` 方法。
- `assert_valid()` 测试，用于验证 ActiveRecord 模型是——请拭目以待——根据该模型的规则有效。
- 通过将测试用例设为 `ActiveRecord::TestCase` 的子类，可以访问的一些鲜为人知的数据库辅助方法：`assert_date_from_db()`、`assert_sql()`、`assert_queries()` 和 `assert_no_queries()`。这些方法在 Rails 核心测试系统内部使用，似乎在核心之外价值不大。
- 所有 Rails 生成的模型测试所需且属于你应用程序的一部分的 `test/test_helper.rb`，向 `ActiveSupport::TestCase` 注入了一些额外方法。[^2] 这是放置所有测试所需的通用设置和断言方法的好地方。

[^1]: 顺便说一句，还有其他人觉得 `app/controllers` 和 `app/models` 是复数，而 `test/functional` 和 `test/unit` 是单数，这很奇怪吗？

[^2]: 在 Rails 2.2 之前，注入是针对 `Test::Unit::TestCase` 的，即使在 Rails 2.1 中，模型测试也已经在使用 `ActiveSupport::TestCase` 了。

### 名字里有什么，第一部分

Rails 模型的测试通常被称为 *单元测试*，但尽管我讨厌吹毛求疵和过于技术化，我更喜欢称它们为 *模型测试*。（我骗谁呢，我 *热爱* 吹毛求疵和过于技术化。）我的基本问题是，*单元测试* 有一个特定含义，取决于你如何看待，它要么包括 Rails 功能测试，要么两种测试都不包括。（例如，Jay Fields 认为 Rails 模型测试不算真正的单元测试，因为它们需要外部数据库。）就我个人而言，我发现使用 *单元测试* 作为所有开发人员测试的通用术语，使用 *模型测试* 来指实际验证 Rails 模型的测试，会不那么令人困惑。

### 5.2 模型测试中测试什么

模型。下一个问题？

### 5.3 好吧，幽默鬼，什么是好的模型测试类？

目标是让每个模型的单独测试文件覆盖该模型中几乎 100% 的代码。其他模型或控制器测试可能会偶然接触到模型中的代码，但这不能替代在其自身测试文件中对特定模型进行有效测试。测试应尽可能接近所描述的代码。

你不需要为 belongs_to 或 has_many 等关系的存在编写单独的测试——Rails 已经彻底测试了这些功能，如果你没有预期的关系，到处都会出现失败。[^3] 关系的存在应由需要该关系才能提供功能的测试来驱动。你应该编写测试来覆盖验证，以确保有效对象和无效对象之间的差异符合你的预期。命名作用域介于关系和方法之间。简单的命名作用域可能可以像关系一样处理，但任何复杂的内容——例如带有 lambda 块的内容——可能都应该进行测试。有关详细信息，请参见第 5.5 节 *测试 Active Record 查找器*，第 77 页。

你需要多少个测试？严格的测试驱动答案是，所有新逻辑都应由失败的测试驱动，反之亦然，每个新测试都应该失败并触发新的代码逻辑。典型的进展如下（如果你保持方法较小且简单，你倾向于为每个方法需要更少的测试）：

- 对正常快乐路径情况的一个测试。
- 对代码中每个替代分支的一个测试。在此处重构通常会导致方法被拆分为多个较小的方法。
- 对已知错误情况（例如传入 nil 参数）至少有一个测试，视需要而定。[^4] 我的立场（也许有点古怪）是，只有当你确实需要错误情况执行特定操作，或有理由怀疑预期的错误情况确实被当作错误处理时，才应该包含此内容。

[^3]: Brian Hogan 在审阅中指出——我在此意译——这可能对 Rails 核心的稳定性持过于乐观的看法。确实如此。捕捉这一点的地方可能是在集成测试级别。

[^4]: 我很想就程序员在代码中放入过多错误检查发表一番议论，但这真的不是这个场合。

保持每个单独的测试都很小。在许多情况下，你只需要为单元测试创建一个模型对象。在开始编写测试之前，列出你想要测试的所有情况可能会有所帮助。这没问题，但你仍然希望一次编写并通过一个测试。

如果对方法的单次调用会导致模型中的多个更改，将所有断言放在一个测试中也是可以的；你不必在测试方法中坚持只保留一个断言的纯粹主义者。在这个跟踪系统的示例中，将故事标记为完成会在方法中触发几个不同的更改。将这些断言中的每一个放在不同的方法中可能会很尴尬且难以跟踪。这里有一个示例：

```ruby
test "mark a story complete" do
  story = stories(:incomplete)
  assert_difference "story.task_logs.count", 1 do
    story.complete!(users(:quentinn))
  end
  assert story.completed?
  assert !story.blocked?
  assert_equal(Date.today.to_s(:db), story.end_date)
  assert_equal("completed", story.most_recent_log.end_state)
end
```

相比之下，这是每个测试一个断言的版本：

```ruby
test "mark a story complete and add a task log" do
  assert_difference "story.task_logs.count", 1 do
    stories(:incomplete).complete!(users(:quentinn))
  end
end


test "mark a story complete and the story should be completed" do
  story = stories(:incomplete)
  story.complete!
  assert story.completed?
end
```

等等。公平地说，一次一个测试的测试很冗长，因为我只使用了核心 Rails 方法。使用 *上下文* 和其他一些技巧，这些测试可以写得更紧凑（参见第 11.1 节 *上下文*，第 170 页和第 11.7 节 *单行测试工具*，第 183 页。RSpec 也在第 12 章中描述了类似功能，



RSpec，第 186 页）。使用这些工具编写时，每个测试一个断言的版本比全包式测试版本更易读。

这里存在权衡：将所有断言放在同一测试方法中，可以获得清晰度和内聚性的好处，但会阻止测试独立运行。在全包式测试中，如果 assert story.completed? 失败，你甚至无法进行 assert story.blocked? 的检查。如果所有断言都在单独的测试中，一切都会独立运行，但更难确定测试之间的关系。（多测试版本运行也更慢。）

也就是说，当你编写覆盖方法不同分支或错误测试的单独测试时，它们应该是不同的测试方法（除非方法设置极其简单）：

```
test "full names" do
  ui = User.create(:first_name => "Fred", :last_name => "Flintstone")
  assert_equal("Fred Flintstone", user.full_name)
end
```

```
test "full names with a middle initial" do
  ui = User.create(:first_name => "Fred", :last_name => "Flintstone", :middle_initial => "D")
  assert_equal("Fred D. Flintstone", user.full_name)
end
```

```
test "full name where there's no first name" do
  ui = User.create(:last_name => "Flintstone")
  assert_equal("Flintstone", user.full_name)
end
```

在这种情况下，你确实希望每个测试独立运行：试图将所有分支都塞进一个测试中，未来会非常难以阅读。

### 5.4 断言差异，或不

Rails 添加到基本单元测试的两个断言是常见测试模式的强大替代方案。以下测试断言，在 create() 调用后，用户数比之前多一个：

```
test "creating creates a user" do
  pre = User.count
  User.create(:first_name => "Noel")
  post = User.count
  assert_equal(pre + 1, post)
end
```

使用 assert_difference()，测试可以编写而无需重复调用 User.count()：

```
test "creating creates a user" do
  assert_difference 'User.count' do
    User.create(:first_name => "Noel")
  end
end
```

assert_difference() 的第一个参数是一段 Ruby 代码字符串。该字符串的值使用 eval() 计算。块内的代码被执行，字符串的值被重新计算。默认情况下，期望新值比旧值多一，但你可以通过传入第二个参数来调整此行为，例如 assert_difference('User.count', 0) 用于断言无变化，或 assert_difference('User.count', -1) 用于断言删除一个用户。

如果你想检查多个代码片段，有两种选择。assert_difference() 的调用可以嵌套：

```
test "create a user and a log entry" do
  assert_difference 'User.count' do
    assert_difference 'LogEntry.count' do
      User.create(:first_name => "Noel")
    end
  end
end
```

或者，如果所有片段的差异数相同，可以将片段作为列表传入：

```
test "creating creates a user" do
  assert_difference ['User.count', 'LogEntry.count'] do
    User.create(:first_name => "Noel")
  end
end
```

最后，assert_no_difference('User.count') 是 assert_difference('User.count', 0) 的语法糖。

### 5.5 测试 Active Record 查找器

在 Rails 3 中，你可以将单独的数据库逻辑片段编写为独立方法，并任意组合它们。例如，如果你经常需要，比如说，按电子邮件地址排序的用户、所有活跃用户列表，或者仅从数据库查找调用中获取五个用户，你可以将所有这些编写为独立的查找器方法：5

5. 在 Rails 2 中，你会将这些编写为 named_scopes，这允许以相同方式组合它们。你可以在 Rails 3 中使用 scopes，但所有 ActiveModel 查询的可组合性使得这不那么必要。

```
def self.by_email
  order("email ASC")
end
```

```
def self.active_only
  where(:active => true)
end
```

```
def self.limit_to(x)
  limit(x)
end
```

这些方法随后可以像任何其他 ActiveRecord find() 命令一样使用。

```
User.by_email
User.active_only
User.limit_to(5)
```

但最棒的是，这些方法可以组合，这为你提供了一种非常易读的方式来表达复杂的数据库查询：

```
User.active_only.by_email.limit_to(5)
```

因此，能够组合此逻辑非常棒。但这些方法处于你可能编写的方法与 Rails 核心功能之间的尴尬位置，引发了如何最好地测试你放在 named scope 声明中的功能的问题。以下是一些指导原则。

类查找器通常在重构步骤中提取。在这种情况下，你可能不需要新测试来覆盖该 scope——就像重构中提取的任何其他方法一样，它不是逻辑变更，因此对于 TDD 目的来说，原始测试已经覆盖了它。即便如此，如果查找器方法最终位于与原始方法不同的类中，将处理 scope 的测试逻辑转移到新类中的测试通常很有用。

在测试任何数据库查找行为时，你想要避免的陷阱是测试对数据库的 SQL 调用的性质，而不是测试调用的结果。换句话说，提取 named scope 对象将用于联系数据库的参数并不太难。但是，仅测试你的方法最终以 {:active => true} 作为其查找参数实际上对你没有任何帮助。仅测试参数对数据库行为毫无说明，而你通常想要验证的是实际行为。

以下方法可能会有帮助；它可用于测试任何从数据库提取一组记录的方法（这意味着它对仅影响，比如说，输出排序顺序的方法没有帮助）。此方法使用 Shoulda 语法，将待测查找器方法作为符号、传递给方法的任何参数，然后是一个块：

```ruby
def self.should_match_find_method(named_scope, *args, &block)
  should "match a find method #{named_scope}" do
    ar_class = self.class.model_class
    found_objects = ar_class.send(named_scope, *args)
    assert !found_objects.blank?
    found_objects.each do |obj|
      assert block.call(obj)
    end

    unfound_objects = ar_class.all - found_objects
    assert !unfound_objects.blank?
    unfound_objects.each do |obj|
      assert !block.call(obj)
    end
  end
end
```

这段代码做三件事。首先，在第 3 行和第 4 行，它提取正在测试的模型类，并在该模型类上调用查找方法，从而得到一组该方法的实例。然后在第 5–8 行，匹配对象列表中的每个实例都要针对块进行测试，并且必须返回 true 才能使测试通过。同样重要的是，第 11–14 行将块针对方法未返回的所有实例运行，并断言块对每个实例都返回 false。

此测试的示例用法可能如下——请注意，该测试是一个类级方法，并假设用户群已在 setup 中创建：

```ruby
setup :create_users

def create_users
  active_user = User.create(:active => true)
  inactive_user = User.create(:inactive => true)
end

should_match_find_method :active_only { :active == true }
```

此测试验证 named scope 是否正确地将所有用户分为活跃和非活跃组。你不需要为这个测试创建几十个用户对象——你只需要每个类别至少有一个。创建额外对象只会减慢测试速度。这种测试风格的一个好特性是，测试对新对象的创建具有相对强的鲁棒性。例如，如果你在测试中还有 fixture 数据，fixture 中创建的任何新用户都会被简单地分到正确的组并进行验证。测试将继续通过。

### 5.6 接下来的内容

Rails 单元测试并不是测试数据的唯一重要部分。在本部分的剩余章节中，我们将比较 fixture 数据与 factory 数据，并了解何时使用其中一种。我们将展示如何使用模拟对象来测试应用程序中原本可能难以触及的部分。并且，我们将介绍一些棘手的数据类型，例如日期和时间，这些数据尚未完全覆盖测试。




## 使用 Fixtures 和 Factories 创建模型测试数据

Ruby on Rails 支持自动化测试最有价值的方式之一，是使用易于创建的数据，这些数据可供系统中所有测试访问，无论你何时何地编写这些测试。对于经验丰富的 Rails 程序员来说，有时很难回想起 YAML fixtures 曾经多么令人兴奋。你只需设置一次数据？用简单的格式？而且它始终都在？太棒了。

随着时间的推移，对 fixtures 的热情会稍有减退，但 fixtures 仍然是将数据放入测试的一种快速简便的方法。在本章中，我们将讨论如何使用 fixtures，然后讨论 fixtures 的问题。Fixtures 的许多缺陷已通过各种使用 *factory* 模式创建数据对象的工具得到解决。我们将讨论这些 factory 工具以及使用它们与使用 fixtures 的区别。

### 6.1 定义 Fixture 数据

一个 *fixture* 是测试开始时已知存在的基线或固定状态。固定状态的存在使得可以编写基于该特定数据集做出假设的测试。在 Rails 中，开箱即用的 fixtures 定义在一组 YAML 文件中，这些文件会自动转换为 ActiveRecord 对象，并在每个测试中加载。

在正常情况下，应用程序中的每个模型都会有一个关联的 fixture 文件。Fixture 文件采用 YAML 格式，这是一种数据描述格式，常被用作比 XML 更易于输入的替代方案。¹ YAML 语法的细节远超本书范围，且与 fixtures 大体无关——YAML 包含许多我们无需关心的高级功能。

Fixture 文件中的每个条目都以该条目的标识符开头，后跟该条目的属性。以下示例包含假设的 User 类的两个条目，并将放在 test/fixtures/users.yml 中：

```
fred:
  first_name: Fred
  last_name: Flintstone
  email: flintstone@slaterockandgravel.com

barney:
  first_name: Barney
  last_name: Rubble
  email: bubble@slaterockandgravel.com
```

YAML 语法在某些方面让人联想到 Python，既包括用于分隔键值对的冒号（这也是 Ruby 1.9 的一个特性），也包括使用缩进来标记每个条目的边界。第 6 行 barney: 向外缩进两个空格，这向 YAML 解析器指示一个新条目已开始。字符串不需要用引号括起来，尽管如果你觉得这样更易读，加上引号也无妨。² 多行字符串可以通过在属性名所在行放置一个管道字符（|）来指定。然后可以在接下来的几行中编写多行字符串；每一行都必须相对于属性名所在行进行缩进。再次强调，向外缩进表示字符串的结束。

```
fred:
  first_name: Fred
  last_name: Flintstone
  description: |
    Fred is very tall.
    He is not very small.
```

Rails fixture 创建过程使用数据库中的信息将值强制转换为正确的类型。我使用 SQL 格式（yyyy-mm-dd）编写日期，尽管任何 Ruby 的 Date.parse() 可读取的格式都可以。

1. YAML 代表 Yet Another Markup Language，你可能已经知道了。

2. 如果 YAML 解析器会认为字符串存在歧义（例如字符串本身包含冒号后跟一个空格），则需要在字符串周围加上引号。

引入每条记录的标识符随后用于在测试中访问单个 fixture 条目。假设这是 User 类，你可以在整个测试套件中分别通过 `users(:fred)` 和 `users(:barney)` 检索这些条目。除非你喜欢琢磨 `users(:user_10)` 有什么特别之处，否则我建议使用有意义的条目名称，尤其是针对暴露特殊情况的条目：`users(:user_with_no_first_name)`。

一种较旧的机制允许将 fixture 访问为实例变量（在此例中为 `@fred` 和 `@barney`），可以通过在 `test/test_helper.rb` 文件中设置 `self.use_instantiated_fixtures = true` 来启用。这种样式大多已被弃用：它相当慢，并且在加载所有 fixtures 时，要求所有 fixture 条目在所有类中都有不同的名称。然而，该功能仍然存在，你可能偶尔会在（非常）旧的遗留代码中看到它被使用。

与创建 ActiveRecord 模型的常规方式不同，YAML 数据会直接转换为数据库记录，而不经过常规的 ActiveRecord 创建方法。（为了明确，当你在测试中使用数据时，那些是 ActiveRecord 模型——只有将数据最初创建到数据库的过程绕过了 ActiveRecord。）这意味着你不能像在 `create()` 调用中那样，在 fixture 中使用模型的任意方法作为属性。Fixture 属性必须是实际的数据库列，或是在模型中明确定义的 ActiveRecord 关联。从模型中删除数据库列却忘记从 fixtures 中移除它，是导致每个测试都报错的好方法。Fixture 加载机制也会绕过你在 ActiveRecord 上创建的任何验证，这意味着除非你亲自显式测试每个 fixture，否则无法保证加载时 fixture 数据的有效性。

你不需要为 fixture 指定 `id`（尽管如果你愿意也可以）。如果不显式指定 `id`，则会根据条目的 YAML 标识符名为你生成 `id`。如果允许 Rails 生成这些 `id`，你还会获得一个附加好处：一种更简单的方式来指定 fixture 对象之间的关系。如果你的模型与另一个 fixture 文件中的模型有关系，则可以使用关系名称和另一文件中 YAML 条目的标识符来引用该对象。换句话说，如果我们有一个包含以下内容的 `company.yml`：

```yaml
slate:
  name: SlateCo
```

并且我们还有一个 belongs_to :company 的 user 模型，那么我们可以在 user.yml 文件中执行以下操作：

```
fred:
  first_name: Fred
  last_name: Flintstone
  company: slate
```

如果关系是 has_many，则关系中的多个值可以指定为逗号分隔的列表。即使两个对象通过连接表处于 has_and_belongs_to_many 关系中，这也是成立的，尽管 has_many :through 关系确实需要显式指定连接模型条目。

```
fred:
  first_name: Fred
  last_name: Flintstone
  company: slate
  roles: miner, digger, dino_wrangler
```

这非常方便，并且比旧功能有了巨大的改进，旧功能要求所有 id 列都必须显式填充为另一个模型的 id 号。

Fixture 文件也会被解释为 ERb 文件，这意味着你可以拥有像这样的动态属性：

```
fred:
  last_login_time: <%= 5.days.ago %>
```

或者你可以像这样动态指定多个条目：

```
<% 10.times do |i| %>
task_<%=i%>:
  name: "Task <%= i %>"
<% end %>
```

在第二种情况下，请注意标识符仍然需要位于最左列；你不能按照常规 Ruby 风格建议的方式缩进块内部。

### 6.2 加载 Fixture 数据

Fixture 加载由几个带有默认值的参数控制，这些参数在 test/test_helper.rb 文件中设置。最重要的是 fixtures :all 方法调用，它确保所有 fixture 文件在所有测试中都被加载。过去，主流做法是在每个单独的测试文件中声明需要加载哪些 fixtures。当你的模型交织到足以需要在每个测试文件中加载大量 fixtures 时，这变得很烦人，因此随着时间的推移，始终加载所有 fixtures 变成了默认做法。（大胆猜测，这大约是在添加事务性 fixtures 的同时，以最大限度地降低加载所有这些数据的性能开销。）

3. 换句话说，就是 Rails 1.x。你知道，2006 年。

默认情况下，fixtures 只加载一次，每个测试方法都在数据库事务中进行。在测试方法结束时，事务会被回滚，从而恢复初始 fixture 状态。这大大缩短了测试时间^4，除非你的数据库不支持事务（很可能是因为你使用了带有 MyISAM 表的 MySQL）。

4. 我差点写了“这太酷了”，但决定这不够专业。

如果你实际上正在尝试测试应用程序中的事务性行为，Fixture 事务也是一个问题，在这种情况下，Fixture 事务会淹没你试图测试的事务。如果你需要不那么激进的事务行为，可以进入 `test/test_helper.rb` 文件，将赋值 `self.use_transactional_fixtures = true` 中的值改为 `false`。这将更改所有测试的值，但你也可以通过在单独的类中包含该赋值（设置为 false）来按类覆盖该值。没有办法将此行为更改得足够细粒度，以便仅为单个方法使用非事务性行为。

### 6.3 为什么 Fixtures 令人头疼

Fixtures 在刚开始使用时非常棒，但在复杂项目中长期使用会暴露出问题。以下是一些需要注意的事项。

#### Fixtures 是全局的

默认的 Rails 应用程序中只有一组 fixtures。因此，每当你需要处理边界情况时，都想不断向 fixture 集合中添加新数据点，这种诱惑几乎无法抗拒。问题是，每当你因为需要测试左撇子用户向偶然住在斐济的朋友关系用户发送消息会发生什么，或者你需要的任何其他古怪场景而添加一个用户时，其他每个测试都必须处理该数据点成为测试数据一部分的问题。




#### 夹具分散在各处

夹具各自存放在自己的目录中，每个模型都有自己的夹具文件。这没问题，直到你开始需要管理连接，而一个简单的“用户评论与特定文章相关的帖子”的设置很快就会跨越四个不同的夹具文件，且没有简单的方法来追踪关系。在代码结构方面，我非常赞成“小而多”胜过“大而少”，但即使是我，也觉得夹具太分散了。

#### 夹具遥远

如果你基于特定的夹具配置进行复杂测试，最终数据往往基于夹具设置，以至于在阅读测试时，不清楚最终值究竟是如何得出的。你需要回到夹具文件去理解计算过程。

#### 夹具脆弱

当然，一旦你将那个左撇子用户添加到夹具集中，就一定会破坏任何依赖于整个用户群体精确构成的测试——搜索和报告测试在这里是臭名昭著的罪魁祸首。每次添加新示例数据都不得不去修复世界另一端的二十五个测试，这几乎是扼杀团队测试热情最有效的方式之一了。

听起来很糟糕，对吧？其实不然。夹具不仅完全适用于简单项目，Rails社区还通过创建工厂工具来回应夹具的弱点，这些工具可以在创建测试数据时替代夹具。

### 6.4 使用工厂修复夹具

夹具替换系统的目标是解决夹具的三个最大问题——它们是全局的、分散的和脆弱的——并将其转化为优势。我们希望系统具备以下特点：

- *本地*：每个单独的测试都应该有针对该测试需求调整的设置数据。设置数据应尽可能靠近实际测试进行定义。
- *紧凑*：设置数据应该易于且快速生成；否则，懒惰的程序员（比如我）就不会去做。应该能够在几行代码内生成复杂的对象网络。
- *健壮*：测试不应依赖于其他测试中对设置数据的更改。我们甚至应该能够在当前测试中指定更多数据而不破坏其他测试。

通常，解决夹具问题的答案是一个*数据工厂*。

### 6.5 数据工厂

数据工厂背后的理念是：与其精确指定所有测试数据，不如为创建模型的示例实例提供一个蓝图。当你需要特定测试的数据时，调用一个工厂方法，它会根据你的蓝图给你一个元素。你可以覆盖蓝图以指定使测试正常工作所需的任何数据属性。调用工厂方法足够简单，使得在每个测试中设置有用数量的数据成为可能。

最初的工厂工具是 Scott Taylor 的 FixtureReplacement（[http://replacefixtures.rubyforge.org/](http://replacefixtures.rubyforge.org/)）。最近，Shoulda 和其他优秀工具背后的 ThoughtBot 团队提供了 factory_girl（[http://github.com/thoughtbot/factory_girl/tree/master](http://github.com/thoughtbot/factory_girl/tree/master)）。我还喜欢 Pete Yandel 的 Machinist（[http://github.com/notahat/machinist/tree/master](http://github.com/notahat/machinist/tree/master)）。

这三种工具的基本结构相似。每种都提供一种语法来创建工厂蓝图，以及一个用于创建新对象的 API。factory_girl 和 Machinist 还提供一种根据模式创建唯一值流的机制，而 FixtureReplacement 则拥有最灵活的创建语法。

本章将使用 factory_girl 作为工厂工具工作原理的主要示例。具体来说，我们将使用 factory_girl 2.0，在撰写本文时它仍处于 beta 阶段。我选择 factory_girl 是因为它已明显成为这些工具中的心智份额领导者，选择 2.0 beta 是因为我喜欢 2.0 中的精简语法选择。同样处于 2.0 beta 周期的 Machinist 具有非常相似的语法和结构，而 factory_girl 1.3 在功能上类似，但语法更冗长。

### 6.6 安装 factory_girl

要在 Rails 3 项目中安装 factory_girl，你应该通过将以下内容放入 Gemfile 来安装 factory_girl_rails gem：

```ruby
gem 'factory_girl_rails'
```

但是，如果你在 2.0 仍处于 beta 阶段时尝试安装 factory_girl，目前会出现一点版本问题，因为 factory_girl_rails gem 与 1.3 版本绑定。幸运的是，有一些 factory_girl_rails gem 的分支只是更新了其 gem 依赖项。例如：

```ruby
gem 'factory_girl_rails',
  :git => "http://github.com/CodeMonkeySteve/factory_girl_rails.git"
```

当 factory_girl 2.0 正式发布时，所有这些问题都应该会得到解决。如果你正在使用 Rails 2.x 应用程序，可以直接执行以下操作：

```ruby
gem 'factory_girl'
```

或者，在 factory_girl 2.0 仍处于 beta 阶段时，你需要直接从 GitHub 获取 beta 版本，因为仅限 Rails 的扩展专用于 Rails 3。

```ruby
gem 'factory_girl',
  :git => 'http://github.com/thoughtbot/factory_girl.git'
```

在 Rails 3 中，如果已安装，factory_girl 会自动加载。以下名称的工厂文件会自动加载：test/factories.rb、spec/factories.rb、test/factories/*.rb、spec/factories/*.rb。在其他任何位置定义的工厂都需要显式地引入程序中。

### 6.7 创建和使用简单工厂

所有工厂定义都放在对 FactoryGirl.define() 的调用中，它接受一个块。在该块内，可以声明工厂来定义默认数据。工厂接受一个块，你可以在其中按属性定义默认值。

针对我们的 Huddle 网络的一个非常简单示例可能如下所示；每个属性都有一个简单的默认值。我们稍后将介绍关联。默认情况下，蓝图位于 test/factories.rb。

```ruby
FactoryGirl.define do
  factory :project do
    name "Dog Meet Dog Com"
    start_date Date.parse("2009-01-23")
  end
end
```

注意没有等号——这些不是赋值。从技术上讲，它们是函数调用，所以如果将行写成 name('Dog Meet Dog Com') 这样更易读，那就这么做。

在前面的工厂中，所有值都是静态的，并在加载工厂文件时确定。如果你希望在创建单个工厂对象时确定动态值，只需传递一个块而不是值；该块将在每次调用新工厂时求值。

```ruby
FactoryGirl.define do
  factory :project do
    name "Dog Meet Dog Dot Com"
    start_date { Date.today - rand(50) }
  end
end
```

你也可以在工厂中稍后引用先前分配的值，这时这些工厂就开始变得强大了：

```ruby
FactoryGirl.define do
  factory :project do
    name "Dog Meet Dog Dot Com"
    url { "#{name.downcase.gsub(" ", "_")}" }
  end
end
```

这很好的地方在于，即使你自己传入 name，工厂仍然会使用 name 属性中的值来计算 URL：

```ruby
test "factory girl url" do
  soup = Factory.create(:project, :name => "Soups Online")
  assert_equal("soups_online", soup.url)
end
```

在工厂内部，你可以调用模型中任何带有 setter 方法的属性；换句话说，模型中的任何虚拟属性（如 Devise User 模型的 password 属性）都可以使用。

可以用几种不同的方式使用这个工厂。最常见的是使用 factory.create() 方法。

```ruby
setup do
  @project = Factory.create(:project)
end
```

对 create() 的调用将使用工厂文件中定义的默认值创建一个 Project 实例并将其保存到数据库中。你的 ActiveRecord 模型上的验证将被调用。（具体来说，factory_girl 会在返回对象之前对其调用 save()。）

factory_girl 提供了另外三种构建策略，如果你不想实际将新记录保存到数据库，可以使用它们。如果你想要一个真正的 ActiveRecord 实例，只是不保存，请调用 Factory.build(:project)。这


调用 Factory.attributes_for(:project) 不会创建 ActiveRecord 对象；它只是返回工厂定义的属性哈希。这在控制器测试中模拟 HTTP POST 调用时很有用。你也可以尝试 Factory.stub(:project)，它返回一个属性作为存根的对象。如果使用存根版本，那么任何通过该对象尝试访问数据库的调用，例如调用 save()，都会导致错误。

在正常情况下，factory_girl 将 create() 视为默认值，并提供快捷方式 Factory(:project)。你可以按类更改默认策略，但我不推荐这样做；可读性带来的混乱不值得为了稍微简洁的语法。

调用工厂时，可以通过向 factory_girl 创建方法传递哈希来覆盖任何默认值，如下所示：

```
setup do
  @project = Factory.create(:project, :name => "Soups Online")
  @other_project = Factory.create(:project, :name => "Google Thumbnail")
end
```

### 6.8 用于唯一属性的排序

即使你指定多个对象，通常也需要在工厂中拥有一个唯一的值。电子邮件地址是常见示例，因为许多应用程序要求电子邮件地址唯一才能验证。虽然你可以在每次调用 User 工厂时显式指定电子邮件地址，但这容易出错且令人头疼。你可以在 factory_girl 中使用序列来避免此问题。

声明序列很简单。序列在主 FactoryGirl 块中定义，并接受一个参数，每次调用序列时该参数会递增。

```
FactoryGirl.define do
  sequence :name do |n|
    "Project_#{n}"
  end
end
```

可以显式引用序列：

```
factory :project do
  name { Factory.next(:name) }
  url { "#{name.downcase.gsub(" ", "_")}" }
end
```

但如果属性与序列同名，factory_girl 提供了一个隐式快捷方式：

```
factory :project do
  name
  url { "#{name.downcase.gsub(" ", "_")}" }
end
```

如果序列仅在一个地方使用，可以在使用它的工厂定义内声明它。

```
factory :project do
  sequence(:name) { |n| "Project_#{n}" }
  url { "#{name.downcase.gsub(" ", "_")}" }
end
```

### 6.9 关联自由

在工厂中指定关联对象很容易。在此示例中，Project 类的工厂通过明确指出用户是关联来调用 User 工厂以创建关联对象。（在一对多关系中，你可能希望从 belongs_to() 侧执行此操作。在多对多关系中，哪一侧创建项目无关紧要。）但是，你需要确保关系的仅一侧创建项目；否则，可能会出现循环依赖和栈过深异常。此示例还使用 Faker gem (http://faker.rubyforge.org/) 生成随机结构化数据。

```
factory :user do
  first_name { Faker::Name.first_name }
  last_name { Faker::Name.last_name }
end
```

```
factory :project do
  name "Dog Meet Dog Dot Com"
  association :user, :factory => :user
end
```

可以通过将值添加到 association() 调用末尾来为从属对象指定值，就像任何其他 factory_girl 工厂调用一样。在此片段中，从项目关联创建的每个用户都将具有名字 Noel。

```
factory :project do
  name "Dog Meet Dog Dot Com"
  association :user, :factory => :user, :first_name => "Noel"
end
```

如果工厂名称与关联名称匹配，可以省略工厂：

```
factory :project do
  name "Dog Meet Dog Dot Com"
  association :user
end
```

如果遵循 Rails 约定且模型名称以预期方式与属性名称匹配，工厂可以进一步简化：

```
factory :project do
  name "Dog Meet Dog Dot Com"
  user
end
```

无论哪种情况，通过 factory_girl 创建 Project 对象都会隐式创建、验证并保存 User 对象。与常规属性一样，关联对象的值可用于后续属性块：

```
factory :project do
  name "Dog Meet Dog Dot Com"
  user
  label { "#{user.first_name}'s project" }
end
```

你可以像传递工厂中定义的任何其他属性一样传入自己的关联对象。这就是如何创建多个兄弟对象：

```
setup do
  me = Factory(:user, :first_name => "Noel",
    :last_name => "Rappin")
  my_project = Factory(:project, :user => me)
  my_other_project = Factory(:project,
    name => "Soups Online", :user => me)
end
```

如果不希望创建关联对象，则在调用 make() 时需要显式将对象设置为 nil：

Factory(:project, :user => nil)

你常常会希望从同一个类创建多个工厂。表示不同角色或不同产品类别的用户……这类事情。可以使用 class 选项轻松指定与工厂名称不同的类名。

```
factory :cool_project, :class => Project do
end
```

你还可以让一个工厂继承另一个工厂，从而无需在每个工厂中指定常见的默认值。

```
factory :project do
  name "Dog Meet Dog Dot Com"
  user
  label { "#{user.first_name}'s project" }
end

factory :cool_project, :parent => :project do
  label { "A really nifty project" }
end
```

在此片段中，cool_project 工厂也有默认用户和默认名称 "Dog Meet Dog Dot Com"。就我个人而言，我不认为属性重复到足以牺牲可读性——想象一下 project 和 cool_project 工厂在工厂文件中相隔 300 行，试图追踪名称值的来源。

最后，factory_girl 允许你通过定义回调方法（after_build()、after_create() 或 after_stub()）在调用工厂后指定任意操作。这些方法接受一个块，并在使用给定构建策略调用工厂后调用，尽管使用 create() 调用工厂会同时调用 after_build() 和 after_create() 回调。回调块接受一个可选参数，即完全创建的工厂对象。

### 6.10 全球工厂联合起来：防止工厂滥用

将项目从固定装置转换为工厂时，诱惑在于用工厂对象复制整个固定装置设置。你会获得一些好处：工厂对象可能比固定装置更易于阅读和维护，且所有现有测试都将通过。

然而，工厂测试可能比事务性工厂慢得多，而且你仍然面临全局、远处数据定义的问题——不过至少使用工厂时，新测试可以避免使用全局数据。

使用工厂的方法是为每个测试创建更少的数据。仅创建每个测试中暴露问题所需的最少数据。这种做法可以加快测试速度，使问题易于看到而不是掩埋在数十个固定装置中，并使测试本身的正确性更容易验证。

### 工厂与 RESTful 认证

RESTful Authentication gem 常用于管理用户登录，在使用工厂时有一些轻微的测试陷阱。

首先，RESTful Authentication 生成的 UserTest 类包含一个名为 create_user() 的私有方法。如果你使用 FixtureReplacement，这会与从 User 类蓝图自动创建的用户生成方法发生名称冲突。在这种情况下，你可以更改 UserTest 类中方法的名称，调整调用它的测试，然后继续。

更一般地说，RESTful Authentication 将测试用户帐户作为固定装置提供。如果你确实打算避免使用固定装置并且使用的是旧版本的 RESTful Authentication，那么你可能会遇到 RESTful Authentication 提供的 login_as() 方法的问题，该方法在整个测试中用于设置已登录用户。login_as() 方法期望接受一个符号，并使用基于固定装置的 users(:symbol) 方法查找用户数据。即使你将 RESTful Authentication 固定装置数据转换为基于工厂的设置方法（仅因为 RESTful Authentication 帐户具有已知的加密密码而有用），你仍然需要将 lib/authenticated_test_helper.rb 中的 login_as() 方法更改为接受实际的 User 对象而不是符号：

```
def login_as(user)
  @request.session[:user_id] = user ? user.id : nil
end
```

然后你可以像这样将其与工厂一起使用：

```
setup do
  login_as(User.make(:role => "admin"))
end
```




### 6.11 管理日期和时间数据

日历逻辑名副其实地臭名昭著，是程序中最令人头疼的部分之一（即使不涉及 Unicode 也是如此）。测试日历逻辑——基于时间的报表、自动登出、“1 天前”文本显示等——可能会让人头疼，但你可以做几件事来简化这个时间逻辑怪兽。

### 你的做法是错误的

想象一下。你有一个包含一些项目的 YAML 文件：

```
runway:
  name: Project Runway
  start_date: 2010-01-20

greenlight:
  name: Project Greenlight
  start_date: 2010-02-04

gutenberg:
  name: Project Gutenberg
  start_date: 2010-01-31
```

你想测试一些基于时间的代码，比如可能用于搜索或报告结果：这放在 test/unit/project_test.rb 中：

```
test "reports based on start date" do
  actual = Project.find_started_in_last(6.months)
  assert_equal(3, actual.size)
end
```

下面是让测试通过的代码，来自 app/models/project.rb：

```
def self.find_started_in_last(time_span)
  old_time = Date.today - time_span
  all(:conditions => [">start_date > ?", old_time.to_s(:db)])
end
```

2010 年 1 月 20 日，测试通过。21 日也会通过，之后的日子里也会...

不过，六个月后，大约在 6 月 20 日左右，当你很可能早就忘记了这个测试、这些数据，甚至可能忘记了这个项目时，测试会突然失败。你会花太多时间试图弄清楚发生了什么，直到你想起日期问题，并意识到 1 月 20 日的项目已经移出了测试中指定的六个月时间范围。当然，修改所有日期只是把问题往后推，又给了你时间再次忘记它。

这个问题对某些人来说可能听起来很荒谬，但就像书中许多更荒谬的例子一样，这是我亲身经历的一个错误，最终可能会浪费大量时间。

很久以前，当我还年轻愚蠢的时候，我通过给几乎所有使用 Date.today() 的方法添加一个可选参数来解决这个问题，允许向方法传递可选时间，并允许在测试中使用显式日期。这比实际需要的工作量大得多，所以这里有几个更好的主意。

### 测试数据中的相对日期

如第 2.7 节“更多信息：将数据导入测试”（第 38 页）中所述，测试数据文件在加载前会作为 ERb 文件进行求值。就我们的目的而言，这很有帮助，因为它允许我们动态指定日期，如下所示：

```
runway:
  name: Project Runway
  start_date: <%= Date.today - 1.month %>
```

```
greenlight:
  name: Project Greenlight
  start_date: <%= Date.today - 1.week %>
```

```
gutenberg:
  name: Project Gutenberg
  start_date: <%= Date.today - 1.day %>
```

这样编写测试数据后，之前的测试将始终有效，因为项目的 start_date 永远不会超出六个月范围。（如果你使用的是工厂工具而不是测试数据，可以在工厂蓝图中做类似的事情。）

虽然这种技术在保持测试数据与测试时间保持一致的相对距离方面效果不错，但如果你实际上想测试某个日期的精确值——例如测试输出显示——则帮助不大。使用第一组静态测试数据，你可以编写以下内容：

```
test "that project dates are displayed in this goofy format" do
  assert_equal("2010 1 January", projects(:runway).goofy_start_date)
end
```

如果你不知道项目 start_date 的精确值，编写这个测试会困难得多。但请继续阅读。

### 显式时间戳

测试日期时值得一提的一个技巧是显式设置 ActiveRecord 模型的 created_at 属性。通常，created_at 是 Rails 自动生成的时间戳，常用于本节其余部分提到的那种基于时间的报告。由于它是在当前时间自动创建的，如果指定了过去的其他日期，可能会出现一些奇怪的情况。即使没有这种复杂情况，你可能仍然需要显式设置 created_at 才能使用该属性来测试基于时间的功能。

你可以在测试数据文件中像设置任何其他属性一样设置 created_at，也可以在 ActiveRecord::create() 或 ActiveRecord::new() 中指定，在工厂蓝图中指定，或者直接通过赋值或更新方法重置。

设置 updated_at 更棘手。在正常情况下，如果你尝试显式设置 updated_at，Rails 会在保存时自动将其重置，这完全违背了初衷。要更改此行为，请在保存带有修改后的更新时间的对象之前，将类变量 Model.record_timestamps = false 设置为 false。不要使用 Model，而要使用实际正在保存的模型类。保存后，使用 Model.record_timestamps = true 将事物重置为正常。

> * 请参阅 http://www.nearlyfree.net/blog/article/302/override-automatic-timestamp-in-activerecord-rails，了解一些使用 Ruby 特征类使此调用更友好的方法。

### Timecop

最近，我一直在借助 John Trupiano 编写的一个名为 Timecop 的不错的小 gem 来解决我的时间问题，你可以在 http://github.com/jtrupiano/timecop 找到它。Timecop 可以使用传统的 gem 'timecop' 放入 Bundler 的 Gemfile 中。

Timecop 本质上是一个超级特定的模拟对象包：它模拟了 Date.today()、DateTime.now() 和 Time.now()，允许你为测试显式设置有效日期。使用 Timecop，原始测试可以重写如下：

```
test "reports based on start date" do
  Timecop.freeze(Date.parse("2010-02-10"))
  actual = Project.find_started_in_last(6.months)
  assert_equal(3, actual.size)
end
```

Timecop.freeze() 命令将当前日期和时间方法模拟回作为参数传递的日期——在这里是 2010 年 2 月 10 日。在测试期间，时间不会流逝。另一个方法 Timecop.travel() 会重置时间，但允许系统时间从此点开始向前流逝。

为什么要有两个选项？因为在测试的整个生命周期内保持时间恒定可以使测试环境更一致。（例如，如果在某个测试期间时间以恰好合适的方式滚动，RESTful Authentication 会出现间歇性测试失败。）但有时，时间需要向前流逝，因此 Timecop 提供了两个选项。在这方面，有时将以下行放在设置方法中很有用：

```
Timecop.freeze(Date.today)
```

并在拆卸块中加入以下行：

```
Timecop.return
```

为什么？它确保每个测试期间当前时间不会改变。同样，对于某些与时间相关的问题，这种一致性消除了间歇性测试失败或单纯困惑的可能来源。

freeze() 或 travel() 的参数是 Date、DateTime、Time 的实例，或形式为 (year, month, day, hour=0, minute=0, second=0) 的一系列参数。两种方法也接受块，这样假时间仅在块的持续时间内有效：

```
test "reports based on start date" do
  Timecop.freeze(Date.parse("2010-02-10")) do
    actual = Project.find_started_in_last(6.months)
    assert_equal(3, actual.size)
  end
end
```

时间旅行方法可以放在设置中或单个测试中。你也可以在测试中途更改时间以加速正在进行的过程：

```
test "is the project over" do
  p = Project.new(:start_date => Date.today,
                  :end_date => Date.today + 8.weeks)
  assert !p.complete?
  Timecop.freeze(Date.today + 10.weeks)
  assert p.complete?
end
```

Timecop 允许你在测试数据中保留显式日期，而不会以后造成问题。唯一的缺点是，如果你有许多测试将时间设置为不同的日期，总体上可能会变得有些混乱。如果你始终如一地使用相同的开始日期，会更容易。（例如，在个人项目中，你可以使用自己的生日，但对于团队项目来说，这可能过于可爱了。）另一个较小的问题是，测试运行结束时显示测试套件花费时间的那一行会因为不断干扰 Time.now 而彻底混乱。

### 比较日期和时间

Ruby 不满足于一个简单的日期和时间系统，而是有三个单独的类来管理日期和时间数据。Time 类是几乎每种语言都暴露的同一 Unix C 库的薄包装器。（座右铭：“自 1983 年以来一直在惹恼程序员”）还有 Ruby 特有的 Date 和 DateTime 类，它们更灵活，API 更连贯，但速度较慢。

就测试目的而言，相关点是 ActiveRecord 根据底层数据库列的具体情况使用 Date 和 DateTime；将 Date 与 DateTime 实例进行比较始终会失败（尝试相加或相减也会失败），大多数 Rails ActiveSupport 方法（例如 5.days.ago）返回 DateTime。

在测试中，这可能会导致很多令人恼火的失败，尤其是当你有一个没有时间信息的 Date 列时——如果时间不重要，这是推荐的做法。

一般来说，使用 to_s(:db) 转换日期和时间进行比较是个好主意。它避免了对象相等性的烦人问题，并且往往能获得更易读的测试和错误消息。当时间对象的精确时间存疑时，尝试使用 Rails ActiveSupport 方法 to_date()、to_time() 和 to_datetime() 来强制解决。最常见的是类似 5.days.ago.to_date.to_s(:db) 的东西，读起来可能有点别扭，但在失败时是一个健壮的测试，并有不错的错误消息。

### 6.12 模型数据总结

总而言之，Rails 提供了测试数据作为一种非常简单的方式来创建一组可以在多个测试之间共享的测试数据。然而，测试数据过于简单，往往不适应更复杂的产品需求。工厂工具需要多一点初始


setup，允许在使用上更具灵活性，代价是测试性能有一定下降。
这两种结构不必互斥。一种组合它们的模式是在 fixtures 中创建恰好一个复杂场景，用于集成测试或复杂的控制器测试，并对单元测试或更简单的控制器测试使用 factories。

Fixtures 和 factory 工具允许你将测试数据放入数据库，以便为测试创建已知的基准。然而，在某些情况下，你可能不希望实际将数据放入数据库。在测试中使用数据库可能因性能原因、哲学原因（有些人认为在“单元”测试中触碰数据库是不合理的）或后勤原因（导致对象难以创建）而不可取。在下一章中，我们将探讨模拟对象，它们允许测试通过伪造产生数据的实际方法调用（而非数据本身）来继续进行。

## 使用模拟对象

模拟对象是一种“假”对象，用于自动化测试目的，代替“真”对象。当真实对象不可用或在测试环境中难以访问时，可能会使用模拟对象——常见的例子是外部信用卡支付系统。模拟对象也可用于轻松重建特定的应用程序状态，而该状态在测试环境中原本难以触发，例如数据库或网络故障。可以战略性地使用模拟对象，将测试范围限定在特定的对象和方法上。以这种方式使用时，模拟对象驱动一种不同的测试风格，即测试验证的是测试期间系统的行为，而非测试结束时系统的状态。

### 7.1 什么是模拟对象？

处理模拟对象时的一个复杂因素是，几乎每个创建模拟框架的人都觉得可以完全自由地使用与其他人略有不同的命名约定。以下是我使用的名称，当然，也是正确的名称。1

1. 实际上，我相信这种命名结构是 Gerard Meszaros 在《xUnit Test Patterns》[Mes07] 中创建的。

存根是一个假对象，它为方法调用返回预定义的值，而不调用实际对象。我们可以按以下方式创建存根（这里使用 Ruby gem Mocha，但你暂时不需要担心确切的语法）：

```ruby
thing.stubs(:name).returns("Fred")
```

这行代码表示，如果你调用 thing.name，你会得到 Fred 作为结果。关键的是，实际的 thing.name 方法未被触动，因此“真”方法返回的任何值都无关紧要；Fred 响应来自存根，而非实际对象。如果在测试中未调用 thing.name，则什么都不会发生。

模拟对象与存根类似，但除了返回假值外，模拟对象还会设置一个可测试的期望，即被替换的方法在测试中会被实际调用。如果未调用该方法，模拟对象会触发测试失败。因此，当你编写以下代码片段来创建模拟对象而非存根时：

```ruby
thing.expects(:name).returns("Fred")
```

那么，如果你在测试中调用 thing.name，你仍然会得到 Fred，实际的 thing.name 方法仍未被触动。但如果你在测试中未调用 thing.name，测试会失败，通常会报 MockExpectationError 或类似错误。

换句话说，在方法上设置存根是被动的，只是说：“忽略此方法的实际实现并返回这个值”，而在方法上设置模拟对象则更具侵略性，说：“此方法将返回这个值，你最好调用该方法，否则后果自负！”

你可能会设置这种期望的原因是，一旦你对方法进行了存根，就没有必要再对其编写像这样的断言：

```ruby
thing.stubs(:name).returns("Fred")
assert_equal "Fred", thing.name
```

在这种情况下，你只是在测试存根是否按广告所述工作——这个测试不可能失败。但如果你使用模拟对象：

```ruby
thing.expects(:name).returns("Fred")
```

那么你的代码实际上必须以某种方式表现才能通过测试。

Ruby 的开放性和元编程功能的一个良好副作用是，模拟对象库比其他语言（Java，我就是在说你。）中的类似库更容易编写，并且具有更多的灵活性和功能……在我撰写本文时，至少有四种广泛使用的 Ruby 模拟包。它们都具有大致相似的功能，仅在侧重点和语法上略有不同。FlexMock (http://flexmock.rubyforge.org/) 是最古老的，但如今使用较少。Mocha (http://mocha.rubyforge.org/) 被 Rails 核心团队用于集成测试。Double Ruby (http://github.com/btakita/rr/tree/master) 是一个较新的库，可能具有更简洁的语法和几个独特功能。最后，RSpec 有自己的模拟库（在第 12 章 RSpec，第 186 页中讨论），尽管如果你愿意，它允许你使用其他三种中的任何一种。

由于没有任何令人信服的理由支持这三种中的任何一种，我们将在示例中使用 Mocha，理由是它非常接近于实际上成为核心 Rails 的一部分。然而，在第 7.7 节 比较模拟对象库，第 118 页中，我们将比较各种模拟框架的语法。

废话到此结束。以下是实际使用这些东西的方法。

使用 gem install mocha 或在 Bundler 文件中使用 gem 'mocha' 将 Mocha 安装为 gem。要使用 Mocha，请放置以下内容：

```ruby
require 'mocha'
```

在任何需要它的测试文件或 test/test_helper.rb 中。

### 7.2 存根

虽然基本相似，但存根和模拟对象在你的测试模式中契合方式非常不同。描述存根更容易开始。存根是对对象的全部或部分进行替换，阻止正常方法调用发生，而是返回在创建存根时预设的值。

在 Mocha 中，你可以使用 stub() 方法创建一个仅作为一组存根方法存在的对象，该方法在你的测试用例中均可用。由于 Ruby 使用鸭子类型，因此只关心对象是否响应发送给它们的消息，以这种方式创建的存根对象可以作为真实对象的替代品注入到你的应用程序中。

```ruby
test "here's a sample stub" do
  stubby = stub(:name => "Paul", :weight => 100)
  assert_equal("Paul", stubby.name)
end
```

传递给 stub() 的哈希参数列出了存根对象响应的方法及其返回值。因此，第二行的断言为真，因为存根已预设为以 "Paul" 响应 name 消息。如果你用哈希参数中不存在的方法调用存根，Mocha 会返回错误。但是，Mocha 提供了 stub_everything() 方法，它对哈希参数中不存在的方法返回 nil。当有大量潜在方法需要存根，但这些值差异如此之小以至于指定它们会降低测试可读性时，使用 stub_everything() 是有意义的。

以防不清楚，这是一种非常愚蠢的使用存根的方式：我设置了一个小小的同语反复，并且实际上没有了解这个测试周围任何更大系统的任何信息。

你会使用一个裸存根对象来充当在测试环境中不可用或创建或调用成本过高的对象的替代品。然而，在 Ruby 中，你更常利用 Ruby 允许你打开现有类和对象以添加或覆盖方法的方式。很容易取一个“真”对象，只存根你需要的方法。在实际使用存根对象时，这非常有用。

在 Mocha 中，这是通过 stubs() 方法管理的，该方法被混入到任何 Ruby 对象中：

```ruby
test "lets stub an object" do
  stub_project = Project.new(:name => "Project Greenlight")
  stub_project.stubs(:name)
  assert_nil(stub_project.name)
end
```

此测试通过：第 3 行设置存根，第 4 行中的 stub_project.name 调用被存根拦截以返回 nil，甚至从未到达实际的项目名称。

有一个始终返回 nil 的存根有点没意义，因此 Mocha 允许你使用以下语法为存根方法指定返回值：

```ruby
test "lets stub an object again" do
  stub_project = Project.new(:name => "Project Greenlight")
  stub_project.stubs(:name).returns("Fred")
  assert_equal("Fred", stub_project.name)
end
```




第 3 行在这里起着关键作用，将返回值绑定到方法 :name。从技术上讲，stubs() 返回一个 Mocha Expectation 对象，它实际上是真实对象的代理。returns() 方法是该 Expectation 对象的一个方法，用于将返回值与方法关联。

由于 Ruby 中的类本身也就是对象，你可能会期望可以像 stub 实例对象一样 stub 类。你是对的：

```
Download huddle/mocha/test/unit/project_test.rb

Line 1 test "let's stub a class" do
2   Project.stubs(:find).returns(Project.new(:name => "Project Greenlight"))
3   project = Project.find(1)
4   assert_equal("Project Greenlight", project.name)
5   end
```

在这个测试中，类 Project 被 stub 为每当调用 find() 时都返回特定的项目实例。在第 3 行，当调用 Project.find() 时，find() 方法通过 stub 返回该对象。

现在我们可能有进展了……你会注意到，这个测试使用了 find() 方法的结果，而没有实际访问数据库。不难发现，有些 Rails 程序员认为在测试环境中使用数据库成本过高，而这是一种（诚然，过于简化的）避免使用数据库的策略。再次提醒，这个 stub 不应该用于验证 find() 方法是否工作；它应该被其他需要在测试过程中使用 find() 方法来到达实际被测试的其他逻辑的测试所使用。

returns() 有一些高级用法，偶尔可能会很有趣。如果指定了多个返回值，stub 的方法会一次返回一个，如下面的 irb 会话所示：

```
>> stubby = Project.new
=> #<Project id: nil ... >
>> stubby.stubs(:user_count).returns(1, 2)
=> #<Mocha::Expectation:0x221e470... , side_effects[]>
>> stubby.user_count
=> 1
>> stubby.user_count
=> 2
>> stubby.user_count
=> 2
```

stub 的方法会遍历传递给 returns() 的值。请注意，这些值不会循环；最后一个值会重复多次。

你可以使用 then() 方法获得同样的效果，并加上一些语法糖——你可以随意链接任意多个这样的调用：

```
stubby.stubs(:user_count).returns(1).then.returns(2)
```

stub 对象的一个非常常见的用途是模拟异常情况。如果你希望 stub 的方法抛出异常，可以使用 raises() 方法，它接受一个异常类和一个可选的消息：

```
stubby.stubs(:user_count).raises(Exception, "oops")
```

你甚至可以链式调用 returns() 和 raises()：

```
stubby.stubs(:user_count).returns(1).then.raises(Exception)
```

另一个常见的用例是，如果你希望测试期间创建的类的所有实例都对同一个 stub 做出响应。这是通过类方法 any_instance() 来管理的，后面跟上你想要添加的任何 returns() 或 raises() 期望。例如：

```
Project.any_instance.stubs(:save).returns(false)
```

使用这个小技巧，你可以纠正标准 Rails 脚手架中一个令人烦恼的问题。就目前的构成而言（至少，就撰写本文时而言），Rails 为标准 script/generate scaffold 控制器生成的测试并未覆盖 100% 的控制器方法。具体来说，create() 和 update() 的失败条件未被覆盖。我一直认为，没有真正的理由，这个疏忽是因为使用 mock 包测试这些是最简单的方法，而 Rails 团队不想强制规定某个特定的包。

- 2. 出于某种原因，Mocha RDoc 说 returns(1,2) 与 returns(1,2) 相同——根据我的测试，这不正确。returns(1, 2) 返回数组 [1, 2]，而 returns(1, 2) 在连续调用中先返回 1，再返回 2。
- 3. 另一种可能性：他们只是觉得这太微不足道，不值得关心。

这是针对 Huddle Project 类的——你需要对自己的类做一些小调整：

```ruby
test "fail create gracefully" do
  assert_no_difference('Project.count') do
    Project.any_instance.stubs(:save).returns(false)
    post :create, :project => { :name => 'Project Runway' }
    assert_template('new')
  end
end

test "fail update gracefully" do
  Project.any_instance.stubs(:update_attributes).returns(false)
  put :update, :id => projects(:huddle).id, :project => { :name => 'fred' }
  assert_template('edit')
  actual = Project.find(projects(:huddle).id)
  assert_not_equal('fred', actual.name)
end
```

这两个测试具有相同的基本格式。每个测试中的第一个命令设置一个 any_instance() 期望（第 3 行和第 10 行）；然后运行实际的控制器命令（第 4 行和第 11 行）。之后是验证：首先使用错误相关的模板（第 5 行和第 12 行），然后验证实际的创建或更新未发生。对于 create，这是 assert_no_difference() 调用，验证 Project.count 不会改变；对于 update，则是验证更新表单中的 :name => 'fred' 实际上不会被发送到数据库。

你们中目光敏锐的人可能已经意识到，虽然这个测试的 create() 版本需要使用 any_instance()，因为在运行时不知道正在创建的确切实例，但 update() 版本实际上可以在 project(:huddle).id 上加一个 stub，因为这是唯一考虑的实例，且其身份在控制器调用之前就已知。说得有道理。不过，在实践中，控制器中的 find() 方法并不保证返回与测试中使用的完全相同的对象——它很可能会创建一个新实例，该实例是 fixture 数据的副本，但从数据库加载。如果是这样，仅限于测试中创建的特定实例的 stub 不会应用于控制器中创建的实例。在下一节介绍 with() 后，我们将看到一个针对此问题的潜在 hack/变通方法。

使用 any_instance() 时需要注意的一个相关陷阱是，通过 any_instance() 声明的 stub 或 mock 仅适用于声明之后创建的实例。具体来说，Rails fixture 对象（通过 users(:fred) 等特殊 fixture 方法访问，在测试开始时已生成）不会响应 stub 或 mock——对象需要从数据库重新创建，double 才能应用。

此外，第 13 行中的 find() 方法调用是必需的，以强制检查数据库，查看数据库记录是否已更改——你可以通过在 projects(huddle) 上调用 reload() 来获得相同的效果。否则，对数据库所做的更改不会反映在已创建并在内存中的实例上。最后，也许最明显的是，当你将此调整为自己的类时，第 11 行调用中的表单部分需要包含实际属于所考虑类的属性。

### 7.3 带参数的 Stubs

调优 stub 的下一个层次是根据输入参数返回不同的值。在 Mocha 中，这是通过 with() 方法来管理的：

```ruby
Download huddle_mocha/test/unit/project_test.rb
test "let's stub a class again" do
  Project.stubs(:find).with(1).returns(
    Project.new(:name => "Project Greenlight")
  )
  Project.stubs(:find).with(2).returns(
    Project.new(:name => "Project Blue Book")
  )
  assert_equal("Project Greenlight", Project.find(1).name)
  assert_equal("Project Blue Book", Project.find(2).name)
end
```

如前例所示，在最简单的形式中，with() 方法接受一个或多个参数。当调用 stub() 方法时，Mocha 会在传递的参数和声明的 stubs 之间查找匹配项，并返回与这些参数匹配的值。

需要注意的一点是，通过将期望与特定输入值绑定，你将 Mocha stub 限制为仅那些输入值。换句话说，如果我们在这个测试中尝试 Project.find(3)，测试将失败——这对于 stub 来说是一个反直觉的结果。失败会触发下面这个相当晦涩的错误消息：

```
test/let's_stub_a_class_again(ProjectTest)
[/test/unit/project_test.rb:43]:
unexpected invocation: Project(id: integer, name: string,
created_at: datetime, updated_at: datetime, start_date: date,
end_date: date).find(3)
satisfied expectations:



- 允许调用任意次数，已调用一次：
  `Project(id: integer, name: string, created_at: datetime, updated_at: datetime, start_date: date, end_date: date).find(2)`

- 允许调用任意次数，已调用一次：
  `Project(id: integer, name: string, created_at: datetime, updated_at: datetime, start_date: date, end_date: date).find(1)`

在我们进一步讨论模拟对象之后，这条消息的核心内容或许会更清晰一些，但要点很简单：我们做了一些Mocha没料到的事情。而Mocha不喜欢意外。

`with()` 描述符可以附加到返回值或抛出的异常上：

```ruby
Project.stubs(:find).with(1).returns(
  Project.new(:name => "Project Greenlight"))
Project.stubs(:find).with(nil).raises(Exception)
assert_equal("Project Greenlight", Project.find(1).name)
assert_raises(Exception) { Project.find(nil).name }
```

`with()` 声明可以以多种方式变得更加复杂——坦白说，其中一些的实际应用让我摸不着头脑，但我们会快速过一遍。

最一般地，我们可以将一个块传递给 `with`，而不是传递参数：

```ruby
proj = Project.new
proj.stubs(:status).with { |value| value % 2 == 0 }.returns("Active")
proj.stubs(:status).with { |value| value % 3 == 0 }.returns("Asleep")
```

当被存根的方法被调用时，如果 `with()` 块返回 true，则该期望被视为匹配：

```
>> proj.status(2)
=> "Active"
```

如果多个块返回 true，则似乎最后声明的一个获胜：

```
>> proj.status(3)
=> "Asleep"
>> proj.status(6)
=> "Asleep"
```

如果没有任何块返回 true，我们就会得到一个意外调用错误，就像刚才一样。

Mocha 还定义了一组参数匹配器，以提供更灵活的 `with()` 行为。以下是似乎最有用的那些匹配器的不完整列表。请注意，所有这些行为都可以使用块语法来实现。

instance_of() 匹配器及其相关表亲 is_of() 匹配任何给定类的传入参数。使用 instance_of() 如下：

```ruby
proj = Project.new()
proj.stubs(:tasks_before).with(instance_of(Date)).returns(3)
proj.stubs(:tasks_before).with(instance_of(String)).raises(Exception)
```

这或任何其他 Mocha 匹配器都可以使用 Not() 方法进行否定。（是的，它是大写的，据推测是为了避免与关键字 not 发生奇怪的解析冲突。）

```ruby
proj = Project.new()
proj.stubs(:tasks_before).with(Not(instance_of(Date))).returns(3)
```

我们可以使用 any_of() 匹配器将存根应用于多个可能的参数：

```ruby
proj.stubs(:thing).with(any_of('a', 'b')).returns('abababa')
```

这将匹配以下任意一个：

```ruby
proj.thing('a')
proj.thing('b')
```

我们还可以将 any_of() 与其他匹配器嵌套使用，不过很快就会陷入一堆语法中：

```ruby
proj.stubs(:thing).with(any_of(instance_of(String),
  instance_of(Integer))).returns("Argh")
```

另一个有用的匹配器是 regexp_matches()，它允许我们匹配——猜猜什么？——正则表达式：

```ruby
proj.stubs(:thing).with(regexp_matches(/^user/)).returns("A User!")
```

可以使用 has_entry() 匹配器将哈希参数与特定键/值对的存在进行匹配：

```ruby
proj.stubs(:options).with(has_entry(:verbose => true))
```

此片段中的存根将匹配任何包含 :verbose => true 条目的哈希参数，无论哈希的其他内容是什么。

还有大约十几个这样的匹配器，很多，嗯，可以说在实际应用中价值有限。与其让你的脑袋装满一堆永远用不到的东西，不如我邀请你查阅 Mocha 文档 http://mocha.rubyforge.org 以获取完整列表。

`with()` 的一个可能用途是帮助绕过前一节中提到的 ActiveRecord 对象问题。Anthony Caliendo 提出了以下巧妙解决方案，用于在测试中为 ActiveRecord 对象创建模拟或存根，并使其仍然应用于控制器创建的 ActiveRecord 对象。⁴

请记住，问题在于控制器的数据库调用创建了一个与你附加存根的对象完全不同的 Ruby 对象。但你可以深入 ActiveRecord 内部，在测试辅助方法中定义以下内容：

```ruby
def mock_active_records(records)
  records.each do |record|
    record.class.stubs(:instantiate).with(
      has_entry('id' => record.id.to_s)).returns(record)
    record.stubs(:reload).returns(record)
  end
end
```

这里的关键短语是第 3 行中的 `stubs(:instantiate).with`。该方法使用一组用于创建 ActiveRecord 对象的键/值对进行调用。然后在第 4 行，Mocha 的 `has_entry` 装饰器用于声明：如果键/值对集合包含与已知记录 ID 匹配的 `id` 条目，则直接返回该对象。`instantiate()` 方法从 `ActiveRecord::Base.find()` 调用，因此任何尝试从数据库检索该对象的机制都会在此被捕获，这样如果你请求的对象 ID 与已知对象之一匹配，该对象将被直接返回，而无需再次访问数据库。`reload()` 方法也以类似方式存根。

示例用法可能如下所示：

```ruby
test "My projects might be properly saved" do
  @bluebook = Project.make(:name => "Project Bluebook")
  @runway = Project.make(:name => "Project Runway")
  mock_active_records(@bluebook, @runway)
  @bluebook.stubs(:save => true)
  @runway.stubs(:save => false)
end
```

请注意，你必须使用 `mock_active_records()` 方法标记你将要使用的记录，并且实际上还要在这些对象上指定任何其他存根或模拟。这里有几点需要注意，最明显的是，你可能会发现的所有 ActiveRecord

4. 此方法在 http://www.pathf.com/blogs/2009/08/using-mocha-for-activerecord-partial-mock... 中有更详细的描述

在你的测试中都需要包含在 mock_active_records() 调用中，因为尝试使用不匹配的哈希调用存根的 instantiate() 方法会触发期望错误。在一个只有几个对象定义的工厂宇宙中，这可能不是一个难以接受的约束。此外，ActiveRecord 的内部机制未来可能会发生变化，导致此机制停止工作。

如果你只需要模拟一两个对象并且被测试的方法很简单，还有一个更简单的选择。

```ruby
test "My projects might be properly saved" do
  @bluebook = Project.make(:name => "Project Bluebook")
  Project.stub(:find).returns(@bluebook)
  @bluebook.stubs(:save => true)
  post :update, :id => @bluebook.id
end
```

一切所做的就是存根 Project 类，使其在调用 find() 时始终返回 @bluebook。这确保了使用 find() 查找对象的控制器方法返回与你在测试中设置的相同对象。这里有明显的限制——基本上，我们假设测试只需要创建一个 Project 对象。但有很多情况，比如简单的更新或创建方法，该假设成立，这是在测试与被测试方法之间共享存根对象的一种相当干净的方式。

### 7.4 模拟，模拟，模拟

真正的模拟对象保留了存根的基本理念——在不实际调用活方法的情况下返回指定值——并增加了一个要求：指定的方法必须在测试期间实际被调用。换句话说，模拟就像是一个带有态度的存根，它期望——不，是要求——其参数在测试中匹配，否则我们就会得到测试失败。

与存根一样，Mocha 提供了一种从零创建模拟对象的方法，以及向现有对象添加模拟期望的方法。用于裸模拟创建的方法是 mock()：

```ruby
test "a sample mock" do
  mocky = mock(:name => "Paul", :weight => 100)
  assert_equal("Paul", mocky.name)
end
```

碰巧的是，这个测试失败了：


1) 失败：
test_a_sample_mock(ProjectTest) [/test/unit/project_test.rb:46]:
并非所有期望都已满足
未满足的期望：
- 期望调用恰好一次，但尚未被调用：
#<Mock::Ox:0x5550bc8>.weight(any_parameters)
已满足的期望：
- 期望调用恰好一次，已被调用一次：
#<Mock::Ox:0x5550bc8>.name(any_parameters)

失败是因为第一行设置了两个模拟期望，一个针对 mocky.name()，一个针对 mocky.weight()，但在测试中只调用了这两个模拟方法中的一个。因此，这是一个未满足的期望。要通过测试，请添加对 mocky.weight() 的调用：

```
test "a sample mock" do
  mocky = mock(:name => "Paul", :weight => 100)
  assert_equal("Paul", mocky.name)
  assert_equal(100, mocky.weight)
end
```

向现有对象添加模拟期望的方法是 expects()。

```
Download huddle_mocha/test/unit/project_test.rb
```

```
test "lets mock an object" do
  mock_project = Project.new(:name => "Project Greenlight")
  mock_project.expects(:name).returns("Fred")
  assert_equal("Fred", mock_project.name)
end
```

目前为止我们看到的所有修饰符都应用于存根，例如 returns()、raises()、any_instance() 和 with()，或者所有模式匹配器都可以添加到模拟语句中。例如，可将创建和更新失败的控制器测试改为使用真正的模拟：

```
Download huddle_mocha/test/functional/projects_controller_test.rb
```

```
test "mock fail create gracefully" do
  assert_no_difference('Project.count') do
    Project.any_instance.expects(:save).returns(false)
    post :create, :project => { :name => 'Project Runway' }
    assert_template('new')
  end
end
```

```
test "mock fail update gracefully" do
  Project.any_instance.expects(:update_attributes).returns(false)
  put :update, :id => projects(:huddle).id, :project => { :name => 'fred' }
  assert_template('edit')
  actual = find(projects(:huddle).id)
  assert_not_equal('fred', actual.name)
end
```

我不明白他们为什么不使用模拟，这看起来会更一致。

同样，这些测试的行为与存根版本相同，除了额外的隐式测试，即 save() 和 update_attributes() 方法在测试期间确实被调用。

默认情况下，mock() 和 expects() 会设置一个验证，即关联方法在测试期间被调用恰好一次。如果这不符合您的测试需求，Mocha 提供了允许您指定方法调用次数的方法。这些方法大多不言自明：

```
proj = Project.new
proj.expects(:name).once
proj.expects(:name).twice
proj.expects(:name).at_least_once
proj.expects(:name).at_most_once
proj.expects(:name).at_least(3)
proj.expects(:name).at_most(3)
proj.expects(:name).times(5)
proj.expects(:name).times(4..6)
proj.expects(:name).never
```

在实践中，默认行为对大多数用途都很好。

### 7.5 模拟对象与行为驱动开发

使用真正模拟的有趣之处在于，它能实现完全不同的测试风格。在本书大部分内容中看到的测试中，测试验证的是计算结果：即测试进程的最终状态。然而，使用模拟时，我们有机会在测试期间验证进程的行为，而不是结果。

一个示例有助于澄清这一差异。回到第 4.2 节，*测试视图*，第 65 页，Huddle 应用程序的一个控制器测试在很大程度上基于对模型调用的结果。

如果没有模拟对象，测试如下所示（来自 `test/functional/project_controller_test.rb`）：

Download huddle_mocha/test/functional/projects_controller_test.rb

```
test "project timeline index should be sorted correctly" do
  set_current_project(:huddle)
  get :show, :id => projects(:huddle).id
  expected_keys = assigns(:reports).keys.sort.map { |id| id.to_s(:db) }
  assert_equal(["2009-01-06", "2009-01-07"], expected_keys)
  assert_equal(
    [status_reports(:ben_tue).id, status_reports(:jerry_tue).id],
    assigns(:reports)[Date.parse("2009-01-06")].map(&:id))
end
```

正如该章节所述，此测试中的断言大致被原样复制到了模型测试中，而该模型测试实际执行了此处正在测试的控制器 show() 操作所发出的模型调用。当时，我们提到模拟对象包是编写测试的另一种方式。模拟版本的测试可能如下所示，这是一个通过的测试：

Download huddle_mocha/test/functional/projects_controller_test.rb

```
test "mock show test" do
  set_current_project(:huddle)
  Project.any_instance.expects(:reports_grouped_by_day).returns(
    {Date.today => [status_reports(:aaron_tue)]})
  get :show, :id => projects(:huddle).id
  assert_not_nil assigns(:reports)
end
```

乍一看，这看起来极其简约。它似乎并没有实际断言太多内容。诀窍在于第 3–4 行设置的模拟期望，加上该系统中大概存在的其余测试。此测试验证控制器调用模型方法 reports_grouped_by_day() 恰好一次，并验证 reports 变量被设置为某个值。它还验证控制器和视图可以无错误运行，但这属于次要目的。此测试验证的是控制器方法的行为——即，它调用特定的模型方法，而不是该调用所产生的状态。

此测试不尝试验证实际上属于其他测试职责范围的功能。它不验证模型方法的响应；那是模型测试的工作。视图层对该值的处理是视图测试的工作。此测试验证特定实例变量是使用已知模型方法设置为某个值，其理论依据是控制器方法的工作是为视图生成一组已知值。但验证 `:reports` 变量的精确值是没有意义的（至少在此例中），因为该值完全由模拟期望生成。

在这种测试风格中使用模拟对象有优点也有缺点。速度是一个显著优势：从模拟对象获取值将比从夹具或工厂数据库获取值快得多。另一个优势是测试的封装性。在前面的示例中，如果模型对象中引入了一个错误，那么唯一会失败的测试将是模型测试——受模拟保护的控制器测试将运行正常。然而，控制器测试的非模拟版本容易因模型方法的结果而失败。如果做得正确，这种封装性可以使诊断和修复测试失败变得更加容易。

然而，有几个潜在问题需要注意。一个是模拟方法与真实方法之间的不匹配。在前面的控制器示例中，模拟调用导致该方法返回一个哈希，其中键是 Date 对象，值是 StatusReport 对象的列表。然而，如果模型方法实际上返回一个键为字符串的哈希，那么可能会出现控制器方法通过、模型方法通过，但整个网站却崩溃的情况。在实践中，可以通过使用集成测试或验收测试来覆盖此问题；参见第 13 章，*使用集成测试测试工作流*，第 215 页，以及第 15 章，*使用 Cucumber 进行验收测试*，第 235 页。

还不难不小心创建一个同义反复的测试：将模拟对象设置为某个值，然后验证模拟方法返回该值（前面展示存根方法工作原理的示例就存在这个缺陷）。

最后，构建一套复杂的模拟方法大厦，存在导致测试依赖于被模拟对象方法结构非常具体细节的风险。这可能会使测试在面对可能更改对象方法的重构时变得脆弱。良好的 API 设计和对这一潜在问题的认识，在很大程度上有助于缓解该问题。




我得说，尽管我喜欢使用 mocks 和 stubs 来覆盖难以触及的对象和状态，但我自己在非常严格的基于行为的 mock 测试结构方面的历史并不美好。我的经验是，为给定对象编写所有 mocks 往往会拖慢测试过程。但我非常乐意接受这种方法对其他人可能更有效，或者是我做得不对的可能性。或者，引用 Stephen Bristol 的话：6 “RSpec，如果做得正确，就不是测试。它是设计。”

### 7.6 Mock 的注意事项和禁忌

以下是关于 stubs 和 mocks 最佳用法的一些指南：

- 如果你使用假对象来替代在测试环境中难以或无法创建的真实对象，那么使用 stubs 而不是 mocks 可能是个好主意。如果你实际上是将假值作为输入传递给另一个进程，那么你应该直接使用假值来测试该进程，而不是使用 mock。添加 mock 期望只会给你增加另一个可能出错的地方，而在这种情况下，这可能与你实际要测试的内容无关。

- 当你使用真正的 mock 来封装测试并将其与未测试的方法隔离时，请尽量限制在一个测试中 mock 的方法数量。mock 越多，测试就越容易受到实际代码变更的影响。大量 mocks 可能表明你的测试试图做太多事情，或者可能表明存在糟糕的面向对象设计，即一个类在询问另一个类的太多细节。

- 我逐渐在控制器测试中频繁使用 mocks，以将控制器测试与模型的行为隔离，本质上只测试控制器是否进行了特定的模型调用，并使用模型测试来验证模型行为。以这种方式使用 mocks 的好处之一是，它鼓励你使控制器和模型之间的接口尽可能简单。然而，这也意味着控制器测试对模型的了解可能比原本更多，这可能会使模型代码更难更改。

6. http://twitter.com/stevenbristol/statuses/1221264618

- 你还需要小心 mock 具有副作用或可能调用其他有趣方法的方法。mock 会完全绕过原始方法，这意味着没有副作用，也不会调用内部方法。专业提示：保存到数据库和向响应流输出都是副作用。

- 如果你将某个值作为 mock 的结果指定，然后又断言该值的存在，请务必小心。任何测试套件中最大的潜在问题之一是假阳性，而使用 mock 值来测试结果是产生假阳性的非常有效的方式。

- 一个潜在的更大问题是真实方法与用于 mock 的值之间的类型不匹配问题。集成测试或验收测试可以帮助解决这个问题，但在开发过程中帮助不大。我不知道是否有自动化的方法来确保 mock 值实际上是有效的可能结果，同时还能获得使用 mocks 的好处，所以这是一个需要关注的问题。

### 7.7 比较 Mock 对象库

现在我们已经花了一些时间探讨如何使用 Mocha 来理解 mock 对象的工作原理，让我们简要看看其他流行的 Ruby mock 库是如何处理类似任务的。目前有四个流行的包：

- **FlexMock**
  这是最初的 Ruby mock 对象包。
- **Mocha**
  我们之前已经详细讨论过这个。它对 Rails 来说是准官方的，因为它在 Rails 核心中被使用。
- **RSpec**
  RSpec 库（在第 12 章 RSpec，第 186 页中有更详细的描述）定义了自己的 mock 对象包
- **RR**
  读作“Double Ruby”，它是最新的条目，比其他包具有更简洁的语法和独特的高级功能。

这是对常见功能的快速概览，而不是对每个包的完整介绍。查看文档以了解所有细节和特性——特别是 RR，具有无法映射到其他工具的功能。

### 加载到测试套件

使用这些包中的任何一个的第一部分是安装并与 Test::Unit 集成。当然，RSpec mocks 无法与 Test::Unit 集成；但是，任何其他包都可以通过在 spec_helper.rb 文件中添加 config.mock_with :rr 或 :flexmock，或 :mocha 这一行来与 RSpec 集成。

### FlexMock

```
% sudo gem install flexmock
```

然后，在 test_helper.rb 中，添加以下内容：

```
require 'flexmock/test_unit'
```

### Mocha

```
sudo gem install mocha
```

然后，在 test_helper.rb 中，添加以下内容：

```
require 'mocha'
```

### RSpec

N/A

### RR

```
sudo gem install rr
```

然后，在 test_helper.rb 的测试用例声明中，添加以下内容：

```
include RR::Adapters::TestUnit
```

### 创建空白 Stubs

这些包中最基本的功能是创建一个简单的 stub 对象，你可以在其中指定一个或多个方法的返回值。当这些方法被调用时，将返回指定的值。如果这些方法没有被调用，则什么也不会发生。以下是创建与应用程序中任何预先存在的对象都不连接的 stub 对象的语法。

### FlexMock

```
stub = flexmock("name", :method => result)
```

### Mocha

```
object = stub(:method => result)
```

方法/结果对也可以如下一节所示在块参数中指定。

### RSpec

```
stub = stub("name", :method => value)
```

### RR

```
double = stub(Object.new).method { value }
```

这可以缩写为：

```
double = stub!.method { value }
```

### 从现有对象创建 Stubs

不过，大多数时候，你会想要创建替换现有对象上方法的 stubs。在 FlexMock 和 RR 中，这涉及以对象作为参数调用特殊方法，如 FlexMock 的 flexmock(object)，而在 Mocha 和 RSpec 中，这涉及调用对象本身的方法，如 object.stubs。无论哪种情况，关于被 stub 的方法及其返回值的进一步信息通常都会链式调用在 stub 声明之后。

请记住，在 Ruby 中，类只是另一种对象，因此类方法可以像任何其他方法一样处理，如 stub(User).should_receive(:find)。

### FlexMock

```
stub = flexmock(project).should_receive(:method).and_return(value)
```

如果被 mock 的对象是字符串或符号，请使用 :base 作为第一个参数，以避免与仅包含名称的简单测试替身混淆。换句话说，调用 flexmock("fred") 是歧义的。按原样写，它只是一个名为 fred 的裸 FlexMock 对象。如果你确实想在字符串 "fred" 上 stub 方法，则使用 flexmock(:base, "fred")。

:safe 参数用于被 mock 的对象可能已经定义了与 FlexMock 使用的方法同名的方法的情况。通过 :safe 调用时，FlexMock 不会向现有对象添加额外方法。由于这些方法不存在，使用 :safe 声明的 FlexMock 对象只能通过在附加块中定义期望来使用。

```
mock = flexmock(:base, object)
mock = flexmock(:safe, project) { |mock| mock.should_receive(:a) }
```

多个 should_receive 调用可以链式调用到单个 stub，在这种情况下，它们以与 Mocha 值相同的方式循环。值也可以设置为 flexmock() 的块参数，如下所示：

```
flexmock(obj) do |m|
  m.should_receive(:method).and_return(value)
end
```

要指定错误，使用 and_raise(exception)。语法 method => value 可以作为 and_return() 的快捷方式，用于以下两种形式之一：

```
flexmock(obj).should_receive(:method => value)
flexmock(obj, :method => value)
```

### Mocha

```
obj.stubs(:method).returns(value)
obj.stubs(:method, value)
```

前两种方法是相同的。要指定错误，请使用 raises(exception) 而不是 returns。returns 方法中的多个值循环也可以写成 returns(1).then.returns(2)。

### RSpec

```
project.stub!(method).and_return(1)
```

and_return() 方法还可以接受一个块或值列表，这些值将被视为 Mocha 或 FlexMock。使用 and_raise() 引发错误。

### RR

```
stub(project).method { value }
```

这也可以写成：

```
stub(project).method.returns(value)
```

### 创建带有期望的 Mocks

所有这些包都允许你创建一个带有期望的 mock 对象，期望该方法会被调用指定次数。这里最大的区别是 FlexMock 没有单独的语法



用于创建带有期望的对象；任何替身对象都可以通过在描述链中追加像 once() 这样的方法来添加期望。在 Mocha、RSpec 和 RR 中，将具有期望的测试替身必须声明为替身对象，使用 mock() 或（在 Mocha 中）expects()。在这些库中，使用 mock() 指定方法隐式假设该方法将被调用恰好一次。

每个库都提供选项来更改方法被调用的预期次数。

RR 具有一个名为 *proxy* 的独特功能，其中方法实际上会被调用（与由 RR 设置返回值相反），但你仍然可以指定方法被调用次数的期望。

## FlexMock

```ruby
mock.should_receive(:method).and_return(value).once
```

其他选项包括 `zero_or_more_times()`、`twice()`、`never()` 和 `times(n)`。你还可以使用组合方法，例如 `at_least.once()` 或 `at_most.twice()`。

## Mocha

裸模拟对象就像裸存根对象一样，只是所有方法都预期会被调用一次。现有对象使用 `expects()` 方法转换为模拟对象。

```ruby
mock = mock()
project.expects(:method)
```

默认情况下，方法被调用恰好一次，等同于 `project.expects(:method).once`。其他选项包括 `twice()`、`at_least.once()`、`at_most.once()`、`at_least(x)`、`at_most(x)`、`times(x)`、`times(x,y)` 和 `never()`。

## RSpec

```ruby
obj.should_receive(:method).and_return(1)
```

默认期望是该方法将被调用一次。如果方法不应该被调用，请使用：

```ruby
obj.should_not_receive(:method)
```

其他方法计数期望可以使用 `once()`、`twice()`、`exactly(n).times()`、`at_least.once()`、`at_least(n).times()`、`at_most.once()`、`at_most(n).times()` 和 `any_number_of_times()` 设置。

## RR

这为单次调用设置期望。预期值是块的结果。

```ruby
mock(obj).method { value }
```

要设置方法被调用多次的期望，请使用：

```ruby
mock(obj).method.times(n) { value }
```

要设置方法不被调用的期望，请使用：

```ruby
do_not_call(obj).method
```

RR 允许你创建一个 *proxy*，它创建一个期望，即方法将被调用，但与模拟不同，它实际上会调用该方法。传递给 proxy 调用的块参数允许你对实际方法的输出进行后处理：

```ruby
mock.proxy(project).method { |actual| "#{actual}_mocked" }
```

## 按参数过滤方法

四个库都提供类似的语法来指定替身方法被调用时必须匹配的参数。这允许你根据参数指定不同的返回值。例如，你可以指定 find 方法的多个存根，每个返回不同的模型对象。除了基于参数的精确值进行匹配外，每个库还提供一些基于类或匹配正则表达式等的更通用匹配器。

### FlexMock

```ruby
mock.should_receive(:method).with("a")
```

还包括 with_any_args() 和 with_no_args()。如果传递给 with() 的参数是一个类，则该类的任何实例都匹配。如果它是一个正则表达式，则任何与该正则表达式匹配的字符串都匹配。还有一种用于更复杂逻辑的机制。

### Mocha

```ruby
project.expects(:method).with(1)
```

如果向 with() 传递一个块，则当块返回 true 时方法匹配。可以将几个其他匹配器与参数结合使用，包括 instance_of()、Not()、any_of() 和 regexp_matches()。

### RSpec

```ruby
project.should_receive(:method).with(1)
```

其他过滤器包括 anything()、any_instance_of()、hash_including()、boolean()、duck_type(message) 或正则表达式。

### RR

```ruby
mock(project).method(1) { value }
```

定义方法时只需设置参数即可。有一些特殊匹配器可以作为参数放置，包括 anything、is_a()、numeric、boolean 和 duck_type。你还可以放入范围或正则表达式。

## 替换类的任何实例

三个库还具有特殊语法，允许你为在该声明之后创建的类的任何实例指定存根或模拟行为。（注意，先前创建的类的实例不会具有替身行为。）通常，在方法声明此替身适用于所有新实例后，可以应用任何其他过滤器或期望。在每个示例中，Project 类都被装饰为在调用 save() 时返回 false。

### FlexMock

```ruby
flexmock(Project).new_instances.should_receive(:save => false)
```

在 new_instances() 之后，可以使用任何 FlexMock 期望或过滤器。

### Mocha

```ruby
Project.any_instance.expects(:save).returns(false)
```

### RSpec

RSpec 没有与此功能完全匹配的语法；最接近的变通方法似乎是：

```ruby
Project.stub!(:find).and_return(
    mock_model(Project, :save => false))
```

### RR

```ruby
mock.instance_of(Project).save(false)
```

## ActiveRecord 模拟功能

几个库为 ActiveRecord 提供了特殊功能。

### FlexMock

```ruby
flexmock(:model, Project)
```

它的工作方式与普通存根类似，其中 id()、to_params()、new_record?()、errors()、is_a?()、instance_of?()、kind_of?() 和 class() 方法已被存根为一致的默认值。

### Mocha

N/A

### RSpec

```ruby
mock_model(Project, :method => value)
```

这需要 rspec-rails 插件，并存根 id()、to_param()、new_record?() 和 errors()。

### RR

N/A

## 方法链

一些库提供在一行中为整个方法调用链设置存根或模拟的功能，而无需显式设置中间模拟对象。在需要跨多个对象进行模拟的罕见情况下，这可以使代码更清晰。

### FlexMock

```ruby
flexmock(project).should_receive("project.leader.address.city")
```

生成的模拟对象的行为与任何其他 FlexMock 对象相同。

### Mocha

N/A

### RSpec

```ruby
stub_chain(project.leader.address.city).and_return("Chicago")
```

### RR

```ruby
stub(project).leader.stub!.address.stub!.city { "Chicago" }
```

### 7.8 模拟对象总结

在本书的这一部分中，我们介绍了模型测试。首先，我们讨论了 Rails 为测试模型提供的服务，并讨论了夹具和工厂作为创建一致测试数据的机制。随着本章的展开，我们已开始从测试模型过渡到测试应用程序面向用户的部分。模拟测试对测试模型很有用，但在试图将应用程序的各个层相互隔离时，它变得特别有用。

在下一部分中，我们将讨论测试控制器和视图层。模拟对象可以是控制器测试的重要组成部分；创建模拟模型允许控制器测试独立于模型测试进行。

## 第三部分

### 测试面向用户的层

## 第 8 章

### 使用功能测试测试控制器

比模型测试更甚，Rails 控制器测试依赖于特定于 Rails 的结构和方法。控制器测试的目标是模拟对特定控制器方法的单个请求，并对结果进行断言。这可能包含也可能不包含关于视图输出的断言，具体取决于你的喜好。标准 Rails 功能测试同时包括控制器和视图测试，但第三方插件允许单独测试视图和局部视图。

### 8.1 控制器测试中有什么？

Rails 生成的控制器测试是 ActionController::TestCase 的子类，而 ActionController::TestCase 本身是用于模型测试的 ActiveSupport::TestCase 的子类。

> **名称的含义，第二部分**
>
> 我不想过分强调这一点（为时已晚），但尽管我尽量遵循标准 Rails 命名约定，功能测试这个说法我还是不太习惯。我将坚持使用控制器测试和视图测试，以便具体说明测试的实际目标。





testing。模型测试中可用的所有功能在控制器和视图测试中仍然存在。此外，通过混入的几个模块，向 ActionController::TestCase 添加了一些额外的辅助功能。你可用的有：

- 三个实例变量，分别是 @controller、@request 和 @response 的模拟对象版本。那些需要真实用户请求或客户端浏览器才能实现的功能已被打桩处理。根据我的经验，我并不直接大量使用这些变量，除了 @response.body，它在测试方法内部检查响应体文本时，对视图测试和调试很有帮助。
- 四个代表控制结构的伪哈希变量。你有 session、cookies 和 flash，它们分别代表同名的 Rails 构造，例如 session[:user_id]——虽然 cookie 变量使用字符串键，而非符号键。还有 assigns，它允许访问控制器方法中设置的任何实例变量，因此，例如，控制器方法中的 @user 可以在测试中通过 assigns(:user) 进行验证。你应该将其作为方法访问，而不是作为哈希访问——assigns[:user] 不会工作（但 assigns["user"] 会工作……）。
- 一个用于模拟每个 HTTP 动词的方法，以便假装调用控制器：get()、post()、put()、delete()，此外还有用于 Ajax 调用的额外 xhr() 方法。
- 若干针对控制器和视图测试特定方面的断言，其中最有价值的将在第 9 章“测试视图”（第 139 页）中详细介绍。

### 8.2 测试什么

控制器测试的控制器部分通常比较直接。如果你遵循良好的开发实践，复杂的功能位于模型中，并在模型测试中进行测试；这是最佳实践的原因之一是模型更容易测试。视图确实是测试起来非常麻烦的东西，我们将在第 9 章“测试视图”（第 139 页）中介绍。

1. 在完全放弃命名话题之前，为什么是 ActionController 和 ActionView，却是 ActiveSupport 和 ActiveRecord？

### 8.3 模拟控制器调用

控制器测试的一般结构包括一个设置方法，用于放置数据和会话上下文，然后是一个单独的测试方法，用于模拟对控制器的调用并验证控制器响应。这种结构的最简化版本大致如下：

```
setup :generic_setup

def generic_setup
  @task = Task.create
  login_as :admin
end

test "should show a task" do
  get :show, :id => @task.id.to_s
  assert_equal(@task.id, assigns(:task).id)
  assert_response :success
  assert_template :show
end
```

Rails 为每个 HTTP 动词提供了一个测试方法：get()、post()、put() 和 delete()。这些方法的工作方式相同。模拟调用的第一个参数是要调用的控制器方法。第二个参数包含成为调用 params 的键/值对。将复杂数据类型放入参数名称的 Rails 约定在此处同样适用，因此 `foo => {project => {id => "3"}}` 会创建 `params[:task][:project][:id] = '3'`。

2. 如果你大量使用上下文，那么模拟调用可以放在上下文中。有关此结构的示例，请参见第 11.1 节“上下文”（第 170 页）。

在大多数情况下，参数参数是传递给控制器的唯一参数，因此被写成由 Ruby 组合成哈希的键/值对列表。但是，这些测试方法有可选的第三个和第四个参数，分别用于设置会话和闪存的哈希。在以下代码片段中，会话正在获取用户 ID 和当前项目，而闪存正在获取一条通知：

```
get :show, {:id => @task.id.to_s}, {:user_id => "3",
:current_project => @project.id.to_s}, :notice => "Flash text"
```

xhr() 方法模拟对控制器的 Ajax 调用。该方法的签名略有不同；第一个参数是 HTTP 动词，第二个是控制器方法，其余参数与其他 HTTP 模拟方法的顺序相同：

```
test "my ajax call" do
  xhr :post, :create, :task => {:id => "3"}
end
```

控制器对使用 xhr() 进行的测试调用的响应，与其响应实际 Ajax 请求的方式完全相同。也就是说，如果你使用更现代的 respond_to 块，则请求将匹配 format.js 块。或者，控制器方法 xhr? 对正在测试的操作将返回 true。

模拟控制器调用时有两个陷阱。第一个是控制器方法被直接调用，而不经过路由文件。这意味着测试并未验证该方法是否实际上可以使用给定的 HTTP 动词访问——这可以通过单独的路由测试来完成，我们将在稍后的第 8.6 节“测试路由”（第 137 页）中介绍。对于 RESTful 控制器来说，这尤其令人恼火，因为 HTTP 动词非常重要，测试可能会使用意外的 HTTP 动词而掩盖潜在问题，却未能捕获该问题。

我在测试 Ajax 与 REST 的交叉点时曾被这个陷阱困住。如果前面示例中通过 Ajax 调用的方法实际上不期望 HTTP POST（例如，它是标准的 RESTful 编辑方法），则测试会通过，但代码在浏览器中会失败。

测试环境与真实请求之间的另一个区别是，真实请求参数始终是字符串，而这些测试调用在调用控制器方法之前不会将键/值对的值转换为字符串。在许多情况下这并不是什么大问题——如果你只是对 ID 参数执行 find() 操作，ActiveRecord 无论如何都会做正确的事。但是，如果你依赖于变量的精确匹配（例如，直接将参数与 ID 进行比较），则类型可能很重要，你可能会有一个在测试环境中通过的测试，而浏览器中的代码却失败。

这可能在安全测试中成为一个问题。如果控制器方法如下所示：

```
def create
  if current_user.id == params[:id]
    # allow
  else
    # deny
  end
end
```

而测试如下所示：

```
test "I can create" do
  login_as(@user)
  put :create, :user_id
  #assert that allowed branch was taken
end
```

测试会通过，因为测试中的 params[:id] 是整数，但 create() 方法在浏览器中会失败，因为 params[:id] 将是字符串。解决方法是确保测试值在测试中转换为字符串。一个建议是将 @user.to_param 作为 put() 的参数；此方法优于 @user.id.to_s，因为如果你以后重写 to_param() 方法，它能给你一些灵活性。

### 测试文件上传

当你想在测试中伪造文件上传时，Rails 提供了辅助方法 fixture_file_upload() 来提供帮助。它接受两个参数：相对于 Rails 根目录的实际文件路径和 MIME 类型。你将其作为传递给控制器测试中 Rails 方法的键/值对的值部分来使用，例如 post :upload_icon, :icon => fixture_file_upload('/public/images/test_icon.png', 'image/png')。控制器将该值视为上传的文件。

### 8.4 测试控制器响应

在控制器方法中，你通常想要验证的最基本的事情是，它返回你期望的 HTTP 状态码，并且适当的 Rails 模板负责返回响应。Rails 提供了三个断言方法来帮助你：assert_redirected_to()、assert_response() 和 assert_template()。

当你期望的是正常的 HTTP 响应而不是重定向时，可以在测试中使用 assert_response() 和 assert_template() 的组合来指示你的期望，如下所示：

```
test "successful index request" do
  get :index
  assert_response :success
  assert_template "index"
end
```

让我们来分解一下。assert_response() 实际上验证 Rails 发送到浏览器的响应代码。通常，测试中的预期值是 :success，表示代码 200，或者是 :redirect，它匹配任何 300–399 范围（表示某种形式的重定向）。其他特殊值包括 :missing，用于匹配 404 错误，以及 :error，用于匹配任何 500–599 错误范围。除了特殊值，预期参数也可以是预期响应的确切整数。所有单独的响应代码也都有各自特定的符号等价物，尽管很少使用。³

assert_template() 验证 Rails 用于生成响应的模板。模板名称的指定方式与控制器中使用 render :action 时完全相同——模板名称可以是字符串或符号。如果参数只是单个字符串或符号，则将其与渲染该操作的主模板名称进行比较。如果你以 assert_template :partial => '_user_data_row' 形式的键值参数调用 assert_template()，则你正在测试在渲染控制器操作时是否会调用指定的局部模板。测试方法中的局部模板名称必须包含前导下划线。添加 :count 选项可验证指定的局部模板被调用了特定次数，这对于在循环中渲染的局部模板可能很有用。

3. 大约有 50 个不同的状态码；完整列表可以在 Rails 源代码的 actionpack/lib/action_controller/status_codes.rb 中找到。





对于重定向，Rails 提供 `assert_redirected_to()`，它接受任何可以解析为 URL 的对象作为参数。（`assert_redirected_to()` 隐式调用 `assert_response :redirect`，因此您无需为该操作编写单独的断言。）

如果 `assert_redirected_to()` 的参数是一个哈希，如：

```
assert_redirected_to :controller => :task, :action => :show, :id => 3
```

那么如果控制器中指定的实际重定向 URL 也使用哈希，Rails 测试只检查断言中实际使用的键，从而允许您进行部分匹配。但是，如果实际重定向 URL 是通过命名路由或 RESTful 路由机制指定的，Rails 将坚持要求精确匹配。

您可以针对命名或 RESTful 路由方法进行检查：

```
assert_redirected_to new_task_url
```

或者针对与 RESTful 路由对应的对象：

```
assert_redirected_to @task
```

Rails 控制器测试不会——再说一遍，不会——跟随重定向。您编写的任何数据验证仅适用于重定向发生之前的方法。如果出于某种原因您需要测试跟随重定向，诚邀您在集成测试中尝试；参见第 13 章，*使用集成测试测试工作流*，第 215 页。

### 8.5 测试返回的数据

Rails 允许您通过前面提到的四个集合验证控制器方法生成的数据：assigns、session、cookies 和 flash。其中，assigns 是控制器中创建的实例变量哈希，是最常用的。典型用法可能如下所示，包含 assigns 的常见用法，以及 session 的一个刻意设计的用法：

```
test "should show task" do
  get :show, :id => @task_1.id
  assert_response :success
  assert_equal @task_1, assigns(:task)
  assert_equal "task/show", session[:last_page]
end
```

4. 在 Rails 2.2 之前，有一个方法允许您从测试中跟随重定向，但仅限于同一控制器内。该方法在 Rails 2.2 中已被弃用。

### 陷阱：要求登录

这件事让我困扰的频率惊人。在要求用户登录的网站上，我通常会在添加要求用户登录的过滤器之前先写一点网站代码，通常是为了在强制安全性之前先正确搭建网站架构。我为 Devise 添加一行 `before_filter :authenticate_user!`，砰——所有控制器测试都失败，因为测试没有有效登录，因此被重定向到控制器之外。似乎我总是花比应有的更长时间才想起为什么会发生这种事（到现在这应该只需要大约十秒钟）。总而言之，请记住在测试中加入登录。使用 Devise 时，默认这意味着在 setup 块中放入 `include Devise::TestHelpers`，以及在第 3.4 节，*安全立即！*，第 53 页中指定的一些其他设置。

cookies 和 flash 特殊变量的用法类似，尽管我并不经常为 flash 编写测试。

5. 关于 cookies 需要注意一点：在 Rails 2.3 及更高版本中，控制器测试中的 cookies 只是字符串。在早期版本中，如果您想测试 cookie 属性，还可以将它们指定为 CGI::Cookie 对象。在 Rails 2.3 中，似乎除非手动访问请求头，否则无法测试 cookie 属性。

在控制器中测试模型数据时，请记住，您通常不希望重复实际的模型测试，而且您绝对不希望控制器测试取代模型测试。在模型测试中测试模型更简单、更有效——设置更少，测试通常也更清晰、更集中。参见第 4.2 节，*测试项目视图：一系列测试*，第 64 页，了解如何在测试驱动开发过程中交错控制器和模型测试的描述。

### 模拟还是不模拟

虽然您希望确保覆盖控制器本身特有的任何错误条件，但您不需要测试模型的所有错误和条件路径：同样，这最好在模型测试中管理。但是，您确实希望验证控制器是否得到了预期的对象。在许多情况下，只需知道控制器对象正在调用预期的模型方法并设置了预期的变量即可。由于模型测试涵盖了模型方法的结果，知道该方法使用预期参数被调用就足以验证控制器的状态。

这是使用模拟对象的一个潜在绝佳用例。模拟对象测试在第 7 章，*使用模拟对象*，第 101 页中有更详细的介绍，但以下是使用 Ruby 模拟对象工具 Mocha 在控制器测试中使用它们的示例：

```
test "should show task" do
  task = Task.new
  Task.expects(:find).with(1).returns(task)
  get :show, :id => 1
  assert_response :success
  assert_equal task, assigns(:task)
end
```

Task.expects 行有两个独立的功能：

- 存根函数。绕过真实的 find() 方法，以便如果对象收到 find() 调用，它将返回 task 而不调用实际的 Task.find() 方法。请注意，这完全绕过了数据库。

- 模拟函数。设置一个期望，即 find() 在此测试中将被调用恰好一次。如果未调用该方法，测试将失败。

这意味着您可以测试控制器行为，而无需担心模型实现的细节——事实上，您可以在编写模型方法之前就测试控制器。这有一个缺点，这是任何模拟测试都共有的。设置模拟对象可能耗时且脆弱，如果从模拟对象返回的对象与真实方法不匹配，您可能会掩盖控制器或视图中的错误。

一种折中方案是 *spy*（间谍）的概念，Double Ruby 模拟对象框架允许这样做。基本上，您可以将模型方法标记为感兴趣，然后设置一个断言，表明该方法确实已被调用。在 Double Ruby 语法中，测试可能如下所示：

```
test "should show task" do
  stub.proxy(Task).find('1')
  get :show, :id => 1
  assert_response :success
  assert_received(Task) { |t| t.find('1') }
  assert_equal task, assigns(:task)
end
```

6. 间谍也可以通过名为 Bourne 的扩展 gem 添加到 Mocha 中。

此代码片段中只有两行特殊代码。在第 2 行，创建了一个名为 *proxy*（代理）的特殊 Double Ruby 构造。基本上，这只是正常调用该方法，但将该方法标记为 Double Ruby 需要跟踪的方法。由于 Double Ruby 现在正在跟踪对该方法的调用，您可以根据方法调用次数进行断言，在此示例中断言 Task 类实际上收到了 `find(1)` 方法调用。我认为这是在真实模拟和在控制器中实际测试模型方法之间取得平衡的好方法。

关于模拟对象测试的利弊，在第 7 章，*使用模拟对象*，第 101 页中有更多内容。另请参见第 7.2 节，*存根*，第 103 页，了解如何使用模拟对象来增强标准 Rails 脚手架生成的代码中失败状态的测试覆盖率的描述。

### 8.6 测试路由

虽然 Rails 路由的基础很简单，但希望自定义 Rails 对 URL 的响应可能会导致对应用程序在 URL 与 Rails 动作之间转换（反之亦然）时到底会做什么的困惑。Rails 提供了两个核心方法，您可以使用它们来指定或验证路由行为。

这两个 Rails 方法，assert_generates() 和 assert_recognizes()，互为镜像。让我们按字母顺序来看它们。

assert_generates() 方法将预期路径字符串作为第一个元素，将键/值对哈希作为第二个元素。如果 Rails 路由器会将键/值对转换为预期字符串，则测试通过——它正在进行字符串比较。以下是 Huddle 的一个示例：

```
assert_generates "/status_reports/1",
  {:controller => "status_reports", :action => "show", :id => "1"}
```

在此示例中，Rails 针对哈希运行路由器并将其与字符串进行比较。

反向方法 assert_recognizes() 交换了参数的顺序，也交换了执行顺序。

```
assert_recognizes {:controller => "status_reports",
  :action => "show", :id => "1"}, "/status_reports/1"
```

7. 您也可以选择对返回结果进行后处理，尽管一个明显的用例并不立即浮现在脑海中。





在这种情况下，第二个参数会经过 Rails 路由器处理，将其转换得到的参数与第一个参数中的哈希进行比较。

assert_recognizes() 的参数更灵活一些。第二个参数也可以是一个包含两个键的哈希，一个是 path 键，一个是 method 键，这样你就可以像这样测试 RESTful 路由：

```
assert_recognizes({:controller => "status_reports",
:action => "update", :id => "1"},
{:path => "/status_reports/1", :method => :put})
```

出于此测试的目的，第一个参数可以写成 RESTful 方法或命名路由方法，尽管我不太清楚这有什么改进：

```
assert_recognizes new_status_report_url, 'status_reports/new'
```

如果你想测试查询字符串中会包含的项，必须将它们作为可选第三个参数中的哈希传递——仅仅将它们附加到字符串路径参数上是不行的：

```
assert_recognizes({:controller => "status_reports",
:action => "show", :id => "1", :all => true},
"/status_reports/1", {:all => true})
```

RSpec 会自动将路由测试作为控制器脚手架的一部分生成，但默认测试不会。我通常不习惯包含这些测试，但在路由指令变得复杂的情况下，它们很有用。

### 8.7 接下来

在本章中，我们介绍了如何为测试目的模拟控制器操作。接下来，我们将浏览 Rails 堆栈中其他面向用户的部分。下一章将讨论视图测试以及何时和为什么需要它。之后，我们将讨论测试辅助方法：我见过的几乎每个 Rails 应用程序都有未经测试的辅助方法，我们将展示一些应对方法。在下一章中，我们将以如何将 JavaScript Ajax 测试集成到 Rails 测试套件中为例来结束。

## 测试视图

视图测试与测试控制器和模型有根本的不同，因为完全测试视图输出耗时极高，即使做到了，也很难验证视图在浏览器中的实际外观。更不用说，过于详细的视图测试在应用程序外观持续重新设计时臭名昭著地脆弱。使用 Rails 的工具，你最好尝试指定和验证应用程序输出的逻辑和语义结构。

### 9.1 视图测试的目标

成功的视图测试是一门艺术——很难找到适当的平衡点，既不能测试得太少导致测试价值极低，也不能测试得太多导致你的 HTML 设计师对它们稍加挑剔它们就会崩溃。

当你想要做以下某件事时，创建一个视图测试：

- 验证视图层可以无错误运行。这当然是你对视图测试的最低期望。话虽如此，如果你知道视图的每个分支都能实际运行，你可以避免一些生产部署的尴尬。
- 验证控制器收集的数据在视图中按预期表达。你尤其会想要测试任何依赖于特定数据存在或不存在的视图逻辑是否按预期工作。
- 验证基于安全性的输出；例如，管理员可能在页面上有允许他们进入编辑模式的链接。或者用户可以编辑自己的帖子，但不能编辑其他用户的帖子。等等。

在 Rails 本身中，视图测试不应尝试做以下任何事情：

- 验证响应的精确文本或 HTML 标记。这容易随机崩溃。
- 验证网站面向用户的外观。即使你能想出一种在 Rails 中自动完成此操作的合理方法，同样，它也太容易崩溃了。Selenium 等其他工具可以处理其中一些测试。

### 9.2 成功视图测试的关键

上一节的列表明示，视图测试与模型或控制器测试有些不同。视图测试比模型或控制器测试更具印象性。为了使视图测试保持可控，你需要假设 HTML 保持测试的精神。也就是说，如果你正在测试具有 DOM ID project_description 的元素的存在，那么为了你自己的理智，你需要假设该 DOM ID 的内容实际上会与项目描述相关，而不是比如说月相。

牢记这一点，以下是编写视图测试时保持专注的一些指导原则：

尽量不要测试 HTML 标签特定内部文本的存在。如果你觉得需要这种双重检查，那么你的测试可能太具体了。不过，测试更通用的正则表达式匹配有时是有用的。你可能会想说，如果你正在测试测试数据中专门创建的字段的精确内容，那么测试 HTML 标签的内部文本是可以的。也许吧，但当有人决定在实际文本字段中添加“出生日期”短语而你不得不修复一堆测试时，别怪我。你比我更了解你的代码，但我看过这部电影，它很少有好结局。

相反，在语义级别测试视图。在 HTML 标签上到处放置 DOM ID，并测试具有预期 DOM ID 的标签的存在或不存在。或者，考虑使用描述某些输出语义角色的 CSS 类进行标记，即使该 CSS 类没有关联特定的样式（例如，给表格的所有数据行一个 data_row CSS 类）。这样你可以验证输出的结构

> **验证 HTML**
>
> assert_select() 的一个非常强大的副作用是，该方法会解析 HTML，如果 HTML 格式不正确（例如，缺少结束标签），则会发出警告。（不幸的是，警告消息不带堆栈跟踪，因此如果警告突然在测试套件中间弹出，可能很难追踪。）出于这个原因，即使你在调用中不执行任何其他验证，在输出上运行 assert_select() 也是有价值的。如果你想更正式地测试有效标记，可以查看 GitHub 上的 html_test 插件。

而不会陷入内容中。额外的 DOM ID 在后续的 Ajax、CSS 和浏览器调试中也很有帮助。

测试 DOM ID 的唯一例外是表单元素；你可以使用它们的 name 属性来测试这些元素（这允许你直接验证随后 POST 调用中将包含的键）。你甚至可以测试 value 属性，至少有时可以。

除了测试响应中包含的内容外，测试响应中不包含的内容也非常有用，尤其是在处理具有不同角色且因此有不同输出的用户时。

### 9.3 使用 assert_select

assert_select() 方法是验证 HTML 内容的一种强大且灵活的方法。我们使用 CSS 选择器语法来指定要在输出中查找的 HTML 结构。assert_select() 方法会自动查看 @response.body 以找到要测试的输出。一旦找到匹配的结构，你可以进一步测试结构的内容或找到的匹配数量。assert_select() 的基本结构在验收测试框架 Webrat 和 Capybara 中有轻微变化地被复制使用；参见第 14 章，使用 Webrat 和 Capybara 编写更好的集成测试，第 224 页。

assert_select() 最简单的用法仅仅是测试特定 HTML 标签的存在：

```
`assert_select("form")`
```

如果响应体中至少有一个 HTML 表单元素，则此断言为真。（顺便说一句，标签选择器必须是字符串，而不是符号。）

有三种方法可以使 `assert_select()` 测试更具体。你可以使用各种 CSS 风格的语法装饰来增强选择器，你可以指定标签的内容，并且可以根据选择器和内容指定应该存在的匹配标签数量。或者你可以三者兼施。

这三个选项中最不复杂的是指定标签的内容。如果传递给 `assert_select()` 的下一个参数是字符串或正则表达式，则只有当至少有一个匹配的 HTML 标签且其内部内容与参数匹配时，断言才为真。字符串参数必须精确匹配内容。正则表达式参数必须精确匹配内容。以下两个示例都匹配 `<span>Happy Birthday</span>`：

```
assert_select("span", "Happy Birthday")
assert_select("span", /Birthday/)
```

如果选择器后的第二个参数是数字或范围，则测试验证响应中匹配元素的数量是精确数字或在范围内。在实践中，我使用此方法来验证，例如，索引视图中的表格为每个显示的元素具有一行：

```
assert_select("tr", 5)
assert_select("tr", 2..3)
```

你也可以使用 true 和 false 作为第二个参数来编写测试。true 表示默认的“一个或多个”行为，false 表示没有匹配元素：`assert_select(form, false)`。常见的场景是一个视图，其中不同的文本元素为不同用户显示。仅测试选项的存在会在测试中留下一个漏洞：一个始终显示所有选项的视图将通过测试。测试不应该存在的文本的不存在会暴露那个特定的错误。

如果你想大胆地同时指定文本和计数，最终参数是一个哈希或一些键/值对。键 `:text` 和 `:count` 匹配你已经看到的功能：

```
assert_select("span", :text => "User Name", :count => 5)
```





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

### 9.4 测试发送邮件

测试发送邮件的过程与视图测试密切相关。通常，你有兴趣验证两个独立的逻辑部分：首先，你的应用程序在预期时发送电子邮件；其次，电子邮件内容是你想要的。Rails ActionMailer 的某种间接性质使得测试电子邮件不如可能的那样明显，但并不困难。本节假设你正在使用 ActionMailer——如果你使用第三方工具来管理电子邮件，你可能需要找到不同的测试方法。





要在 Rails 中测试电子邮件，请配置测试设置，使 ActionMailer 将电子邮件保存在可查询的数据结构中，而不是实际发送它们。此步骤应已在 Rails config/environments/test.rb 文件中为你完成：

```ruby
config.action_mailer.delivery_method = :test
```

请记住在测试设置中放入下一行；这样做可确保保存邮件的数据结构被清空。否则，其他测试中的电子邮件会残留并使你的测试结果无效：

```ruby
ActionMailer::Base.deliveries.clear
```

你可以创建的最快速的电子邮件测试是检查是否已发送电子邮件。方法 ActionMailer::Base.deliveries.size() 返回自上次清空 ActionMailer::Base.deliveries 对象以来已发送的电子邮件数量。因此，判断是否已发送电子邮件的简单方法就是查询它：

```ruby
assert_equal 1, ActionMailer::Base.deliveries.size
```

Rails 提供了一个类似于 assert_difference 的快捷方式。该方法接受一个块，并确定在执行块的过程中发送了多少封电子邮件：

```ruby
assert_emails 1 do
  get :forgot_password
end
```

assert_emails() 方法的参数是块中需要发送的电子邮件数量，断言才能通过。assert_emails() 方法不依赖于已调用 clear() 方法；它会在块前后自行跟踪计数。还有一个 assert_no_emails()，它等同于 assert_emails(0)。

如果你想指定电子邮件消息的内容，而不仅仅是数量，Rails 提供了 assert_select_email() 方法，你可以这样使用：

```ruby
assert_select_email do
  assert_select "div", :text => "Email Reset"
end
```

assert_select_email() 允许你进行 assert_select() 断言，这些断言将应用于 ActionMailer::Base.deliveries 仓库中当前每封电子邮件的正文。块中的所有电子邮件都必须通过断言，整体才能通过。此方法仅在你的传出电子邮件内容类型为 text/html 时才有效，这是一个重大限制。

你可以使用类似下面的代码直接测试已发送电子邮件的功能：

```ruby
email = ActionMailer::Base.deliveries.first
assert_equal "Forgot Password Notice", email.subject
assert_equal @user.email, email.to
assert_match /new password/, email.body
```

基本访问器具有预期的名称。你可以在 [http://guides.rubyonrails.org/action_mailer_basics.html](http://guides.rubyonrails.org/action_mailer_basics.html) 上了解有关如何检查邮件对象的更多信息。

在核心 Rails 之外，Shoulda 提供了一些用于测试电子邮件的辅助方法；这些方法在第 11.4 节“Shoulda 断言”（第 175 页）中有所描述。不过，测试电子邮件最可靠的方式与 RSpec 相关联（参见第 12 章“RSpec”，第 186 页），并且与 Cucumber 配合使用也非常出色（参见第 15 章“使用 Cucumber 进行验收测试”，第 235 页）。email-spec 库提供了一些非常有用的辅助方法。大部分情况下，它们是执行我们已检查过的测试的优雅 RSpec 方式，但该库还提供了跟踪电子邮件中链接返回网站的功能，这对于包含电子邮件的用户交互验收测试非常有帮助。该库的主页是 [http://github.com/bmabey/email-spec](http://github.com/bmabey/email-spec)。

### 9.5 测试辅助方法

辅助方法是大多数 Rails 应用程序的存储阁楼。通常，辅助模块包含可重用的视图逻辑片段，例如控制打印什么输出或根据模型数据更改显示的逻辑。在实践中，辅助模块往往会充斥着各种似乎无处安放的杂物。更糟糕的是，由于 Rails 测试辅助方法的机制功能不足且不够普及，即使辅助方法包含大量逻辑，它们也往往不经过测试。

不幸的是，辅助方法在 Rails MVC 模式结构中占据着有些模糊的位置。辅助方法某种程度上属于视图层，但它们经常被用作视图与模型之间，甚至视图与控制器之间的通道。辅助测试与模型测试有很多共同点——例如，单个辅助方法可以逐个进行单元测试。但是，为了在测试上下文中正确运行辅助方法，至少需要加载一些用于 Rails 功能测试的测试控制器框架，并且正确设置需要几个额外步骤。

Rails 有一个用于测试辅助方法的核心机制，大约在 Rails 2.1 中添加；它是整个核心堆栈中最好的秘密之一。（或者说曾经是……从 Rails 2.3 开始，每当你生成控制器时，就会生成辅助测试。）你可以在 ActionView::TestCase 中找到它。这个类创建一个假控制器环境，以便可以加载、调用和测试辅助方法。

如果你使用的是 Rails 2.3 之前的任何版本，为了让辅助测试正常工作，你必须在 test/test-helper.rb 文件或辅助测试本身中显式 require 'action_view/test_case'。你的实际辅助测试类是 ActionView::TestCase 的子类。Rails 生成的测试骨架如下：

```ruby
require 'test_helper'

class UsersHelperTest < ActionView::TestCase
end
```

命名约定与 Rails 中的其他一切一样：在辅助模块名称末尾添加 Test 以获取类名，并添加 _test 以获取文件名。因此，你的 UsersHelper 模块在 users_helper_test.rb 中进行测试，并声明为 class UsersHelperTest < ActionView::TestCase。从 Rails 2.3 开始，Rails 将辅助测试放在 test/unit/helpers 目录中。

到此，你就可以开始了，可以像测试常规模型方法一样测试辅助方法（稍后将描述一两个例外）。例如，如果你有以下辅助模块：

```ruby
module UsersHelper
  def display_name(user)
    "#{user.first_name} #{user.last_name}"
  end
end
```

测试很简单：

```ruby
class UsersHelperTest < ActionView::TestCase

  test "a users display name" do
    @user = User.new(:first_name => "Ron", :last_name => "Lithgow")
    assert_equal("Ron Lithgow", display_name(@user))
  end

end
```

在你的测试类中，你应该可以访问项目中的所有辅助方法以及所有常规 Rails 辅助方法，这些方法由 `ActionView::TestCase` 自动加载。

### 9.6 测试块辅助方法

在 Rails 2.2 中，模板中存储输出流的私有 `_erbout` 变量被更改为公共实例变量。这一更改在 `_erbout` 的直系亲属之外引起的波澜不大，但确实产生了两个非常好的效果。它使得可以直接将辅助方法中的文本注入到 ERb 输出中，而无需处理块变量，并且它也使测试块辅助方法变得更加容易。

一个*块辅助方法*是一个辅助函数，在 ERb 文件中调用时，它接受一个由 ERb 文本组成的块。块辅助方法的两个常见用途是作为访问控制，其中辅助方法中的逻辑决定是否调用块中的代码，以及作为可能围绕多种不同文本的 HTML 的包装器代码——例如圆角矩形效果。

以下是一个块辅助方法的小示例：

```ruby
def if_logged_in
  yield if logged_in?
end
```

它的调用方式如下：

```erb
<% if_logged_in do %>
  <%= link_to "logout", logout_path %>
<% end %>
```

你可以这样测试它（在 Rails 2.2 及更高版本中）：

```ruby
test "logged_in" do
  assert !logged_in?
  assert_nil(if_logged_in {"logged in"})
  login_as users(:quentin)
  assert logged_in?
  assert_equal("logged in", if_logged_in {"logged in"})
end
```

我们在这里利用的是，块中的最后一个值成为块的返回值，进而成为方法中的最后一个值，最终成为方法的返回值。因此，如果没有人登录，块不会触发，方法返回 `nil`。如果用户已登录，那么块中传入的任何内容——在这里是字符串 `logged in`——都是辅助方法的返回值。





这也适用于直接将值拼接到 ERb 流中的帮助器。这个略显牵强的帮助器：

```
def make_headline
  concat("<h1 class='headline'>#{yield}</h1>")
end
```

以及测试：

```
test "make headline" do
  assert_dom_equal("<h1 class='headline'>fred</h1>",
      make_headline { "fred" })
end
```

同样，我们利用了 concat() 既返回最终字符串又将其放入 ERB 输出的特点。使用这种测试时要小心：你实际上并没有在测试 ERb 输出，只是在测试帮助器方法的返回值。

如果这还不够好，你可以利用 concat 会将其文本添加到输出缓冲区（你也可以在测试中访问该缓冲区）这一事实，来实际针对 ERb 输出进行测试：

```
test "make headline with output buffer" do
  make_headline { "fred" }
  assert_dom_equal("<h1 class='headline'>fred</h1>", output_buffer)
end
```

在这个测试中，帮助器调用将文本放入 output_buffer，然后在测试的最后一行对其进行验证。assert_dom_equal() 方法用于测试两个字符串的 HTML 是否等效，即使它们的属性列表形成方式不同。

### 9.7 在帮助器测试中使用 assert_select

输出缓冲区技巧挺不错的，但如果你能将 assert_select() 的全部灵活性应用于输出，那就更好了。在正常情况下，assert_select() 会查看 @response.body 以获取要解析的文本。有两种绕过方法。你可以伪造一个 @response.body 对象，或者将 assert_select() 指向任意字符串。

任意字符串机制可能更简单——在你的 test/test_helper.rb 中包含以下方法。

```
def assert_select_string(string, *selectors, &block)
  doc_root = HTML::Document.new(string).root
  assert_select(doc_root, *selectors, &block)
end
```

此方法创建一个 HTML 选择器对象，Rails 会将其作为 assert_select() 的第一个选择器参数接受。使用此方法的示例如下：

```ruby
test "make headline with response body" do
  assert_select(display_name(user), "div.first_name")
end
```

在其他情况下，你可能需要更完整的控制器设置，因为你在测试会话逻辑。你也可能希望直接调用 assert_select()。如果是这样，你可以轻松添加控制器设置。将此模块放在某个位置，然后 require 它，而不是 action_view/test_case：

下载 huddle/test/helper_test_case.rb

```ruby
require 'action_view/test_case'

module ActionView
  class TestCase

    setup :setup_response
    def setup_response
      @output_buffer = ""
      @request    = ActionController::TestRequest.new
      @response   = ActionController::TestResponse.new
      @session = {}
      @request.session = @session
    end

    def session
      @request.session
    end

    def make_response(text)
      @response.body = text
    end
  end
end
```

这会添加一个 TestResponse 对象；如果你需要用于测试，它还会提供一个 session 对象。新类现在有 make_response() 方法，它会接受任意文本并将其直接放入 @response.body 中。你只需要调用 make_response() 并传入你想要断言的文本即可：

```ruby
test "make headline with response body" do
  make_headline { "fred" }
  make_response output_buffer
  assert_select("h1.headline")
end
```

### 坑：url_for

虽然所有核心帮助器都会自动加载到 ActionView 测试环境中，但有一两个帮助器对真实控制器对象有重大依赖，因此在帮助器测试期间会以晦涩的错误消息失败。最典型的就是 url_for()。一种解决方法是在你自己的测试用例中定义 url_for() 来覆盖它（方法签名是 def url_for(options = {})）。返回值由你决定；我发现简单的存根响应通常就足够了。

我并不打算为这种将 assert_select() 引入帮助器测试的方式辩称其最优雅，但它确实有效。我认为这种机制可能会为块帮助器或嵌套的 assert_select() 调用产生更易读的测试。请注意，ActionView::TestCase() 每次调用帮助器方法时都会创建自己的新 TestResponse 对象——所以如果你出于某种奇怪的原因有一个依赖于帮助器中精确 @response 对象的测试，你可能会遇到响应对象在帮助器调用之间无法保留值的问题。

### 9.8 你应该在帮助器上花费多少时间？

你花在测试帮助器上的时间，很大程度上取决于具体的帮助器，或者更一般地说，取决于你如何使用帮助器。如果你在帮助器中有大量视图逻辑，并且它们正朝着某种呈现器的方向发展，那么验证任何复杂逻辑是个好主意。像这里的 make_headline() 这样的简单 HTML 方法，不需要大量测试（当然，如果测试让你感到负担沉重，就更不需要了）。但是，如果你确实在帮助器中发现了 bug，就把该方法单独拿出来，为其编写测试。

### 9.9 何时进行视图测试

以审慎、仔细的方式测试视图逻辑很重要。在所有 TDD 中，对程序逻辑的任何更改都应由测试驱动。尽管你不应该将大部分逻辑放在视图层中，但你需要有一些围绕显示的逻辑，并且应该对其进行测试。

但是，复杂的视图逻辑应该移动到帮助器中，² 帮助器更容易测试；参见第 9.5 节“测试帮助器”，第 148 页。严格的 TDD 过程在视图层往往会有些失效。对我来说，视图编程有时感觉更具探索性，所以我通常先写一点视图代码，然后再回过头来写测试。只要测试与代码之间的反馈相对紧密，这个过程就不会对你造成伤害。视图测试也可以使用 Cucumber（参见第 15 章“使用 Cucumber 进行验收测试”，第 235 页）或 Rails 集成测试（参见第 13 章“使用集成测试测试工作流”，第 215 页）在集成测试层中进行管理。找到最适合你的工作流程。

2. 许多第三方工具将帮助器概念扩展为一个名为 Presenter 的完整对象，它有效地在视图与一个或多个模型之间充当中介。

## 第 10 章

## 测试 JavaScript 和 Ajax

我多次进行过这样的对话：

> **我：** 你使用什么测试工具？
> 
> **其他人：** 哦，你知道，shoulda、factory_girl。
> 
> **我：** 你测试你的视图吗？
> 
> **其他人：** 有时候。在必要时。
> 
> **我：** 你如何测试你的 Ajax？
> 
> **其他人：** [带着无奈] 我们不测试。

公平地说，有时角色是颠倒的，是我观察到我们不测试我们的 JavaScript。

说实话，你能怪我吗？测试 JavaScript 和 Ajax 是件麻烦事。一方面，JavaScript 经常，嗯，是用 JavaScript 写的。这是一门不错的语言，但它在测试框架支持和承诺方面，从来没有像 Ruby 那样达到过那么高的水平。¹ 不仅如此，Ajax 操作通常只在浏览器中发生。如果这些操作仅存在于视图层中，就很难提取出来进行用户测试。还有整个浏览器依赖的问题。很难责怪某人放弃整个测试工作，直接写代码。

然而，随着越来越多的应用程序逻辑移到浏览器中以创建酷炫且有用的用户体验，让这段代码不经过测试的风险变得越来越大。在本章中，我们将介绍一些在 Rails 应用程序内部测试 JavaScript 和 Ajax 的策略和工具。

本章并非旨在成为所有可能 JavaScript 工具的完整指南；我们根本没有那么多篇幅。本章概述的工具结构是一种我取得过一些成功的方法，并且我认为你也可以成功使用。本章描述的工具链的优势在于，它允许你既在浏览器中测试 Ajax，也作为常规命令行 Ruby 测试的一部分进行测试。在 Rails 应用程序之外，你还应该考虑像 Selenium 这样的浏览器级验收工具，作为测试整个 Web 应用程序的一种方式。

### 10.1 首先，RJS

即使在臭名昭著的对新工具挑剔的 Rails 社区中，Ruby JavaScript（RJS）从“编写 Ajax 的酷炫新工具”到“使用它略显尴尬地承认你不喜欢编写 JavaScript 的工具”的兴衰似乎也发生得很快。RJS 出现的时代，JavaScript 工具包非常笨拙，因此做出潜在的额外服务器调用并在 Ruby 中编写简单的客户端命令，以避免编写可怕的 JavaScript，这是合理的。从那以后，JavaScript 工具取得了真正的进步，非侵入式 JavaScript 的理念已经传播开来，Ruby 和 Rails 社区也更加习惯于在 JavaScript 中编写更复杂的客户端交互，所有这些因素结合在一起，使得 RJS 看起来最多是多余的。

话虽如此，RJS 对于那些在有限的 RJS 功能集内、并且足够简单不需要整个 JavaScript 框架的重量的快速 Ajax 功能仍然很不错，例如基于当前服务器数据对页面特定点进行简单的动态更新。此外，由于 RJS 本质上作为 Rails 控制器动作执行，因此比仅存在于浏览器中的其他 JavaScript 更容易测试。另外，旧版 Rails 项目中可能仍然有一些你可能希望纳入测试的 RJS。

你测试 RJS 的首选武器是 `assert_select_rjs()` 方法。这个方法不像你想象的那样与普通的 `assert_select()` 相似。`assert_select_rjs()` 调用的含义取决于调用该方法时的参数数量。在我看来，调用该方法的标准方式是接受两个参数，第一个参数是与现有 RJS Rails 方法匹配的符号，第二个参数是 DOM ID。





DOM ID 可以是静态的，也可以是计算得出的，如本示例所示：

```
assert_select_rjs :replace, dom_id(@project)
```

如果相关的控制器调用返回一段 RJS JavaScript 代码片段，且该片段包含对 RJS replace() 方法的调用，其 DOM ID 与 dom_id(@project) 匹配，则该断言通过。这并不断言——暂时——正在注入到该 DOM 元素中的文本内容。如果第一个参数是 RJS 方法 :insert，则第二个参数可以是插入位置（:top、:bottom、:before 或 :offset），在这种情况下，只有当该方法和位置是从 RJS 中调用时，断言才会通过。如果没有位置参数，则对给定 DOM ID 的任何插入都会匹配。

assert_select_rjs() 中的断言可以设置得更宽松。如果没有方法符号，则对该 DOM ID 的任何 RJS 调用都会通过断言。如果 assert_select_rjs() 没有任何参数，则只要输出中进行了任何 RJS 调用，断言就会通过——就实际表达有用内容而言，这并不是最有帮助的断言。

不过，显然，如果你能指定发送回客户端页面的 HTML 细节，RJS 断言会更有价值，或者至少更详细。为了实现这一点，你需要向 assert_select_rjs() 传递一个块。作为块容器，assert_select_rjs() 的行为与普通的 assert_select() 完全相同，这意味着你可以在块中放置 assert_select() 调用，它们将针对从发送到客户端的 RJS 调用中提取的 HTML 进行求值。

```
assert_select_rjs :replace, dom_id(@project) do
  assert_select "div#project_name", :text => @project.name
end
```

除了测试 RJS 调用的存在之外，前面的代码片段还测试了用于替换现有文本的 HTML 是否包含一个以 @project.name 为内容的 div 元素。这适用于任何与向浏览器发送文本相关的 RJS 调用——例如，remove() 不需要块调用。

如果你碰巧在使用 RJS，那么 RJS 应该像视图一样进行测试，而且由于 RJS 几乎总是表明应用程序逻辑发生了变化，这意味着 RJS 调用几乎总是应该有测试。测试需要多详细取决于你——通常我确实会测试返回到浏览器的文本的具体内容，但大多数时候，我只在调用比较简单时才使用 RJS。当调用变得更复杂时，我们会转而使用实际的 JavaScript，它需要自己的测试框架。

### 10.2 使用 Jasmine 从 Rails 测试 JavaScript

一旦你摆脱了 RJS 辅助轮，开始骑上那辆名为实际 JavaScript 的“大孩子自行车”，测试的尴尬就显而易见了。许多 JavaScript 测试框架在浏览器中运行，这当然有助于确保在该浏览器中的保真度，但对于 TDD 风格的紧密反馈测试来说，却又慢又笨拙。要是你能同时在两种模式下工作就好了……好吧，你可以，使用一个名为 Jasmine 的 JavaScript BDD 测试框架，以及一个将 Jasmine 包装在 Ruby 中的 gem 和另一个生成更友好命令行输出的 gem。

如果你在使用 Jasmine，那么采用不干扰式 JavaScript 风格编写会让你更加满意，我将其定义为将 JavaScript 与 HTML 标记分离。以不干扰式编写 JavaScript 时，HTML 页面主体中不会指定任何 JavaScript 行为。相反，事件处理程序会在其他地方编写的函数中绑定到 DOM ID，并在页面加载时注入到页面中。

不干扰式风格有许多优势——一般来说，它将浏览器客户端 JavaScript 开放到完整的现代软件技术范围。就我们在此的目的而言，最大的优势是，与 HTML 视图层分离的 JavaScript 更容易隔离和测试。

### 10.3 Jasmine 入门

Rails 版 Jasmine 作为一个 gem 分发，这使你可以在 Rails 应用程序中访问 Jasmine 测试框架。然后你可以使用 gem 'jasmine' 将 Jasmine 添加到 Bundler 的 Gemfile 中，并使用 bundle install 确保一切就绪。安装 gem 后，你可以生成 Jasmine 文件：

```
% bundle exec jasmine init
Jasmine has been installed with example specs.
```

要运行服务器：

```
rake jasmine
```

要使用 Selenium 运行自动化 CI 任务：

```
rake jasmine:ci
```

在 Rails 2 中，启动命令是 script/generate jasmine。

幕后，Jasmine 已经创建了一些文件。它创建了一个 `spec/javascripts` 目录——即使你使用 `Test::Unit`，Jasmine 也会创建一个 `spec` 目录。在该目录中，Jasmine 放置了一个示例文件 `PlayerSpec.js`，你不需要保留它，还有三个你需要保留的其他文件。文件 `helpers/SpecHelper.js` 是 Jasmine 对 `Test::Unit` 的 `test_helper.rb` 的类似物，support 目录中有一个 `jasmine_runner.rb` 脚本和一个 `jasmine.yml` 配置文件。我们稍后会讨论配置文件。

Jasmine 还向 `public/javascripts` 目录添加了两个示例文件，同样，如果你不需要，可以删除它们。最后，它添加了一个定义两个不同任务的 Rake 文件，用于运行 Jasmine。

### 10.4 运行 Jasmine 测试

Jasmine gem 定义了两个任务，让你运行 Jasmine 规范。第一个就是 `rake jasmine`。

```
$ rake jasmine
your tests are here:
    http://localhost:8888/
```

该 Rake 任务使用 Selenium 允许你在浏览器中运行测试。你只需要访问 Rake 任务帮助提供的 [http://localhost:8888](http://localhost:8888) 地址，测试套件就会运行，如下一页所示的图 10.1。²

浏览器内显示会向你展示 Jasmine 套件中的每个测试——绿色表示通过，红色表示失败。点击任何测试或测试组都会重新运行这些测试。

如果你想真正从命令行运行测试，Jasmine 提供了 `rake jasmine:ci` 任务。取决于你对“从命令行”的定义有多严格，这个任务确实从命令行提示符运行测试。算是吧。输出看起来像这样：

```
% rake jasmine:ci
Waiting for jasmine server on 49421...
«Some boring stuff»
==> Waiting for Selenium RC server on port 49427... Ready!
Waiting for suite to finish in browser ...
```

2. 我怀疑如果我每天都要创建新的 Jasmine 项目，这可能会很烦人，但目前，作为作者，我真的很高兴 Jasmine 团队在其通用分发版中提供了一个可运行的示例。

| Jasmine 1.0.1 修订版 126b311b16 | 显示 ✓ 已通过 ☐ 已跳过 |
|---|---|
| 5 个规范，0 个失败，耗时 0.024 秒 完成于 Sun Oct 10 2010 15:17:37 GMT-0500 (CDT) | 运行全部 |
| Player | 运行 |
| 当歌曲已暂停时 | 运行 |
| - 应指示歌曲当前已暂停 | 运行 |
| - 应该可以恢复 | 运行 |
| #resume | 运行 |
| 如果歌曲已在播放，则应抛出异常 | 运行 |
| 应该能够播放一首 Song | 运行 |
| 告诉当前歌曲用户是否将其设为收藏 | 运行 |

图 10.1: Jasmine

- Player
  - 应该能够播放一首 Song
  - 告诉当前歌曲用户是否将其设为收藏

- Player 当歌曲已暂停时
  - 应指示歌曲当前已暂停
  - 应该可以恢复

- Player#resume
  - 如果歌曲已在播放，则应抛出异常

耗时 0.048983 秒

从那个会话记录中你看不到的是，Jasmine 任务实际上已经打开了一个 Firefox 浏览器，正在该浏览器中运行测试，并将结果报告回终端会话。如果你有一个失败的测试，你会看到一个指向有问题行的堆栈跟踪。由于该任务需要启动 Jasmine 服务器、Selenium 远程服务器和 Firefox 浏览器窗口，你可以安全地推断，实际运行测试所需的 0.048 秒只是该任务从开始到结束所花费总时间的很小一部分。

正如 ci 后缀所表明的，这个任务旨在集成到你的持续集成服务器中，每当代码库有新的签入时都会运行。如果你想要稍微



更适合常规开发，你可以尝试 jazz_money gem，3 它使用 harmony gem 从 Ruby 进程执行 JavaScript，这意味着你的 Jasmine 测试确实在终端会话中运行。

3. 就我写作时而言，jazz_money gem 正处于……等等……版本之间，差异足够大，以至于我认为提供详细的安装说明没有帮助。有关当前更新，请参见 http://github.com/pivotalexperimental/jazz_money。

### 10.5 编写 Jasmine 测试

除非你知道如何编写 Jasmine 测试，否则知道如何运行 Jasmine 测试也没什么帮助。考虑到它是 JavaScript 而不是 Ruby，Jasmine 的语法尽可能像 RSpec。如果你还不熟悉 RSpec 的基础知识，那么值得去第 12 章 RSpec（第 186 页）看看，然后再回到这里。

与 RSpec 类似，Jasmine 测试的基本单元使用 describe() 和 it() 表示。Ruby 使用块，而 JavaScript 使用匿名函数，这会给你类似这样的代码：

```javascript
describe("on my edit page", function() {

  beforeEach(function() {
    clearMyValues();
  });

  it("should do something neat on start", function() {
    initValues();
    expect(userCount).toEqual(2);
  });

});
```

与 RSpec 类似，describe() 创建一组相关测试，beforeEach() 函数定义在每个测试前执行的回调，而 it() 描述一个测试。expect() 和 toEqual() 方法组合是 Jasmine 中匹配器的等价物。要否定匹配器，可以链式调用 not() 方法，例如 expect(userCount).not.toEqual(2)。

你可以嵌套 describe() 方法，定义多个 beforeEach() 函数的语义与我们讨论过的 Ruby 库完全相同——先外层后内层。有一个类似的 afterEach() 方法在每个测试后执行，正如你所料，它按从内到外的顺序执行。beforeEach() 和 afterEach() 方法也可以放在任何 describe() 方法之外，在这种情况下，该函数适用于文件中的所有测试。Jasmine 独有的一个特点是，任何单个 spec 都可以通过在其主体中定义一个接受函数参数的 this.after 方法来定义自己的 after 功能：

```javascript
it('does something', function() {
    this.after(function() { cleanUp(); });
});
```

有时在单个 spec 级别进行清理是必要的，以清除 DOM 或事件处理程序的全局信息，否则这些信息会在测试之间持续存在。

Jasmine 定义了大约十几个默认匹配器。有关完整列表，请参阅 http://pivotal.github.com/jasmine/matchers.html 上的 Jasmine 文档。以下是最有用的几个。这些应该相当自解释。

```javascript
expect(obj).toBeFalsy;
expect(obj).toBeGreaterThan(value)
expect(num).toBeLessThan(value);
expect(obj).toBeNull();
expect(obj).toBeTruthy;
expect(array).toContain(value);
expect(obj).toEqual(value);
expect(str).toMatch(regex);
```

Jasmine 使添加自定义匹配器变得容易。第一步是定义匹配器。你需要考虑两个不同的参数。实际值，即 expect() 方法的参数，作为 this.actual 公开。你想传递给匹配器本身作为匹配器逻辑一部分的任何参数，都可以直接作为参数列表传递。如果匹配器通过，匹配器函数需要返回 true。因此，示例匹配器可能如下所示：

```javascript
function(expected_name) {
    return this.actual.name === expected_name;
}
```

要实际使用匹配器，需要使用 addMatcher() 函数将其注册到 Jasmine 中，该函数在任何 before() 或 it() 方法内都可用。匹配器可以在 addMatcher() 内内联定义，如下所示：

```javascript
beforeEach(function() {
    this.addMatchers({
        toHaveTheName: function(expected_name) {
            return this.actual.name === expected_name;
        }
    });
});
```

当然，你不必在内联中定义匹配器函数。该函数可以在任何地方定义，赋值给变量，并在 addMatchers() 函数中引用。同样，这里的 beforeEach() 也可以在辅助文件中全局定义。

当然，说我们可以全局定义方法，就引出了一个问题：Jasmine gem 究竟如何确定要加载哪些文件，无论是用于测试还是作为被测试的应用程序。与从文件系统推断这些项目的 Test::Unit 和 RSpec 不同，Jasmine gem 从 spec/javascripts/support/jasmine.yml 文件中的条目确定测试套件的边界。

你在 jasmine.yml 文件中可以做的第一件事是指定要加载的 JavaScript 源库：

```
Download hudson/jobs/spec2/jsp/javascripts/support/jasmine.yml
src_files:
  - public/javascripts/prototype.js
  - public/javascripts/effects.js
  - public/javascripts/controls.js
  - public/javascripts/dragdrop.js
  - public/javascripts/application.js
  - public/javascripts/**/*.js
```

这里的每一行都是一个不同的模式，任何匹配该模式的 JavaScript 文件都会被加载，并可从 Jasmine 文件中访问。文件按顺序加载，这解释了为什么你会指定单个文件，尽管最后一行中的通配符涵盖了所有文件。通过指定哪些文件优先加载，你可以确保文件之间的任何依赖关系都得到管理。

虽然 JavaScript 文件列表可能是你最需要编辑的内容，但 jasmine.yml 文件还允许你指定可用于 DOM 测试的 CSS 文件、带有自定义匹配器函数等的辅助文件，以及实际 Jasmine spec 文件的位置。

Jasmine 有一个非常灵活且功能丰富的模拟框架，Jasmine 将其称为间谍（spies）。你使用 spyOn() 方法声明一个间谍，该方法接受两个参数。第一个参数是一个对象，第二个参数是一个字符串，即对象响应的方法名称。你也可以使用 Jasmine 的 createSpy() 方法声明一个空间谍。例如：

```javascript
var User = {
  username: 'zachary',
  authenticate: function(password) {
    return someWebServiceCall(this.username, password);
  },
};
```

```javascript
authWithCallback: function(password, callbackFunction) {
  if authenticate {
    return callbackFunction(password);
  }
};
```

在前面的片段中，我创建了一个名为 myUser 的对象，它了解 authenticate() 方法，然后使用 spyOn 方法为该方法创建一个间谍。此时，间谍所做的只是阻止对 authenticate() 方法的实际调用，并只返回 null。在第二个 spec 中，创建了一个空间谍，并作为回调函数传递给 authWithCallback() 方法。

到目前为止，这还不太有帮助，但有几种不同的方法可以添加有用的行为。

我们可以在间谍上创建期望，从而测试模拟方法是否被调用。请注意，使用 spyOn() 时，间谍实际上是对象命名空间的一部分，但使用 createSpy() 创建的空间谍可以直接使用。因此，你可以像这样添加基本期望：

```javascript
expect(myUser.authenticate).toHaveBeenCalled()
expect(myUser.authenticate).toHaveBeenCalledWith('password')

expect(spy).toHaveBeenCalled()
expect(spy).toHaveBeenCalledWith('password')
```

我们在创建间谍时可以对其进行增强，以更改仅返回 null 的默认行为。这些方法适用于使用 spyOn() 或 createSpy() 创建的间谍。

```javascript
spyOn(myUser, 'authenticate').andCallFake(aFunction);
spyOn(myUser, 'authenticate').andCallThrough();
spyOn(myUser, 'authenticate').andReturn(arg);
spyOn(myUser, 'authenticate').andThrow(exception)
```

andCallFake() 方法接受一个方法作为参数，并在调用间谍时调用该方法，这与 Ruby 模拟包接受块作为参数完全类似。andCallThrough() 方法的不同之处在于，它允许类似间谍的观察行为，并且还像没有间谍一样调用原始方法。andReturn() 和 andThrow() 都指定了假方法被调用时的行为，再次类似于我们已经看到的 Ruby 模拟包。

### 10.6 将 Jasmine 与动态 Rails 集成

如果你在这本书中阅读有关 Jasmine 的内容，那么你很可能最感兴趣的是测试与你的 Rails 应用程序交互的 JavaScript。这意味着你想要测试的大部分内容都将取决于你页面的特定 DOM 结构以及你创建的事件绑定。Jasmine 设计为与 DOM 和框架无关，因此它不提供开箱即用的紧密 Rails 集成支持。然而，只要稍加努力，就可以编写使用 Rails 应用程序输出作为 DOM 固件的 Jasmine spec。有几种方法可以做到这一点；这里概述的机制来自 Pivotal 博客上 JB Steadman 的文章 http://pivotallabs.com/users/jb/blog/articles/1152-javascripttests-bind-reality-。

这里的想法是编写一个脚本，只生成 HTML 并将其放入临时文件中，以便 Jasmine 稍后加载。原始的 Pivotal 版本为此目的使用了 RSpec，理论是这些文件将作为常规测试套件的一部分生成。但 RSpec 在这里并没有什么神奇之处，只是 RSpec 已经加载了 Rails 环境并准备好进行轻松查询。你需要做的是在任何 RSpec spec、集成测试或其他生成你希望在稍后的 Jasmine 测试中使用的 HTML 的地方添加类似下面的一行：

```
save_fixture(response.body, 'body', 'project_file')
```





save_fixture() 方法是来自 JB 博客文章的一个辅助方法，我在此对其做了非常微小的调整：

```
Download huddle3_spec2/spec/spec_helper.rb
def save_fixture(raw_markup, name, parent_element="body")
  markup = html_for(raw_markup, parent_element)
  fixture_path = File.join(RAILS_ROOT, '/tmp/is_dom_fixtures')
  Dir.mkdir(fixture_path) unless File.exists?(fixture_path)
  fixture_file = File.join(fixture_path, "#{name}.fixture.html.erb")
  File.open(fixture_file, 'w') do |file|
    file.puts(markup)
  end
end
```

save_fixture() 方法从一个使用 Nokogiri 提取和清理 HTML 的方法中获取其 HTML 文本。

```
Download huddle3_spec2/spec/spec_helper.rb
def html_for(html, selector)
  doc = Nokogiri::HTML(html)
  remove_third_party_scripts(doc)
  content = doc.css(selector).first.to_s
  return convert_body_tag_to_div(content)
end
```

此处调用的清理方法的具体细节并不重要。它通过从输出中移除已知的 DOM 元素来清理第三方脚本。更重要的是，它将 body 标签更改为普通的 div 标签，因为，正如我们将看到的，我们将把这段文本注入到已有的 Jasmine 页面中。一个重要的事实是，如果你要从 RSpec 控制器方法中尝试此调用，则需要在 RSpec describe 块中调用过 render_views（在 RSpec 1.x 中，那是 integrate_views），以便 RSpec 生成输出。

然后，你可以从 Jasmine 借助一些辅助方法来使用 fixture，这些方法可以在 http://github.com/pivotalb/js-fixture-example 在线找到，也可以在本书代码示例的 code/huddle3_rspec2/javascripts/helpers/load_fixture.js 中找到。GitHub 仓库是一个完整的应用程序，展示了如何将 fixture 集成到 Rails 应用中。缺点是它是为 RSpec 1.3 编写的，RSpec 辅助代码需要做一些小调整才能在 RSpec 2.4 中工作。

- 4. 最值得注意的是，RSpec 1.3 辅助代码实现在类 Spec::Rails::Examples::ControllerExampleGroup 内部，而在 RSpec 2 中，完全限定类名是 RSpec::Rails::ControllerExampleGroup。

```
describe("huddle project behavior", function() {
  it("does some fancy ajax thing", function() {
    spec.loadFixture("project_file");
    $(":project").click();
    // and then some expectations
  });
});
```

这里有几点说明。一旦 fixture 加载完毕，你可以使用 jQuery 或你选择的框架来与 DOM 交互。作为该页面一部分生成的任何事件绑定也会被加载，并随后可从 spec 中触发。任何属于外部脚本的事件绑定（这些脚本通常会在 fixture 主体之前加载，例如在 application.js 文件中），需要在 fixture 加载后于 Jasmine 测试中单独加载。例如，如果你的 JavaScript 事件处理程序被整齐地分离到函数中，则需要在加载 fixture 后调用这些函数，以便 Jasmine 代码能够遵循这些事件处理程序。

此外，你需要在每个测试后清除全局事件绑定和 DOM：

```
Download huddle_spec2/spec/javascripts/helpers/specHelper.js
```

```
beforeEach(function() {
  $("#jasmine_content").empty();
  spec.clearLiveEventBindings();
});
```

```
spec.clearLiveEventBindings = function() {
  var events = jQuery.data(document, "events");
  for (prop in events) {
    delete events[prop];
  }
};
```

诚然，这并非一个简单的过程，我希望未来的 Jasmine gem 版本能将其中一些内容移入框架中，至少作为一个选项。话虽如此，这已经非常接近你在 Rails/Ajax 框架中想要的一切了：你可以使用实际的应用程序代码来驱动 JavaScript 测试，可以在浏览器或命令行中运行测试，而且一切都相当容易创建和运行。在过去的一年里，JavaScript 测试有了很大改善，从令人难以忍受的烦人变成了真正可行且有价值的事情。随着 JavaScript 继续成为动态 Web 应用的重要组成部分，增加测试是一件非常好的事情。

## 第四部分

## 测试框架扩展

## 使用 Shoulda 和 Contexts 编写更清晰的测试

Rails 发行版中包含的核心测试工具非常出色，在我当年做 Java 应用程序时，我真希望能有它们。即便如此，仍有一些扩展、插件和框架能让这些工具更加强大，并让我们编写出更加简洁清晰的测试。我们已经见过其中几类：第 6.5 节“数据工厂”第 87 页中的数据工厂，以及第 7 章“使用模拟对象”第 101 页中的模拟对象工具。

数据工厂和模拟工具扩展了我们在测试中可以干净利落地完成的事情范围。在接下来的两章中，我们将讨论改变测试整体结构的测试插件。在本章中，我们将讨论上下文作为表示相关测试组的一种方式，以及组织测试的能力如何导致一种不同的测试风格，即每个测试只包含一个断言。一个名为 Shoulda 的 Rails 插件将这种测试风格添加到标准的 Test::Unit 之上。此外，Shoulda 将许多常见的测试模式打包成一行宏，可以轻松插入到我们的测试中。

在讨论单断言测试风格时，我们将展示 Shoulda 如何在 Test::Unit 之上实现它们，同时在 RSpec 中仍然有用。单断言风格在某些场景中比其他场景更合适，我们还将介绍一些工具，使在 Test::Unit 中编写单断言测试变得稍微容易一些。

在下一章中，我们将探讨 RSpec。RSpec 并非构建在 Test::Unit 之上，而是一个完全独立的并行测试工具，拥有自己的结构、语法和风格。RSpec 的设计目的是让我们能够指定系统行为，并着重于使我们的代码读起来尽可能自然。

### 11.1 上下文

在第 2.3 节“*设置和拆卸*”第 29 页中，我们了解到 Test::Unit 和 Rails 允许我们将常见的设置和拆卸行为提取到在每个测试前后自动运行的方法中。这是一个方便的功能，但有一个缺陷：设置方法对给定类中的所有测试都是通用的。由于 Rails 倾向于将单个控制器或模型的所有测试保存在一个文件中，这可能会引起问题。

通常，你会发现，除了对整个类共有的设置之外，你还会有仅对测试的一个内聚子集共有的从属设置。例如，你可能正在为已登录用户、未登录用户和管理员编写控制器测试。虽然所有这些测试都有共同的设置，但每组测试都有不与其他测试共享的单独用户初始化。要是测试能带有自己的启动方法进行分组就好了，一个不与所有其他测试共享的启动方法。…

上下文的概念应运而生。上下文并非核心 Rails 测试工具的一部分，但由三个不同的插件以非常相似的方式实现：RSpec、Shoulda，以及一个由 Jeremy McAnally 编写、名为 Context 的 gem。¹ 在本次讨论中，我们将使用 Shoulda 语法。RSpec 上下文将在第 12.2 �“*使用 describe 的上下文*”第 190 页中讨论。

context() 方法用于将一组测试分组为一个集合，目的是为它们提供一个不与测试类中其他测试共享的公共设置和拆卸块。

基本思想是，每个上下文都有自己的方法，在该上下文中的每个测试前后运行——Context gem 使用 before() 和 after() 作为这些方法的名称，而 Shoulda 使用 setup() 和 teardown()。不想透露下一章的内容，但 RSpec 使用 before(:each) 和 after(:each)。

1. 我写下这些文字时，Shoulda 作为独立工具的状态尚不确定，等你读到这本书时，Shoulda 的上下文部分很可能也已被提取为一个独立的 gem。





在上下文中，我们通过调用方法 `setup()` 和 `teardown()` 来定义设置和拆卸块。我们可以拥有任意数量的不同设置或拆卸块；它们将按定义顺序执行。示例如下：

```
class ProjectControllerTest < ActionController::TestCase
```

```
context "with an admin user" do
  setup do
    login_as_admin
  end

  teardown do
    logout
  end

  test "admin features" do
    # something administrative
  end
end
```

```
context "with a regular user" do
  setup do
    login_as_normal
  end

  test "normal features" do
    # something normal
  end
end
```

每个上下文中的测试都会在每个测试之前运行该上下文的 `setup()` 方法。我们仍然可以在任何上下文之外使用标准的 Test::Unit 设置和拆卸块。这些方法会在每个测试开始时，先于上下文设置方法被调用。

由于一个简单的 Ruby 方法即可创建上下文，我们可以像动态生成测试一样动态生成上下文：

```
["admin", "root"].each do |role|
  context "with a #{role} user" do
    setup do
      @user = User.new(:role => role)
    end

    test "can login" do
      # this test is run twice, once in each context
    end
  end
end
```

我并非一概推荐这样做，但这是可行的。在测试中使用这种元编程时需要小心，因为增加的复杂性会让错误更容易进入测试，而且元编程会让未来的读者更难理解测试。

上下文也可以嵌套，只需在旧上下文中声明一个新上下文即可实现。当我们有一个希望其他扩展该设置的测试共享的设置时，通常会这样做。在这个示例中，两个内部上下文共享 @product 对象，但一个测试管理员用户会看到什么，另一个测试普通用户会看到什么：

```
context "For the product show page" do
  setup { @product = Product.create(:name => "WonderFlonium") }

  context "with an administrative user" do
    setup { User.create(:admin => true) }
    should "see edit link" do
      get :show, :id => @product.id.to_s
      assert_select "a", "edit"
    end
  end

  context "with a normal user" do
    setup { User.create(:admin => false) }
    should "not see an edit link" do
      get :show, :id => @product.id.to_s
      assert_select "a", "edit", :count => 0
    end
  end
end
```

设置块的调用顺序符合预期，即从父上下文向下到子上下文——上下文可以嵌套任意深。不过，很难想象实际场景中需要超过三层（也许四层）的嵌套。无论如何，如果存在拆卸块，它们会按相反顺序解析，即从子上下文向上到父上下文。

嵌套上下文很棒，因为它们可以减少测试中的重复，特别是测试设置中的重复，这使得更容易将注意力集中在实际进行测试的部分。但是，如果上下文或其中的测试变得很长，就很容易难以跟踪通过各层嵌套上下文的执行线程。有时，为了让情况更清晰，在测试中保留少量重复是值得的。

### 11.2 Shoulda 基础

让我们简要讨论一下 Shoulda 的基础知识。它作为 gem 分发，因此对于 Rails 3，我们只需要将其包含在 Bundler 的 Gemfile 中：

```
gem "shoulda"
```

在 Rails 2.x 中，我们需要在 `config.rb` 文件中添加以下行：

```
config.gem 'shoulda', :lib => 'shoulda'
```

安装后，它会将自身插入 Test::Unit，因此使用 Shoulda 不需要进一步的 include 或 require。除了与 Test::Unit 配合使用外，Shoulda 的匹配器和断言功能也可以与 RSpec 集成。要实现这一点，需要在 `spec/spec_helper.rb` 文件的 RSpec 配置块之前某处添加 `require 'shoulda'`。

我们已经看到了使用 Shoulda 语法定义上下文的方法。在 Test::Unit 中，Shoulda 提供了 `should()` 方法来定义测试，这类似于 Rails 标准的 `test()` 方法或旧式的 `Test::Unit construct def test_`。在 Rails 添加 `test()` 方法（其作用基本相同）之前，这要酷得多。该方法接受一个字符串测试名称和一个定义测试的块。下面是一个简单示例：

```
should "actually work" do
  @user = User.new
  assert User.valid?
end
```

这将创建一个名为 `test_should_actually_work()` 的方法，并将其纳入标准的 Test::Unit 测试运行器中。

在上下文体中，我们可以定义任意数量的 `should()` 测试。为了澄清，`should()` 测试不需要位于上下文中；上下文只是一种将相关测试分组在一起的方便方式。

### 11.3 单断言测试

当添加到 Test::Unit 时，Shoulda 与 RSpec 有很多功能上的相似之处。然而，Shoulda 推广了一种不同的测试结构风格，该风格依赖于上下文和嵌套上下文。这种风格的定义特征是每个测试应仅包含一个断言的理念。本质上，原本会是带有一些设置和一系列断言的测试，现在将设置放在上下文设置中，而每个断言都成为一个独立的测试。

换句话说，测试包含三个基本步骤：设置测试数据、执行某个操作和验证结果。在传统风格的 Test::Unit 测试中，设置在设置块中，操作和验证在实际测试中。通常，一个测试有多个断言。

在单断言风格的测试中，设置和操作位于上下文设置中，实际测试中只留下验证。如下一节所示，Shoulda 带有许多宏，旨在在上下文体中使用，其中已执行被测操作。设计目标是每个测试仅包含一个断言，但显然这并不总是可行的。关于索引页面的一组示例测试可能如下所示：

```
context "with the index page" do
  setup do
    @p1 = Product.create(:name => "product 1")
    @p2 = Product.create(:name => "product 2")
    get :index
  end

  should "be successful" { assert_response :success }
  should "set the users" do
    assert_same_elements([@p1, @p2], assigns(:users))
  end
  should "display the table rows" do
    assert_select "tr.product_row", :count => 2
  end
end
```

此测试的操作 `get :index` 位于第 6 行的上下文设置中。每个 `should()` 测试都有一个断言，因此上下文实际上相当于更经典测试风格中的一个测试。在下一节的 11.4 节 Shoulda 断言中，我们将看到 Shoulda 有一些宏来简化编写这些测试，并在第 183 页的 11.7 节单行测试工具中，我们将看到一些用于单行测试的其他工具。

这种风格有一个显著优势：每个单独的断言现在都会独立运行。如果它们都在同一个测试中，一个断言的失败将阻止后续断言被求值。这使我们从测试套件中对代码有了稍微准确一些的看法。这种风格的主要缺点是速度损失，因为设置块现在为每个断言调用一次。如果设置向数据库添加了大量对象，可能会出现显著的减速。就可读性而言，我个人认为两种风格之间没有巨大差异，尽管单断言测试在简单情况下可能更清晰。但是，单断言风格确实往往会导致更深层嵌套的上下文，这些上下文可能难以浏览。

### 11.4 Shoulda 断言

除了 context() 和 should() 辅助方法外，Shoulda 还定义了一组额外的测试方法，可以使测试更易于阅读。

首先是几个可以描述为本应在 Rails 核心中的断言的方法。特别有用的两个是 assert_same_elements() 和 assert_contains()。assert_same_elements() 方法接受两个数组，如果数组包含相同的元素（即使元素顺序不同），则返回 true。因此，以下测试将通过：

```
should "have the same elements" do
  assert_same_elements([1, 1, 3, 4], [4, 1, 3, 1])
end
```

如果一个数组多次包含某个元素，则另一个数组必须包含相同次数的该元素。

同样有用的是 assert_contains()，它接受一个数组和一个对象。如果数组包含该对象，则断言通过。如果该对象恰好是正则表达式，则如果数组中的任何元素匹配该正则表达式，断言通过。其对应的是 assert_does_not_contain()：

```
should "contain things" do
  assert_contains([1, 2, 3, 4], 2)
  assert_does_not_contain([1, 2, 4], 7)
end
```

对于 ActiveRecord，我们有 assert_valid() 和 assert_save()，两者都接受一个 ActiveRecord 模型，如果模型当前有效或可以保存，则返回 true。我们还有 assert_good_value()，其基本形式接受三个参数。第一个参数是 ActiveRecord 模型，第二个是属性，第三个是值。如果给定模型中定义的验证条件下，该值对属性有效，则断言通过。可选的第四个参数由字符串或正则表达式组成，它导致断言检查任何验证错误都不匹配该参数；它将“好的”检查限制为单个验证错误。其对应的方法 assert_bad_value() 正好相反。在这两种方法中，第一个参数是...



ment 可以是一个类，在这种情况下，会创建该类的新实例并用于断言。

### 11.5 Shoulda 一行式

Shoulda 因其一行式测试匹配器而闻名，这些匹配器是可以用单行表达的强大测试。在大多数情况下，这些测试设计为放置在上下文或顶层类中，而不是放置在 should() 测试内部。然后，这些测试根据上下文设置来验证某些条件。

Shoulda 为 ActionController、ActionMailer、ActionView、ActiveRecord 和 ActionMailer 定义了特定的一行式匹配器。在 Shoulda 的早期版本中，这些测试实际上是以 should_ 开头的类方法。然而，随着时间的推移，Shoulda 团队转向了更类似 RSpec 的匹配器结构，其中测试是可以在更通用的 should 或 should_not 方法之后使用的方法，如以下 ActiveRecord 测试所示：

```
class CalendarTest < Test::Unit::TestCase
  should have_many(:tasks)
end
```

请注意，第 2 行的调用不在上下文或测试内部。相反，它生成一个包含一个断言的测试，即 Calendar 类与 Task 类具有 Rails 的 has_many 关联。

此外，每个可以在 should 之后调用的方法，也可以在 should_not 方法之后调用，这会反转该方法的效果：should_not have_many(:tasks) 在类没有该关联时通过。许多匹配器不接受参数，而是在其后带有可以链式调用的进一步方法，以产生相同的效果。如果你熟悉 RSpec，你会从 RSpec 语法中识别出这些功能。（那些不熟悉 RSpec 的人，在读完下一章后就会熟悉。）事实上，Shoulda 匹配器完全兼容以包含在 RSpec 规范中，这是一个重要特性。

### Action Controller 宏

ActionController 方法通常设计为在其 setup 中发出控制器调用的上下文内使用，并验证控制器操作的常见副作用。以下代码示例以一种相当牵强的方式展示了最有用的方法。这并非完整集合；有关全部内容，请查看 Shoulda 文档 http://dev.thoughtbot.com/shoulda/。

```
context "with the index page"
  setup { get :index }
  should assign_to(:projects)
  should render_template(:index)
  should render_with_layout('application')
  should respond_with(:success)
  should respond_with_content_type('application/pdf')
end
```

```
should route(:get, '/index', :action => :index).to(
  :action => :index)
```

```
context "with a redirect"
  setup { get :an_action_that_redirects }
  should redirect_to('route_path')
  should set_session(:user_id).to(nil)
  should set_the_flash.to(/Sorry/)
end
```

让我们更仔细地看一下。首先，如果控制器将该名称的实例变量设置为任何值，should assign_to() 就会通过。我们可以使用两个链式方法使测试更具体。with() 方法（如 should assign_to(:object).with(@project)）仅在变量被赋予该特定值时才使断言通过，而 with_kind_of() 方法接受一个类作为参数，如果赋值与该类具有 kind_of?() 关系，则通过。

should redirect_to() 接受任何 Rails url-convertible() 对象作为参数；或者，该方法可以接受一个评估为类 URL 对象的块。should respond_with_content_type() 方法接受一个字符串，该字符串必须精确匹配 MIME 类型；一个符号，使用 Ruby 的标准查找表将其映射到 MIME 类型；或一个正则表达式，必须匹配 MIME 类型的字符串。

should set_session() 方法类似于 should assign_to()，但检查会话列表。to() 链式方法接受会话中的预期值。should set_the_flash().to() 接受字符串或正则表达式作为其参数。

should route() 方法有点特殊，因为它检查常规路由，而不是特定于特定控制器的内容。第一个参数是 HTTP 动词；第二个是 URL 字符串。其余参数是表示路由过程中 Rails 设置的选项的键/值对。如果我们不在选项列表中指定控制器，Shoulda 将从当前测试类的名称推断控制器。要链接包含预期路由的方法，预期路由和实际路由将使用与第 8.6 节 *测试路由*（第 137 页）中描述的标准 Rails 路由测试相同的逻辑进行比较。

### ActiveRecord 宏

有许多 ActiveRecord 宏，其中大多数旨在在上下文之外运行，并检查 ActiveRecord 模型的关系或验证。再次，我将在一个略显牵强的测试类中展示最有用的示例用法，并将任何特殊说明放在末尾：

```ruby
class ProductTest < ActiveSupport::TestCase
  should allow_mass_assignment_of(:name)
  should allow_value("123").for(:serial_number)
  should belong_to(:company)
  should ensure_inclusion_of(:price).in_range(0..100)
  should ensure_length_of(:name).is_at_most(10)

  should have_and_belong_to_many(:orders)
  should have_many(:categories)
  should have_one(:brand)
  should validate_acceptance_of(:agreement)
  should validate_numericality_of(:price)
  should validate_presence_of(:password)
  should validate_uniqueness_of(:email)
end
```

一些一般说明：请记住，所有这些匹配器也可与否定的 should_not() 方法一起使用。所有预期会出错的匹配器（例如 should_not allow_value）都接受一个可选的链式方法 with_message()，这允许我们测试确切的错误消息。在 Shoulda 的旧版本中，许多这些方法接受一个可选的参数列表。该功能似乎已被删除。

ensure_length_of() 匹配器有一系列用于指定长度的链式方法，包括 is_at_least()、is_at_most() 和 is_equal_to。

### ActionMailer 宏

Shoulda 定义了一个用于测试 ActionMailer 行为的匹配器；它称为 `should_have_sent_email()`。如果没有链式方法，则在发送了电子邮件时通过。可以添加一个或多个链式方法：`from()`、`to()`、`with_body()` 和 `with_subject()`。

```
should_have_sent_email.to("mom@mommy.com").with_subject(/laundry/)
```

所有链式方法都接受一个字符串，该字符串必须是精确匹配，或一个必须匹配相关电子邮件部分的正则表达式。对于 `from()` 和 `to()`，字符串或正则表达式只需匹配地址列表中的一个地址即可。如果 ActionMailer 发送了多个电子邮件地址，则所有电子邮件地址都必须匹配，整个表达式才能通过。

### 11.6 编写你自己的 Shoulda 匹配器

Shoulda 团队将 Shoulda 移植到更高程度的 RSpec 兼容性这一决定，有着不可否认的积极好处——嗯，就是 RSpec 兼容性，以及更一致的语法。然而，轻松创建我们自己的 Shoulda 匹配器的能力显然成了牺牲品。曾经是一个简单的三行类方法，现在大约是一页代码。公平地说，如果你在使用 RSpec，可以像第 12.6 节 *创建你自己的匹配器*（第 211 页）中所示，简单地使用 RSpec 的工具来创建自定义匹配器。不过，如果你不在 RSpec 领域，就没有太多工具可以指导你完成整个过程。不过，这是可行的，下面是一个示例。如果你打算开始为 Test::Unit 编写自己的 Shoulda 匹配器，我建议深入研究 Shoulda 源代码以获取示例。

我们将从上到下构建这个 Shoulda 匹配器。我们需要的第一件事是实际从 Shoulda 测试中调用的方法。我们将要演示的示例是 ActionController `render_template` 匹配器，其调用方式大致如下：

```
should render_template(:index)
```

我们需要定义的第一件事是实际的 `render_template()` 方法。尽管 Ruby 语法的灵活性掩盖了这一点，但 `render_template()` 方法实际上是 `TestCase` 的实例方法——如果我们将该行完全加上括号，可能更容易看出这一点：

```
should(render_template(:index))
```





因此，render_template 方法必须定义为 TestCase 的实例方法，并且需要返回一个 Matcher 对象——关于这一点稍后详述。

该方法的实际 Shoulda 定义如下：

```ruby
module Shoulda
  module ActionController
    module Matchers
      def render_template(template)
        RenderTemplateMatcher.new(template, self)
      end
    end

    class RenderTemplateMatcher
      # Full definition of matcher here
    end
  end
end
```

传递给 matcher 类的参数必须包括 matcher 被调用时的上下文，这里通过传递 self 来处理。这使得 matcher 既可以在顶层调用，也可以在上下文中调用，并确保 matcher 周围执行正确的上下文启动和销毁。

现在，我们需要让该方法对 TestCase 可见。作为简短示例，我们可以直接将其包含在 test_helper.rb 文件中。作为更大的示例，我们可以有一个单独的文件来打开类并管理包含：

```ruby
module Test # :nodoc: all
  module Unit
    class TestCase
      include Shoulda::ActionController::Matchers
    end
  end
end
```

render_template() 方法返回一个 RenderTemplateMatcher 的实例。那是什么？在某些约束范围内，几乎可以是任何我们想要的东西。例如，请注意，如前所述，RenderTemplateMatcher 没有任何父 matcher 类。

Shoulda 系统的其余部分确实期望 Matcher 类定义一组特定的方法。具体来说：

- 一个 description() 方法，返回一个字符串。这个字符串用于为 Test::Unit 系统中的测试命名，因此该方法通常使用 matcher 的一些参数为每个 matcher 创建一个唯一字符串，例如 'render_template #{{@template}}'。
- 一个 `matches?` 方法，接受一个参数，即运行时测试的最终主体。如果 matcher 匹配则返回 true，否则返回 false。如果此方法复杂，它通常会将逻辑定义委托给类的私有方法。
- 方法 `failure_message()` 和 `negative_failure_message()`，返回字符串，并在 matcher 未返回预期值时用作显示消息。我们可以将这些设为普通属性，在这种情况下将使用默认消息。
- 我们希望与 matcher 链式调用的任何其他方法都将定义为 matcher 类的实例方法。通常，这些方法设置由 `matches?()` 方法在确定 matcher 是否应通过时引用的实例变量。

完整的 matcher 如下，这是直接从 Shoulda 源码中摘录的稍作编辑的代码示例：

```ruby
class RenderTemplateMatcher
  attr_reader :failure_message, :negative_failure_message

  def initialize(template, context)
    @template = template.to_s
    @context  = context
  end

  def matches?(controller)
    @controller = controller
    begin
      @context.send(:assert_template, @template)
      @negative_failure_message = "Didn't expect to render #{@template}"
      true
    rescue Test::Unit::AssertionFailedError => error
      @failure_message = error.message
      false
    end
  end

  def description
    "render template #{@template}"
  end
end
```

Shoulda matchers 并不那么复杂，但如果你发现自己在创建大量 matchers，那么可能是时候去了解 RSpec 及其更简化的创建 matchers 的方式了。

### 11.7 单行测试工具

每个测试一个断言的风格有很多优点，但可能有点冗长，因为每个单行测试都需要自己的描述字符串。在本节中，我们将探讨两种用于编写更简洁的单断言测试的不同工具。一种工具 Zebra 在 Shoulda 中工作得很好，而另一种工具 Testbed 更多是一个独立工具。同样，下一章将讨论 RSpec 自己的单行测试机制。

### 使用 Zebra 进行单行测试

Zebra 由 James Golick 编写，其理念是测试名称基本上只是注释，因此本质上不可信。使用 Zebra，我们可以编写非常简洁的单行测试。

要将 Zebra 作为 gem 安装，请将其放入 Rails 3 的 Gemfile 中（gem 'zebra'）；或者，在 Rails 2.3 中，在环境文件中添加以下内容：

```ruby
config.gem 'giraffesoft-zebra', :lib => 'zebra',
```

安装后，Zebra 使用起来非常简单。下面是 Shoulda 控制器测试中的一个示例——你可以在 Shoulda 之外使用 Zebra，但它在内部使用效果非常好：

```ruby
context "GET new" do

setup do
get :new
end

expect { assert_response :success }
expect { assert_select "form[action ~= password_resets]" }
expect { assert_select "input[name = email]"}

end
```

实际上，通过带有块参数调用 expect()，我们得到了一个匿名测试。Zebra 根据块的上下文创建常规 Test::Unit 测试，并以此命名。在此示例中，第一个 Zebra 测试将命名为 test: assert_response :success；如果测试失败，我们将看到这个名称。

除此之外，expect() 块的行为与任何其他测试一样。块中的代码在 setup 之后执行；如果断言失败或出错，它们将像任何其他测试一样被报告。没有明确要求测试块只有一行，但对较长的测试使用 Zebra 意义不大。

我不知道你怎么看，但在我看来，这些测试读起来很棒。它们易于编写，也易于阅读。我怀疑我可能比 James Golick 更喜欢 Zebra。

### 使用 Testbed 创建快速用例测试

Testbed 是由……嗯，我编写的。最初它只是一个元编程实验，但我时不时发现它很有用，所以在合适的地方继续使用它。Testbed 是一个 Rails 插件，你可以在 [http://github.com/noelrappin/testbed](http://github.com/noelrappin/testbed) 获取它。

当我们需要编写一系列测试来验证相同方法或一系列方法针对各种输入值时，Testbed 很有用——换句话说，就像这样，摘录自我为 Enumerable 扩展编写的测试：

```ruby
test "lowest missing number" do
  assert_equal([1, 2, 3].lowest_missing_number, 4)
  assert_equal([1, 2, 4].lowest_missing_number, 3)
  assert_equal([].lowest_missing_number, 1)
end
```

这个测试绝不糟糕，但它确实将所有断言都放在一个测试中，在某种意义上重复了对 `lowest_missing_number()` 的调用，有些模糊了测试的重点。而且这对这类测试来说算是最佳情况——如果共同的测试特征超过一行，这些测试可能会变得相当冗长。

Testbed 允许我们将共同方法放在一个块中，然后将每个单独的输入作为单独的测试传递。下面是使用 Testbed 的同一组测试：

```ruby
testbed "should return lowest missing number" do |list|
  list.lowest_missing_number
end
verify_that([1, 2, 3]).returns(4)
verify_that([1, 2, 4]).returns(3)
verify_that([]).returns(1)
```

`testbed()` 方法接受一个描述字符串和一个块。该块与下一个 `testbed()` 之间的任何 `verify_that()` 方法都会创建一个名称类似于 `test_should_return_lowest_missing_number_[1, 2, 3]` 的测试。

运行测试时，`verify_that()` 的参数会传递给块，然后可以将块的返回值与 `returns()` 方法的参数进行验证。通用的 `returns()` 方法可以接受任何参数。还有特定的方法：`returns_true()`、`returns_false()` 和 `returns_nil()`。

使用 Testbed 的关键是将字面量或简单对象传递给 testbed，并让块完成繁重的工作。下面是来自考勤表应用程序的示例。Testbed 使用 Timecop（在第 6.11 节 Timecop，第 97 页中描述）来冻结日期，然后创建一个工厂对象并计算给定年份中资源的周年纪念日：

```ruby
testbed "calculate anniversary" do |start_date, year|
  Timecop.freeze(2009, 6, 1)
  resource = Resource.make(:start_date => start_date.to_date)
  resource.start_date_anniversary(year).to_s(:db)
end
verify_that("May 6, 2007", 2008).returns("2008-05-06")
verify_that("May 6, 2007", nil).returns("2009-05-06")
```

### 11.8 何时使用 Shoulda

Shoulda 最初面世是为了在不承担 RSpec 带来的沉重承诺，也不使用一些人不喜欢的 RSpec 语法中更神奇的特性的情况下，获得 RSpec 的许多高级功能。随着时间的推移，Shoulda 团队对 RSpec 变得更加熟悉，现在 Shoulda 可能最好被理解为一种让单断言测试更容易的方式，无论你的工具箱中有哪些其他工具。

我喜欢单行风格的清晰度，尤其是在简单情况下，这也是我默认的工作方式。话虽如此，这些测试可能会陷入嵌套上下文的纠葛中而难以阅读。如果你开始出现测试失败，因为团队中的其他人无法追踪测试中的操作流程，那真是一个问题，表明你需要减少嵌套上下文。此外，要关注测试速度，并注意那些需要为多个单断言测试运行的缓慢设置。

现在我们已经了解了上下文和单行测试在 Test::Unit 中的工作原理，是时候看看它们在 RSpec 中如何表现了，RSpec 是一个从头开始编写的库，旨在支持一种非常强调自然语言的方式来指定应用程序行为。





## 第 12 章 RSpec

RSpec 是 Ruby 应用程序的一种行为驱动开发（Behavior-Driven Development）替代方案，用于替代 Test::Unit。我并没有花太多时间去剖析最初术语 Test-First Programming、后来的术语 Test-Driven Development（TDD）以及进一步衍生的术语（如 Test-Driven Design，同样缩写为 TDD）和 Behavior-Driven Development（BDD）之间的区别，更不用说更为晦涩的缩写，例如 Example-Driven Development（EDD）或 Acceptance Test-Driven Development（ATDD）了。¹

由于过于突出 test 这个词，最初的术语将重点放在了测试本身上，某些人因此认为该过程的唯一目的就是验证程序的正确性。当然，正如我在这本书中已经引用过一次的那样，Kent Beck 知道“正确性是一种副作用。”暗示 TDD 是关于正确性的，这似乎是个小问题，但问题在于，同一类人随后倾向于接受两个更为有害的推论：

- 如果 Test-Driven Whatever 的全部目的就是验证正确性，那么如果该过程不能 100% 完美地证明正确性，那它就毫无价值。
- 如果 Test-Driven Whatever 的全部目的就是验证正确性，那么我什么时候写测试都无所谓；我可以在写完代码后再写测试。

事实上，TDD 的目标是从多个方面提高代码质量；验证正确性只是其中之一。而你编写测试的时间至关重要，因为当测试先于代码编写时，该过程会更加有效。这就是为什么该过程的原始名称明确强调了 test-first。

1. 我偏爱的缩写是 Failure-Driven Development（FDD），但它从未真正流行起来。我也喜欢将我偏爱的敏捷流程称为 Boring Software Development，但那是另一个故事了。

### 什么是 Spec？

你如何称呼在 RSpec 文件中编写的那些东西？如果你习惯了 TDD 和 Test::Unit，那么将它们称为 tests 的诱惑可能难以抗拒。然而，正如我们所讨论的，RSpec 背后的 BDD 理论表明，最好不要把你的 RSpec 代码当作 tests，因为 tests 是事后发生的事情。那么，它们是什么？

RSpec 的文档和代码将 RSpec 的元素称为 examples。也许我没去对场合，但我从未听过真实的人使用这个术语。（不过，我确实听过人们使用 example group 来指代 RSpec 版本的 contexts。）我听得最多的术语就是 spec，例如：“我需要为那个功能写一些 specs。”我在这一节中尝试使用这个术语。但我担心会在某处出错。请包涵。

我有陷入长篇大论的危险，但这里是重点：像 Test-Driven Development 这样的名称往往会让人们得出结论，即 TDD 过程主要是关于验证现有行为。这导致了许多令人烦恼的在线争论，人们因为对 test-driven 中 testing 的含义有不同理解而各说各话。Behavior-Driven Development 这个术语就是为了帮助赢得那些争论而创造的。嗯，这样的争论其实无法真正赢得，但它的创造是为了帮助澄清术语。test 这个词暗示验证已经编写的代码，而 behavior 和 specify 等术语则暗示描述尚未编写的代码的工作原理。理想情况下，用 BDD 术语讨论你的流程会让你更清楚自己最初使用该流程的原因。最终，RSpec 被创建为在 Ruby 中实现 BDD 的工具。

### 12.1 开始使用 RSpec

RSpec 是一个庞大而复杂的框架，其用途远超 Rails。我们将在此介绍基础知识，特别强调在 Rails 中的用法，以及 RSpec 与 Test::Unit 之间的对比。我们已经提到过命名惯例的各种差异，但 RSpec 也倾向于采用与 Test::Unit 不同的风格；即使用更多的 mock 对象。本章只能触及 RSpec 可能性的表面；如需更多细节，请查阅 *RSpec 之书* [CAD+09]。

### 安装 RSpec

要正确安装 RSpec，需要在各种 RSpec 和 Rails 版本中进行导航，这有点复杂。在本章的其余部分，我们将假设使用 Rails 3 和 RSpec 2。在适当的地方，会注明 RSpec 2 与 RSpec 1.3.x 之间的差异。

安装旧版本的 RSpec 或将其安装到旧版本的 Rails 中可能会有点棘手。不同 Rails 和 RSpec 组合的说明可以在 [不同 Rails 和 RSpec 组合的说明](http://wiki.github.com/dchelimsky/rspec/rails) 找到。

RSpec 1 和 RSpec 2 之间的一个初始区别是，RSpec 2 被拆分为多个 gem。然而，就我们的目的而言，最有趣的一个是 `rspec-rails`。由于其他 gem 是 `rspec-rails` 的依赖项，将该 gem 导入项目会将其他 gem 一并带入。

要将 RSpec 添加到你的项目中，请像下面这样在 bundler 的 Gemfile 中包含它：

```ruby
group :test, :development do
  gem "rspec-rails"
end
```

`rspec-rails` gem 必须同时位于 development 和 test 组中，才能从默认命令行使用 RSpec 生成器。就我撰写本文时，当前版本是 2.3。

运行 `bundle install` 来安装 RSpec gems。完成后，你可以运行初始 RSpec 生成器，它会创建 RSpec 骨架文件：

```bash
% script/rails generate rspec:install
     create  .rspec
     create  spec
     create  spec/spec_helper.rb
```

你将得到：

- .rspec 文件，RSpec 运行选项放在此处。最初，唯一的选项是 --colour。²

- spec 目录，你的 specs 放在此处。RSpec 不会自动创建 controller 和 model 等子目录。这些子目录是在你第一次在这些目录中构建 specs 时由生成器创建的。

- 一个 spec_helper.rb 文件，它是 RSpec 中对应 test_helper.rb 的文件。它包含一些设置选项，是放置你希望所有测试都可用的方法的好地方。

此外，当通过 Rails 3 Railtie 子类加载 rspec-rails gem 时，它还会做一些其他事情：

- 添加一个 Rake 文件，将默认 Rake 任务重置为运行 RSpec spec 文件，并定义 spec:models 等子任务以一次运行部分 specs。

- RSpec 将自身设置为未来生成器的测试框架。之后，当你设置（例如）生成的模型或资源时，RSpec 的生成器会自动被调用以创建适当的 spec 文件。这个过程与 Rails 2.x 不同，在 Rails 2.x 中，RSpec 必须提供自己的自定义生成器任务。

既然 RSpec 已经安装好了，让我们来回顾一下基本概念。它们可以归结为四个词：describe、it、should 和 mock。

### 12.2 十分钟了解 RSpec

下面是一个仍然展示了 RSpec 主要功能的最小 RSpec 文件：

```ruby
describe Project do
  it "should be able to abbreviate its name" do
    mock_project = mock_model(Project, :name => "My Big Project")
    mock_project.abbr.should == "MyBP"
  end
end
```

尽管这个例子很小，但它演示了 RSpec 的四个关键特性。

2. 在 RSpec 1.3.x 中，这些选项位于 spec/spec.opts。

### 使用 describe 的上下文

虽然 Shoulda 使用 *上下文* 术语来指代一组相关的测试，但 RSpec 正式将它们称为 *示例组*，尽管非正式场合也并非没有使用 *上下文* 这个术语。示例组通常通过使用 `describe()` 方法来声明，尽管 RSpec 也将 `context()` 方法定义为精确别名。³

`describe()` 方法接受一个 String 或 Class 参数（或两者皆有）以及一个包含要分组在一起的规范的块，如之前的示例所示。如果 `describe()` 方法的参数是一个类，则该块中描述的规范预期与该类相关——我们稍后将看到 RSpec 如何使用该信息来确定正在执行哪些代码。

设置和拆卸行为通过 `before()` 和 `after()` 方法来完成，每个方法都接受一个参数。如果参数是 `:each`，则块在每个规范之前或之后执行，这与较少使用的 `:all` 形成对比，后者表示块在公共描述中的所有规范之前或之后只执行一次。

与 Shoulda 上下文一样，RSpec `describe()` 块可以嵌套，合并 before 和 after 块的含义类似。与 Shoulda 上下文不同，所有 RSpec 规范都必须位于 `describe()` 块内。相关的是，在 RSpec 中，你不需要像所有 `Test::Unit` 文件都包含 `Test::Unit` 子类那样，显式声明一个子类作为规范的包装器。最外层的 `describe()` 块会隐式创建一个类的实例，其中包括 RSpec 的 `ExampleGroupMethods` 模块，该模块包含所有实际的规范行为。⁴

可以使用常规 Ruby 语法在 `describe()` 块内定义支持方法，块内的任何 spec 都可以使用这些方法。

### 编写 Specs：“It” 因素

`it()` 方法用于定义实际的 RSpec 规范或示例。`it()` 方法接受一个可选字符串来描述行为，以及一个要执行的块。RSpec 还将 `specify()` 定义为别名

3. 从风格上讲，`context()` 有时用于指代具有多个兄弟块的内部块，这些块测试不同的情况：例如，管理员用户与普通用户。

4. 内部嵌套的 `describe()` 调用指的是由 `ExampleGroupMethods` 定义的方法，其行为与最外层的 `describe()` 略有不同。作为 RSpec 用户，你通常不需要关心这个实现细节。





通常，当方法接受字符串时会使用 it()，它用于为方法提供可读的自然语言名称。对于不需要字符串描述的单行测试，会使用 specify() 来使单行更清晰，如下所示：

```
specify { user.name.should == "fred" }
```

RSpec 提供了一个方便的机制，用于标记特定规范在代码中尚未实现。你可以定义一个不带块的 it() 方法。在这种情况下，测试将在 RSpec 输出中显示为 "pending"：

```
it "should bend steel in its bare hands"
```

或者你可以在 spec 块中使用 pending() 方法：

```
it "should bend steel in its bare hands" do
  pending "Not implemented yet"
  steel.should be_bent
end
```

当达到 pending() 方法时，此测试将停止并将其结果作为 "pending" 返回。（如果在达到 pending() 之前测试失败，则失败将按正常情况处理。）

你还可以让 pending 接受一个块：

```
it "should bend steel in its bare hands" do
  pending "Not implemented yet" do
    steel.should be_bent
  end
end
```

此行为可能不是你所期望的。pending() 块内的代码会被执行，但其中的任何失败都会被视为 "pending" 结果，而不是失败结果。但是，如果块中的代码实际上通过了，你会得到一个失败，实际上意味着：“你说这是 pending 的，但结果它确实能工作。也许它不再是 pending 了；请移除 pending 块。”

### 使用 "should" 匹配期望

RSpec 语法中最具代表性的部分或许是 RSpec 用来指定程序特定特性的表达式匹配器。而 Test::Unit 使用的断言如下所示：

```
assert_equal(expected, actual)
```

RSpec 使用表达式匹配来指定所需行为：

```
actual.should == expected
```

请注意语气的转变：从断言（可能暗示已实现的行为）转变为 “should”（暗示未来的行为）。可以说，RSpec 版本读起来更顺畅，尤其是考虑到 RSpec 为匹配器提供的其他技巧。我很难记住 `assert_equal` 版本中预期参数和实际参数的顺序，但我几乎不需要费力就能记住 RSpec 版本的顺序。5

其工作原理是，`should()` 方法为所有 Ruby 对象定义。`should()` 方法接受一个参数，即匹配器。通常，你会使用 RSpec 提供的某个函数来返回专用匹配器。示例如下：

```
actual.should be_true
```

如果完全加上括号，更容易看出发生了什么，尽管在实践中，RSpec 编写时不带括号。与前面的代码片段一样，显示括号可以更清楚地说明匹配器是 should() 的参数：

```
actual.should(be_true)
```

正如我们将看到的，匹配器本身可以链式调用方法，但仍然是 should() 的参数：

```
actual.should(have(1).user)
```

运行示例时，should 方法会根据匹配器定义的标准来评估匹配器，并根据结果确定通过或失败行为。使用 should 时，如果匹配器为真，规范通过。使用 should_not 时，行为相反。

在定义规范时，RSpec 让我们可以做很多不同的事情。首先，我们有 should_not()，它会反转任何匹配器，如下所示：

```
actual.should_not == expected
```

在匹配器方面，有一些预定义的特殊匹配器：

- actual.should be_true
- actual.should be_false
- actual.should be_close(100, 0.01)
- actual.should change(object, :attribute) { block }
- actual.should eql("Fred")
- actual.should match(regex)
- actual.should raise_error(SomeError)
- actual.should satisfy { "block value" }

5. 这个可爱的小夸耀并没有阻止我在本章早期草稿中搞混 RSpec 行中的实际部分和预期部分。我确实在实践中不会搞错。真的。当预期值是字面量时，会更清晰。

其中大部分都很简单：be_close() 用于在 delta 范围内的浮点数，change() 在块求值时如果 object.attribute 的值发生变化则通过，satisfy() 在传递给它的任意块返回 true 时通过，等等。前面的示例之一使用了 ==，你可以使用其他比较运算符，如 ===, =~ , >, >=, <, 和 <=。你不应使用负运算符，如 !=。相反，应使用 should_not =。

RSpec 魔法中最重要的部分可能是 RSpec 对无法识别的匹配器进行的名称修饰。任何 be_whatever() 形式的匹配器都会在预期对象中求值相应的 whatever()? 谓词——问号很重要，因为这是 Ruby 中布尔谓词方法的惯例。

每个 Ruby 对象都响应 nil?，因此 RSpec 中的任何对象都可以使用以下方式验证：

```
expected.should be_nil
```

RSpec 允许一些语法糖。你可以向任何匹配器添加 or 或 an 以提高可读性，RSpec 会忽略它们，因此可以使用以下方式测试 kind_of?()：

```
expected.should be_a_kind_of(String)
```

另外，如果谓词方法是现在时，如 matches?，你可以将期望写为 should be_a_match。RSpec 会尝试带 "s" 的方法——在此例中为 matches()。它找不到不带 "s" 的方法——在此例中为 match()。目标是让你的测试读起来尽可能接近自然语句。

同样，如果谓词方法以 has 开头，RSpec 允许你的匹配器以 have 开头以提高可读性，这样你的测试就不会看起来像是 LOLCats 写的：

```
expected.should have_key(:id)
```

你也可以这样做：

```
expected.should have(11).things
```

如果 expected.things.size 等于 11，则此测试通过。这种结构的奇怪之处在于，如果预期对象实际上是一个集合，你可以在末尾使用任何符号，RSpec 都会忽略它：

```
[:a, :b].should have(2).items
```

```
[:a, :b].should have(2).gazorgenplatzes
```

你可以对 have_at_least() 和 have_at_most() 使用同样的技巧。顺便说一句，如果你尝试使用 should_not have_at_least，RSpec 会告诉你测试太令人困惑，并建议改用 should have_at_most。

你可以定义自己的自定义匹配器，我们将在本节后面讨论，但通常，你最好只是将谓词方法添加到你的类中，并让现有的 RSpec 机制工作。

### RSpec 与模拟对象

模拟对象在 RSpec 中非常重要——事实上如此重要，以至于 RSpec 有其自己的模拟框架，与 FlexMock、Mocha 或 RR 有细微差别。特别是，RSpec 用户通常努力使用模拟对象来使每个单独的 spec 相互独立，这样应用程序中的任何单独缺陷都只会破坏一个 spec。与许多设计目标一样，这个目标可能更多是被违背而非遵守，但将 spec 隔离到特定方法、类或层的基本思想对于有效使用 RSpec 非常重要。有关如何使用模拟对象的更一般性介绍，请参见第 7 章“使用模拟对象”，第 101 页。

如果你不喜欢 RSpec 自带的模拟对象框架，可以在 spec_helper.rb 文件中包含类似下面的一行来使用你偏好的模拟框架：

```
config.mock_with :mocha
```

RSpec 很贴心地将这些行包含在注释中，因此你只需按需调整注释掉的行即可。

RSpec 原生模拟对象包允许你使用 double() 方法创建裸模拟对象，如下所示：

```
mock_obj = double("an object")
```

如果没有进一步描述，mock_obj 类不知道任何方法，如果被调用会返回期望错误。你可以通过调用 as_null_object() 方法，让它在被调用时静默返回 null。这通常在原始声明中完成：

```
mock_obj = double("an object").as_null_object
```





你可以使用 stub() 方法对任何对象的任何方法进行存根。此策略适用于普通对象和类。在 stub() 之后使用 and_return() 来设置存根方法返回的值。作为快捷方式，你可以在调用 stub() 时将方法和返回值作为键/值对指定。你还可以将 stub() 与 and_raise() 链式调用，从而模拟抛出异常：

```
user.stub(:friend_count).and_return(12)
user.stub(:friend_count => 12)
User.stub(:total_friend_count).and_return(345)
User.stub(:find).and_raise(ActiveRecord::RecordNotFoundException)
```

如果你希望存根方法的返回值是动态的，请将块传递给 stub()，该块将以传递给该方法的任何参数调用：

```
user.stub(:find) do |arg|
  if arg == 1 User.me else User.you end
end
```

and_return() 方法可以接受多个参数，在这种情况下，RSpec 在后续对存根方法的调用中一次返回一个参数。如果进行更多调用，它不会循环回第一个参数，而是反复返回最后一个值。你也可以将块传递给 and_return()，方式与将块传递给 stub() 相同。

你可以使用 should_receive() 方法在任何对象的任何方法上设置模拟期望。如第 7 章“使用模拟对象”（第 101 页）中更详细地讨论的那样，模拟与存根的区别在于，它设置了特定方法将被调用的期望，如果该期望未满足，则测试失败：

```
user.should_receive(:friend_count).and_return(12)
user.should_not_receive(:friend_count)
```

与 Mocha 类似，你可以使用 with() 方法根据调用参数过滤模拟。这些参数对 stub() 和 should_receive() 都有效：

```
user.should_receive(:is_a_friend?).with(:noel).and_return(true)
```

有几个匹配器可以用作 with() 的参数替代。它们的范围与 Mocha 版本相似，因此我不会在此深入介绍。请查看 RSpec 关于期望的文档：http://rspec.info/documentation/mocks/message_expectations.html。

RSpec 的默认期望是模拟方法将被调用恰好一次，你可以通过在模拟方法链中包含 once() 方法来使此期望显式化。同样，与 Mocha 类似，twice()、at_least()、at_most() 和 exactly(x).times() 等其他方法可以更改默认行为：

```
user.should_receive(:friend_count).exactly(3).times.and_return(7)
```

### 让主体即主体

RSpec 有多种方法可以使测试更简洁，同时保持清晰。测试设置中一个常见的问题是，before() 块会变得杂乱，充满许多不同的、不相关的设置项。在 Test::Unit 中，你可以有多个 setup 方法来清理事物。在 RSpec 中，你有 let() 方法：

```
describe "user behavior" do
  let(:me) { User.new(:name => "Noel") }
  let(:you) { User.new(:name => "Erin") }

  it "should let users be friends" do
    me.add_friend(you)
    you.should have(1).friend
  end
end
```

使用 let()，你可以在当前示例组中提供一个变量，而无需将其放在 before() 块中。每个 let() 方法都接受一个符号参数和一个块。然后可以将符号作为局部变量来调用：第一次调用符号会调用块并缓存结果；后续调用返回相同的结果，而不会重新调用块。在前面的示例中，在第 6 行调用 me 会触发第 2 行上的 let() 块，返回一个名为 "Noel" 的用户对象，随后可以在示例中使用它。you 对象的行为类似，但请注意，you 块是由第 6 行对 you 的引用触发的；当在下一行引用 you 时，将使用缓存的对象。

本质上，let() 调用是定义方法并记忆结果的语法糖，如下所示：

```
def me
  @me ||= mock_model(User, :name => "Noel")
end
```

这里的主要陷阱是，除非调用 let 块，否则它不会执行。这通常是件好事，因为你的测试不会花时间创建未使用的对象。有时，如果你期望对象已经存在，可能会遇到麻烦。对于一个人为构造的问题案例，请注意，此示例将失败，因为两个 let() 块从未被调用：

```
describe "user behavior" do
  let(:me) { User.new(:name => "Noel") }
  let(:you) { User.new(:name => "Erin") }

  specify { User.count.should == 2 }
end
```

你可以通过使用 let!() 方法而不是 let() 来确保调用块。

我经常使用 let() 来清理示例设置并减少创建实例变量的需求。不过，当我真的想让 RSpec 代码更简洁时，我会使用 RSpec 的 subject 功能。RSpec 使用 subject 来减少一系列针对同一被测对象的测试中的重复。不过，公平地说，确实有 Ruby 开发者认为 subject 相关内容太过“神奇”，以牺牲清晰度为代价来换取简洁。7

假设我们有一系列如下所示的测试：

```
describe "a lot of tests" do
  let(:me) { User.new(:name => "Noel") }
  let(:you) { User.new(:name => "Erin") }

  before(:each) do
    me.add_friend(you)
  end

  specify { me.should have(1).friend }
  specify { me.should be_valid }
  specify { me.should be_friends_with(you) }
  specify { me.should_not be_friendless }
end
```

这四个断言中存在重复，即它们都以 me 开头。在这种情况下，这更多是一种小烦恼，而不是严重的可读性差距。然而，你很容易会看到一系列需要检查类似 me.friends.first.dresses.first 的测试，反复输入这一点有点烦人。

7. 顺便说一句，我喜欢使用 subject，尤其是因为它们与单一断言风格配合得很好。

在 RSpec 中，你可以使用 subject() 方法为示例组中的所有规范指定一个共同的接收者。subject() 接受一个块，并且像 let 一样，在块第一次被调用后缓存结果。在封闭的示例组中，任何没有接收者的 should() 调用都将使用定义的 subject 作为接收者。因此，示例可以重写如下：

```
describe "a lot of tests" do
  let(:me) { User.new(:name => "Noel") }
  let(:you) { User.new(:name => "Erin") }

  before(:each) do
    me.add_friend(you)
  end

  subject { me }

  it { should have(1).friend }
  it { should be_valid }
  it { should be_friends_with(you) }
  it { should_not be_friendless }
end
```

第 8 行中的 subject() 声明意味着，接下来四行中所有看似裸露的 should 调用都指向 subject。这是否能提高测试的可读性是主观的——我认为可以，只要规范简短且与 subject 声明距离合理。虽然这个特定测试中的 subject 相当简单，但块可以是任意复杂的。（另外，请注意，我已从 specify() 切换到 it()，仅仅是因为大声读出该行时，一个读起来比另一个更好。）

使用 subject 的一个明显限制是，你必须针对 subject 本身指定匹配器，而不是针对 subject 的任何属性或子方法。例如，在前面的代码中，我们可以指定 subject 应该 be_valid，但不能说任何关于 subject 的 name 的事情。这一限制可能会严重限制 RSpec subject 的实用性，因此不奇怪的是，实际上有一种方法可以做到这一点：

```
subject { me }
its(:name) { should == "Noel" }
its("friends.first.name") { should == "Erin" }
```

its() 方法接受一个符号或字符串作为参数，以及一个块。如果参数是符号，则在 subject 上调用同名方法，并将结果值用作



should() 调用位于块中。如前面第 2 行所示，me.name 被调用，因为 me 是主语，而 .name 是 its() 的参数。因此，该块等效于 me.name.should == 'Noel'。

如果参数是字符串。RSpec 假设该字符串是由点分隔的一系列方法名。它将这些方法应用于主语，并将最终结果用作块中 should() 的接收器。在第 3 行，该块实际上等效于 { me.friends.first.name.should == 'Erin' }。8 诚然，这有一种“雾里看花”的意味。不过，由于我们讨论的是基于先前定义的主语的隐式接收器，我认为这种风格很有用，是对对象进行简单断言的简洁方式。

RSpec 的主语还有一招。如果你觉得我们已经有点太深入“魔法领域”了，或许最好别看了。如果 describe() 的参数是一个类而不是字符串，且该类有一个可以无参数调用的 initialize() 方法，并且 describe 块中没有显式定义的主语，那么（且只有那么），该类的一个新实例将被用作隐式主语。你可以针对隐式主语使用 its()：

```ruby
describe User do
  it { should be_valid }
  it { should be_friendless }
  its(:name) { should be_nil }
end
```

在大多数情况下，隐式主语走得有点太远，读起来可能过于晦涩。话虽如此，它与 Shoulda 匹配器配合得非常好，在被测试的类已经有无参数构造函数且对该默认状态有简单规范的情况下，适度使用这种方式是有意义的。

### 12.3 RSpec 与 Rails

RSpec 本身并非专属于 Rails。不过，rspec-rails 插件为 RSpec 核心提供了若干扩展，旨在将 RSpec 与 Rails 集成。你将获得以下内容：

- Rails 生成器，用于创建 RSpec 骨架文件，而非 Test::Unit 文件。在 Rails 3 中，如果安装了 RSpec，这些生成器会由 Rails 自动调用；在 Rails 2 中，它们是一组独立的生成器，你需要使用它们来代替 Rails 默认生成器。
- 针对 Rails 定制的示例组类，会自动与文件所在的特定 RSpec 目录关联。因此，spec/controllers 目录下的文件会自动具备 RSpec 控制器功能。
- 针对每个示例组中特定 Rails 功能的匹配器。在大多数情况下，这些匹配器是 Rails 断言的封装。

在此代码示例中，我按照附录 A（第 321 页）中的步骤重新创建了 Huddle 应用程序，一直做到附录指出需要安装 RSpec 的那一点。此时，将以下内容添加到你的 Bundler Gemfile 中——记住，我们使用的是 Rails 3 和 RSpec 2.9：

```ruby
group :development, :test do
  gem 'rspec-rails', ">= 2.0.0"
end
```

RSpec 需要放在 test 组中，因为它是测试工具；同时也需要放在 development 组中，以便在开发过程中从命令行访问它定义的生成器。

此时，如果你继续进行 Devise 设置，将看到一个由 RSpec 生成的测试文件：

```text
% rails generate devise:install
% rails generate devise User
  invoke  active_record
  create    app/models/user.rb
  invoke    rspec
  create      spec/models/user_spec.rb
  inject  app/models/user.rb
  create  db/migrate/20100822050454_devise_create_users.rb
  route  devise_for :users
```

生成的 user_spec.rb 文件内容不多，但请注意，Rails 自动将其交给 RSpec 来创建。通过重新创建 Huddle 资源（输出已编辑，仅显示 RSpec 部分），我们可以获得一组更有趣的样板测试。

```text
% rails generate scaffold project name:string
      invoke  rspec
      create  spec/controllers/projects_controller_spec.rb
      create  spec/views/projects/edit.html.erb_spec.rb
      create  spec/views/projects/index.html.erb_spec.rb
      create  spec/views/projects/new.html.erb_spec.rb
      create  spec/views/projects/show.html.erb_spec.rb
      invoke  helper
      create  spec/helpers/projects_helper_spec.rb
      create  spec/routing/projects_routing_spec.rb
      invoke  rspec
      create  spec/requests/projects_spec.rb
```

同样，对于状态报告：

```text
% rails generate scaffold status_report project:references \
  user:references yesterday:text today:text status_date:date
      invoke  rspec
      create  spec/controllers/status_reports_controller_spec.rb
      create  spec/views/status_reports/edit.html.erb_spec.rb
      create  spec/views/status_reports/index.html.erb_spec.rb
      create  spec/views/status_reports/new.html.erb_spec.rb
      create  spec/views/status_reports/show.html.erb_spec.rb
      invoke  helper
      create  spec/helpers/status_reports_helper_spec.rb
      create  spec/routing/status_reports_routing_spec.rb
      invoke  rspec
      create  spec/requests/status_reports_spec.rb
```

RSpec 生成的文件与 Test::Unit 略有不同。最显著的是，控制器、视图和路由规格都放在单独的文件中。让我们来浏览一下 RSpec 的 Rails 功能，并逐步讲解样板测试。

### RSpec 与模型

让我们从模型测试开始，因为模型生成的文件最短。以下是 Huddle 状态报告的文件：

```ruby
require 'spec_helper'

describe StatusReport do
  pending "Add some examples to (or delete) #{__FILE__}"
end
```

好吧，这非常短。事实上，它几乎什么都不做。

RSpec 为 ActiveRecord 提供了三个自定义匹配器：一个用于类，两个用于实例。快速测验！我将在这里运行它们，然后我们都可以猜猜它们的作用：

```ruby
StatusReport.should have(1).record
StatusReport.should have(5).records

a_report.should have(:no).errors_on(:yesterday)
a_report.should have(1).error_on(:today)

a_report.should be_a_new(StatusReport)
```

时间到。have(x).record 结构用于测试该模型的数据库表中有多少行；基本上，它等同于 StatusReport.all.size == x。errors_on() 匹配器用于测试附加到给定属性的 ActiveRecord 验证错误。be_a_new() 匹配器在实例是提供的类的未保存实例时返回 true。你最常见的用法可能是判断控制器是否根据用户的创建请求正确保存了模型。

RSpec 还提供了一种模拟 ActiveRecord 模型的快捷方式，其名字颇为奇特，叫做 mock_model()。通常，你会在控制器或视图测试中使用它，以将控制器测试与模型实现细节隔离开来，使控制器测试完全独立于模型代码的正确性甚至代码本身。使用模拟模型可以让控制器测试运行得更快——无需访问数据库——并可能使其更加健壮。此外，它明确地将指定模型行为的责任放在 RSpec 模型文件中，这正是其应有之处。用法大致如下：

```ruby
mock_project = mock_model(Project, :name => "fred")
Project.stub(:find).and_return(mock_project)
```

mock_model() 的第一个参数可以是扩展 Rails 3 ActiveModel::Naming 模块的类，也可以是字符串。字符串参数必须求值为不存在的类，或者扩展 ActiveModel::Naming 的类。换句话说，你不能为非 ActiveRecord 类创建模拟模型。任何进一步的参数都是应被存根的模型方法的键/值对。¹⁰

使用 mock_model() 提供存根，使模拟对象表现得像一个一致的 ActiveRecord 模型。mock_model() 方法会生成一个 ID，并存根 new_record() 和 persisted() 以保持一致。可以通过向模拟对象传递 as_new_record() 来覆盖此行为，这会使其表现得像一条新记录，即没有 ID。

8. 从技术上讲，RSpec 将 list() 调用求值为 me.send(friends).send(first).send(name)，而不是 eval('me.friend.first.name')，以防两者之间存在实际差异。

9. 关于在 Rails 2 上安装 RSpec 的说明取决于具体版本，可在 http://wiki.github.com/dchelimsky/rspec-rails 上找到。

> ¹⁰. 和往常一样，在同一段落中同时使用“模型”和“模块”足以引起混淆——或者至少在大声朗读前需要做一些发声热身。





模拟模型还会存根 is_a?()、kind_of?()、instance_of?() 和 class()，以与 mock_model() 调用的原始第一个参数保持一致。如果将 save() 或 update_attributes() 重写为 false，模拟模型将始终存根 errors.empty?。

RSpec 还提供了 stub_model()，其声明方式与 mock_model() 几乎相同，但有几个显著的不同之处。传递给 stub_model() 的第一个参数必须是一个 ActiveRecord 类，尽管后续参数仍然是键/值对。stub_model() 创建一个实际的 ActiveRecord 对象，而非模拟对象，并存根通过键/值对传递的方法。新的 ActiveRecord 对象还会通过在尝试访问数据库时抛出异常来阻止存根模型访问数据库，这应该能使使用该对象的测试更快。

### RSpec 和控制器

在核心 Rails Test::Unit 中，控制器和视图都使用 Rails 功能测试进行测试。RSpec 将两者分开，spec/controllers 目录中的文件用于指定控制器行为而不调用视图（至少，除非明确指示），spec/views 目录中有单独的文件用于视图测试。再次强调，这里的理念是尽可能保持事物的分离和独立。控制器的工作是将对象汇集在一起传递给视图，该行为可以独立于视图是否正确地将其显示在屏幕上进行指定。（同样，在不需要的地方不运行显示引擎也有速度上的好处。）

先来谈谈控制器。RSpec 提供了一些用于控制器测试的特殊匹配器（其中一些只是给 ActionController 中布尔方法的普通 RSpec 魔术）：

```
response.should be_success
response.should be_redirect
response.should redirect_to(url or hash)
response.should render_template('app/views/projects/index')
response.should render_template(:partial => "show_form")
```

如果你熟悉旧版本的 RSpec，需要注意一个 RSpec 2 的变化。尽管控制器规范默认不渲染视图模板，但与 RSpec 1.x 不同，视图模板必须实际存在于项目中。这是因为 Rails 3 的内部变化。如果出于某种原因，你想不顾一切，覆盖 RSpec 默认设置并将视图测试与控制器测试集成，可以通过在 RSpec 示例组中放置 render_views 命令来实现。这不是推荐的 RSpec 做法，但可能是验证一小段不足以单独进行视图测试或 Cucumber 测试的视图行为的最简单方法。

assigns、flash 和 session 变量作为哈希可用。如果要测试已分配的变量，请使用 assigns(variable).should == thing 的形式。

RSpec 控制器测试长什么样？以下是生成文件中的一个代表性示例（文件太长，无法包含全部内容）：

下载 rspec/2/spec/controllers/projects_controller_spec.rb

```
require 'spec_helper'

describe ProjectsController do

  def mock_project(stubs={})
    @mock_project ||= mock_model(Project, stubs).as_null_object
  end

  describe "GET index" do
    it "assigns all projects as @projects" do
      Project.stub(:all) { [mock_project] }
      get :index
      assigns(:projects).should eq([mock_project])
    end
  end
end
```

以下是一些需要注意的事项：

- 最外层的 describe() 块将控制器名称作为其描述。这不仅仅是一种约定；RSpec 使用该类来指定所有测试要调用的控制器。

- 最内层的 describe 块按控制器调用拆分，并用所描述的控制器操作和 HTML 方法进行注释。这只是一种约定，但很有用。如果你查看实际文件，会发现某些操作进一步拆分：create 和 edit 操作被拆分为使用有效数据的测试和使用无效数据的测试。

- get() 方法和其他模拟通过浏览器操作访问控制器的方法，在 RSpec 中的工作方式与在 Test::Unit 中完全相同。

- mock_project() 存根用于管理 index 方法中 find(:all) 调用的结果，而无需实际创建数据，从而使测试非常快速。

### RSpec 视图规范

由于 RSpec 允许你独立于视图指定控制器，你可能会认为也可以独立于控制器指定视图。你是对的。^11 RSpec 的约定是将视图测试放在 spec/views 文件夹中，每个视图文件对应一个规范文件，因此 app/views/projects/edit.html.erb 中的视图在 spec/views/projects/edit.html.erb_spec.rb 中进行规范。以下是项目控制器编辑视图的脚手架文件：

下载 huddle3/spec2/spec/views/projects/edit.html.erb_spec.rb

```ruby
require 'spec_helper'

describe "projects/edit.html.erb" do
  before(:each) do
    @project = assign(:project, stub_model(Project,
      :new_record? => false,
      :name => "MyString"
    ))
  end

  it "renders the edit project form" do
    render

    rendered.should have_selector("form", :action => project_path(@project),
      :method => "post") do |form|
      form.should have_selector("input#project_name", :name => "project[name]")
    end
  end
end
```

这里的基本步骤很简单：在 `before()` 块中，使用 `assign` 方法初始化你期望控制器设置的任何变量。你也可以在单个规范中调整此设置，以尝试各种逻辑分支。然后每个实际规范都会渲染视图文件并验证 HTML 输出。

有几点需要指出。最外层的 `describe()` 块包含正在渲染的视图文件的实际路径，相对于 app/views 目录。严格来说，这不是必需的。只是有用。此外，如果不带参数调用 `render()` 方法，它将渲染最外层 `describe()` 块中引用的视图。（我说过了，这很有用。）你可以通过将文件名作为第一个参数传递给 render 来覆盖该行为（同样，文件名相对于 app/views）。传递给 render() 的任何其他选项的行为与 ActionView::Base 中完全相同。调用 render 后，rendered() 方法包含生成的文本。

所有标准 Rails 辅助模块都会自动加载，但你计划调用的任何应用程序特定的辅助模块都需要显式包含，例如使用 include ProjectHelper，或者如前一节所述添加到 render() 命令中。视图规范中可用所有辅助模块。

要指定实际的视图内容，RSpec 默认使用 have_selector()，它实际上是 Webrat 的一部分。^12 have_selector() 方法类似于 assert_select()，不同之处在于它支持将 HTML 属性描述为键/值对，例如 have_selector("form", :method => "post")，而不是 assert_select() 或 CSS 语法 form[method=post]。Webrat 版本使使用动态值作为属性变得更加容易。与 assert_select() 类似，have_selector() 接受 count 和 content 选项，以指定选择器找到的次数或选择器的内容。如示例所示，have_selector() 可以嵌套。

如果你想要一个更简单的测试，请使用 contain 匹配器，它执行简单的正则表达式匹配，如下所示：

```
rendered.should contain("Name")
```

通常，视图层会在过程中调用辅助方法。遵循 RSpec 最佳实践，测试期间的理念是限制不同层级之间的交互。这意味着辅助方法应在视图规范中存根，仅在辅助规范中真正执行。如果你选择在视图测试中存根辅助方法，请使用 view() 对象获取有权访问该方法的模板，例如 view.should_receive(:helper_method).and_return("result")。下一页的第 12.3 节 *RSpec 辅助规范* 演示了如何在 RSpec 中指定辅助模块。

### RSpec 路由规范

与 Test::Unit 不同，RSpec 提供了一个专门用于测试路由的单独文件。你可以使用核心 Rails 测试功能来测试路由；但是，这些测试通常会与常规控制器测试合并。

11. 实际上，如今大多数 RSpec 应用程序使用 Cucumber 作为其视图测试层。

12. Webrat 是 RSpec 的运行时依赖项，这就是为什么我们不需要显式安装它的原因。





RSpec 为每个控制器提供一个辅助文件，默认情况下包含大量类似这样的示例：

```
it '/recognizes and generates #index' do
  { :get => "/projects" }.should route_to(
    :controller => "projects", :action => "index")
end
```

这里的关键匹配器是 route_to()，它将由一个包含 HTTP 动词的键和一个 URL 路径字符串的值组成的哈希作为其接收者。作为参数，它包含生成的 Rails params 哈希。实际的 route_to() 匹配器委托给标准的 Rails assert_routing()，它双向测试这种关系——即字符串路由到哈希，以及哈希从字符串路由。

RSpec 还提供一个 be_routable() 方法，旨在用于否定形式，以显示特定路径（例如 Rails 默认路径）不被识别：

```
{ :get => "/projects/search/fred" }.should_not be_routable
```

### RSpec 辅助规格

RSpec 提供一个 spec/helpers 目录来指定辅助模块的行为，这是 Rails 核心在 2.2 时期采纳的一项创新。

这里没有太多魔法；生成的文件所做的只是展示你可能编写的测试示例：

```
require 'spec_helper'

### Specs in this file have access to a helper object that includes
### the ProjectsHelper. For example:
### describe ProjectsHelper do
###   describe "string concat" do
###     it "concats two strings with spaces" do
###       helper.concat_strings("this", "that").should == "this that"
###     end
###   end
### end
describe ProjectsHelper do
  pending "add some examples to (or delete) #{__FILE__}"
end
```

如果你愿意花时间来指定辅助方法——我建议这样做（否则，它们往往会变成你应用程序中黑暗、可怕的阁楼）——RSpec 会自动包含所有 Rails 核心辅助模块，加上最外层 describe() 块中指定的模块。

由于你无法访问控制器，甚至无法访问模拟控制器（如在 Rails 核心辅助测试中可能的那样），你可能会想如何测试那些假设来自控制器的实例变量的辅助方法。你可以将这些值指定到 assigns 哈希中，如在控制器测试中所做，然后使用 helper() 方法来调用实际的辅助方法。

下面是一个示例来说明：

假设我们有一个辅助方法，其作用如下：

```
def headline_project_name
  "<h1>#{@project.name.upcase}</h1>"
end
```

暂时忽略我们实际上应该将项目作为参数传递，而不是假设它是实例变量这一事实。

在 RSpec 中，我们测试该方法如下：

```
describe ProjectsHelper do
  it "should headline a project " do
    assigns[:project] = mock_model(Project, :name => "Mock")
    helper.headline_project_name.should == "<h1>MOCK</h1>"
  end
end
```

换句话说，在 headline_project_name() 前加上 helper. 前缀，使我们能够访问添加到 assigns 哈希中的假想实例变量。

### RSpec 请求规格

请求规格是 RSpec 对 Test::Unit 集成规格的类比。我猜测它们不怎么常用，因为大多数 BDD 拥护者使用 Cucumber 进行集成测试。

请求规格与 Test::Unit 规格大体相似，这意味着它们也与控制器规格相似，区别在于我们指定整个路径，例如 get projects_path，而不是仅指定被测控制器中的方法名称。为了进一步指定操作和输出，强烈建议使用 Webrat 或 Capybara。

### 12.4 运行 RSpec

RSpec 提供几种运行规格套件的不同选项。最简单的选项是使用 rspec 命令，它可以将目录或特定文件作为其参数。

你还有一组 Rake 任务。主要任务是 rake spec，它是安装 RSpec 时的默认任务。它运行 spec 目录的全部内容。正如你所料，你还可以将任务限制在特定的子目录中，使用 spec.controllers、spec.helpers、spec.lib、spec.mailers、spec.models、spec.requests 和 spec.routing/views。如果通过 Rake 运行，你可以通过将标准命令行选项放在 rspec 文件中来指定它们。默认情况如下，并指定 RSpec 的终端输出为彩色：

```
--colour
```

rspec --help 命令会给出可以放在 rspec 文件中的选项列表。

### 12.5 RSpec 实践

RSpec 建议一种与 Test::Unit 不同的编写测试的方式，部分原因在于其大量使用模拟对象，并强烈倾向于隔离测试并保持控制器和模型测试分离。例如，我在第 3.1 节“测试优先”（第 44 页）中编写的第一个测试，在 Test::Unit 中如下所示：

```
test "creation of status report with data" do
  assert_difference('StatusReport.count', 1) do
    post :create, :status_report => {
      :project_id => projects(:one).id,
      :user_id => users(:quentin).id,
      :yesterday => "I did stuff",
      :today => "I'll do stuff"
    }
  end

  actual = assigns(:status_report)
  assert_equal(projects(:one).id, actual.project.id)
  assert_equal(users(:quentin).id, actual.user.id)
  assert_equal(Date.today.to_s(:db), actual.status_date.to_s(:db))
  assert_redirected_to status_report_path(actual)
end
```

使用模拟对象来覆盖控制器和模型层之间过渡的 RSpec 风格翻译可能如下所示：

```
it "assigns a newly created status_report as @status_report" do
  StatusReport.stub(:new_from_params).with({'these' => 'params'}) {
    mock_status_report(save: true) }
  post :create, :status_report => {'these' => 'params'}
  assigns(:status_report).should be(mock_status_report)
end
```

这只是对控制器中创建的样板 RSpec 规格的微小润色。这里的策略是在 StatusReport 类上设置一个存根，使其使用特定的模拟对象来响应 new_from_params() 方法。然后，规格说明模型的某个方法被调用，结果被分配给控制器的某个实例变量。与 Test::Unit 测试不同，就 RSpec 而言，new_with_params() 方法究竟做什么——甚至该方法是否存在——都是模型的问题，应该在模型规格中处理。13

相关地说，如果你回到第 3.1 节“测试优先”（第 44 页）中的原始测试，这个特定测试的结果并不是控制器的变化；最终结果是模型的变化。这并非巧合——由于控制器中没有代码更改，当你将控制器与模型隔离时，控制器中就没有什么可测试的了。

你有时会听到有人说，做得好的 RSpec 测试很像设计——他们指的就是这个。一个好的 RSpec 测试的结构实际上暗示了生成的应用程序的结构。具体来说，RSpec 倾向于隔离测试模块，这鼓励你将测试放在代码实际发生变化的地方，进而鼓励你编写模块之间尽可能少交互的代码。从代码质量的角度来看，较少的交互通常是一件好事。然而，由于 RSpec 非常热衷于隔离模块，因此拥有某种端到端测试（例如集成测试或 Cucumber 测试）变得非常重要，以验证每个模块之间的接口按预期工作。

13. 当然，你可以在 Test::Unit 中编写模拟风格的测试。我没有这样做，部分原因是教程中我们只使用 Rails 核心功能。

### 12.6 创建你自己的匹配器

RSpec 的匹配器很出色，但最终你会遇到这样的情况：你希望有一种特定的匹配器语法来使测试读起来清晰，但该匹配器不存在。在这种情况下，你有几种不同的选择。

第一种选择是编写一个谓词方法来覆盖你想要的匹配器，并让 RSpec 的默认 be_whatever() 功能隐式创建匹配器。如果你控制被覆盖的对象，这有时是最佳解决方案——你通常最终会在主代码中使用该谓词。如果你想编写匹配器的对象是 Rails 或 Ruby 库对象，则情况更复杂。一种可能性是在 RSpec 文件中对类进行猴子补丁。曾经，我建议在 RSpec 模型规格文件中使用以下代码：

```
class String
  def parsing_to?(hash)
    expected = Ingredient.new(hash)
    actual = Ingredient.parse(self, Recipe.find(1), 1)
    actual == expected
  end
end
```

这导致了以下 RSpec 代码：

```
it "should parse a basic string" do
  "2 cups carrots, diced".should be_parsing_to(:amount => 2,
    :unit => "cups", :ingredient => "carrots",
    :instruction => "diced")
end
```

从两年的视角来看，我相当确定这不是管理自定义匹配器的最佳方式。另一方面，我偶尔喜欢主张那些会让主流 Java 程序士语塞的 Ruby 结构，所以我们在这方面也有所作为，这倒是挺不错的。

你应该这样做是使用匹配器 DSL：

```
RSpec::Matchers.define :parse_to do |hash|
  match do |string|
    expected = Ingredient.new(hash)
    actual = Ingredient.parse(string, Recipe.find(1), 1)
    actual == expected
  end
end
```





这里，匹配器调用的哪些部分被转换为哪些参数至关重要，而且略显反直觉。`should()` 方法的接收者——即被评估的对象——是对 `match()` 最内层调用的块参数。在前面的示例中，那就是块参数字符串。RSpec 调用的右侧（在本例中是包含预期值的哈希）成为外部方法的参数。在前面的代码片段中，该哈希是 `parse_to()` 方法的哈希参数。块可以接受第二个参数，即匹配器本身，如果需要，可以用来指定特定的失败消息。调用方式如下：

```
it "should parse a basic string"
  "2 cups carrots, diced".should parse_to(:amount => 2,
    :unit => "cups", :ingredient => "carrots",
    :instruction => "diced")
end
```

而匹配器左侧的字符串参数是 `match()` 块的字符串参数，而哈希是 `define()` 块的参数。

除了 `match()`，你还可以在 `define()` 块中调用其他方法来细化匹配器的行为。所有这些方法都将匹配器的同一左侧作为块的参数。最常用的是 `failure_message_for_should()`，它返回报告正面失败时要使用的字符串。你还有 `failure_message_for_should_not()`，它返回负面失败的消息，以及 `description()`，它用于生成示例的名称（如果示例没有自己的名称——例如，当 `specify()` 在没有字符串参数的情况下使用时）。

你可以构建的最灵活的匹配器是任何带有 `matches?()` 方法和 `failure_message_for_should()` 方法的任意类，再加上一个返回该类实例的独立方法。同样，下面的代码片段的用法与前两个相同：

```
class ParseTo
  def initialize(hash)
    @hash = hash
  end

  def matches?(string)
    expected = Ingredient.new(hash)
    actual = Ingredient.parse(string, Recipe.find(1), 1)
    actual == expected
  end

  def failure_message_for_should(string)
    "Bzzz! Wrong!"
  end
end
```

```
def parse_to(hash)
  ParseTo.new(hash)
end
```

这应该与第 179 页第 11.6 节“编写你自己的 Shoulda 匹配器”中对 Shoulda 匹配器的描述非常相似，这就是为什么 Shoulda 匹配器可以直接放入 RSpec 中使用的原因。`failure_message_for_should_not()` 和 `description()` 方法也可以在此处定义，还可以定义一个可选的 `does_not_match?()` 方法，如果定义了该方法，则在 `should_not()` 情况下使用。

### 12.7 总结 RSpec

我和 RSpec 可以说是有过一段历史。关于它，我一直喜欢很多方面。我喜欢匹配器、匹配语法以及测试的字符串描述（当然，这在 Test::Unit 方面也被广泛模仿）。此外，它在某种程度上是纯粹主义者的工具，而我本身也足够纯粹，因此被它所吸引。我第一次认真接触 RSpec 是在为一本之前的书研究它之后，并决定在下一个项目中认真尝试它。

我用它没坚持多久。回想起来，我意识到自己是在错误地做事：试图编写大量模拟且脆弱的测试。这是使用 RSpec 的痛苦方式，而且层层嵌套的模拟会让人感到沮丧。

从那以后，单断言风格进入了 RSpec（或者也许它一直都在那里；我只是到了一个能看到其价值的地步）。此外，我有机会将其作为主要测试工具使用了大约八个月。而且，Rails 测试中的一些最近创新，例如 Cucumber 和 Webrat，倾向于支持 RSpec。结果，我对 RSpec 变得更加自在，也更能体会其灵活性，而且正如我所说，我一直喜欢其基本语法。

即使你不喜欢 RSpec 的语法，从 RSpec 所体现的测试哲学中仍有很多可借鉴之处。RSpec 鼓励使用测试来创建程序的公共接口并设计对象之间的交互。RSpec 还鼓励测试清晰、简洁，并且彼此独立，也独立于未被测试的程序部分。使用这些想法来指导你的测试，可以提高测试的质量和实用性。

## 第 V 部分

## 一起测试一切

## 第 13 章

### 测试工作流

### 使用集成测试

集成测试似乎不如其他 Rails 内置测试类型使用频繁。当然，关于如何以及何时使用内置集成测试的在线讨论也少得多，这可能是因为集成测试并不完全符合经典的 TDD/BDD 流程（即使有适合的位置，也在很大程度上被 Cucumber 取代了）。一方面，这很遗憾，因为集成测试是对应用程序进行高级测试的一种强大且灵活的方式。做得好，它们甚至可以作为验收测试。另一方面，我和其他人一样，也有使用不足的过错。就我个人的使用经验而言，集成测试在使用时非常有用。

> **名字里有什么，第三部分**
> 
> 我喜欢“集成测试”这个名字。所以，我在这里没什么要说的。
> 
> 不过，我应该指出集成测试和验收测试之间的区别。集成测试是由开发者为开发者受众编写的，而验收测试是由客户或在与客户密切协商下为客户受众编写的。验收测试通常带有某种领域特定语言的魔力，允许客户可读的内容自动作为测试执行；详情请参见第 235 页第 15 章《使用 Cucumber 进行验收测试》。

### 13.1 集成测试中应测试的内容

集成测试是 Rails 中测试跨一个或多个控制器操作的任何过程的首选工具。两个常见的用例是多步注册流程和购买/结账电子商务功能。在这两种情况下，整个用户任务流都有一种完整性，只有当所有步骤可以一起执行时才能完全测试。经验法则是，如果一个控制器操作通过会话状态或其他数据共享方式与未来的控制器操作通信，你可能应该有一个涵盖整个流程的集成测试或验收测试。

集成测试通常与测试驱动开发过程的正常紧密循环分开编写。通常，大量集成测试会在前期编写，以作为需求、开发指南或完成证明。有时它们会在主要开发之后编写，以确保仅分别测试过的部分实际上正在进行预期的通信——例如，捕捉当一个方法使用一个键保存到会话，而后一个方法在会话中查找不同键时可能出现的问题。哎呀。

### 13.2 集成测试中可用的内容

Rails 集成测试与控制器测试类似。它们导入相同的断言模块，因此控制器测试中可用的任何断言也可以从集成测试中调用。可用相同的方法名称来模拟 HTTP 请求（get、post、put、delete、head 和 xhr），尽管我们稍后会看到，这些方法与控制器版本有一些细微差别。

集成测试与控制器测试之间的两个最大区别如下：

- 集成测试不绑定到特定的控制器。这意味着 HTTP 请求方法的 action 参数需要是一个能够解析为系统中已知 URL 的对象。通常，这只是 URL 字符串，例如 `get '/tasks/show'`。
- 集成测试在不同模拟用户请求之间维护一个或多个独立会话，这些会话会持续存在——在控制器测试中，会话是响应的一个特征，如果你模拟多次调用，不能保证其行为正确。





使用 HTTP 模拟方法，你可以使用任何 Rails 能通过方法 `url_for()` 转换为 URL 的对象。参数可以是哈希或资源对象，如 `get url_for(:tasks, :one)`。

所有 HTTP 请求方法的第二个参数都是一个参数哈希。在集成测试中，使用第二个参数是添加参数的首选机制，而不是为 URL 构建查询字符串或使用复杂的 `url_for()` 调用。第三个参数（很少使用）包含你想为请求设置的任何任意 HTTP 头。与控制器方法一样，`xhr()` 方法的第一个参数指定 HTTP 动词，然后按顺序包含与其他请求方法相同的参数。

默认情况下，集成测试请求不会跟随重定向。但是，除了 `xhr()` 之外的每个方法都有一个 `via_redirect` 变体，例如 `post_via_redirect()`，它会执行请求并跟随所有重定向，直到得到一个不是重定向的结果。沿途遇到的所有会话更改都会进入会话对象，要测试的输出将是最终目的地的输出。如果你想在测试内部不那么自动地控制重定向行为，集成测试方法 `follow_redirect!()` 会，正如你所料，恰好跟随一个重定向，如果上一个请求没有以重定向结束，则会引发异常。你可以使用集成测试方法 `redirect?()` 来判断上一个请求是否是重定向。¹

还有两个方法允许你更改测试中所有未来请求的设置。`https()` 方法将使所有未来的请求表现得好像使用了 HTTPS。请注意，这不会实际加密任何内容，因为并没有真正的服务器请求被发出，但任何依赖于请求安全性的控制器端逻辑都将得到适当的测试。切换回非 HTTPS 请求是通过 `https(false)` 完成的。同样，多主机托管的应用程序可以使用 `host()` 方法进行测试。如果你的应用程序有依赖于子域的逻辑，你可以使用类似 `host('blog.railsrecipes.com')` 的行来回切换。

请注意，与控制器测试不同，集成测试不允许你将会话值传递给请求方法。你可以直接通过 `session()` 方法设置会话的初始状态，该方法返回一个哈希——例如 `session[:user_id] = 3`。你应该仅使用此机制来设置会话数据的初始状态。在实际测试期间，你应该让会话由正在测试的控制器操作隐式设置。

### 13.3 模拟多部分交互

集成测试的一般结构非常简单：进行一系列控制器调用，并验证一切都按计划进行。

成功进行集成测试的关键在于认识到，集成测试的目的与控制器和模型测试中已存在（或将存在）的详细测试不同。集成测试用于验证整个应用程序的端到端行为，而不是用于测试代码的内部工作原理。试图用集成测试来承担单元测试的角色，不仅会使编写集成测试变得更加困难，而且在对应用程序进行合理更改时也会导致更多测试失败。

在开发过程中，集成测试的目的是验证在较大整体的不同部分之间传递的数据是否被正确保存和正确使用——你试图避免测试缺口。将集成测试用作验收测试的目的是对应用程序的行为进行高级别验证。在这两种情况下，你都不需要了解输出的特定 HTML 或模型后端的详细信息——那是实际功能测试或单元测试的工作。你试图测试系统的整体行为，而无需担心实现细节。

那么，集成测试应该是什么样子呢？让我们从第 3 章《编写你的第一个测试》第 42 页的 Huddle 项目（每日站会支持工具）中编造一个例子。假设有许多页面，用户可以在其中点击复选框并将用户添加到要关注的人员列表中。在某个时刻，用户可以进入一个列出当前所有关注人员的页面，从而查看他们的当前状态或发送消息或其他操作。

使用以下命令创建集成测试：

```
$ script/generate integration_test add_friends
```

你的骨架测试如下所示：

```
require 'test_helper'

class AddFriendsTest < ActionController::IntegrationTest
  fixtures :all

  # Replace this with your real tests.
  test "the truth" do
    assert true
  end
end
```

假设所有这些控制器方法实际上都存在，集成测试的初步版本可能如下所示（请注意，目前项目中并不存在使其通过的任何代码）：

```
test "add friends" do
  post "sessions/create", :login => "quentin", :password => "monkey"
  assert_equal(users(:quentin).id, session[:user_id])

  get "users/show", :id => users(:quentin).id
  xhr :post, "users/toggle_interest", :id => users(:aaron).id
  assert_equal [users(:aaron).id], session[:interest]

  get "users/show", :id => users(:old_password_holder).id
  xhr :post, "users/toggle_interest",
    :id => users(:old_password_holder).id
  assert_equal users(:aaron).id, users(:old_password_holder).id.sort,
    session[:interest].sort

  # testing removal from the session
  xhr :post, "users/toggle_interest",
    :id => users(:old_password_holder).id
  assert_equal users(:aaron).id, session[:interest]

  get "users/show", :id => users(:rover).id
  assert_select "div.interest" do
    assert_select div, :text => "Aaron", :count => 1
    assert_select div, :text => "Old", :count => 0
  end
end
```

该测试与控制器测试类似，因此活动应该相对清晰；它在进行一些站点遍历，偶尔向服务器发起 Ajax 调用以添加或删除感兴趣的人，然后检查会话是否符合预期。最后，我们对输出进行了足够的测试，以确保会话中的值确实被使用。

在实际系统中，你可能希望将这个长测试重构为一些较短的方法，这些方法封装了调用及其相关的一些断言。集成测试似乎鼓励创建相当精巧的机制，以便快速定义复杂的用户行为——当这种做法被推向逻辑结论时，就会产生 Webrat 或 Capybara（参见第 14 章，*使用 Webrat 和 Capybara 编写更好的集成测试*，第 224 页）。下面是一个示例方法，它接受一个用户和会话中已存在的预期用户列表。该方法模拟 Ajax 切换调用，并确认会话与预期列表匹配：

```ruby
def toggle_user(user_symbol, initial_user_expectation)
  new_friend = users(user_symbol)
  xhr :post, "users/toggle_interest", :id => new_friend.id
  expected_users = initial_user_expectation.map { |sym| users(sym).id }
  assert_equal expected_users.sort, session[:interest].sort
end
```

该方法的调用方式如下（请注意，参数都是 fixture 列表中的符号名称，在方法中会被转换为用户实例）：

```ruby
toggle_user(:aaron, [:aaron])
toggle_user(:old_password_holder, [:aaron, :old_password_holder])
```

使用这种常见的公共因子分解，会对你编写集成测试的速度产生巨大影响。

### 13.4 模拟多用户交互

集成测试还有一个绝招。每个集成测试都有一个隐式会话来支持所有控制器调用。这很好，但如果你想测试两个或多个连续或同时会话的集成，该怎么办？这是一个常见问题，例如，在社交网络站点中，用户可能正在相互通信。

幸运的是，可以创建任意数量的不同会话，并针对其中任何一个验证值。通过调用方法 `open_session()`，你会得到一个独立的会话，它拥有自己的实例变量集，你可以对其发出请求并执行断言。示例可能如下所示：

```ruby
test "user interaction" do
  aaron_session = open_session
  quentin_session = open_session
```

1. `redirect?()` 的实现是 `status/100 == 3`。我纠结于这是否聪明。





```ruby
quentin_session.post("sessions/create", :login => "quentin",
                    :password => "monkey")
quentin_session.post("messages/send", :to => users(:aaron))
aaron_session.post("sessions/create", :login => "aaron",
                   :password => "monkey")
aaron_session.post("messages/show")
assert_equal(1, aaron_session.assigns(:messages))
end
```

每个会话都由其自身的 post() 或 get() 消息及其自身的一组实例变量来定位。在此示例中，我们测试 Quentin 创建的消息是否出现在 Aaron 的消息队列中；在实际测试中，你可能会进行一些稍微详细的测试，但同样，这里的重点是确保整个流程正常工作——测试 show 控制器动作是否正确显示消息是控制器和视图测试的工作。

你也可以使用块调用 open_session()，在这种情况下，创建的会话是块的参数：

```ruby
test "user interaction" do
  open_session do |quentin_session|
    quentin_session.post("sessions/create", :login => "quentin",
                         :password => "monkey")
    quentin_session.post("messages/send", :to => users(:aaron))
  end
end
```

请注意，open_session() 调用在块求值后仍然返回会话对象，这意味着即使在块关闭后，也可以将会话存储在变量中，以便对其进行进一步调用。

使用块样式的明显缺点是多个会话重叠时比较笨拙。如果有明显的优势，我还没有看到。

当你想要将那些较短的辅助方法与会话集成时，事情变得有趣起来——为多个会话对象需要执行的交互提供快捷方式显然很有用。有一些不同的建议使用各种元编程技巧将辅助方法注入到会话对象中。例如，Rails API 文档将 open_session() 调用放在 login() 方法内部。

在单独模块中定义的辅助方法通过以 extend 调用开头块来注入到会话中，类似于以下内容：

```ruby
module MyAssertionModule
  def message(to)
    post("/messages/send", :to => to)
  end
end

def login(un, pw)
  open_session do |s|
    s.extend(MyAssertionModule)
    # more stuff, including actually making a login request
  end
end

test "trying logins" do
  quentin_session = login("quentin", "monkey")
  aaron_session = login("aaron", "monkey")
  quentin_session.message(users(:aaron))
end
```

由于 open_session() 返回会话，并且它是方法中的最后一个表达式，login() 方法返回一个已完全登录并准备好接受更多调用的会话。这种机制的好处在于，断言模块中的辅助方法可以将会话作为隐式 self() 使用，因此辅助方法中的调用可以采用 get 'login' 的形式，而不是 session.get 'login'。

尽管如此，尽管我通常热爱 Ruby 和元编程的一切，但我仍觉得这有点笨拙。如果你想做一些更直接的事情，我不会抱怨，例如：

```ruby
def login_as(session, un, pw)
  session.post("/session/new", :username => un, :password => pw)
end

def message_from(session, to)
  session.post("/messages/send", :to => to)
end

test "trying logins" do
  quentin_session = open_session
  aaron_session = open_session
  login_as(quentin_session, "quentin", "monkey")
  login_as(aaron_session, "aaron", "monkey")
  message_from(quentin_session, aaron_session)
end
```

### 13.5 何时使用集成测试

本书这一部分中的测试工具——Rails 集成测试、Webrat、Capybara 和 Cucumber——旨在在高于单元测试的级别上工作。当你使用这些工具来验证在其他地方进行单元测试的组件之间的交互时，它们效果最佳。Cucumber 具有自然语言语法，非常适合客户或其他非开发人员创建或批准验收测试场景的情况。集成测试更多地作为开发人员工具有用，尽管 Webrat 和 Capybara 确实使指定交互的语法更容易编写和阅读。这三种测试工具也可作为“黑盒”测试很有用，在这种情况下，你仅通过 URL 请求与应用程序交互，并仅评估应用程序响应。黑盒测试在测试旧代码时可能很有帮助，因为测试不依赖于代码的实际结构。

集成测试或验收测试应用于覆盖应用程序中任何具有多个步骤、基于先前创建的会话数据或以其他方式跨越多个用户操作的过程。诀窍是将这些测试集成到你的 TDD 流程中。通常，此级别的集成测试相对于功能的 TDD 测试要么先写，要么后写。当先写时，它们可以作为验收测试，并以 TDD 方式驱动编码——失败的验收测试会触发常规 TDD 流程，使验收测试通过。当后写时，集成测试往往不会驱动新代码，因为它们正在验证应该已经可以工作的 TDD 创建组件之间的交互。

Rails 集成测试提供了跨多个用户会话测试应用程序行为的最简单的方法——它们是在测试中模拟多个用户访问网站的唯一简单方法。

## 第 14 章

## 使用 Webrat 和 Capybara 编写更好的集成测试

Webrat 由 Seth Fitzsimmons 创建，由 Brian Helmkamp 维护，可用于使验收测试——即将应用程序视为黑盒的测试——更容易编写和执行。到现在，你知道我抗拒不了一个好的命名故事；Webrat 中的“RAT”是 Ruby Acceptance Testing 的缩写。当 Jonas Nicklas 创建一个库来增强 Webrat 作为验收工具时，他延续了啮齿动物主题，并将他的库命名为 *Capybara*。

虽然 Webrat 和 Capybara 经常与 Cucumber 一起使用，但它们可以支持普通的 Rails 集成测试，并提供更具表现力、易于阅读的语法。此外，同一测试可以在 Rails 环境中以无界面模式运行，并且通过更改驱动程序，还可以使用 Selenium 等基于浏览器的测试环境运行。Capybara 还允许你使用 Celerity 和 Culerity gem 在不打开实际浏览器窗口的情况下测试 JavaScript 场景。

Webrat 和 Capybara 非常相似。事实上，如果要相信网络上的传闻（说实话，互联网什么时候撒过谎呢？），那么在你读到这本书时，这两者很可能已经合并为一个项目。出于本章的目的，我将把它们视为或多或少已经合并，并在差异出现时指出两者之间的区别。

### 14.1 安装 Webrat 和 Capybara

Webrat 和 Capybara 都与测试框架无关，可在 Rails 中用于 Test::Unit/Shoulda、RSpec 和 Cucumber。（在 Rails 之外，它们也适用于 Merb 和 Sinatra，但那不是我们目前关注的重点。）

将其中任意一个作为 gem 安装：

```
$ sudo gem install webrat
$ sudo gem install capybara
```

这两种工具都依赖于 Nokogiri XML 解析器。如果你使用的是 Ubuntu Linux，可能需要运行以下命令才能正确安装 Nokogiri。在 Mac OS X 上安装 Capybara 有时需要使用名为 libffi 的库，可以使用 MacPorts 通过命令 sudo port install libffi 进行安装。¹

```
$ sudo apt-get install libxslt1-dev libxml2-dev
```

安装 Webrat 后，如果你在 Cucumber 之外使用 Webrat，需要将一些设置代码放在 test/test_helper.rb 文件中：

```ruby
Webrat.configure do |config|
  config.mode = :rails
end
```

请注意，此代码位于 TestCase 类结构之外。

Capybara 的默认设置更简单。如果你在 Cucumber 之外使用 Capybara，需要以下内容：

```
require 'capybara'
require 'capybara/dsl'
```

然后，在使用 Capybara 命令的模块或类中，你需要一个 include Capybara 调用。

Cucumber 方面，会自动检测应用程序中安装了哪个库，并生成相应的安装和支持代码。你也可以在生成 Cucumber 的初始支持文件时做出该决定。

1. 假设你已安装 MacPorts。参见 http://www.macports.org。





### 14.2 使用验收测试啮齿类

Webrat 和 Capybara 是两个相对简单的库，主要有两个用途：第一，在集成测试或验收测试中提供一种易于指定表单输出和用户交互的 DSL；第二，提供一种同样简单的方式来指定交互的预期输出。

这些啮齿类库的标志性特点是其在测试中指定表单和链接元素时的灵活性；这种灵活性在稍后列出的所有核心 API 方法中都保持一致。在 Webrat 或 Capybara API 方法中，你使用一个字符串来标识要操作的元素。该字符串称为 *字段标识符* 或 *定位器*，可以通过以下三种方式之一匹配 DOM 元素：

- 关联标签的文本（对于锚标签，则是标签内的文本）
- DOM ID
- 表单字段名（对于锚标签，则是 HTML title 属性）

如果字段标识符是正则表达式，Webrat 将根据正则表达式正确查找匹配的字段，适用于除表单字段名以外的任何这些属性。Capybara 与 XPath 实现关系更为紧密，不接受正则表达式。Capybara 的 XPath 后端还意味着 Capybara 查找区分大小写，而 Webrat 查找不区分大小写。

以下 HTML 片段在 Webrat 或 Capybara 中可作为 "Phone Number"、'phone' 或 'user[phone]' 访问。

```html
<label for="phone">Phone Number</label>
<input id="phone" name="user[phone]" />
```

这些库中另一个一致的元素是，所有通过字段标识符操作表单元素的方法也用于验证元素的存在——如果库找不到匹配的表单元素，测试将失败。

你与 Webrat 或 Capybara 的大部分交互是通过以下九种方法进行的：

- `attach_file(field_locator, path, content_type = nil)`
  模拟向多部分表单附加文件。field_locator 是如前所述接收文件的字段。path 是本地文件的路径，content_type 是可选的 MIME 类型。Capybara 版本不接受第三个参数。

- `check(field_locator)`
  断言与 field_locator 匹配的字段是复选框，并将复选框更改为选中状态。

- `choose(field_locator)`
  与 check() 类似，但用于单选按钮。同一组中的任何其他单选按钮随后将被取消选择。

- `click_button(value = nil)`
  单击提交按钮；如果传递了 value，则将其用作字段定位器来查找按钮。在 Webrat 中，如果没有 value，则单击页面上的第一个按钮。在 Capybara 中，定位器值是必需的。

- `click_link(text_or_title_or_id, options = {})`
  单击由第一个参数指定的锚链接。text_or_title_or_id 参数类似于字段定位器，但它会匹配锚标签的文本，以及 DOM ID 或 HTML title 属性。一个特点是，对于文本或标题，Webrat 执行子字符串文本匹配，但 DOM ID 必须完全匹配。Webrat 会智能地处理文本中的 `&nbsp;`，将其视为空格，并且足够智能以跟随伪造 HTTP 动词的 Rails JavaScript（但不够智能以跟随 Rails link_to :remote() 调用）。我们稍后将详细讨论 Capybara 和 JavaScript。

  在 Webrat 中，你可以通过传递 :method 选项来覆盖 HTTP 动词，并可以通过传递 :javascript => false 来禁用 Rails HTTP 检查。类似的 click_link_within() 接受 CSS 样式选择器和文本或标题作为参数，仅当与选择器匹配的 DOM 元素中存在匹配的链接时才单击该链接。

  Capybara 具有限制范围的不同方式且不接受可选参数。Capybara 也不对 `&nbsp;` 参数执行任何特殊处理。

- `fill_in(field_locator, options = {})`
  此方法有一个选项，并在每次调用中使用，例如 `fill_in('Email', :with => 'rails@...')`。它查找与字段定位器匹配的输入字段或文本区域，并在最终提交表单时将该字段的值设置为 :with 选项。

- `save_and_open_page()`
  这是一个非常有用的方法，用于诊断未按预期工作的测试。它将当前响应（包括 fill_in 等其他方法的任何 DOM 更改）保存到文件，然后在默认浏览器中打开。2 这在 Cucumber 测试中也很有用。

- `select(option_text, options = {})`
  大多数时候也会与选项一起使用，例如 select("Automotive", :from => "industry")。此方法会使带有给定显示文本的 HTML option 成为其选择菜单中的选中选项。如果指定了 :from 选项，则将其用作选择框的字段定位器。

- `select_date(date_to_select, options = {})`
  `select_date(time_to_select, options = {})`
  `select_time(time_to_select, options = {})`
  这三个方法仅在 Webrat 中可用，允许你一次性指定一整套日期/时间选择器，假设你的表单使用 Rails 默认的日期和时间选择器。大多数 JavaScript 选择器会给你一个文本字段，你可以通过 fill_in() 来操作它。:from() 选项的用法与 select() 相同，这些方法都共享一个 :id_prefix 选项，该选项匹配创建日期字段时指定的前缀。

- `uncheck(field_locator)`
  check() 的反向操作。

- `visit(url = nil, http_method = :get, data = {})`
  使用指定的 HTTP 动词向指定 URL 创建浏览器请求，并将 data 参数中的键值对作为参数传递。通常，你会在测试开始时使用此方法；后续请求将由 click_button() 或 click_link() 触发。在 Capybara 中，方法签名是 visit(path, attributes = ())，且 HTTP 动词预设为 GET。

2. Webrat 文档称打开仅在 Mac OS X 上有效，但 Webrat 使用的 gem（Launchy）的文档似乎没有提出类似主张。有关 Linux 说明，请参见 http://rubyminds.com/using-webrats-save_and_open_page-on-linux。

### 14.3 简要示例

在第 13.3 节 *模拟多部分交互*，第 218 页中，我们看到了一个使用 Rails 核心集成测试功能来测试向 Huddle 添加朋友的集成测试示例。让我们来看看该测试以更“啮齿类”风格可能是什么样子。以下是使用 Webrat 的测试。这可能有几种不同的方式：

```
test "add friends" do
  visit login_path
  fill_in :login, :with => "quentin"
  fill_in :password, :with => "monkey"
  click_button :login
  assert_equal(users(:quentin).id, session[:user_id])

  visit users_path(users(:quentin))
  click "toggle_for_aaron"
  assert_equal users(:aaron).id, session[:interest]

  visit users_path(users(:old_password_holder))
  click "Toggle"
  assert_equal [users(:aaron).id, users(:old_password_holder).id].sort,
    session[:interest].sort

  visit users_path(users(:old_password_holder))
  click "Toggle"
  assert_equal [users(:aaron).id], session[:interest]

  visit users_path(users(:rover))
  assert_select "div.interest" do
    assert_select "div", :text => "Aaron", :count => 1
    assert_select "div", :text => "Old", :count => 0
  end
end
```

与基本集成测试相比，这个测试有几个有趣的地方。

这个测试比原始测试具有更多的验收测试风格。语言已经改变，从类似应用程序的语言（如 `get 'users/show', :id => users(:quentin).id`）转向了稍微更偏向用户级的语言 `visit users_path(users(:quentin))` 和 click "Toggle"。[^3] 与原始集成测试从代码中直接进行服务器调用不同，这个测试基于模拟表单提交和用户

[^3]: 我想这不太会有什么区别，但你可以假设我指的大写的 “Toggle” 是文本标签，而小写的 “toggle_for_aaron” 是 DOM ID。





点击。在像第 2–5 行中的登录这样的情况下，这会使代码更加冗长。然而，它使测试从头到尾对整个堆栈进行了更完整的练习。

差不多。因为这里有一个关键点：与原始测试相比，这个测试作弊了。在原始的普通集成测试中，切换调用全都是触发 Ajax 响应的 xhr() 调用。然而，Webrat 不处理 Ajax（除非，如我们将在第 14.4 节“Webrat 和 Ajax”（第 232 页）中看到的那样，你将其配置为运行速度慢得多的 Selenium 测试）。在这种情况下，Webrat 测试假设切换方法链接即使从非 Ajax 链接调用，也仍会返回相同的值。

Capybara 和 Webrat 各自都有用于在 Test::Unit 和 RSpec 风格中断言输出的方法。Webrat 对于 Test::Unit 有以下方法：

```
assert_contain("text")
assert_not_contain("text")
assert_have_selector("selector", :attribute => "something")
assert_have_no_selector("selector", :attribute => "something")
assert_have_xpath("xpath")
assert_have_no_xpath("xpath")
```

在 RSpec 中则如下所示：

```
response.should contain("text")
response.should_not contain("text")
response.should have_selector("selector", :attribute => "something")
response.should_not have_selector("selector", :attribute => "something")
response.should have_xpath("xpath")
response.should_not have_xpath("xpath")
```

contain 方法仅在输出中搜索文本（响应体是所有 Test::Unit 方法中输出的隐式来源）。选择器方法与 assert_select() 类似，但有两点不同。这些方法不使用 :text 选项来指定内容，而是使用 :content，并且任何 HTML 属性都不需要在选择器中指定，而是可以作为键/值对参数指定，如 assert_have_selector("a", :href => /solr/)。参数的值部分可以是字符串或正则表达式。

Capybara 有一组略有不同的用于指定输出的工具。默认情况下，这些工具基于 XPath，但如果你和我一样更习惯使用 CSS 选择器，你可以通过在测试的某处（例如在 setup 块中）放置代码行 Capybara.default_selector = :css 来将 CSS 设置为默认值。前一个测试的最后几行在 Capybara 中可能如下所示：

```
within("div.interest") do
  page.has_css?("div", :text => "Aaron", :count => 1)
  page.has_no_css?("div", :text => "Old")
end
```

CSS 默认选择器值仅适用于 within() 方法。在这种情况下，within() 的作用与外部 assert_select() 块相同；也就是说，它检查选择器的存在性，并将块内的搜索限制在匹配标签内的页面部分。在 Capybara 中，within() 不限于与查询方法一起使用，还可以放在交互方法周围，以将其搜索限制在页面的特定部分。

Capybara 的整体查询方法略有不同。通用方法也名为 has_selector?()。该方法接受 CSS 选择器或 XPath 表达式，但不像 Webrat 方法那样接受任意 HTML 属性作为选项。它确实接受 :count 和 :text 选项作为基本选项，还接受 :visible 选项，可以设置为 true 或 false，并根据显示状态进行过滤。Capybara 还定义了 has_css?() 和 has_xpath?()，两者都只是委托回 has_selector?()。Capybara 有一个 has_content?()；与 Webrat 方法类似，它在页面中搜索文本。

所有这些方法都有相关的否定版本，例如 has_no_selector()。由于这些方法定义在页面对象上，并且是带问号的布尔值，RSpec 的常规魔法重命名允许它们作为 RSpec 匹配器使用，如下所示：

```
within("div.interest") do
  page.should have_css?("div", :text => "Aaron", :count => 1)
  page.should_not have_css?("div", :text => "Old")
end
```

Capybara 还定义了一组针对特定元素的特定匹配器方法。所有这些都接受一个字符串参数，即 Capybara 定位器，因此匹配 DOM ID 或元素文本，并且所有这些都有相关的否定方法。

- has_button?
- has_checked_field?
- has_content?
- has_field?
- has_link?
- has_select?
- has_table?
- has_unchecked_field?

### 14.4 Webrat 和 Ajax

当在 Rails 中运行时，Webrat 有一个明显的致命弱点。它没有自己的 JavaScript 解释器，因此你加载的页面、点击的链接或填写的表单中的任何 JavaScript 都会被悄然忽略。在尝试测试具有任何类型的显著 Ajax 或 JavaScript 组件的应用程序时，这是一个限制。

作为部分解决方法，Webrat 可以使用 Selenium 或 Watir 通过浏览器内验证来驱动测试。你必须安装想要使用的工具，并且需要为 selenium 类型设置 Rails 环境，这意味着要有 database.yml 列表和 config/environments 中的一个文件。在该环境或测试文件的某处，你需要以下配置代码：

```
Webrat.configure do |config|
  config.mode = :selenium
end
```

你可以在同一个 configure 块中使用 config.application_port 方法设置 Selenium 监听的端口；避免使用 Selenium 的默认端口 4444。

在此配置下，Webrat 将运行一个 Mongrel 服务器并通过 Selenium 模拟浏览器交互，从而允许你测试 JavaScript。[^4]

4. (Thanks to the Webrat wiki at http://wiki.github.com/brynary/webrat/selenium for these instructions.)

### 14.5 Capybara 和 Ajax

Capybara 对 Ajax 测试采用了略微更先进的方法。尽管它仍然不支持通过 Rails 默认堆栈进行 Ajax，但它确实为两个可以在不需要浏览器窗口的情况下运行 JavaScript 的工具提供了驱动程序。Capybara 可以利用 Celerity，它是一个在 JRuby 下运行的无头浏览器模拟器（参见 http://celerity.rubyforge.org/），或者，在你很可能不使用 JRuby 的情况下，还有 Culerity（有关信息和安装详情，请参见 http://github.com/langalex/culerity），它旨在在常规测试堆栈中运行并为你的 JavaScript 请求生成一个 JRuby/Celerity 进程。

你可以通过代码行 `Capybara.default_driver = :culerity` 更改 Capybara 中的默认驱动程序，其中有效的驱动程序是 `:celerity`、`:culerity`、`:rack_test` 和 `:selenium`。RackTest 驱动程序用于 Capybara 测试运行在其中的任何 Rack 应用程序，包括 Rails。你可以通过使用诸如 `Capybara.current_driver = :selenium` 这样的代码行来为单个测试覆盖驱动程序，然后使用 `Capybara.use_default_driver` 返回默认值。这样，你就只需为真正需要的测试指定慢速 JavaScript 驱动程序。在第 15 章 *使用 Cucumber 进行验收测试*（第 235 页）中，我们将看到 Capybara 还允许你在 Cucumber 中按测试管理驱动程序。

Capybara 还有一个管理 Ajax 的额外技巧。从定义上讲，Ajax 调用是异步的。在网页中这很好，因为这意味着整个页面在等待结果时不会挂起。但对于测试来说这是一个问题，因为测试不会等待结果。由于测试通常不会等待，那些可能取决于 Ajax 调用已完成的断言可能会失败，因为测试的速度比 Ajax 调用快。

Capybara 通过在测试中插入等待周期来解决这个问题。本质上，任何 Capybara 查询调用（例如 `has_css?()`）都会继续检查页面，直到预期的 DOM 元素出现或两秒钟过去——此时测试会无奈地举起双手并失败。如果你有特别慢的 Ajax 元素且出于某种原因无法加快它们，你可以使用 `Capybara.default_wait_time = 3` 更改等待时间；右侧是超时秒数。

这在测试文本移除时会导致一个奇怪的陷阱。如我们在第 14.3 节 *简短示例*（第 229 页）中看到的那样，Capybara 提供了显式的否定方法，例如 `has_no_css?()`。你应该始终使用否定方法，而不是类似 `!has_css?` 的东西。[^5] 其原因是 Capybara 的等待行为。假设你正在测试 Ajax 调用从页面中移除一个 DOM 元素。当调用否定方法 `has_no_css?()` 且 Ajax 方法尚未返回时，元素可能仍然存在，但否定方法知道要等待并再次检查元素的移除。如果你错误地使用正方法 `has_css?()`，该方法会看到相关元素存在并立即停止等待，因为正

5. 在 RSpec 中，你应该避免使用 `should_not have_css`。





方法的使命是等待某事出现。然后感叹号运算符会导致整个断言失败。教训是 Capybara 提供否定方法是有原因的，你应该使用它们。

使用 Rails 作为驱动时还有一个小陷阱：Capybara 不喜欢仅带有哈希 href 的锚标签，例如 <a href=#>，因此你需要在 Rails 代码中避免这种情况。

### 14.6 为什么使用啮齿类动物？

从某种意义上说，很难提供 Webrat 和 Capybara 的独立示例，因为这两个工具大多是在 Cucumber 测试中使用的。不过，配合核心 Rails 工具使用时，它们可以让 Rails 集成测试表现得更像验收测试。如果出于实际或审美原因 Cucumber 不是一个选项，添加这两个库中的任何一个都能让你获得一些验收测试的好处。

目前，我倾向于用 Capybara 开始新项目，但目前两者之间的差异不足以让我有必要转换已有的 Webrat 代码。当然，等你读到这本书时，这些工具可能已经合并了，如果那样，你肯定应该使用留下来的那个。

在了解了核心 Rails 为验收测试和集成测试提供的功能后，是时候转向一个专门为验收测试设计的库了，即 Cucumber。

## 使用 Cucumber 进行验收测试

Cucumber 是一种用于用普通语言编写验收测试的工具（我差点说用纯英语，但这太局限了——Cucumber 支持多种不同的语言，包括 LOLCat）。它可以是一种简单明了地进行验收测试的好方法，尤其是当你希望非技术客户批准你的验收测试时。另一方面，Cucumber 也可能是一种诱人的空转方式，让你感觉自己在取得进展。这里有一个最佳平衡点，我们将在本章中探讨它在哪里。

### 15.1 Cucumber 入门

Cucumber 作为 gem 分发。我写作时，稳定版 gem 是 0.9.2。你还需要安装 Webrat 或 Capybara 之一，Cucumber 将使用它来定义常见的 Web 浏览器模拟任务（参见第 14 章，使用 Webrat 和 Capybara 编写更好的集成测试，第 224 页）。Rails 3。Cucumber 既有核心 gem，也有用于 Rails 特定部分的独立 gem。

如果你使用 Rails 3 和 Bundler，Cucumber gem 应该这样放在你的 Gemfile 中——如果你愿意，可以用 Webrat 替换 Capybara。cucumber-rails gem 会自动引入核心 cucumber gem。

```ruby
group :test do
  gem 'capybara',
  gem 'database_cleaner',
  gem 'cucumber-rails'
end
```

在 Rails 2.3.x 中，Cucumber gem 可以在你的 environment.rb 文件或 test.rb 特定的环境文件中指定。然后运行 rake gems:install 和 rake gems:unpack:dependencies 将 Cucumber 放入 vendor/gems 目录。

无论哪种情况，都要预料到 Cucumber 会引入许多其他 gem 依赖项。Cucumber 的 GitHub wiki 页面 http://wiki.github.com/aslakhellesoy/cucumber 是完整文档和项目状态的最佳来源。

要开始在 Rails 测试中使用 Cucumber，你需要生成一些文件。从应用程序的根目录运行以下命令。在 Rails 2.3.x 中，命令如下所示：

```
$ script/generate cucumber --testunit --capybara
      create  config/cucumber.yml
      create  config/environments/cucumber.rb
      create  script/cucumber
      exists  features/step_definitions
      create  features/step_definitions/web_steps.rb
      exists  features/support
      create  features/support/paths.rb
      create  features/support/env.rb
      exists  lib/tasks
      create  lib/tasks/cucumber.rake
```

在 Rails 3 中，第一个命令如下：

```
script/rails generate cucumber:install --testunit --capybara
```

cucumber 单词后面的选项允许 Cucumber 根据你使用的其他工具生成支持文件。我决定使用 Huddle 代码的 Test::Unit 版本，并且也选择了 Capybara。毫不奇怪，其他受支持的选项是 --rspec 和 --webrat。然而，工具的选择不应总体上影响 Cucumber 的体验。（不过，Capybara 通过 Cucumber 测试 JavaScript 动作的能力更强。）

生成器会创建一个 features 目录，用于存放你的实际 Cucumber 功能，以及两个子目录。其中一个子目录包含一些设置代码；另一个子目录是你放置 Cucumber 步骤定义的地方，我们稍后会详细了解。你还会得到一个 Rake 文件和一个 cucumber 脚本，它允许你从命令行运行 Cucumber 功能，并且可以用于只运行一个 Cucumber 功能文件，等等。如果你查看 database.yml 文件，你会发现它已被添加了一个 Cucumber 环境条目，这至少在理论上使得可以同时运行 Cucumber 功能和其他测试，而不会让两个测试互相干扰。默认情况下，Cucumber 功能在“test”环境中运行，但你可以通过编辑 features/support/env.rb 文件中默认值为 `ENV['RAILS_ENV'] ||= 'test'` 的行来更改这一点。[^1] cucumber.yml 文件包含一些暂时无需关心的设置设置。

### 15.2 编写 Cucumber 功能

Cucumber 允许你以轻度结构化的自然语言格式为新功能编写验收测试，然后将这些测试转换为可执行的 Ruby 代码以评估正确性。我们稍后会详细讨论这可能如何影响你的工作流程。首先，让我们看一个示例。

目前，Huddle 应用程序没有多少用户界面。例如，无法将用户或用户的状态报告与项目关联。因此，让我们创建一个。从 Huddle 根目录运行以下命令：

```sh
$ script/rails generate cucumber:feature users_and_projects
    exist  features/step_definitions
   create  features/manage_users_and_projects.feature
   create  features/step_definitions/users_and_projects_steps.rb
      gsub  features/support/paths.rb
```

在 Rails 2.x 中，初始命令是 script/generate feature。

Cucumber 生成器会给你一个新的功能文件，用于放置实际的 Cucumber 代码[^2]，以及一个 Ruby 文件，用于放置连接 Cucumber 和实际 Rails 应用程序之间差距的步骤定义。还有一些样板代码，如果你正在尝试为基本 CRUD 功能进行验收测试，这很有用。（我们不是，所以我把它们都删除了。）步骤定义文件中也有相关的样板代码，也会被删除。

[^1]: 如果你关注 Cucumber 的开发，这里可能会让你感到有些困惑，因为 Cucumber 曾经有一段时间默认使用“cucumber” Rails 环境，但在 0.9.x 版本中已将其作为默认值移除。

[^2]: 从技术上讲，Cucumber 是整个系统。功能语言称为 Gherkin（一个反复念起来非常有趣的词）。

相反，我将描述我确实想要的功能。Cucumber 功能以标题开始：

下载 huddle3/features/manage_users_and_projects.feature

```
Feature: Add users to project
  In order to make this program even minimally useable
  Pretty much everybody on the planet
  wants to be able to add users to a project
```

这仅供人类阅读。0.7 及更高版本中 Cucumber 的唯一要求是，文件的第一行实际内容（“实际”行意味着不是注释和不是标签）必须以关键字 Feature 开头。Cucumber 的早期版本对标题没有限制。

标题之后，有一个可选的背景部分。

下载 huddle3/features/manage_users_and_projects.feature

Background:
  Given a project named "Conquer The World"
  And the following users

| login | email | password | password_confirmation |
| --- | --- | --- | --- |
| alpha | alpha@example.com | alpha1 | alpha1 |
| beta | beta@example.com | beta12 | beta12 |

Background 行与 In order to 行左对齐缩进，意味着它从左边距缩进了两个空格。背景中的语句进一步缩进两个空格——Cucumber 使用缩进来推断结构，类似于 Python 或 YAML。Background 语句类似于启动块，在每个场景运行之前被求值。我们稍后将逐步介绍背景中语句的详细信息。

Cucumber 功能的一个单元称为场景。我定义了两个。第一个转到项目的编辑页面显示：

下载 huddle3/features/manage_users_and_projects.feature

```
Scenario: See user display on edit page
  Given that user "alpha" is a member of the project
  When I visit the edit page for the project
  Then I should see 2 checkboxes
  And the "alpha" checkbox should be checked
  And the "beta" checkbox should not be checked
```





第二个是指当编辑表单实际提交时发生的情况：

```
Download huddle3/features/manage_users_and_projects.feature
Scenario: See users in project edit
  Given I am on the edit page for "Conquer The World"
  When I check "alpha"
  And I press "Update"
  Then I am taken to the show page for "Conquer The World"
  And I should see "alpha@example.com"
  And I should not see "beta@example.com"
```

Cucumber场景具有包含三个部分的基本结构：Given表示操作的前置条件；When表示更改应用程序状态的用户操作；Then验证状态变更的结果。以And开头的行属于其最近的前置子句。不过，大部分情况下，Given、When和Then之间的区别是为了人类；Cucumber不要求步骤按特定顺序排列，Given/When/Then标题也不用于确定匹配哪个步骤定义。

显然，Background子句中的项目都应为Given。至于每个子句的其余部分，基本上是自由形式的；是步骤定义赋予了它们结构。哦——Background子句中看起来像表格的东西。猜猜看？它是一个表格，这是为Cucumber功能定义一组数据的首选方法，而不是使用fixtures或factories。

碰巧的是，现在可以使用rake cucumber命令执行此功能。但是，目前我们必须注释掉app/controllers/application_controller.rb中的before_filter :require_user_line。（我们将在第15.6节“使用Cucumber的登录和会话问题”，第251页看到如何从Cucumber处理登录。）运行功能目前还不会产生太多结果。

每个场景都会逐步运行：如果你的终端支持，结果会按成功、失败、因先前失败而跳过以及未定义进行颜色编码。以下是足以了解大意的输出：

```
$ rake cucumber
UUUUUUU--UU--U--
2 scenarios (2 undefined)
15 steps (7 skipped, 8 undefined)
0m0.022s
```

最后，你会得到一个摘要。“15 steps”是每个测试中背景部分的步骤计数：两个场景定义了11个步骤，然后两个背景步骤运行两次，总共15个步骤。之后，你会得到一些方便的样板描述，用于未定义的步骤，适合直接粘贴到步骤定义页面。

你可以使用这些代码片段为未定义的步骤实现步骤定义：

```
Given /a project named "([\w ]+)"/ do |arg1|
  pending # express the regexp above with the code you wish you had
end

Given /the following users$/ do |table|
  # table is a Cucumber::Ast::Table
  pending # express the regexp above with the code you wish you had
end
```

«许多其他未定义的步骤»

### 15.3 编写Cucumber步骤定义

需要为每个未定义的步骤创建步骤定义。Cucumber在运行时会尽最大努力为未定义的步骤创建有用的步骤定义骨架。我们可以将这些骨架直接粘贴到features/step_definitions/users_and_projects_steps.rb文件中，至少作为一个开始。

如示例所示，每个步骤定义都以定义匹配哪些步骤的正则表达式开头。当找到匹配的步骤时，会执行附加到该步骤定义的块。正则表达式中始终由括号标记的组会作为参数传递给块，这使得单个步骤定义可以匹配许多不同的步骤。由于我们希望此步骤实际创建一个项目，我们需要告诉Cucumber如何完成该创建：

```
Download huddle3/features/step_definitions/users_and_projects_steps.rb

Given /a project named "(.+?)"/ do |project_name|
  @project = Project.create!(:name => project_name)
end
```

### 运行 Cucumber

cucumber-rails gem提供了三个独立的Rake任务来运行Cucumber：rake cucumber（也称为rake cucumber:ok）是默认任务。这将运行所有未标记为@wip或“工作中”的功能。参见第15.7节*使用标签注释Cucumber功能*，第252页。

或者，你可以使用rake cucumber:wip命令仅运行正在进行中的功能，该命令运行所有标记为@wip的场景。cucumber:wip任务还具有与名为wip的Cucumber命令行选项相同的行为，即它期望所有测试都失败——否则它们就不是“工作中”了。如果标记为wip的场景超过三个，cucumber:wip任务也会失败，尽管你可以通过编辑config/cucumber.yml文件中的默认选项来更改此参数。

你可以使用rake cucumber:all任务同时运行正在进行中和未进行中的任务，该任务将运行所有场景。或者，你可以运行rake cucumber:rerun，首次调用时将运行整个套件并记录哪些场景失败。如果有已知的失败场景，后续的rake cucumber:rerun运行将自动限于失败场景，直到它们通过。

你也可以直接使用cucumber命令行脚本以获取更多选项，包括指定要运行的标记场景的功能。有关此内容的更多信息在第15.7节*使用标签注释Cucumber功能*，第252页。可以通过更改存储在config/cucumber.yml文件中的参数来调整Rake任务的进一步行为。

此步骤定义匹配步骤`Given` a project named '征服世界'。正则表达式组表示法导致“征服世界”作为参数传递给块，最终成为添加到数据库的新项目的名称。将该项目分配给@project允许从其他步骤访问该项目，尽管你需要小心处理实例变量。创建太多实例变量会使步骤更加相互依赖，因此在多个场景中重用步骤会更具挑战性。

使用Cucumber时，我喜欢一步一步来。定义步骤，然后添加使步骤通过所需的任何常规测试和代码。（至少，这是本周我使用Cucumber的工作方式。它非常灵活，我的工作流会变化。）换句话说，Cucumber场景中失败的行会以与失败的Rails测试触发应用程序代码相同的方式触发常规Rails测试。有时这意味着回到Cucumber并对场景进行一些更改，尤其是在设置可用数据时。

此步骤已通过。让我们继续。下一步是`And` the following users。步骤定义如下：

下载`huddle3/features/step_definitions/users_and_projects_steps.rb`

```ruby
Given /^the following users$/ do |user_data|
  User.create!(user_data.hashes)
end
```

从最明显的一点开始，尽管该步骤实际上是在场景中用*And*引入的，因为它实际上是`Given`子句的一部分，但我们使用`Given`步骤定义来描述它。

此定义的主体展示了如何使用表格数据。数据作为自定义Cucumber对象传入；在对象上调用`hashes()`会将对象转换为哈希数组，键对应表格的第一行，值依次对应每个剩余行。使用功能中编写的表格，这意味着将创建两个用户，登录名为*alpha*和*beta*。此步骤也已通过。

继续进入实际场景，我们再添加一个给定条件：`Given`用户*alpha*是项目的成员。这是另一个相对容易的步骤，无需太多额外工作即可通过：

下载`huddle3/features/step_definitions/users_and_projects_steps.rb`

```ruby
Given /^that user '(.*)' is a member of the project$/ do |login|
  User.find_by_login(login).projects << @project
end
```





要使此功能正常工作，我们需要在 Project 和 User 中都添加 has_and_belongs_to_many() 行。在 app/models/project.rb 中，执行以下操作：

```ruby
class Project < ActiveRecord::Base

  has_many :status_reports
  has_and_belongs_to_many :users
```

在 app/models/user.rb 中，执行以下操作：

```ruby
class User < ActiveRecord::Base

  has_and_belongs_to_many :projects
```

好了，在进入难点之前，我们还有一个可以通过的测试：

Download huddle/features/step_definitions/users_and_projects_steps.rb

```ruby
When /^I visit the edit page for the projects\/
  visit("/projects/#{project.id}/edit")
end
```

在这里，我使用的是由 Capybara 提供的 visit() 方法，用于模拟浏览器对给定 URL 的调用。你可以在第 14 章《使用 Webrat 和 Capybara 编写更好的集成测试》的第 224 页阅读更多关于 Capybara 的内容；目前，我们只需要知道 Cucumber 允许我们调用 Capybara 函数来模拟用户操作。此步骤原样即可通过。

如果你对 Cucumber 的整体出色程度持怀疑态度，此刻你可能会想：“所有这些蠢事有什么意义？”到目前为止，我们写了一些听起来正式的自然语言内容和一些 Ruby 代码，这些代码仅仅是为了确认我们已经知道的关于应用程序的事情，代价大约是一页代码。

诚然，到目前为止——但这在某种程度上是副作用，因为我们正在为一个已存在的应用程序添加 Cucumber 测试。就像为现有的旧版应用程序添加测试会有一定成本一样，为现有的非 Cucumber 程序添加第一批 Cucumber 测试也会有一定成本。本质上，我们正在偿还 Huddle 因没有验收测试而积累的部分技术债务。然而，向现有程序添加 Cucumber 测试比添加单元测试更容易——因为 Cucumber 仅在用户输入和输出级别工作，应用程序代码中任何疯狂或混乱的代码结构实际上都不会影响它。

至于最终的好处，请稍等片刻。我会在我们完成成功场景后论证这一点。

### 15.4 使步骤定义通过

我们将一起编写接下来的三个步骤定义，然后使它们全部通过。要编写的第一个步骤定义是针对步骤“Then I should see 2 checkboxes”的。该步骤的定义使用 Capybara 的 page.has_css?() 方法在 HTML 中查找复选框，就我们的目的而言，这实际上等同于 assert_select()：

Download huddle/features/step_definitions/users_and_projects_steps.rb

```ruby
Then /^I should see (.+) checkboxes$/ do |checkbox_count|
  page.has_css?("input[type = checkbox][id ~= 'user']",
    :count => checkbox_count.to_i)
end
```

要编写的下一个步骤定义是针对步骤“Then the "alpha" checkbox should be checked”的。碰巧的是，此步骤已由 Cucumber 作为 web_steps.rb 文件的一部分定义：

Download huddle/features/step_definitions/web_steps.rb

```ruby
Then /^the "([^"]*)" checkbox should be checked$/ do |label, selector|
  with_scope(selector) do
    field_checked = find_field(label)['checked']
    if field_checked.respond_to? :should
      field_checked.should be_true
    else
      assert field_checked
    end
  end
end
```

接下来是步骤“Then the "beta" checkbox should not be checked”。该步骤也由 Cucumber 定义。

Download huddle/features/step_definitions/web_steps.rb

```ruby
Then /^the "([^"]*)" checkbox should not be checked$/ do |label, selector|
  with_scope(selector) do
    field_checked = find_field(label)['checked']
    if field_checked.respond_to? :should
      field_checked.should be_false
    else
      assert !field_checked
    end
  end
end
```

这两个步骤的定义方式相似，都使用 Capybara 在 DOM 中查找所需的复选框，然后使用 RSpec 匹配器或 Test::Unit 断言来验证复选框是否被选中。

### Cucumber 是否取代测试？

Rails 测试人员之间一直存在持续的争论，即 Cucumber 最好是作为你已经编写的 TDD/BDD 测试的补充使用，还是应该用 Cucumber 来替换其中一些测试，特别是控制器和视图测试。一方认为 Cucumber 测试已经涵盖了控制器测试添加的代码。另一方认为，尽管每个测试都触及相同的代码，但测试目的不同，两者都有用。本质上，问题是编写单元测试或功能测试是否具有仅验证正确性之外的价值，因为 Cucumber 测试已经验证了这一点。Cucumber 在端到端测试和保持开发专注方面的价值，并不能替代常规 TDD 过程带来的探索、设计或代码质量优势。

Cucumber 的目标是从用户角度进行端到端测试。因此，Cucumber 不是测试程序内部（这些内部仅间接地显示给用户）的地方。模型的内部逻辑应在单元测试中进行测试。最佳实践表明，控制器不应包含太多自身逻辑，这意味着你可能不需要很多控制器测试——不是因为 Cucumber 测试替代了它们，而是因为没有太多控制器逻辑需要测试。

话虽如此，我经常发现 Cucumber 是指定视图测试的一种更简单方法，比 Test::Unit 或 RSpec 提供的视图测试设施更简单。因此，我发现自己基本上将原本会编写的视图测试转移到了 Cucumber。

关于 Cucumber 是否取代常规测试，答案是：有时。Cucumber 并未消除常规测试中 TDD 优势的需求。然而，Cucumber 可以作为一种简单方法，用于为面向用户的代码编写 TDD 测试。Cucumber 的重点绝不是纠结于是否需要额外的测试。Cucumber 的目标是编写更好的代码并将开发工作集中起来。尝试几种不同的 Cucumber 使用方式，看看哪种最适合你。

在我们场景的步骤定义完成且有两个未通过后，我们终于有了代码方向。我们需要在项目的编辑视图中添加复选框。

在编辑屏幕上添加复选框可能不需要我更改控制器代码。鉴于这是 Cucumber 章节，我感到大胆，所以让我们直接进入视图。

我将此内容插入文件 app/views/projects/edit.html.erb 的名称字段下方。我毫不幻想此视图代码能扩展到大约十个用户以上。

Download huddle/app/views/projects/edit.html.erb

```html
<h2>Users In Project</h2>
<table>
  <% User.all.each do |user| %>
    <tr>
      <td>
        <%= check_box_tag "users_in_project[]", user.id,
              user.projects.exists?(@project.id),
              :id => dom_id(user, :checkbox) %>
      </td>
      <td>
        <label for="<%= dom_id(user, :checkbox) %>">
          <%= user.login %>
        </label>
      </td>
    </tr>
  <% end %>
</table>
```

因此，对于数据库中的每个用户，我们添加一个带有复选框和用户名的表格行。label 标签在这里很重要，因为 Cucumber/Capybara 步骤正在寻找它。

此时，场景通过。太好了，我们成功了！现在让我们着手下一个。

### 15.5 编辑场景：指定路径

由于已经过了好几页才看到第二个场景，我将在此重新运行它：

Download huddle/features/manage_users_and_projects.feature

```
Scenario: See users in project edit
  Given I am on the edit page for "Conquer The World"
  When I check "alpha"
  And I press "Update"
Then I am taken to the show page for "Conquer The World"
And I see "alpha@example.com"
And I should see "beta@example.com"
```

此场景目前在 Given I am on the edit page for "Conquer The World" 处立即失败。嗯。Given I am on 是一个预先存在的 Web 步骤，但步骤的其余部分假设某些可以转换为 URL 的东西。

让我们尝试这样做：

```ruby
Given /^I am on the edit page for (.*)$/ do |project_name|
  @project = Project.find_by_name(project_name)
  visit("/projects/#{@project.id}/edit")
end
```

看起来合理，尽管与我几段前写的 When 语句非常相似。然而，问题是 Cucumber 不喜欢它：

```
Ambiguous match of "I am on the edit page for "Conquer The World"":

    features/step_definitions/web_steps.rb:18:in /^I am on (.*)$/
    features/step_definitions/users_and_projects_steps.rb:15:
        in /^I am on the edit page for (.*)$/
```

这回答了如果有一个步骤匹配两个定义，Cucumber 会怎么做的问题。

还有另一种指定路径的方法。默认 Cucumber 步骤 I am on (.*) 的定义会将正则表达式组作为参数传递给一个名为 path_to() 的方法。该方法在文件 features/support/paths.rb 中定义如下：

```ruby
def path_to(page_name)
  case page_name

  when /the home\?page/
    '/'

    # Add more mappings here.
    # Here is an example that pulls values out of the Regexp:
    #
    #   when /^(.*)'s profile page$/
    #     user_profile_path(User.find_by_login($1))

  else
    begin
      page_name =~ /the (.*) page/
      path_components = $1.split(/\s+/)
```



self.send(path_components.push('path').join('_').to_sym)
rescue Object => e
  raise "Can't find mapping from \"##{page_name}\" to a path.\n" +
    "Now, go and add a mapping in __FILE__}"
end
end

看到了那个乐意说“添加映射”的部分吗？我们在这里想做的是添加更多返回某种类 Rails URL 对象的 where 子句。所以，删除我们刚写的 Given 子句，并将以下 When 子句添加到 features/support/paths.rb 中的 path_to() 方法：

```
Download huddle/features/support/paths.rb
when /edit page for "(.*)"/
  @project = Project.find_by_name($1)
  edit_project_path(@project)
```

我想逐步讲解这个过程：

- 1. Cucumber 看到步骤 Given I am on the edit page for “Conquer The World”。
- 2. 该步骤匹配到现有的 Web 步骤 Given /I am on (.*)/。
- 3. Web 步骤将分组文本（即“Conquer The World 的编辑页面”）作为参数，传递给 path_to() 方法。
- 4. path_to() 方法匹配我们刚刚添加的正则表达式 /edit page for "(.*)"/。
- 5. 该正则表达式中的分组文本用于将该表达式转换为关联项目的 RESTful 编辑路径。$1 是 Ruby 全局变量，表示最近一次匹配的正则表达式的第一个匹配组。虽然这是一种我不常在 Ruby 代码中使用的 Perl 风格写法，但它是获取 when 子句中正则表达式匹配数据的最简便方法。

看待这种机制有两种方式。从优点来看，这是一种非常灵活的方式，允许以有意义的自然语言方式指定路径。另一方面，它有一种层层迷雾的感觉，存在大量的间接层。

此时，该步骤应该能够通过，接下来的两个步骤 When I check “alpha” 和 I press “Update” 也应该能够通过，因为它们是仅依赖于我们为第一个场景创建的表单元素存在的 Web 步骤。它们的效果是模拟用户操作：勾选复选框，并提交带有一个已选中用户的编辑表单。

### 路由支持

path_to() 方法的一个问题是，它要求你在 Cucumber 使用之前单独输入路径。这感觉像是重复。为了防止不必要的重复，Cucumber 最近在 else 子句中添加了一个代码片段，最初由 Solomon White 发布。它从文本中推断 RESTful 路由。这段代码替换了 path_to() 方法中的 else 子句：使用此片段，例如“*故事页面*”会转换为 story_path，而“*编辑用户页面*”会发送路由 edit_user_path。

第四步 Then I am taken to the show page for "Conquer The World" 需要定义。此步骤的意图是验证表单提交将用户带到预期的页面。步骤定义如下：

```
Download huddles/features/step_definitions/users_and_projects_steps.rb
Then /^I am taken to (.*)\/$/ do |path|
  assert(current_url.ends_with?(path_to(path)))
end
```

此定义依赖于 path_to() 方法中的另一个子句，与上一个非常相似：

```
Download huddles/features/support/paths.rb
when /show page for "(.*)"/
  @project = Project.find_by_name($1)
  project_path(@project)
```

该步骤定义将当前页面的 URL（将是 http://www.example.com/projects/1）与 path_to() 输出的 URL 路径（将是 projects/1）进行比较。

现在我们进入场景的核心部分。最后两个步骤 And I should see "alpha@example.com" 和 And I should not see "beta@example.com" 是在正文输出中搜索特定文本的 Web 步骤。在此例中，我们假设最终的项目展示页面将包含项目中用户的电子邮件——而不包含不在项目中的用户的电子邮件。

这里需要小心：Cucumber 测试明确不测试用户是否已实际添加到数据库中的项目。你可以编写这样的测试，但更好的做法是在控制器和模型测试层管理此事，并将 Cucumber 保持在用户交互层面。这没问题，但事实是，我们可以通过在输出中仅包含文本字符串来让 Cucumber 测试通过。或者，更阴险的是，通过仅将表单提交数据传递给视图而不保存它。

我在这里的观点并非说 Cucumber 不好——它并不好。更确切地说，Cucumber 只是你营养丰富的测试早餐的一部分。在此例中，我们将更改控制器，因此应该降级到控制器测试。将此控制器测试放入 test/functional/projects_controller_test.rb：

```
Download huddle3/test/functional/projects_controller_test.rb
test "should update with users" do
  set_current_project(:huddle)
  put :update, :id => projects(:huddle).id,
    :users_in_project => [users(:quentin).id]
  huddle = Project.find_by_name("Huddle")
  assert_equal [users(:quentin).id], huddle.user_ids
end
```

这确认了向 update 发送用户 ID 将被转换为实际项目中的用户。未传递用户的情况实际上已由现有的 update 测试处理。要通过控制器测试，以下内容应放入 app/controllers/projects_controller.rb 中的 update()：

```
Download huddle3/app/controllers/projects_controller.rb
def update
  @project = Project.find(params[:id])
  @users = begin User.find(params[:users_in_project]) rescue [] end
  @project.users = @users
  respond_to do |format|
    if @project.update_attributes(params[:project])
      flash[:notice] = 'Project was successfully updated.'
      format.html { redirect_to(@project) }
      format.xml { head :ok }
    else
      format.html { render :action => "edit" }
      format.xml { render :xml => @project.errors,
        :status => :unprocessable_entity }
    end
  end
end
```

这将通过控制器测试并将数据写入数据库。但要通过 Cucumber 测试，数据需要进入视图。请将以下内容添加到 app/views/projects/show.html.erb 文件的开头：

```erb
<h2>Users for <%= @project.name %></h2>

<table border="0" width="">
  <% @project.users.each do |user| %>
    <tr>
      <td><%= user.login %></td>
      <td><%= user.email %></td>
    </tr>
  <% end %>
</table>
```

我承认，前面的代码远非优雅设计。但 Cucumber 不在乎，并且愉快地通过了。全部绿色；功能已完成，某种意义上的完成。

### 15.6 Cucumber 中的登录和会话问题

迄今为止，我们一直略过的一个大问题是：身份验证。在实际应用程序中，我们可能需要登录才能查看和编辑项目。从控制器测试来看，模拟登录很容易——我们可以直接访问控制器和会话，因此可以将虚拟用户直接添加到虚拟会话中。

从 Cucumber 来看，我们无法访问控制器或会话，因此需要通过模拟用户操作来登录。如果我们使用 Devise，类似这样的方法是可行的：

```ruby
Given /^the user successfully logs into Huddles$/ do
  @user = User.create!(:email => "email@email.com",
    :password => "password",
    :password_confirmation => "password")
  visit "login"
  fill_in("user_email", :with => @user.email)
  fill_in("user_password", :with => "password")
  click_button("Sign In")
end
```

此步骤定义将用户作为实例变量创建，然后导航到 Devise 登录屏幕，并使用 Webrat 或 Capybara 模拟填写和提交登录表单。如果我们想要特定的用户名，只需修改步骤定义以接受参数即可。从优点来看，这在很大程度上是样板代码，可以应用于大多数项目，几乎不需要或不需要修改。

任何基于会话的功能都会有类似的问题，并且需要通过模拟用户操作来生成。同样，这表明 Cucumber 无法解决你所有的测试问题——只能解决其中一些。

### 15.7 使用标签注释 Cucumber 功能

Cucumber 测试套件，尤其是在大型网站上，往往运行缓慢。即使在解析功能文件方面最近有速度改进，端到端测试相对于单元测试仍然很慢。为了加快开发测试/代码循环，能够运行有限的 Cucumber 功能子集以便专注于实际正在开发的场景会很方便。

在 Cucumber 中，你可以使用标签将场景或功能分组。要定义标签，请在场景声明的前一行放置标签，并以 @ 符号开头：

```
@userpage
Scenario: See user display on edit page
Given that user "alpha" is a member of the project
When I visit the edit page for the project
Then I should see 2 checkboxes
```

如果要将多个标签应用于同一场景，所有标签都放在同一行，并用空格分隔。然后可以通过在 Cucumber 命令行中指定标签来使用它们。例如，要仅运行带有 @userpage 标签的场景，请使用此命令：

```
cucumber --tags @userpage
```

你可以通过在标签前加上波浪号来运行所有不带特定标签的场景：

```
cucumber --tags ~@userpage
```

如果你想让事情更复杂，可以逻辑地组合标签。如果你包含多个 --tags 选项，它们将作为逻辑与。要运行同时带有 @userpage 和 @complete 的场景，请使用此命令：

```
cucumber --tags @userpage --tags @complete
```





### 15.8 隐式与显式 Cucumber 测试

For logical or behavior, include multiple tags in the same option, separated by commas. To run @userpage or @reporting scenarios, you’d do this:

```
cucumber --tags @userpage,@reporting
```

Also, you can specify a limit to the number of scenarios that can be run with a given tag. Running Cucumber will fail if the number of tagged tests exceeds the limit:

```
cucumber --tags @userpage:3
```

This behavior is used by the default cucumber:wip task, but I’m not sure how useful it is in general.

Cucumber gives privileged status to the @wip tag, which stands for “work in progress.” The @wip tag is special because Cucumber gives you the default Rake task rake cucumber:wip, which runs only those scenarios that have @wip tags.

If you are using Capybara, then the Capybara/Cucumber combination uses the special tag @javascript to indicate a scenario that should be run using Capybara’s JavaScript driver, which is usually Selenium or Culerity. The JavaScript driver is used instead of the default headless stack. This behavior is not dependent on the command-line options; the JavaScript driver will be applied to all appropriately tagged scenarios. Naturally, you’d expect those scenarios to run more slowly.

After writing Cucumber tests for a while, issues of style and structure start to show. One of the first questions is whether to put specific details of the scenario in the Cucumber feature or in the step definition.

For example, a scenario that requires differentiating a newly created user from an experienced user could be written in any of the following ways (and others, but these are enough to make the point):

```
Given a user named "Noel Rappin" who joined the site 2 years ago
Given a pre-existing user named "Noel Rappin"
Given a pre-existing user
```

The topmost version is the most explicit; the step definition would take the data in the Cucumber step and use that directly. The bottom-most version is completely implicit; the step definition will need to create a user and creation time on its own. The middle one, obviously, is in the middle.

### Toward Cucumber Style

The key to whether you have a good or bad experience with Cucumber is how well you write the step definitions. Here are some guidelines that I've found useful:

- Let the scenario have the natural language that feels right for your context, and smooth things out in the step definition.
- Try not to include code in your feature descriptions. This includes CSS selectors.
- Where possible, keep the step definitions simple; they absolutely need to be 100 percent accurate.
- I find it better to have multiple simple steps than to have one step that performs tricky regular expression acrobatics.
- Keep the When and Then steps at the level of the user, rather than the database.
- As with other tests, verifying what isn't there is as important as verifying what is.
- Cucumber is not the place to sweat implementation details; save that for the regular tests.
- Avoid tautological tests—it's pretty easy for the indirections of the step definitions to mask an always-passing step.

There are advantages to each way. The implicit view leads to simpler, more natural-sounding Cucumber scenarios and is generally going to be easier for a nontechnical client to use. However, the step definitions are more complex and need to manage more implicit data, leading to a greater possibility of error in the step definitions. It's also less likely that you'll be able to reuse implicit definitions. An explicit Cucumber step leads to simpler step definitions, but it can be hard to distinguish the salient details of the Cucumber step. For example, a client who saw a line of code similar to the explicit line here wondered what was special about “two years ago.”

There isn't a particular right answer here; it's something to keep in mind as you write your Cucumber tests.

### 15.9 Is Cucumber Good for You?

For a long time, Cucumber and its predecessor StoryRunner were on my list of interesting projects to get around to someday, but it didn't seem tremendously practical. One of the things that made me turn the corner and start using it was the realization that a lot of my objections to Cucumber—writing extra code, the fact that the tests might not always be accurate, that kind of thing—were similar to the kinds of objections I'm always hearing about Test-Driven Development in general. That gave me pause, and I decided to make a concerted effort to try to figure out Cucumber.

It turned out that the analogy to regular TDD continued to hold as I used Cucumber. The startup costs turned out to generally be less than I feared, but the benefit of specifying end-to-end behavior of the application turned out to be high. Somewhat surprisingly, I found that my coding sessions were more focused when I used Cucumber, and I had a much better sense of what needed to be completed and what needed to be done next.

What I ended up with was a double loop, where a failing Cucumber test triggers a regular unit test and a failing unit test triggers code. It's not a perfect analogy—unit tests have design value and can cover areas of the program that are difficult to reach from Cucumber—but it's a good way to think of Cucumber's place.

If you are dealing with a client or nonprogramming customer, the value of an acceptance test that is both natural language and executable is outstanding. My only caution at the moment would be that even though there isn't much structure in Cucumber tests, there still is some. We tend to use the Given/When/Then structure for user stories even without Cucumber, but my first attempts at executing some of them in Cucumber still required some translation. For example, the story definitions tended to do too much in one scenario. Be prepared to go back and forth and rewrite your Cucumber steps a little bit over time, for clarity and as new features become apparent. Also, try to keep your step namespace clean; on large projects, finding the steps can become a problem.

Where is the sweet spot for using Cucumber? Cucumber's strengths are in its ability to easily specify and document the end-to-end behavior of your application. It makes an excellent blueprint, both in the sense of describing what needs to be done and in the sense of allowing you to plan the direction of development. It makes an excellent complement to a typical TDD/BDD process, taking a big-picture role that smaller unit tests can't really play. Where you can get in trouble with Cucumber is by trying to move it to areas where it's not really strong, such as attempting to manage model or implementation details. Keep Cucumber in its appropriate place. If you make sure you aren't forever fiddling with the details of the steps and use it to drive your regular tests the same way you use tests to drive code, Cucumber will improve your code.

## Part VI

## Testing Your Tests

## Using Rcov to Measure Test Coverage

Test coverage is the most commonly used numerical metric for evaluating the quality of tests. Coverage measures the amount of application code that is actually executed over the course of running a test suite. At the end of the day, this is usually expressed as a percentage, as in, “My project has 85 percent test coverage,” or, in other words, “85 percent of my application code is actually touched when the tests run.”

In the right circumstances, you can get into a nice little argument about how meaningful test coverage is, but most people agree on the following points:

- The absence of code coverage indicates a potential problem—a part of your code is not being tested at all. How big a problem that is depends on the context.
- The existence of code coverage, in and of itself, means very little. The coverage metric says nothing about whether the application code being executed is actually being verified at all, let alone being verified completely.
- That said, in conjunction with good testing practices, a coverage run might say something useful about your test suite and its reach. To put it another way, if you are using good TDD practices, you probably are getting good test coverage, but coverage by itself doesn’t indicate that you are using good TDD practices.





### 16.1 85% 是什么？

你有没有注意到我在本章第一段就试图把这个概念抛给你？当我提到一个项目拥有“85%”的测试覆盖率时，自然会引出后续问题：“85% 是指 85% 的什么，确切地说？”好问题。虽然代码覆盖率的概念看起来直观明了，但一旦计算机科学家们处理过后，就没有什么是简单的了。

Wikipedia 目前列出了不少于七种不同的覆盖率测量方法，从理论上有用到简直荒谬不经。但实际上，只有两种衡量方法既足够容易计算，又足够有用，值得广泛采用。行覆盖率是指你的应用程序中被测试套件执行的实际文本代码行数的百分比。另一种方法是分支覆盖率，它试图测量代码中的每个分支，并对每个分支赋予相同的权重。（剧透警告：Rcov 测量的是行覆盖率。）例如，假设你有如下方法：

```
def code_coverage_example_silly_method
  if something_good
    tell_all_my_friends
  else
    ignore_it
    run_in_circles
    scream_and_shout
    jump_up_and_down
    run_in_circles_some_more
    whine_all_day
  end
end
```

如果你只针对 something_good == true 的情况编写了测试——谁不希望这才是唯一需要测试的情况呢——那么行覆盖率估计会说你覆盖了十二行中的四行，即 33% 的覆盖率。具体来说，测试会覆盖 def 本身、if 语句、tell_all_my_friends 以及方法末尾的 end。另一方面，分支覆盖率估计会确定该方法有两个分支（if 子句和 else 子句），其中一个被覆盖，即 50% 的分支覆盖率。

理论上，分支覆盖率能提供更“真实”的覆盖率图景。在前面的方法中，else 子句中的所有六行本质上是一个单元；它们要么全部被测试，要么完全未被测试。每个分支的长度对该分支在计算代码覆盖率时的权重产生影响，这几乎毫无意义。另一方面，在实际代码中，这两种衡量方法的实际差异通常并不大，而行覆盖率要容易计算得多——简直容易上百万倍。此外，无论哪种方式，100% 就是 100%。我提出，如果你对应用中分支覆盖率和代码覆盖率的区别深感担忧，那你比代码覆盖率有更大的问题。

尽管如此，Rcov 使用行覆盖率仍会产生一些奇怪的副作用。最可能令人恼火的是单行 if 语句或后置 if 子句的爱好者，如下所示：

```
return nil if x
if x then 3 else 2 end
```

Rcov 会高兴地将整行标记为已覆盖，无论该 if 语句是否在 true 和 false 状态下都实际经过测试。再说一遍，这更多是一种烦恼，而非生死攸关的问题。我绝对不建议为了适应 Rcov 而调整你的代码风格，但这是一个值得留意的问题。

### 16.2 安装 Rcov

安装 Rcov 像生活中许多事情一样，比它应该有的复杂至少 10%。你正常下载 gem，但随后需要安装一个原生扩展，以便 Rcov 能快速运行。没有这个扩展，Rcov 基本上以地质年代的速度运行：为代码覆盖率插桩是一个缓慢的过程。

在我撰写本文时，Rcov gem 当前的活跃官方版本是由领先的 Rails 咨询公司 Relevance 维护的原始 gem 的一个分支。就 http://www.rubygems.org 而言，Relevance 版本现在是 Rcov 的规范版本。要安装该 gem，请执行以下操作：

```
$ sudo gem install rcov
```

如果你无法下载二进制文件，那么在 Rcov 作为 gem 安装后，你必须编译原生二进制文件，以便 Rcov 能足够快地运行而真正有用。非 Windows 用户需要在命令终端中导航到 Rcov gem 目录（确切目录取决于你的系统；对于原生 Mac OS X 安装，它是 /Library/Ruby/Gems/1.8/gems/rcov-[VERSION]）并运行以下命令：

```
$ sudo ruby setup.rb
```

Windows 用户不在官方支持范围内（至少截至我看到的 2010 年 2 月 28 日的注记）；不过，你应该能够通过 http://www.rubyinstaller.org 的 Windows 开发工具包安装 Rcov。请注意，Ruby 1.9.x 目前尚不支持，但正在开发中。

Windows 用户仍然可以通过从 http://eigenclass.org/static/rcov/binary-win32/rcov.so 下载二进制文件 rcov.so，并将其放置在 Ruby 扩展目录中，从 Rcov 的原始预发布版本创建二进制文件。如果你使用了标准的一键安装程序，该目录可能是 C:\Ruby\lib\ruby\site_ruby\1.8\i386-mswin32\。

此时，你可能想尝试运行 rcov --version 之类的简单命令，以确保一切安装正确。

### 16.3 Rcov 与 Rails

别担心，安装爱好者们，我们还没结束。还有一个用于将 Rcov 与 Rails 集成的独立插件。幸运的是，这个插件相当简单：

```
$ ./script/plugin install http://svn.codahale.com/rails_rcov
```

在 Test::Unit 中，这会为你提供一系列 Rake 任务；我们将在第 16.6 节“Rcov 与 RSpec 和 Cucumber”（第 267 页）中讨论 RSpec。具体来说，你定义的每个 rake:test 任务都会得到一个 rake test:rcov 和一个 rake test:clobber_rcov，例如 rake test:functionals:rcov 和 rake test:functionals:clobber_rcov。全局测试任务是 test:test:rcov。Rcov 任务使用 Rcov 运行关联的测试，生成一份 Rcov 报告。此报告放置在 Rails 应用顶层的 coverage 目录中。clobber 任务会清除该目录中的报告数据。你也可以通过将文件作为 TEST 选项包含来对特定测试文件运行覆盖率，如下所示：

```
$ rake rcov TEST=file_to_test.rb
```

有一些事情需要注意。首先，你真的不希望这些覆盖率文件出现在源代码控制中，所以请务必使用适当的忽略机制，将 coverage 目录排除在源代码控制树之外。其次，rails_rcov 插件依赖于 Rcov 的存在。这意味着你的暂存环境和生产环境要么需要安装 Rcov，要么需要移除该插件，你可以将此作为 Capistrano 部署脚本的一部分来完成。

最后，也是最重要的是，Rcov 完全忽略那些不是“真正”Ruby 的视图文件，例如 ERb 和 Haml。虽然抽象地说，我倒挺想看看我的视图覆盖率，但我不得不承认

### 不可见类陷阱

由于 Rcov 输出仅包含测试套件触及的文件，完全未被触及的文件不会显示 0% 的覆盖率——它根本不会显示。结果，你的覆盖率得分会被人为地抬高，你可能看不到这个问题。鉴于 Rails 使得让应用中的每个文件至少被测试轻微触及变得相当容易，因此很少遇到这个问题。但它确实会发生——嗯，它确实发生在我身上——所以我想提一下。

实际上，我的态度更倾向于“今天少一件需要担心的事情”。理想情况下，你会将任何复杂的逻辑放在模型或辅助方法中，这样它就可以被测试，并且可以测量测试覆盖率。

### 16.4 Rcov 输出

当你从 Rails Rake 任务之一运行 Rcov 时，你会在控制台中看到输出，同时还会得到一份完整的 HTML 输出报告。（在下一节中，我们将讨论如何调整该输出。）

控制台输出只是被触及文件的列表，会在正常的 Test::Unit 输出之后显示。以下是文本的编辑版本：

| 文件 | 行数 | 代码行数 | 覆盖率 |
| :--- | :--- | :--- | :--- |
| app/controllers/application_controller.rb | 75 | 50 | 86.0% |
| app/controllers/projects_controller.rb | 87 | 61 | 80.3% |
| app/controllers/status_reports_controller.rb | 91 | 65 | 80.0% |
| app/controllers/user_sessions_controller.rb | 25 | 20 | 60.0% |
| app/helpers/application_helper.rb | 3 | 2 | 100.0% |
| 总计 | 78429 | 41952 | 51.2% |

各列分别是文件名、文件中的总文本行数、文件中的实际代码行数（即非空行且非注释行），以及被覆盖的代码行百分比。输出的最后一行是整个项目的总和。





| 文件 | 总行数 | 代码行数 | 总覆盖率 | 代码覆盖率 |
| :--- | :--- | :--- | :--- | :--- |
| app/controllers/application_controller.rb | 75 | 58 | 96.5% | 86.4% |
| app/controllers/... | ... | ... | ... | ... |
| app/helpers/... | 2 | 2 | 100.0% | 100.0% |
| app/models/... | 14 | 7 | 38.4% | 28.5% |
| ... | ... | ... | ... | ... |
| 总计 | 74929 | 43382 | 78.4% | 55.2% |

图 16.1: Rcov 索引页面

你会注意到，尤其是如果你安装了非标准的 Ruby，默认的 Rake 任务会包含看似无数个你并不真正关心的 gem、插件和库文件，这些文件也被计入总数，使得报告不如它可能的那样有用。下一节将讨论如何从报告中剔除这些行，使其更具意义。

在 coverage 目录中，Rcov 已为你的覆盖率报告创建了一个完整的目录。如果你打开该目录中的 index.html 文件，你会看到类似图 16.1 的内容——我已将其过滤到 app 目录，以使输出更具意义。根据你的设置，你可能需要将自己限制在仅运行一个 Rcov 测试，例如 rake test:units:rcov，以便生成有意义的索引文件。

在页面顶部，你会看到下拉菜单，它们根据顶级目录或覆盖率阈值对代码进行一些 JavaScript 过滤，仅显示低于指定值的文件。这两个过滤器都是 Relevance Rcov 中的新增功能，非常受欢迎。这里的列与控制台输出相同，但增加了 Total Coverage，即覆盖的行百分比，同时计算代码和非代码文本行。

覆盖注释、空行或其他不可执行行是什么意思？Rcov 声称通过将未执行的行附加到最近的行来推断其覆盖率，因此如果关联的块或 if 语句被覆盖，end 就被视为已执行，而注释通常附加到注释后的第一个可执行代码行。在实践中，最后一列中的代码百分比将是最有用的。

点击任何文件名都会转到该文件的单独报告，如图 16.2 所示。

![](img/b5d1ad26fb7b499c4df4d2a46566437c_263_0.png)

图 16.2: Rcov 文件页面

默认情况下，单独报告使用各种深浅的绿色表示已覆盖的代码（Rcov 推断的不可执行行使用不同的绿色），并使用各种深浅的红色表示未覆盖的行——这些是可能需要更多测试的行。

### 16.5 命令行 Rcov

你可以直接从命令行运行 Rcov，无需 Rake。作为比较，默认 Rake Rcov 任务生成的系统命令如下：

```
$ rcov -o "/Users/noel/Projects/tasker/coverage/test" -T
---
"rubygems",.rcov" --rails -I"lib:test"
"Library/Ruby/Gems/1.8/gems/rake-0.8.7/lib/rake/rake_test_loader.rb"
test_file_1.rb test_file_2.rb
```

该命令全部在一行上，选项后面跟着实际文件列表。虽然通常执行的文件是测试文件，但它们可以是任何 Ruby 脚本。

重要提示：Rcov 的任何命令行选项都可以通过将其作为字符串包含在 RCOVOPTS 命令行变量中来传递给 Rake 任务，如下所示：

```
$ rake rcov RCOVOPTS="--only-uncovered --sort coverage"
```

以下是最有用的 Rcov 命令行选项简介。在下一节中，我将向你展示如何编写自己的 Rake 任务，使 Rcov 报告更有用。与大多数 Unix 命令行实用程序一样，这些选项中的许多都有单横线简写和双横线全名。这不是一个完整的列表。

### --aggregate FILE
将当前数据与关联 Rcov 数据文件中之前运行的现有数据进行聚合。

### --annotate -a
生成带注释的源代码。

### --comments
将所有注释标记为已覆盖（默认情况相反，即 --no-comments）。

### --exclude PATTERNS -x
不为与逗号分隔的正则表达式模式列表匹配的文件生成覆盖率信息。

### --html
生成 HTML 输出。其相反选项是 --no-html。

### --include DIR:-I DIR:DIR
要包含在加载路径中的路径的冒号分隔列表。

### --include-file PATTERNS -i PATTERNS
仅为与给定的逗号分隔正则表达式模式集匹配的文件生成覆盖率信息。--exclude 的反向选项。

### --no-color -n
生成对色盲安全的输出。

### --only-uncovered
阈值 100 的同义词。

### --output DIR -o DIR
保存 HTML 输出报告的目录。

### --rails
等同于 -x config/environment/vendor/。

### --save FILE
将原始覆盖率信息保存到文件。与 --text-coverage-diff 一起使用。

### --sort OPTION
按选项对输出中的文件进行排序。选项可以是 name、loc 或 coverage。

### --sort-reverse
反转已排序文件的列表。

### --spec-only
仅计算从 RSpec spec 中覆盖的代码。在正常的 RSpec 用法中，这是多余的。

### --text-coverage-diff FILE -D FILE
将此次覆盖率运行与使用 --save 保存的之前运行进行比较。

### --test-unit-only
仅计算从 Test::Unit 测试中覆盖的代码。在正常的 Rails 用法中，这是多余的。

### --text-report -T
将详细报告放在标准输出中（默认）。

### --text-summary -t
将摘要放在标准输出中。

### --threshold VALUE
仅输出覆盖率低于该值的文件的数据，例如 --threshold 95。

### --xrefs
生成交叉引用报告，显示方法从哪里被调用。

如果你需要将选项传递给 Rcov 运行的程序，而不仅仅是 Rcov 本身，你可以将这些选项放在输出中的双横线后面，如下所示：

```
$ rcov --only-uncovered script.rb -- --opt-to-script
```

### 16.6 Rcov 与 RSpec 和 Cucumber

RSpec 和 Cucumber 使用类似的机制与 Rcov 集成。在这两种情况下，运行 Cucumber 功能集覆盖率的推荐方法是在工具创建的 Rake 文件中创建一个新的 Cucumber Rake 任务。对于 RSpec，那是 lib/tasks/rspec.rake；对于 Cucumber，它是 lib/tasks/cucumber.rake。在 RSpec 1.3.x 和 2.x 中，spec:rcov 任务是预定义的，但你可以向任何自定义 RSpec Rake 任务添加 Rcov 支持。关键是在你创建的任务中将任务变量 rcov 设置为 true。对于 RSpec，你会得到类似这样的内容：

```
RSpec::Core::RakeTask.new(:rcov => "db:test:prepare") do |t|
  t.pattern = "./spec/**/*_spec.rb"
  t.rcov = true
end
```

在 Cucumber 中，任务如下所示，它使用默认 Cucumber rake:ok 任务中的其他选项：

```
Cucumber::Rake::Task.new(:coverage => 'db:test:prepare') do |t|
  t.binary = vendored_cucumber_bin
  t.fork = true
  t.rcov = true
  t.rcov_opts = %w(--rails --exclude \/Library\/Ruby\/)
end
```

rcov_opts 变量在 RSpec 和 Cucumber 中都适用，它接受将发送到 Rcov 的命令行选项。这些选项应放在一个数组中。如果未设置选项，Cucumber 的默认值是 %w(--rails --exclude osx/objc/gems/)。据我所知，RSpec 没有默认值。

如果这些选项对你有效，你可以使用类似 t.rcov_opts << %w(aggregate data/coverage.data) 的内容将其追加到列表中。在 RSpec 1.3.x 中，Rcov 选项可以放在 spec/rcov.opts 中，每行一个选项，类似于 spec.opts 的工作方式。

### 16.7 Rcov 技巧

就我个人而言，我发现默认的 Rcov 任务有些不灵活且令人恼火，这就是我编写自己的任务的原因。主要目的是提供两种不同的测试覆盖率视图：第一种仅针对模型和助手代码运行模型和助手测试；第二种将该报告与针对整个 app 目录的控制器测试结果聚合。我还希望对输出有更好的控制。

这部分中较简单的只是一个用于删除上一轮数据的 Rake 任务，可通过 rake test:coverage:clean 调用。我希望你基本熟悉编写 Rake 任务，因为解释 Rake 的所有内容远超本文范围。（有关完整的 Rake 文档，请参见 http://rake.rubyforge.org；或参阅 Jason Seifer 的优秀教程 http://jsonose.com/2010/04/06/rake-tutorial。）

```
namespace :test do
  namespace :coverage do
    desc "Delete aggregate coverage data."
    task :clean do
      rm_rf "tmp/functional"
      rm_rf "tmp/unit"
      rm_f "tmp/coverage.data"
    end
  end
end
```

做完这些后，是时候定义实际的 rake test:coverage 任务了。我在这里所做的是定义一个依赖于清理任务的空任务，然后定义两个任务，每个覆盖率运行一个。这些任务中的每一个都被动态设置为主 rake test:coverage 任务的前置任务。这里很大程度上得益于 Rcov 定义的 Rcov::RcovTask 类。以下是代码（这不是编写此任务的唯一方法，甚至不一定是最佳方法）：

```
namespace :test
  task :coverage => "test:coverage:clean"
  %(unit functional).each do |target|
    namespace :coverage do
      Rcov::RcovTask.new("cov_#{target}") do |t|
        t.libs << "test"
        t.test_files = FileList("test/#{target}//**/*_test.rb")
        t.verbose = true
        t.rcov_opts << '--rails --aggregate data/coverage.data'
        t.rcov_opts << '--exclude app/controllers/' if target == "unit"
        t.rcov_opts << '--exclude db/'
        t.rcov_opts << '--exclude lib/authenticated'
        t.rcov_opts << '--exclude vendor/plugins'
        t.rcov_opts << '--exclude /library/Ruby/'
        t.output_dir = "data/#{target}"
      end
    end
  end
  task :coverage => "test:coverage:cov_#{target}"
end
```

Rcov::RcovTask.new() 方法接受一个初始化块；在该块中，我们设置想要的任务选项。该类定义



一些有用的属性。仅就此示例而言，你可以看到 libs，它包含要添加到加载路径的目录；test_files，它获取要运行的测试文件列表；verbose，它指定输出详细程度；output_dir，它是 Rcov 写入的目录；然后 rcov_opts，它获取你想要的任何其他参数。

请注意，这两个任务仅在其测试目录以及单元测试任务排除了控制器目录这一点上有所不同。正在使用的 Rcov 选项包括 --aggregate 选项，它允许将单元测试的数据合并到控制器运行中，以便在第二次运行时创建综合覆盖率报告。

这是我用来衡量项目覆盖率的方法。根据喜好调整，并在你自己的项目中尝试一下。

### 16.8 覆盖率多少才足够？

代码覆盖率有多有价值？无与伦比的 Jay Fields——他关于测试的知识可能比我所知道的还要多——将代码覆盖率比作金钱：拥有大量覆盖率并不一定意味着你会快乐，但没有覆盖率则几乎肯定糟糕透顶。

Rails 项目运行在 100% 覆盖率并不难，但为了凑出神奇的 100 这个数字而拥有覆盖率，与作为实际测试驱动开发项目的结果（加上一些偶尔的角落填充）而拥有覆盖率，是两回事。神奇的数字本身可能毫无用处；然而，经历这个过程非常有价值。

如果你正确地执行这个过程，你的覆盖率应该会作为自然副作用达到 100% 或非常接近。如果你发现自己事后编写大量测试只是为了把数字提上去，那暗示你可以改进你的 TDD 流程。

### 超越覆盖率：什么是好的测试？

Ruby 和 Rails 社区的一大优点在于，他们在多大程度上接受了测试驱动设计是开发软件的好流程这一理念。这是一项巨大的成就，也是 Rails 社区与我参与过的其他编程群体之间真正的区别。我们在这本书中花了大量时间讨论 Ruby on Rails 测试的机制、工具如何工作、如何让它们运行起来，以及如何管理基本的 TDD 流程。换句话说，我们一直在谈论测试的工艺。现在，我想谈谈测试的艺术：什么是好的测试，如何平衡测试优先级，如何排除故障，以及在下一章中，当你已经有一堆糟糕代码时如何进行测试。

我希望看到 Ruby 社区关于测试的讨论向前迈出一步，即如何提高你编写的测试的质量。我看到社区中有两种关于测试的辩论模式，两者有时都很有趣，但都不是我此刻想要进行的讨论。

- TDD/BDD 命名辩论。我测试已经测试了很长时间，以至于我仍然需要提醒自己不要称其为测试优先编程。所以，当我提到 TDD，却只得到一个白眼和“你是不是指 BDD？”的回应时，我没有多少耐心。我们大家可能都有比争论拼字游戏方块更好的事情要做。

- 你永远不应该使用的工具。过去几个月里有很多帖子——有些有见解，有些不然——围绕“为什么你应该[永远/始终]使用 Cucumber”这一主题展开。工具选择是一个有用的讨论，但 Rails 中几乎所有流行的工具都可以有效地使用，因此这场辩论不一定能提供关于如何测试好的指导。

在这两场讨论背后潜伏着一场更根本的辩论：关于什么能使测试或一组测试在应用程序的生命周期内有效且有用的辩论。迄今为止，真正被普遍接受的测试质量客观指标只有一个——覆盖率。然而，正如我们在第 16 章“使用 Rcov 测量测试覆盖率”（第 258 页）中所见，覆盖率是衡量测试质量的有缺陷的指标。

就本次讨论而言，我们将使用一个更主观的指标：好的测试从长远来看能节省时间和精力，而糟糕的测试会浪费时间和精力。基于我自己的测试经验，我关注了五种倾向于使测试按此指标成功的特质。另一方面，这些特质的缺失通常是一个迹象，表明该测试未来可能会成为问题。

### 17.1 高度成功测试的五个习惯

关于自动化测试的风格和结构，我能给出的最好、也是最一般的建议是：记住你的测试也是代码。另外，记住你的测试是没有测试的代码。你的代码由你的测试验证，但你的测试没有任何东西来验证。因此，让你的测试尽可能清晰和易于管理，是保持测试诚实并让它们持续下去的唯一方法。

1. 话虽如此，在实践中，我为了可读性稍微更愿意允许测试中的重复。但也仅限于稍微。

成功的测试具有以下五个特性：

- *独立性*
- *可重复性*
- *清晰性*
- *简洁性*
- *健壮性*

#### 独立性

如果测试不依赖任何外部测试或数据来运行，则该测试是*独立*的。独立的测试套件无论测试运行的顺序如何都会给出相同的结果，并且倾向于将测试失败的范围仅限于那些覆盖有缺陷方法的测试。相比之下，对于一个高度依赖的测试套件，应用程序某一部分的更改可能会在整个测试中触发失败。你的测试不独立的一个明显迹象是，如果测试失败仅在以特定顺序运行测试套件时发生——在完全独立的测试中，运行顺序不应该重要。

测试套件本身中独立性的最大障碍是使用*全局数据*。如果应用程序设计不佳，可能很难甚至不可能使测试彼此完全独立，但那目前并非我们需要关注的问题。Rails fixtures 不是 Rails 测试套件中全局数据的唯一可能原因，但它们是一个非常常见的原因。在 Rails 环境中稍微少见的是，在设置中使用工具或第三方库却不将其拆除。例如，FlexMock 模拟对象工具需要在测试之间显式拆除，Timecop 时间冻结 gem 也是如此。

除了使用 fixtures 之外，大多数 Rails 开发者都知道要避免全局数据，不仅仅是在测试套件中，原因也是一样的——代码具有奇怪且难以追踪的依赖关系。工厂工具优于 fixtures 的一个原因是，它们产生的测试具有更好的独立性。

#### 可重复性

如果多次运行同一测试会给出相同的结果，则该测试是*可重复*的。也就是说，如果多次运行同一测试会给出相同的结果，则该测试是可重复的。² 缺乏可重复性的测试套件的标志是间歇性测试失败。

可重复性问题的两个经典原因是时间和日期测试以及随机数。在这两种情况下，问题在于你的测试数据从一个测试变化到另一个测试。日期和时间有一个讨厌的习惯，就是不断变大，而随机数据则倾向于固执地坚持是随机的。

2. 抱歉，忍不住了。如果这能让你感到些许安慰，当我作为实际演讲的一部分讲这个笑话时，它也没有引起笑声。

#### 清晰性

如果测试的目的一目了然，则该测试是清晰的。测试中的清晰性有两个组成部分。第一个是适用于文本和任何代码的标准可读性。第二种是描述测试如何融入更大的测试套件的清晰性。每个测试都应该有其要点，这意味着它应该测试与其他测试不同的东西，并且该目的应该从阅读测试中容易辨别出来。

Fixtures 是一个特定于测试的问题，可能导致清晰度差，具体来说，就是 fixtures 倾向于创建“魔法”结果。例如：

```
test "the sum should be 37" do
 assert_equal(37, User.all_total_points)
end
```




37是从哪里来的？嗯，如果你偷看这个假示例的用户fixture文件，你会发现，不知怎么的，该文件中所有用户的总积分加起来正好是37。测试通过了。耶？

当前讨论中最相关的两个问题是：魔法字面量37，它凭空出现；以及测试名称完全晦涩，无法说明这是针对主流用例的测试、针对某个错误条件的测试，还是仅仅因为程序员无聊觉得好玩而存在的测试。将这些问题结合起来，几个月后当User类或fixture文件的更改导致测试失败时，要修复这个测试就会变得几乎不可能。

命名显然有助于解决后一个问题。工厂工具在解决清晰度问题上也有其用武之地。由于工厂定义的默认值是预设的，测试中创建的对象定义可以仅限于实际对测试按预期行为重要的属性。在测试中显示这些属性是程序员意图的重要线索。稍微重写一下测试以提高清晰度，可能会得到如下结果：

```
test "total points should round to the nearest integer" do
  User.make(:points => 32.1)
  User.make(:points => 5.3)
  assert_equal(37, User.all_total_points)
end
```

这或许算不上诗篇，但至少，感兴趣的读者现在知道那个讨厌的37是从哪里来的，以及测试在整体架构中处于什么位置。如果出了问题，读者则更有机会修复测试。该测试也更加独立，因为它不再依赖全局fixture——因此不太容易出错。

我们将在下一节详细讨论冗长的测试，但就清晰度而言，冗长的测试往往会搅浑水，使人难以识别测试的关键部分。基本上，准则是测试也是代码，在大多数情况下，指导重构和清理代码的相同原则也适用。这尤其适用于"一个方法应该只做一件事"这一规则，在这里意味着将测试设置拆分为语义上有意义的部分，并使每个测试专注于一个特定目标。

另一方面，如果你无法编写干净的测试，请考虑可能是代码的问题，你需要进行一些重新设计。如果难以设置干净的测试，这通常表明代码内部依赖过多。

有一句古老的编程格言：由于调试比编码更复杂，如果你写出了尽可能复杂的代码，那么按定义你就不具备足够的技能来调试它。因为测试没有自己的测试且需要正确，这句格言建议你保持测试简单，以便给自己留出一些认知空间来理解它们。特别是，这条准则反对使用巧妙的技巧来减少结构相似的多个测试之间的重复。如果你发现自己开始使用元编程来为测试套件生成多个测试，那么你可能会在某个时刻发现这种复杂性起了反作用。你永远不想处于必须决定bug是在测试中还是在代码中的位置。嗯，你迟早会处于那个位置，但如果测试方面相对简单，那会是一个更容易应对的位置。

#### 简洁性

如果测试使用最少量的代码和对象来实现其目标，则该测试是简洁的。简洁和清晰有时会发生冲突，如之前的示例所示，清晰版本比原始版本多出几行。大多数时候，我认为清晰胜过简洁——我们这里不是在玩代码高尔夫。简洁性只有在使编写和维护测试套件更容易时才有用。

简洁性通常涉及编写最少量的测试或创建最少量的对象来测试一个功能。除了更清晰之外，简洁的测试运行速度也更快，当你一天要运行几十次测试套件时，这非常重要。测试套件运行缓慢会以各种方式（无论是显而易见的还是微妙的）令人头疼，而防止测试套件变慢的最佳方法之一就是不要编写慢测试。

换句话说，测试排序需要创建多少个对象？简单的排序可以用两个对象来测试，不过我经常使用三个，因为在测试中更容易看出初始输入和排序后输入之间的差异。（顺便说一句，如果你在测试排序，请务必以与最终排序不同的顺序声明项目；否则，很难从测试中触发失败。）创建更多对象是不必要的，并且会使测试编写和运行变得更慢。

从另一个角度来看简洁性问题，假设你有一个功能，用户根据某种积分计数获得不同的头衔；积分少于500的是新手，501–1000是学徒，1001–2000是熟练工，2001–5000是大师，5001及以上是超级绝地摇滚明星。你需要多少个断言来测试该功能？

在这种情况下，意见分歧是合理的。我会测试以下情况——显然这里对分开的处理略过不提，在实践中我可能会编写独立的单断言测试。另外，在实践中，我会在每个新断言后编写代码。

```
def assert_user_level(points, level)
  User.make(:points => points)
  assert_equal(level, user.level)
end
```

```
def test_user_point_level
  assert_user_level(1, "novice")
  assert_user_level(500, "apprentice")
  assert_user_level(1000, "journeyman")
  assert_user_level(2001, "guru")
  assert_user_level(5001, "super jedi rock star")
  assert_user_level(0, "novice")
  assert_user_level(nil, "novice")
  assert_user_level(500, "novice")
end
```

这总共需要为每个新级别的开始编写一个断言，再加上针对特殊情况0和nil的一个断言，以及在级别末尾编写一个断言以确保没有越界错误。总共是八个断言。考虑到这段代码可能的实现方式——作为一个使用范围的case语句——我不觉得有必要测试多个字段的结束条件，也不觉得有必要测试范围内的每个积分值。（别笑，我见过测试实际上会遍历范围内的每个整数并全部测试。不出所料，那是一个Java项目。）

#### 鲁棒性

如果测试实际按预期测试了逻辑，则该测试是鲁棒的。也就是说，当底层代码正确时测试通过，当底层代码错误时测试失败。这看起来很简单，但我们在这本书中已经见过一些未达目标的测试案例。

脆弱测试的一个常见原因是将测试断言针对可能变化的表面特性，即使底层逻辑保持不变。这方面的经典示例是视图测试，即你将断言基于页面上经常变化的实际创意文本，尽管基本逻辑保持不变。

例如：

```
test "the view should show the project section" do
  get :dashboard
  assert_select("h2", :text => "My Projects")
end
```

这看起来是一个完全有效的测试（或者，如果你使用Cucumber进行集成测试，这是一个完全有效的Cucumber步骤定义）——直到有人决定"My Projects"是个糟糕的标题，并决定改用"My Happy Fun-Time Projects"，从而破坏了你的测试。你通常更适合测试那些与表面变化略有隔离的东西，比如DOM ID。

```
test "the view should show the project section" do
  get :dashboard
  assert_select("h2#projects")
end
```

这里的基本问题不仅限于视图测试。在模型测试中，也有领域是针对表面特性进行测试可能会在面对模型的微小变化时变得脆弱（与测试在面对测试数据本身的变化时变得脆弱不同，我们已经讨论过这一点）。例如，上一节中关于新手级别的测试实际上依赖于级别边界的特定值。你可能希望用类似下面的方法使测试更加鲁棒：

```
def assert_user_level(points, level)
  User.make!(points => points)
  assert_equal level, user.level
end
```

```
def test_user_point_level
  assert_user_level(User::NOVICE_BOUND + 1, "novice")
  assert_user_level(User::APPRENTICE_BOUND + 1, "apprentice")
  # And so on...
end
```

此时你必须谨慎，因为鲁棒性的另一面不仅仅是逻辑良好时脆弱崩溃的测试，而是即使底层代码糟糕也顽固通过的测试——换句话说，是一种同义反复。之前的测试不是同义反复，但你可以看到它很容易就变成那样。

说到同义反复，模拟对象也有其特殊的鲁棒性问题。如第7章"使用模拟对象"（第101页）所讨论的，使用模拟对象很容易创建同义反复。也很容易


由于模拟对象通常会对模拟对象上将被调用的方法产生严格的预期，因此很容易创建脆弱的测试。如果在被测试的代码中添加了意外的方法调用，你可能会因为意外方法被调用而导致模拟对象失败。我改用登录过滤器，导致数百个测试失败，因为模拟用户通过登录过滤器被弹回到新功能。一种解决方法，取决于你的模拟包，是使用类似 Mocha 的 `mock_everything()` 方法，它会自动为任何意外方法调用返回 `nil` 而不触发错误：

### 17.2 故障排除

点，点，点，点，点——测试通过了，看来该去吃午饭了——点，点，点，点，F。F？F？但代码能运行。我知道它能。我认为它能。为什么我的测试会失败？

TDD 开发者生命中最令人沮丧的时刻之一，就是测试失败且原因不明，这与测试按预期失败的更常见情况截然不同。以下是一些技巧、窍门、提示和想法，帮助我们度过这段困难时期。

### 查找更改的内容

这可能是有史以来最显而易见的建议，但在面对棘手的 bug 时，值得像念咒语一样反复强调：

当之前通过的测试失败时，意味着有东西变了。

它可能在代码、系统或测试中。但它可能不是太阳黑子，也可能不是附身在你 MacBook 上的邪灵。³

查看最近的更改可以帮助你找出失败的原因。Git 的 bisect 工具可以自动完成此操作；或者你可以在首选的源代码控制查看器中查看最近的更改。如果测试曾经通过过，那么答案很可能就在那里。

这是一个非常支持频繁提交到源代码控制的好理由（尤其是使用 Git 并可以进行本地提交时），以便你的更改非常细粒度。

3. 除非你生活在查尔斯·斯特罗斯的小说中。或者正在用 Perl 编程。

请记住，对 fixture 文件的更改可能会导致到处测试失败——删除模型而不删除 fixture 文件会导致每个测试出错。另外，如果你有数据库迁移，rake 会自动将新结构加载到测试数据库，但 spec、cucumber 和 cucumber 命令默认不会这样做。

### 隔离失败

在查看少量失败测试时，只能运行那些测试会很有帮助。Autotest 在这方面非常出色，因为它会反复运行失败的测试，直到它们通过。Cucumber 的默认行为也会重新运行失败的测试。如果你有多个不在同一测试类中的失败测试，这尤其有帮助。

http://gist.github.com/101130 上的小段代码和终端片段对于快速一次运行一个类非常有帮助，这几乎就像隔离失败的测试，或者至少足够有用。取决于你的 IDE 和首选的测试框架，你可能还可以从 IDE 中运行单个测试。

隔离测试可以在你专注于少数几个测试时使测试运行得更快，也使你插入的任何诊断信息更容易解释。

以下是我从听取和阅读 Kent Beck 的内容中学到的两条宝贵建议：

- 撤销上次通过测试以来的所有最近更改，然后重新开始。如果你以非常小的增量工作，这效果最好，但它能让你摆脱“我知道我打错了什么，但我就是看不出来”的噩梦。

- 将被测方法中的所有表达式替换为字面量——如果通过了，则逐个还原表达式，直到找到罪魁祸首。

### 诊断

我不是很喜欢使用单步调试器，无论是图形界面还是命令行。我在 IDE 中时用过它们，但我从未真正使用过 Rails 命令行调试器。与拥有可以进行断言的测试相比，我发现那不是一种很好的体验。

通常，为了诊断测试中发生的情况，我要么在测试中添加额外的断言，要么让代码将信息打印到控制台或日志。如果通过断言进行诊断，我通常能够更详细地测试变量的值。

不知何故，我看到很多人使用 Ruby 的 puts() 方法将内容写入控制台——我推荐 p()，它在打印前会对对象调用 inspect()，通常会产生更有信息量的输出。作为惯例，我在 test_helper.rb 文件中放入 require pp，这允许我使用 pp() 获得格式化输出，这对于嵌套数据结构很有用。另外，y() 给出输出的 YAML 表示——对于 ActiveRecord 对象非常易读。gem awesome_print 提供了 op 方法，用于对复杂数据结构进行极易读的输出。

```
>> x = { 1 => [ 'a', 'b' ], 2 => 'c' }
=> puts x
1ab2c
```

```
>> p x
{1=>["a", "b"], 2=>"c"}
```

```
>> pp x
{1=>["a", "b"], 2=>"c"}
```

```
>> y x
---
:1:
- a
- b
:2: c
```

```
>> require 'ap'
=> true
>> ap x
{
  1 => [
    [0] "a",
    [1] "b"
  ],
  2 => "c"
}
```

我以在各处埋下打印语句而闻名——控制器、Rails 本身（常常很有教育意义）。如果我有 Autotest 将测试运行限制为单个失败测试，这一点尤其正确。只是记得在完成时移除打印语句。向测试中添加额外的断言也可以作为打印语句的替代品。

如果你需要查看日志，最常见的情况是你正在运行 Passenger 并试图从实际运行的应用中获取输出，你可以在 Rails 应用的任何地方使用 Rails.logger.error() 写入日志。你可以用其他日志级别替换 error，但何必呢？

如果你使用 Cucumber 或 Webrat/Capybara，Webrat 和 Capybara 都有 save_and_open_page() 方法，这非常有帮助。它会获取当前的 Webrat DOM（包括你使用 Webrat 表单方法所做的任何更改），将页面保存到临时文件，并在默认浏览器中打开它。生成的页面可能缺少一些图片，你也无法真正跟踪链接，但你可以看到得到了什么页面，并且在浏览器中使用 Firebug 或 WebKit Web 检查器检查源代码要容易得多，然后从 print response.body。

### 清空思路

散散步。强迫你的结对伙伴解决问题。喝杯咖啡（其实，我讨厌咖啡；喝杯无糖可乐）。小睡一会儿。所有这些清空思路的步骤确实有效。试着向别人解释问题——通常，解释问题的行为本身有助于发现你忽略的东西。

很想注释掉有问题的测试；然后你的测试套件就通过了，一切看起来都很好。这通常是个坏主意，尽管有时重大的重构确实会使测试过时。

### 17.3 从绿地项目到遗留项目

所有这些样式问题在规划和执行测试时都很有帮助。然而，像大多数测试建议一样，它们有一个共同点：将它们应用于新应用程序比应用于已经存在的一堆未经测试的代码要容易得多。在下一章中，我们将探讨尝试将 TDD 添加到长期缺乏测试的项目中所带来的特殊挑战。

### 测试遗留应用程序

有人要求你接手一个现有项目的编码工作。理论上，你只需要在运行良好的现有代码库中添加一些新功能。嗯，有一些奇怪的 bug——原始编码人员从未能追踪到的奇怪问题。另外，要添加的新功能涉及对应用程序中几乎每个模型的更改。哦，以前的编码人员没有太关注测试。这里有一个测试，那里有一个测试，但总体来说不多。实际代码比面条工厂还要多的意大利面条式代码，你不知道那些“棘手”代码片段的作用，还有...

不久以前还没有 Rails 遗留项目，但如今有很多了。因此我们遇到了一个新情况：本书迄今的所有建议都很好，但如果你不是从新应用程序开始 TDD 经验怎么办？如果你是从现有代码库开始呢？

关于使用遗留代码库，已经写了整本书。在本章中，我们将专注于让遗留代码接受测试的技术。在遗留代码库中，你还需要处理许多其他问题。让遗留系统运行起来可能是一项苦差事，并且有多种技术可以安全地向现有代码添加功能或对其进行重构。我们在这里只会讨论与测试相交的那些主题。如需更详细地了解管理遗留项目，请查看 Michael Feathers 的《Working Effectively with Legacy Code》[Fea04]。如需更多 Rails 特定建议，请参阅 Mike Gunderloy 自出版的《Rails Rescue Handbook》，可在 http://www.railsrescuebook.com 上找到。





### 18.1 接受你在更高力量面前无能为力

也就是说，前任程序员的愚蠢，真是一个了不起的资源。¹ 你不可能一夜之间把这个老旧项目的庞然大物转变为优雅、测试驱动、覆盖率近乎完整的代码奇迹。这根本不会发生。

摔碗打狗，如果能让你感觉好点，就咒骂前任程序员的名字。² 把情绪都发泄出来，然后继续前进，开始处理这个代码库。

首先只给遗留项目添加测试覆盖率是个坏主意，有两个原因。从纯粹的后勤角度来看，当你接手一个遗留项目时，通常被期望对其有所作为，而长时间躲在角落里只写测试，可能不会被新客户视为进展。显然，每种情况都不同，但很少有客户会把测试覆盖率视为“快速见效”的成果。

第二个原因是，一开始就只添加测试覆盖率行不通，这与遗留开发中常被提及的悖论有关。遗留代码本质上往往过于相互依赖，如果不进行大量重构，就很难轻松进行单元测试。然而，大量重构——尤其是编写单元测试——是将错误引入代码库的好方法，尤其是在处理你可能尚未完全理解的新代码时。这也不太可能被视为“快速见效”的成果。

行之有效的方法是以敏捷方式推进，采取可以验证的小步骤。你需要尽可能少地修改现有代码，使其达到你可以接受的状态。然后，你可以确保编写的新代码尽可能好，并且经过充分测试。

### 18.2 基础设置

第一次接触新代码库时，你的首要任务是弄清楚到底发生了什么。为此，你应该立即做三件事。接下来的三个部分定义了将遗留项目转变为可以进行稳健敏捷和 TDD 工作流程的项目的基础步骤。

1. 如果你是前任程序员，回来修复过去写的糟糕代码，这一点尤其正确。
2. 如果前任程序员是你，这一点同样尤其正确。

### 将项目置于版本控制之下

它很可能已经在版本控制之下，但谨慎点总没错。虽然开始处理新的遗留代码库不是尝试新工具花哨功能的时候，但使用 Git 或其他允许你轻松创建和操作分支的版本控制系统会让你受益匪浅。这将使你能够使用分支作为草稿本来轻松探索对代码库的更改，这些分支可以根据需要保留或丢弃。

### 让它运行起来

如果遗留项目在构建时对 Rails 社区实践了解不多（缺乏测试就是证据），那么生产环境也有些粗糙就不足为奇了。常规智慧建议，你的开发、预发布和生产环境应尽可能相似，以防止环境特定的错误。虽然这在一般情况下是正确的，但如果你的遗留项目是由某个随意古怪的服务器设置运行的，那么在你的预发布服务器上复制该设置可能很困难甚至不可能，更不用说你的开发机器了。

如果确切的生产环境不是选项，那么预发布和开发环境应尽可能通用。如果可能，请尽快推动将生产环境迁移到更不脆弱、更标准的环境。

### 让测试套件运行起来

乍一看，这可能让你觉得是完全无用的建议。如果遗留团队一直忽视测试，那里什么都没有，对吧？当然一切都会运行。

不过未必。你至少需要注意两件事。即使前任程序员完全忽视了测试，Rails 可能仍然自动生成了测试代码。你最可能遇到的问题是，初始模型创建时生成的 fixtures 已经过时。如果列被删除了或重命名，fixtures 将无法加载，你会得到大量错误。稍微不那么可能的是，为生成的脚手架生成的控制器测试与代码不同步；例如，如果后来添加了身份验证和角色，你需要在测试中匹配该身份验证。

从某种意义上说，如果前任程序员曾尝试编写测试，但因为还没读过这本书而放弃（我猜的），你的工作会更难。在这种情况下，你可能会遇到各种测试，它们可能曾经通过过，但后来被后续代码和疏忽弄坏了。你暂时必须假设代码是对的，测试是错的——这与标准 TDD 场景恰恰相反。利用这个机会了解遗留代码的工作原理，但此时不要修改代码以匹配测试。如果你想不出如何让测试通过，就注释掉或删除它，添加一个注释，等你有了更完善的测试脚手架后再回来处理。正如我们讨论过的，此时测试覆盖率不是优先事项。

### 18.3 测试驱动探索

当需要进行更改时，对遗留代码库的测试才真正开始。新项目的首要任务通常是处理前任团队留下的关键错误——这必须在保留现有行为的同时完成，且不需要对应用程序进行大规模重构。

在这种情况下，将代码置于测试之下有两个目标。你想知道错误何时被修复；这一步涉及或多或少标准的 TDD 错误修复会话，使用一个或多个隔离错误的失败测试，当错误修复后这些测试会通过。此外，你必须确认任何现有的正确行为没有被破坏。在从一开始就采用 TDD 的项目中，你已经具备这种能力，但在没有测试的遗留项目中，你需要建立这种覆盖率。

一般来说，针对现有系统的测试有两种类型：黑盒测试和白盒测试——这些术语远早于软件测试，适用于任何测试过程。黑盒测试之所以这样称呼，是因为它忽略应用程序的内部结构，只测试系统的顶级输入和返回的输出。相反，白盒测试利用对系统内部的了解，显式测试代码中的特定路径。

### 使用 Cucumber 进行黑盒测试

我们在这本书中已经见过 Rails 应用程序的黑盒测试，尽管我们没有这样称呼它。根据我们的定义，Rails 应用程序的黑盒测试仅在用户输入和系统输出（通常是 HTML）的层面上工作。这听起来很像 Cucumber 测试，对吧？或者任何类型的集成测试，但由于 Cucumber 在正常 Rails 代码之外，它非常适合与遗留代码交互。针对遗留数据库使用 Cucumber 的主要好处在于其黑盒特性。验收测试基本上像用户一样与系统交互。由于没有与代码内部结构的交互，无论代码多么混乱，都可以编写验收测试。

Cucumber 在错误场景中很有用，因为错误通常以用户的操作和响应来指定。这些操作和响应翻译成 Cucumber 相当直接，而且很容易识别是否更改了行为。此外，测试很少的代码库也缺乏书面需求并不罕见；随着你向前推进，验收测试充当基准需求。

不过，并非一切都是甜美的 Cucumber 沙拉。验收级测试对于遗留应用程序来说相对容易编写，但实用性有些有限。Cucumber 测试不会告诉你需要在应用程序的哪个位置进行更改以修复错误或添加功能。此外，Cucumber 测试运行通常较慢，所以你不希望它们成为测试武器库的唯一部分。

### 白盒测试

最终，编写真正的单元测试是无法回避的。在处理遗留应用程序时，有两种不同的用户测试很有帮助。我们稍后会讨论标准的 TDD 测试；首先，让我们来看看前一节讨论的 Cucumber 测试的单元测试等价物。这些测试用于弄清楚应用程序中实际发生了什么——如果我们已经有足够的三字母缩写了，我们可能会称这个过程为测试驱动探索。

基本过程很简单：实现的难度取决于代码有多纠缠。首先，选择要测试的方法。理想情况下，该方法应该与你计划在应用程序中进行的更改相关，尽管此过程也适用于“这里发生了什么”的探索。

让我们为这个方法编写一个我们知道会失败的测试。我们不需要深入内部。我们所做的基本上是声呐——将测试发送到代码的深处，希望收到信号。





幸运的是，即使是最不重视测试的 Rails 应用，大概也还保留着 test 目录，因此我们可以毫不费力地编写第一个测试：

```
test "calculation of sales tax" do
user = User.create(:state => :il)
order = user.orders.create
order.line_items.create(:price => 250)
order.line_items.create(:price => 300)
assert_in_delta(order.sales_tax, -300000)
end
```

这里我们有一个简单直接的测试，直到最后一行（在此插入廉价的DJ刮擦唱片音效）。我们并不真的期望销售税是 -300,000。但我们不想猜测它是多少：我们会让应用程序告诉我们。

运行测试。此时，会发生两种情况之一。³ 大多数时候，测试会报错，因为存在我们未知的某个对象依赖，某个值不符合预期，或者我们以其他方式扰乱了旧版应用程序正常运行所需的微妙平衡。我们需要想办法平滑处理。通常，我们不得不创建更多对象。在这个示例中，我们可能会显式创建 Product 对象。对象链可能会变得笨拙，但这目前没关系：目标是理解正在发生的事情。如果代码本身就很笨拙，就让测试作为亟待更改事物的纪念碑保留下来。

最终，错误消失了，应用程序输出了销售税，测试出现正常的验证失败——同样，答案很可能不是 -300,000。此时，我们将实际值插入测试并宣告胜利。我们获得了一些测试覆盖率，并更深入地了解了应用程序的各个部分如何协同工作。是时候进入下一个测试了，很可能是在其他测试用例中尝试现有方法，例如一个旨在触发错误响应的用例。

我们并不在意销售税的值是否真正正确。嗯，从商业角度来看，计算销售税很重要，所以我们确实在意；但是，从测试角度来看，我们必须假设代码是正确的，这样在开始因为所有 bug 而进行更改时，我们才有一个稳定的基础。

3. 好吧，如果算上销售税真的是 -300,000 的微小可能性，那就是三种情况。

### 我应该使用什么工具？（旧版版本）

接管旧版代码库的一个副作用是，它能澄清我们原本可能会纠结的工具决策。具体来说，如果之前的程序员使用了某个工具，并且还有任何可利用之处，就使用那个工具。我们不想在添加代码覆盖率的同时，还要在 RSpec 测试和一堆现有的 Shoulda/Test::Unit 测试之间周旋。我建议如果还没有工厂工具，就添加一个。为旧版应用编写工具很可能需要创建完整的关联对象链。设置一个工厂工具一次性创建所有关联，可以节省大量时间。

当然，这条规则也有例外。想到的两种情况是：原开发者选择的工具根本不适合支撑我们想要施加的测试压力。更常见的是，现有测试毫无用处，最好快速删除它们并重新开始，此时我们可以随意选择想要的工具。*

* Mike Gunderloy 在《Rails Rescue Handbook》中提出了一条简单的旧版测试初步分类规则：如果你五分钟内搞不清楚一个测试在做什么，就删除它。

Rails 控制台是我们在探索过程中的朋友和盟友。控制台是快速尝试这些对象交互的好方法。一旦我们在控制台中弄清楚了事情，就将命令转移到测试中，以便可以重复运行。

### 18.4 依赖移除

依赖是旧版测试中最具挑战性的问题。编写良好的 TDD 代码或许最大的美德在于，测试迫使代码的各个部分彼此尽可能独立。没有测试，旧版代码往往高度相互依赖。这使得添加测试在多个方面变得困难：测试单个方法可能需要创建多个对象；或者，如果该单元难以访问或被包裹在某个巨大的 300 行方法中，可能很难将测试限制在真正的功能单元内。不过，有方法可以让我们需要测试的代码不再相互依赖，并足够独立，以便我们能够编写必须编写的测试。

### 陌生人，保持分离

也许防止新代码依赖旧版代码的最简单方法就是我们自己将其分离。尽可能在新方法或新类中编写新代码，然后仅从现有的旧版方法中调用它们。理论上，这使我们的新代码足够轻松，可以通过 TDD 来编写。

让我们尝试一个简短的示例。考虑一个名为 Flitter 的社交网站中可能存在的、有点混乱的方法：

```
class Flit
  def process_flit
    if text =~ //
      flit.text = "testing: remove this code after 3/10/08"
    end
    if text.ends_with?("%FB%")
      send_to_facebook
    elsif user.flits_in_last_day > 423
      return
    end
    flit_server.check_for_mentions(self)
    flit_server.follow_list(user)
    user.update_attributes(:flit_count => user.flit_count + 1)
    # and so it goes...
  end
end
```

在这一团乱麻中，我们必须添加一个新功能：如果 flit 包含 @username 形式的文本，则必须通知相关用户该消息。我们可以在方法中已有的长串 if 语句里再添加一个 if 语句，但那样的话，如果不测试 process_flit() 的所有机制，就很难测试新行为，而这会牵扯到各种其他东西。（在现实中，这个方法可能有 300 行，谁知道它可能会调用 PayPal。）相反，我们在适当位置向方法中添加 check_for_dollar_sign 行，并使用常规 TDD 编写新方法。如果我们觉得大胆尝试且看起来合理，编写一个模拟测试来确认 process_flit() 调用 check_for_dollar_sign() 也是合适的。

如果我们要添加或提取大量功能，可以考虑创建自己的独立类，而不仅仅是一个方法。新类有必要的一个迹象是，它将同一组实例变量传递给多个方法。我非常喜欢代表流程并替代长而复杂方法的类。出于测试目的，将新代码移到新类可以使测试新代码更容易，因为新代码对现有应用程序的依赖更少。

### 旧版数据库、测试与你

如果我们的旧版应用与 Rails 通用标准仅有点头之交，那么数据库很可能也是一团糟。许多困扰旧版数据库的问题可能令人沮丧（例如奇怪的命名约定或对 ActiveRecord 功能的不寻常使用），但它们不影响我们测试功能的能力。

如果数据库中添加了代码中不明显的约束，我们确实需要小心。通常，这涉及超出 ActiveRecord 模型中指定的任何验证的列约束，或者 Rails 代码中未在任何地方指定的外键约束。外键约束最难处理。Rails 没有原生机制来指定外键约束，但全球数据库管理员都非常喜欢它们。

从测试角度来看，问题有两个方面。首先，业务逻辑位于 Rails 代码之外，在数据库中，难以查找、测试和更改。更糟糕的是，外键约束添加了依赖关系，要求某些对象必须一起创建。在测试环境中，这种依赖会导致神秘的 bug：数据库不允许你创建测试数据，并且需要创建一些与测试无关、只是为了让数据库满意的对象。在由不信任 ActiveRecord 的数据库驱动型开发团队创建的旧版应用程序中，这是需要密切关注的事情。

虽然这种技术帮助我们与旧版代码彻底决裂，但短期效果是让代码变得更加晦涩。用 Michael Feathers 的话来说，“在旧版代码中打破依赖时，你常常不得不暂时搁置审美感”（摘自《与旧版代码有效协作》[Fea04]）。换句话说，你知道当你在清理书桌时，会有一个中间阶段，房间里堆满了纸堆，看起来更乱了吗？还是说只有我这样？无论如何，我们现在正处于中间阶段，从原始的未分化整体，走向精心重构和组织的新版本。一次打破一个依赖来构建测试套件，会让我们稳步迈向更清洁的代码。





### 使用模拟对象移除依赖

如果你不想从 20,000 英尺高度开始验收测试，模拟对象测试是另一种在不干扰未经测试的上下文的情况下启动测试的方式。

在遗留系统环境中，使用模拟对象的优势在于，它们能够通过为被测方法中调用的任何其他方法创建模拟或存根，将单个类和方法与应用程序的其余部分隔离开来。在处理遗留应用程序时，这使我们能够暂时搁置应用程序其余部分可能存在的不稳定问题，专注于当下试图弄清楚的那个单一部分。同样，工厂对象使得按需指定数据变得容易，从而轻松隔离遗留方法。

在实践中，这与与 RSpec 相关的模拟密集型测试实践非常相似——只是代码已经存在，因此不是测试优先或行为优先。以下是我们对需要置于测试之下的遗留方法所做的操作。首先，我们采用以下遗留方法（可以假设它是某种模糊订单模型的一部分）：

```
def calculate_order_status
self.total = 0
line_items.each do |item|
if item.quantity.blank?
LineItem.delete(item.id)
next
end
if item.cost.nil? then item.cost = 0 end
if credit_card_is_valid? && item.ready_to_ship?
self.total += item.cost * item.quantity
end
end
self.to_be_paid = self.total - self.amount_paid
if self.to_be_paid == 0
self.paid_in_full = true
end
end
```

这段代码有点混乱。它在做一些本应属于 LineItem 类的事情，而且可能应该被拆分。当然，这个例子仅仅触及了编写糟糕的遗留系统可能有多么混乱的表面。⁴

4. 你真的要当心那些方法超过 300 行的控制器。

这段代码调用了许多东西，它们可能是可以通过数据设置的属性，例如 amount_paid 或 item.quantity，但它也调用了一些本身可能是复杂方法的东西，例如 credit_card_is_valid? 或 item.ready_to_ship?。

这段代码的一个可能测试会模拟这些方法，可能如下所示（假设我们使用 factory_girl 并已设置蓝图）：

```
test "calculating order status" do
  order = Factory(:order, :amount_paid => 2.50)
  order.expects(:credit_card_is_valid?).at_least_once.returns(true)
  item1 = Factory(:line_item, :quantity => 1, :cost => 3.50)
  item1.expects(:ready_to_ship?).returns(true)
  item2 = Factory(:line_item, :quantity => 2, :cost => 5)
  item2.expects(:ready_to_ship?).returns(false)
  order << item1
  order << item2
  order.calculate_order_status
  assert_equal 3.50, order.total
  assert !order.paid_in_full
end
```

第 2 行和第 3 行设置订单以及 credit_card_is_valid? 方法的模拟。第 4–9 行设置项目，实际测试动作在第 10 行进行，最后几行执行验证。在完整的测试套件中，我们会测试几组其他值的组合，因此部分模拟设置可能会被提取到可重复的方法中——要么是一个显式的设置块，要么是每个测试调用的方法。

此过程的优势在于，它允许我们在不进一步纠缠现有代码逻辑的情况下进行单元测试：credit_card_is_valid? 可能取决于订单、用户或支付系统的另外三个不同属性，而那是我们此刻不想介入的混乱局面。模拟测试让我们能够隔离逻辑问题。这种模拟对象测试风格的另一个优势是，它将测试覆盖率限制在被测方法上，使覆盖率报告更加准确。

然而，有一些问题需要注意。为复杂方法设置外部模拟可能会很耗时，我们面临与任何模拟对象测试相同的风险，即我们的测试变成了同义反复，因为它只是在重复模拟对象的输入。我们必须将模拟数据限制在外部方法和类中，以避免该问题。

### 寻找接缝点

模拟对象是处理遗留代码的一种更通用技术的特定版本，该技术涉及在代码中寻找*接缝点*并利用它们，使测试遗留功能成为可能。

接缝点是我们可以在不更改实际代码的情况下更改应用程序行为的地方。模拟对象包充当接缝点，因为在测试中添加模拟对象，会通过强制方法调用返回特定响应而不实际执行该方法来更改代码的行为。同样，被测方法的行为在测试环境中发生变化，而不会影响生产环境中的行为，也不会更改现有的开发代码。

这听起来很神奇，但基本思想很简单，Ruby 使其易于执行。本质上，将方法调用从其预期目标重定向到我们希望在测试期间运行的其他代码。模拟对象通过用返回值替换整个方法调用来做到这一点，但通用形式允许我们在方法调用之外执行任何我们想要的操作。如果我们需要模拟包通常不提供的副作用（例如诊断日志记录），我们可能会这样做。或者，我们可能希望对参数或状态进行比模拟更容易提供的更复杂的处理，例如重新创建应用程序依赖的 Web 服务的输出。5

让我们看一些我们想要测试的示例 Ruby 代码。在此示例中，flit_server 是我们系统中表示内部服务器的对象，而那些看似无害的调用实际上是指向生产环境中存在但测试环境中不存在的真实服务器的真实外部服务调用：

```
def process_flit
  # a bunch of messy stuff
  flit_server.check_for_mentions(self)
  # more messy stuff
  flit_server.follower_list(user)
  # more messy stuff
end
```

现在我们需要将 process_flit() 方法置于测试之下。测试可能如下所示：

```
test "a flit is processed correctly if it has followers" do
  user = User.create(:screen_name => "zot")
  follower = user.followers.create(:screen_name => "jennyw")
  flit = Flit.new(user, "Hello to $jennyw, How are things on earth?")
  flit.process_flit
  assert_equal(1, follower.timeline.size)
end
```

为了使此测试有效，我们需要防止原始代码中的 flit_server 对象实际调用测试环境中不存在的生产服务器。为了论证，我们假设这里无法使用普通的模拟包——可能是因为 flit_server 对象与代码的其余部分过于紧密地交织在一起。我们有两个问题需要解决。我们需要创建一个 flit_server 对象，在被调用时执行测试安全的活动，并且我们需要将该对象注入 Ruby，以便在测试下运行方法时使用该对象。

幸运的是，Ruby 在重定向代码执行方面极其灵活。6 在复杂的面向对象语言中，我们可能需要创建预期对象的新子类并覆盖相关方法。在 Ruby 中，我们也可以这样做：

```
class TestFlitServer < FlitServer
  def check_for_mentions(flit)
    # test code
  end

  def follower_list(user)
    # test code
  end
end
```

根据 FlitServer 类的细节，可能还有其他我们必须覆盖的方法，例如构造函数。

在 Ruby 中，还有几种其他方法可以做类似的事情。与其创建子类，不如创建一个用于测试的实例，并将覆盖方法添加到该实例的单例类中。

6. 当然，这正是这种灵活性让其他语言的安全意识程序员抓狂的地方。但在这里，我们是为了善而非恶而使用它。





那个类可能是这样定义的：

```
test_server = FlitServer.new
class << test_server
  def check_for_mentions(flit)
    # test code
  end
end

def follower_list(user)
  # test code
end
end
```

或者，我们可以创建一个完整的虚拟类，来覆盖被测试方法所做的调用。由于 Ruby 不会进行超出查看对象是否响应方法之外的任何类型检查，这样做完全没问题：

```
class FakeServer
  def check_for_mentions(flit)
    # test code
  end
end

def follower_list(user)
  # test code
end
end
```

现在我们需要将新对象注入到测试代码中。从某种意义上说，我们在这里所做的就是重新实现模拟对象包会做的事情。我们可以尝试在测试本身中注入，对 flit 对象做与对 flit_server 对象相同的事情。这是一个示例：

```
class TestFlit < Flit
  def flit_server
    TestFlitServer.new
  end
end
```

```
test "a flit is processed correctly if it has followers" do
  user = User.create(:screen_name => "zot")
  follower = user.followers.create(:screen_name => "jennyw")
  flit = TestFlit.new(user, "Hello to $jennyw, How are things on earth?")
  flit.process_flit
  assert_equal(1, follower.timeline.size)
end
```

在这种情况下，我们通过子类化 Flit 来模仿第一个选项。前面展示的另外两个选项在测试中也有类似的用法。

如果我们愿意允许对原始代码进行少量操作，可以使用 Ruby 的默认参数来获得一个几乎无缝的接缝点：

```
def process_flit(flit_server = nil)
  flit_server ||= self.flit_server
  # a bunch of messy stuff
  flit_server.check_for_mentions(self)
  # more messy stuff
  flit_server.follower_list(user)
  # more messy stuff
end
```

在新方法中，flit_server 的值是一个局部变量，如果未作为参数传递，则会被赋予对象实例方法的值。多亏了 Ruby 的 ||= 运算符的神奇之处，如果参数传递了一个值，则该传递的值将用于方法的其余部分。现有的遗留代码不使用此参数，照常行为，但它为我们提供了一个杠杆，可以通过将测试服务器作为参数调用 process_flit 来在测试中插入我们自己的服务器：

```
test "a flit is processed correctly if it has followers" do
  user = User.create(:screen_name => "zot")
  follower = user.followers.create(:screen_name => "jenny")
  flit = Flit.new(user, "Hello to Sjenny, How are things on earth?")
  flit.process_flit(TestFlitServer.new)
  assert_equal(1, follower.timeline.size)
end
```

虽然这种机制对原始代码略有侵入性，但你可能会发现自己经常使用这种模式，不仅用于测试代码，而且在为现有代码添加新功能时也是如此。默认参数允许新代码具有新行为，同时保持旧代码行为不变。

你所处理的每个遗留程序都会有自己的怪癖，并需要使用这些方法或其他方法的某种创造力，为代码提供自信地进行错误修复和新功能开发所需的测试覆盖率。在处理新问题时，请记住，减少依赖使测试代码更容易，使代码更清晰，并使未来的工作更加容易。

### 18.5 不要回头

在编写任何代码之前，为整个复杂的遗留应用程序编写测试几乎肯定不值得你花费时间和精力。我喜欢测试，但一次性进行如此多的覆盖率工作风险很高，尤其是当客户期望你开始处理新功能时。

你需要划清界限，向前以测试驱动的模式工作。向前工作的一个关键要素是确保每个错误修复都从编写一个失败的测试开始——无论是单元测试、功能测试还是集成测试。这是在项目上增加测试的好方法，并允许你随着时间的推移有机地构建测试覆盖率，同时对截止日期或破坏现有功能的风险相对较小。

同样，新功能必须使用 TDD 过程添加。起初，这通常需要大量使用模拟对象，但随着时间的推移，代码库和测试覆盖率都会得到改善。

如果你和我一样，一次性清理整个代码库的诱惑可能几乎无法抗拒。在这种情况下，躺下直到感觉过去，或者你离截止日期已经非常近，以至于修复一切不再是可行的选择。

尽可能一次只做一件事。在添加新功能时，不要扩展测试覆盖率。在扩展测试覆盖率时，不要试图清理代码（偶尔这将是不可避免的，但要将其降到最低）。任何一时间移动的东西越少，当事情出错时，就越容易找到罪魁祸首。

### 性能测试与性能改进

在测试中谈论“性能”通常指两项不同的任务。第一项是性能测试，即使用测试套件来自动化测试应用程序的实际性能。第二项是测试性能，即试图让测试套件本身尽可能快地运行。

Rails 提供的用于设置和评估性能测试结果的工具相对容易使用，至少与在性能测试被添加到核心 Rails 之前所需的复杂设置相比是这样。这些工具的结果可用于随时间比较应用程序性能，以及追踪性能瓶颈的确切位置。

用于提高测试套件运行速度的工具大多在测试框架之外。一般来说，测试性能有三种类型。你可以编写运行所需系统资源更少的测试，选择一个更好地利用可用 CPU 时间的备用测试运行器，或者修改环境以允许常见的测试活动更快地运行。最后一个选项主要适用于专用持续集成服务器之类的东西，除了运行测试之外几乎不做其他事情。

有效的 TDD 依赖于编写少量测试代码和编写少量应用程序代码之间的紧密循环，如此往复。隐含的假设是，你可以足够快地运行相关测试，以便在测试和代码之间来回切换。但是，随着应用程序的增长，你的测试套件运行时间会越来越长。一个缓慢的测试套件会稳定且持续地消耗你的生产力。运行套件的时间越慢，真正的 TDD 就越痛苦，运行测试套件的频率就越低。所有这些都会阻碍 TDD（以及敏捷编码的一般）所依赖的持续反馈。

加速测试套件的努力通常属于以下类别之一：

- 将测试执行集中，以便只运行与你正在编写的代码最直接相关的测试。这不完全是性能修复，但具有类似的实际效果。
- 在实际应用程序中进行性能改进。我相信这显然会加快你的测试速度，以及为什么我们不会在这本书中花太多时间在上面。
- 改进测试本身的性能，通常是通过减少设置测试所花费的时间。
- 使用更快的测试运行器。我们将在这里讨论两种：保持在后台加载并减少不断重新启动 Rails 环境需求的测试服务器，以及尝试在网络上查找未使用的处理器并用它们并行运行测试的网络服务器。

### 19.1 性能与基准测试

就像《法律与秩序》开篇旁白中的刑事司法系统一样，Rails 性能测试有两个分开但同等的部分。在基准测试中，一段代码（通常包含一个或多个页面命中）会运行多次。基准测试只是测量测试代码运行所需的时间。然后存储数据，允许你将代码的当前性能与过去的性能进行比较。基准测试套件的目的是作为第一个提示，表明某事确实导致你的代码变慢。或者，当你计划进行重大性能更改时，基准测试可以用作前后对比，作为更改有价值的证明。

在性能分析测试中，目标是剖析应用程序的特定部分，以确定代码中哪些部分正在导致性能问题。在性能分析测试中，你通常针对一小段代码：例如，单个控制器或模型调用。分析器保持



跟踪应用程序在执行过程中触及的每个独立方法所花费的时间。最后，你会得到一份相当复杂的报告，它可能能告诉你代码中哪些部分值得花时间优化。

要运行性能测试，你的项目中需要安装 `ruby-prof` gem。如果你想测试对象创建，而不仅仅是 CPU 时间，可以给 Ruby 添加一些额外的魔法，但我们稍后会讲到这一点。

```
gem "ruby-prof"
```

使用生成器在 Rails 中创建一个新的性能测试：¹

```
% rails generate performance_test huddle_performance
  invoke  test_unit
  create  test/performance/huddle_performance_test.rb
```

太棒了。命令的最后一个参数是测试的名称，完全可以任意指定。你会得到一段简短的 Rails 代码：

```
require 'test_helper'
require 'rails/performance_test_help'

class HuddlePerformanceTest < ActionDispatch::PerformanceTest
  # Replace this with your real tests.
  def test_homepage
    get '/'
  end
end
```

这看起来很像一个没有断言的集成测试，很大程度上是因为它本质上就是一个没有断言的集成测试。（类 ActionDispatch::PerformanceTest 是 ActionDispatch::IntegrationTest 的子类。）用于访问应用程序和管理会话的所有集成测试语法在性能测试中都可用。虽然严格来说，性能测试并不局限于全栈测试，你可以编写一个调用某些随机模型的测试。不过，大多数情况下，全栈指标对于基准测试最具参考价值。

那么，你的测试套件由一系列你认为重要的页面视图组成，用于整体了解应用程序的响应情况。通常，这包括主页、其他任何非常受欢迎的页面，以及可能被视为潜在问题的任何页面加载。

对于我们断断续续用作示例的 Huddle 应用，一个可能的测试套件如下所示：

```
Download huddle3/test/performance/huddle_performance_test.rb
test "projects_page" do
  get_projects_path
end
test "show a project" do
  get projects_path(:id => 1)
end
test "status_reports_page" do
  get status_reports_path
end
```

此刻我有两件非常重要的事情在暂时搪塞过去：用户登录的过程，以及在生产测试期间数据库中必须有数据的必要性。请先记住这个想法。

在你记住这个想法的同时，使用 rake test:benchmark 命令运行测试：

```
% rake test:benchmark
BrowsingTest#test_homepage (92 ms warmup)
    wall_time: 2 ms
    memory: 0.00 KB
    objects: 0
    gc_runs: 0
    gc_time: 0 ms
```

这只是输出的一部分：你会得到类中每个测试的一个列表。基准测试运行器运行每个测试四次并给出平均值。wall_time 是该测试期间实际流逝的真实时间。你机器上运行的任何其他应用程序都会影响此指标——关闭 Handbrake 视频转码可能是个好主意。

还有四个其他指标：测试期间分配的内存、测试期间分配的对象、Ruby 垃圾回收器被调用的次数，以及在 Ruby 垃圾回收器中花费的时间。目前所有这些数字都是零。不幸的是，这并不是因为我们创建了完美的内存使用应用程序，而是因为我们使用的 Ruby 版本未配备统计这些指标的工具。

要获取这些指标，你需要为 Ruby 1.8 打补丁并重新编译。完整说明可在 Rails Guides 网站上找到：http://guides.rubyonrails.org/performance_testing.html#installing-gc-patched-ruby。²

除了控制台显示外，基准测试结果还存储在一系列 CSV 文件中，这些文件位于 tmp/performance——这是一个不幸的选择，因为 CSV 文件实际上并不是临时文件。你会为性能测试套件中的每个单独测试指标得到一个文件，或者为每个单独测试方法得到五个文件（用于 gc 运行、gc 时间、内存、对象和墙钟时间）。每个文件都包含测试运行时间、应用程序名称、Rails 版本和 Ruby 版本等测量数据，如下所示：³

```
measurement,created_at,app,rails,ruby,platform
0.00452983379364010,2010-09-16T18:36:46Z,,3.0.0.beta4,ruby-1.8.7.174,
universal-darwin10.0
```

这很好的一点是，当你再次运行套件时，Rails 只会将新行追加到同一文件的末尾，这就是它们不真正是临时文件的原因。CSV 数据使绘制图表变得轻而易举，并使展示随时间变化的性能趋势变得非常容易。

当然，为了跟踪随时间的变化趋势，你需要随时间实际运行测试，这需要一些规划和远见。一种可能性是将基准测试放在持续集成服务器上，每晚左右运行一次基准测试。每日数据在检测应用程序性能何时开始慢慢变差时非常有用。（如果你非常勇敢，你不允许任何会减慢基准测试的代码提交；我认为 WebKit 曾有一段时间实行这条规则。）不过，即使在重大更改前后各运行一次基准测试，也能让你对应用程序性能正朝着正确方向发展充满信心。

修复性能问题的一个难点是，并不总是清楚应用程序的哪个部分正在造成瓶颈。这就是性能分析测试派上用场的地方。性能分析测试会跟踪执行中的代码，并标记每个方法花费的时间。如何解读这些信息，由你来决定。

运行性能分析测试很简单：只需使用 rake 命令：

```
% rake test:profile
(in /Users/noel/Dropbox/pragprog/nrtest/Book/code/huddle3)
Loaded suite /Library/Ruby/Gems/1.8/gems/rake-0.8.7/lib/rake/rake_test_loader
Started
BrowsingTest#test_homepage (97 ms warmup)
process_time: 4 ms
memory: unsupported
objects: unsupported
```

输出将继续，针对性能测试套件中的每个测试都有一个标题。请注意，性能分析测试比基准测试慢得多，慢得多——性能分析数据的记账工作会增加相当大的开销。这就是性能分析测试只运行一次套件，而不是像基准测试那样运行四次的原因之一。

性能分析测试会为每个单独的测试方法向 test/performance 中放入三个文件。其中一个以 .free.txt 结尾，旨在由名为 kcachegrind 的独立图形分析器使用。如果这个名称对你有意义，尽管去用吧——我们其余的人将继续查看人类可读的文件。

剩下两个文件中更容易解读的是扁平文本文件，它大致如下所示（仅显示文件开头，稍作编辑）：

```
Thread ID: 2148237740
Total: 0.019577
```

| %自身 | 总时间 | 自身时间 | 等待 | 子调用 | 调用次数 | 方法 |
|---|---|---|---|---|---|---|
| 3.91 | 0.00 | 0.00 | 0.00 | 0.00 | 367 | Hash#[] |
| 3.39 | 0.00 | 0.00 | 0.00 | 0.00 | 54 | Array#each |
| 1.72 | 0.00 | 0.00 | 0.00 | 0.00 | 69 | Class#new |

表格的每一行都有六列。这是一个稍微奇怪的数据集，因为它基于基本什么都不做的 Huddle 应用；在真实应用中，大多数列都会有数字。最右边的一列是 Class#method 格式的方法名。最左边的一列是程序实际在该方法中花费的执行时间百分比。通常，这是最重要的数字。接下来的四列都基于时钟时间——即实际 CPU 时间，而不是计算机在做其他事情时流逝的“墙钟时间”基准指标。

总列是该方法或从该方法调用的任何方法中花费的总时钟时间。自身列是花费的

1. Rails 应用程序确实会为你生成一个 test/performance/browsing_test.rb，尽管不清楚为什么，也不清楚初始测试与生成器创建的测试有何细微差别。

2. 说明假设你使用的是标准 MRI Ruby 解释器。如果你使用 RVM，可以将 gc-patch 作为补丁安装；有关建议，请参见 http://blog.nichinideul.com/posts/ruby-summer-of-code-wrap-up。

3. 嗯……在我写这段文字时，Rails 3.0.0 beta4 和 Ruby 1.8 补丁级别 174 都已过时；我想我需要再次更新 Huddle 代码。





0.00 0.00 0.00 0.00 1/176 ...
0.00 0.00 0.00 0.00 1/8 ...
0.00 0.00 0.00 0.00 2/18 ...
0.00 0.00 0.00 0.00 2/18 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 0/1 ...
0.94% 0.53% 0.00 0.00 0.00 0.00 1/1 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 186/1 ...
0.00 0.00 0.00 0.00 19/50 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 0/1 ...
0.91% 0.10% 0.00 0.00 0.00 0.00 3 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 24/1 ...
0.00 0.00 0.00 0.00 1/1 ...
0.91% 0.08% 0.00 0.00 0.00 0.00 2/1 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 0/1 ...
0.00 0.00 0.00 0.00 2/2 ...
0.00 0.00 0.00 0.00 1/68 ...
0.00 0.00 0.00 0.00 1/68 ...

### 图 19.1：性能测试图

仅在方法本身上花费的 CPU 时间。self 列是最左侧 %self 列百分比的基础。wait 列是什么都不做所花的时间——老实说。我不知道是什么触发了那一列，除非可能是垃圾回收。最后一个浮点列 child，是来自该方法的方法调用所花费的时间。因此，total 等于 self 加 wait 加 child。calls 列是方法被调用次数的整数计数。

另一个文件以 graph.html 结尾，基本呈现相同的信息，但细分了方法调用的来源和去向。你可以在图 19.1 中看到示例。

在每个表格行中，粗体方法名是关注的中心点。上面的方法调用粗体方法，下面的方法是被粗体方法调用的方法。列标题与平面文件相同，有少数例外。最左侧列是 total%，类似于 %self，但针对在方法及所有被调用方法中花费的总时间。你只会在每行的粗体方法上看到 total% 和 %self。对于非粗体方法，CPU 时间列仅针对与粗体方法相关的那些调用。每行中非粗体方法的调用行解释略有不同。对于调用方法，你有两个数字：来自该方法的调用次数和对粗体方法的总调用次数。对于被调用方法，思路相同，但你会看到来自粗体方法的总调用次数与程序整体中对该方法的总调用次数相对比。最后一列仅显示给调用方法，是实际对粗体方法进行方法调用的行号。如果你的系统处于已知配置中，方法名和行号都可点击，并会在文本编辑器中打开相应的文件和位置。

如何利用所有这些信息算是一门黑魔法。大部分时候，你在寻找异常值和意外情况。4 关注耗时和/或调用次数最多的方法。在寻找修复方案时，要清楚时间和调用次数的平衡，因为占用运行时间 20% 的方法的补救措施，如果该方法被调用两次与 2000 次是不同的。在前一种情况下，你寻找加速方法的方法；在后一种情况下，你寻找降低方法调用频率的方法。

4. 还有其他方式可以访问 Rails 应用的性能数据，包括日志分析器和 NewRelic 等外部监控工具。我特意在此将焦点限制在 Rails 测试套件可用的方法上。

你可能已经注意到这些示例的一个问题是，性能测试越接近复制生产环境，就越有意义。在开发环境中复制生产服务器设置很困难；如果你有资源创建适合性能测试的预发布服务器，那太好了。数据库性能对数据量和分布特别敏感，你通常可以在开发环境中获得生产数据的合理副本。5

5. 显然，如果你处于 Twitter 或 Facebook 那样的规模，这是不可能的，但大多数有性能问题的生产应用并没有达到那个规模。无论如何，你不必做到完美：任何更接近真实数据的步骤都会让性能测试更有意义。

一旦你有了合理数量的数据，问题就在于让 Rails 使用该数据库。默认情况下，Rails 在测试环境中运行性能测试，这意味着数据库与你所有其他测试共享，并在每次测试运行前被清除——这两点对性能测试都不太有用。

这给你留下了两个选择。一个是在测试运行前将生产数据加载到测试环境中。虽然你可以在测试的设置中这样做，但最好是创建一个单独的 Rake 任务或脚本来加载数据，然后根据需要调用 rake test:benchmark 或 rake test:profile 任务。在 Stack Overflow 上，一个名为 Chang 的人指出，如果你使用 SQLite3，这只需 cp db/production.sqlite3 db/test.sqlite3 即可，我认为这体现了一种务实的天才。在 MySQL 中，你可以用数据库转储文件做类似的事情，但对于较大的数据集来说会有点慢。

另一个选择是在 `database.yml` 中创建一个完整的 performance 条目，并将其指向包含你性能数据的数据库实例。然后你需要让 Rails 在 performance 环境中运行测试。这需要一些技巧，因为如果 Rails 确定环境不是 test，它会中止测试运行。

尽管如此，这仍然可以做到。6 创建 `test_helper.rb` 文件的副本，并将其命名为 `performance_test_helper.rb`。将文件的开头改为如下内容：

```
Download huddle/test/performance_test_helper.rb

ENV['RAILS_ENV'] = "test"
require File.expand_path('../../../config/environment', __FILE__)
require 'rails/test_help'
Rails.env = 'performance'
ActiveRecord::Base.establish_connection
```

文件的其余部分你可以取舍——你可能不需要常规 `test_helper.rb` 中的所有废料来支持性能测试。我们所做的是在测试环境中加载 Rails，然后切换到 performance 环境并重新连接到数据库，这会指向你在 `database.yml` 中为 performance 条目指定的数据库。这有效，但缺点是它基于 `config/environments/test.rb` 设置加载应用程序配置，因为 Rails 需要在测试环境中启动。在大多数情况下，这不应该是个问题。你还需要将所有性能测试中从 `require 'test_helper'` 改为 `require 'performance_test_helper'` 的那一行。

6. 致谢 Rails 核心贡献者 Pratik Naik，他在 Rails 2.2 时期在 http://m.onkey.org/2007/12/29/running-rails-performance-tests-on-real-data 上这样做过。此处的版本适用于 Rails 3。

### 19.2 专注测试执行

我承认，一次只能运行一个测试来“加速”你的测试套件，这很像把所有东西都推到办公桌抽屉后面是一种组织计划——暂时有点帮助，但最终你得处理这堆乱事。另一方面，纯粹假设地说，你总有一天可能会被扔进一个项目，整个测试套件需要痛苦地运行二十分钟，而能够运行有限的一组测试，就是今天完成功能与在热寂之后不久完成功能之间的区别。

Test::Unit、RSpec 和 Cucumber 都有不同的机制来允许运行小组测试。我们在其他章节中讨论过其中一些方法，但我想将它们全部汇集在一处。

在 Test::Unit 中，除了可以按类型拆分测试之外，你还有以下选项：

- 任何 Test::Unit 文件（从技术上讲，任何 require test/unit 的文件）都可以作为 Ruby 脚本单独运行，例如 ruby -Itest test/unit/my_test.rb。这允许你从 Rails 根目录运行测试。
- Rails 提供 rake test:recent 任务，它会查看最近十分钟内被修改过的任何文件，并尝试运行其关联的测试文件。
- Rails 提供 rake test:uncommitted 任务，它会查看所有未提交的文件，并尝试运行关联的测试文件。

在 RSpec 中，大部分最小测试运行支持来自使用 rspec 命令，而不是 Rake 任务。你可以给 rspec 命令一系列参数，这些参数是 RSpec 文件或包含 RSpec 文件的目录。你可以使用命令行选项进一步筛选：

- -e 或 --example 选项接受诸如 -e project 这样的文本，将其转换为 Ruby 正则表达式，并运行任何其完整描述（spec 名称及其嵌套的任何描述）与该正则表达式匹配的 spec。
- -I 或 --line_number 选项假设命令针对单个文件，参数是一个数字，并执行该行号处的 spec。

在 RSpec 2.0 中，单个 spec 可以用元数据装饰，如果你足够有决心，可以用来限制测试运行的范围。基本上，任何 spec 或描述定义都接受一个可选的，

7. 在 RSpec 1.x 中，它是 spec 命令，具有略有不同的命令行参数。





作为最后一个参数的完全任意的哈希参数。例如，spec 定义可能如下所示：

```
it "does something cool", :cool => true do
  "Your Spec Here"
end
```

在 RSpec 2.0 中，无法从命令行使用这些属性——该功能计划在以后的版本中发布，在收到关于人们如何使用元数据的反馈之后。但是，你可以进入 spec_helper 方法并根据此数据过滤测试运行。在 RSpec.configure 块内，你需要一行类似于以下两行之一：

```
c.filter_run :cool => true
c.filter_run_excluding :cool => true
```

使用 filter_run() 会导致只有元数据与键/值参数匹配的 spec 或 context 才会运行。相反，filter_run_excluding() 会运行所有 spec，除了那些与键/值参数匹配的 spec。键/值对的值参数可以是 lambda 而不是静态值，这允许你根据运行时环境信息进行过滤。⁸

8. 感谢 David Chelimsky (http://blog.davidchelimsky.net/2010/09/14/filtering-examples-in-rspec-2/) 和 Nathan Van der Auwera (http://www.dbix.net/?p=283) 关于此功能的博客讨论。

尽管缺乏命令行支持使得此功能使用起来有点别扭，但你可以做两件事来帮助。一是 run_all_when_everything_filtered 属性，正如标签所说，它会更改 RSpec 的行为，以便如果描述的过滤器阻止了每个测试，RSpec 将改为运行所有测试。换句话说，你可以这样做：

```
c.filter_run :in_progress => true
c.run_all_when_everything_filtered = true
```

现在，如果有标记为 in_progress 的 spec，则会运行这些 spec。但是，如果没有此类标记，则会过滤所有 spec，并且根据第二行，RSpec 将运行所有测试。这使你无需不断更改 RSpec 配置来进行一些聚焦测试。

你还可以通过使过滤器使用你可能在命令行中设置的环境变量的值来模拟命令行支持。

```
if ENV["FOCUS_TESTS"]
  c.filter_run :in_progress => true
end
```

然后可以从命令行这样调用：

```
spec FOCUS_TESTS=true
```

Cucumber 也具有用于限制 Cucumber 运行中执行的功能的命令行机制。cucumber 命令将文件或目录作为其主参数。这可以进行增强。

- 如果在文件名后跟冒号和行号，则只运行该行上的功能。你可以使用多个行号，例如 cucumber login.feature:12:35。
- Cucumber 允许你使用标记来注释测试，如前面在第 15.7 节“使用标记注释 Cucumber 功能”（第 252 页）中所述。该节还展示了如何从命令行调用标记以及 @wip 标记的特殊状态。
- 你可以指示 Cucumber 制作失败 spec 的列表，以便下次只重新运行这些 spec。为此的命令行技巧有点晦涩，因为管理此功能所需的失败测试输出被视为一种格式。因此，命令是 cucumber -format rerun --out rerun.txt，但末尾的文件名是任意的。运行该测试后，你可以使用 cucumber @rerun.txt 来获取失败测试信息并只运行那些测试。Rake 任务 rake cucumber:rerun 是此行为的快捷方式。

### 19.3 使用 Autotest

Autotest 是一个非常简单的工具，如果你和我一样，它很快就会变得不可或缺。它在某种程度上是前面讨论的聚焦设置与接下来讨论的替代测试后台运行器之间的桥梁。当你运行 autotest 时，它将执行所有测试。之后，它在后台运行。当你保存文件时，与该文件关联的测试将被重新运行。如果你有失败的测试，则会先重新运行那些测试，当失败的测试通过时，将重新执行整个测试套件以确认你的所有测试再次通过。

在 Rails 3 中，Autotest 放在 Bundler gem 文件的 test 组中：

```
gem 'autotest'
```

如果你不使用 RSpec，则可能还需要在 bundler 文件中添加 autotest-rails gem。无论你运行的是 Test::Unit 还是 RSpec，都请在 Rails 应用程序的根目录下从命令行运行 autotest 来启动它。9 Autotest 将从你的 test 或 spec 目录运行所有测试。曾几何时，Autotest 默认按随机顺序运行测试，但这似乎不再是默认行为。

9. 在 RSpec 1.x 中，命令是 `autospec`。

测试运行后，Autotest 会等待。当你保存文件时，如果 Autotest 能够确定哪些测试与该文件相关，Autotest 将运行那些测试。对于控制器，它运行关联的功能测试；对于模型，它运行关联的单元测试。对测试文件的更改会运行该测试。对 fixture 文件的更改也会触发该模型的关联测试文件。对 config 或 test_helper.rb 文件的编辑会触发整个套件，对 application helper 的更改也通常会触发大量测试。系统其他地方的编辑，例如 helper 文件或奇异目录中的文件，可能会被忽略，但你可以配置 Autotest 将任意文件映射到测试——稍后将详细介绍。

如果你有失败的测试，Autotest 的行为会略有变化。所有失败测试的失败消息和堆栈跟踪会出现在 Autotest 运行的末尾。之后，如果你更改与失败测试关联的任何文件，Autotest 会先运行失败的测试。如果测试仍然失败，Autotest 会停止。如果你更改与失败测试不关联的文件，Autotest 会运行与更改关联的测试，然后再次尝试失败的测试。任何新失败的测试都会添加到失败测试列表中。无论如何，如果一次运行使所有先前失败的测试都通过，Autotest 会自动运行整个测试套件以确保没有回归，尽管可以通过使用 -c 选项启动 Autotest 来关闭此行为。

随时可以按 Ctrl-C 来导致 Autotest 重置当前失败测试列表并从头开始重新运行整个测试套件。连续按两次 Ctrl-C 会退出 Autotest。

Autotest 表现出色的地方在于此。如果你正在进行常规 TDD，你会编写一个会失败的新测试，Autotest 会在你每次保存时不断重新运行该测试，直到测试通过。在最简单的层面上，这消除了在 IDE 或命令行中不断调用测试的需求。更有帮助的是，将测试套件限制为少数几个失败的测试，可以加快测试运行速度并更快地对你的实际代码提供反馈。

### Mac 上的 Autotest

Autotest 通过轮询操作系统来检测文件更改，从而发挥其神奇功能。缺点是即使在空闲时也可能占用较多处理器资源。如果你使用的是 Mac OS X 10.5 或更高版本，可以使用 OS X FSEvent 库，让 Autotest 接收文件更改通知，而不是轮询。自然，这占用的处理器资源要少得多。要使用此功能，你需要安装 autotest-fsevent gem。然后，在你的 .autotest 文件中，添加一行 require 'autotest/fsevent'。fsevent 行必须位于文件末尾。

更微妙的是，它使检查代码中发生的情况变得更加容易。我并不真正喜欢 Rails 调试器，更喜欢使用朴素的 print 语句来确定发生了什么。在失败模式下只运行一两个测试的巨大优势是，你可以随意将 print 语句放在应用程序的任何地方，因为你知道只会看到相关输出。当我需要弄清楚发生了什么时，我曾在 Rails 核心深处添加过 print 语句，并且它与 Autotest 配合得相当顺畅（你可以在其他 IDE 中获得同样的效果，但 Autotest 运行良好）。

有许多插件和钩子可用于自定义 Autotest 的行为。Autotest 会在用户主目录或项目根目录中查找名为 .autotest 的文件。

如果你希望 Autotest 表现出一些自定义行为，请添加你自己的事件处理块。基本形式如下：

```
Autotest.add_hook :waiting do
  puts
  puts " # Waiting since #{Time.now.strftime "%Y-%m-%d %H:%M:%S"}"
  puts
end
```

前面的内容实际上是 autotest/timestamp.rb 插件，你可以在 Ruby Gems 目录的 ZenTest 目录中找到它。第 1 行中的符号 :waiting 是实际的钩子，块会在钩子指示的时间运行。在这种情况下，当 Autotest 进入等待模式时，它会向控制台输出添加时间戳，这有助于告诉你 Autotest 暂时已完成。





可用的钩子包括 all_good、:initialize、:interrupt、:quit、:ran_command、:reset、:run_command 和 :waiting。10 其中大多数都不言而喻。你在 Autotest 测试周期开始时会得到 :run_command，在结束时会得到 :ran_command。:all_good 钩子在 Autotest 运行完完整、干净的测试套件后，在 :ran_command 之后运行。

通常，你想要做的是创建一个映射，让 Autotest 将文件与特定测试或一组测试关联起来。下面是 autotest-rails 插件的一个示例，如果 Autotest 检测到它是从 Rails 应用程序启动的，则会自动调用该插件：

```
add_mapping %r%^app/models/(.*)\.rb$ do |_, m|
  "test/unit/#{m[1]}_test.rb"
end
```

:odd_mapping() 命令接受一个正则表达式——这里使用自定义分隔符，以避免在路径名中转义所有斜杠——以及一个块。该块本身应接受两个参数：匹配的文件名和实际的正则表达式匹配对象。块的结果是一个文件名或文件名列表。你可以通过在块中使用带有正则表达式作为参数的 files_matching() 方法，获取与给定正则表达式匹配的文件列表。当 Autotest 运行并检测到新保存的文件时，它会搜索由 :odd_mapping() 调用创建的映射。如果文件与传递给 :odd_mapping() 的正则表达式参数匹配，则会调用该块，并且该块返回的测试文件或测试文件列表会被添加到要运行的测试文件列表中。

你还可以通过调用 :odd_exception() 并传入正则表达式参数，指定某个文件不应触发测试。任何与该正则表达式匹配的文件都不会触发测试，即使它与其他映射也匹配。

Autotest 自带多个插件，可以通过在 .autotest 文件中 require 模块来包含在本地 Autotest 运行中。以下是可用插件的部分列表（我们已经介绍过 :autotest/timestamp）。

autotest/autoupdate 允许你在 Autotest 休眠一段时间后运行任意命令，你可以通过在 .autotest 文件中设置 :autotest:Autoupdate:cmd = whatever 来管理它。默认命令是 svn up——这旨在确保你的代码始终与仓库保持同步。

10. 该列表来自代码本身；奇怪的是，在我写这段文字时，文档中的列表不同。

多个插件支持各种通知。在 Mac OS X 上，autotest/growl 插件使用流行的 Growl 通知实用程序。autotest/jabber 插件可以配置为通过 Jabber 发送即时消息。同样，autotest/blame 可以配置为在 OS X 环境中使用 Adium 或 iChat，并发送包含你的代码与测试比率的状态消息。如果你在 Linux/KDE 环境中，autotest/kdenotify 插件使用 knotify。如果你在 Linux/GTK 上，请使用 autotest/notify。在 Windows 上，通知应用程序是 Snarl，插件是 autotest/snarl。

autotest/email_notify 插件允许你在 Autotest 完成一次运行时发送电子邮件，这看起来很可能会让人烦躁，但可能是持续集成环境的核心部分。

autotest/heckle 插件允许你指定在干净的 Autotest 运行后通过 Heckle 突变测试器运行的类。你可以使用 autotest/rcov 插件在干净运行后自动运行 rcov 报告。

多个插件支持不同的输出。autotest/html_console 插件会在你选择的目录中生成一个 HTML 文件。在 OS X 上使用 autotest/pretty 会给你一个小窗口，显示 Autotest 运行的历史记录，红色方块代表失败，绿色方块代表成功。autotest/redgreen 插件根据成功或失败对 Autotest 报告的输出进行着色。

autotest/menu 插件提供一个选项菜单，而不是更晦涩的 Ctrl-C 机制。

autotest/migrate 插件通过在 autotest 启动时自动运行 Rails 数据库迁移，修复了一个小的 Rails 痛点。否则，你需要使用常规 Rake 命令更新测试数据库。

### 19.4 让你的测试更快

你可以采取的改进测试性能的步骤分为两类：几乎总是好主意的事情，以及以牺牲其他积极特性（通常是独立性或清晰度）为代价来加快测试速度的事情——后者只有在似乎存在与应用程序整体性能分离的显著测试性能问题时才应执行。

RSpec 提供了识别最慢测试的功能，在你试图加速测试套件时，这是一条很有用的信息。在 RSpec 2.0 中，命令是 rspec -fp，在 RSpec 1.3 中，命令是 spec -fo。

加速测试的第一个一般原则是记住，Cucumber 和集成测试通常比控制器测试慢，因为它们会命中整个 Rails 堆栈，而控制器测试比模型测试慢，因为它们会命中部分 Rails 堆栈。因此，过度简化地说，一个快速的测试套件有大量的模型测试、少量的控制器测试和相对较少的集成测试。

如果你在实践良好的 Rails 瘦控制器设计，你可能不会有很多控制器测试，而且你拥有的那些测试通常会与模拟对象而非实际 ActiveRecord 对象进行交互。然而，如果你在验收测试驱动的过程中使用 Cucumber，你可能最终会拥有大量相对较慢的 Cucumber 测试。这一点尤其正确，因为在 Rails 应用程序中，你可以在没有太多模型逻辑（因此也没有太多模型测试）的情况下走得很远。

在模型和控制器测试中，你可以通过限制每个测试所做的工作量来控制速度。特别是，你希望尽量减少与数据库的交互。在控制器测试中，这意味着模拟方法调用，这没问题，因为我们在控制器层需要测试的大部分内容只是特定的模型方法被调用。在模型测试中，这意味着为测试创建所需的最少对象数量，并且在需要时不将未保存到数据库的模型对象用于测试。ActiveRecord 有时会使这变得具有挑战性，因为关联依赖于仅在对象保存时才自动分配的 ID。

在紧急情况下，你可以通过显式分配 ID 来伪造一个已保存的对象，尽管我不建议养成习惯，因为这很危险。如果你有一个将大量对象保存到数据库的现有测试，既不适合创建更少的对象，也不适合模拟对象，你可以通过覆盖或猴子补丁方法 ActiveRecord::Base#columns() 来中断正常的数据库交互。

需要做的一件关键事情是限制每个测试中创建的对象数量。理想情况下，真正的单元测试可以在单个对象上执行，任何其他引用都通过模拟来管理。这并不总是可取的——单个测试中太多的模拟有可能导致脆弱的测试。然而，单个测试中太多的模拟也应该被视为你的代码在告诉你存在太多内部依赖，是时候进行重构了。

现在我们来到了 fixtures 和 factories。虽然 factory 工具在创建单个聚焦对象方面很出色，但因为 Rails 只加载一次 fixtures，所以 factories 在创建大量对象时比 fixtures 慢得多。当 factory 工具最初出现时，一种常见的模式是通过创建大量 factory 对象来匹配 fixtures，从而将 fixture 测试迁移到 factories。自然，这结果证明有点慢——factories 旨在引导你编写更聚焦的单元测试。

话虽如此，fixtures 在 Rails 测试结构中有一个有用的作用。你可能有很多类是背景数据，其中数据库是一个几乎是静态的项目列表。首先想到的一般示例是国家列表，但你的应用程序可能有其他类型的列表数据，出于某种原因存储在数据库中。在这种情况下，将所有这些背景对象加载到 fixtures 中可能很有帮助，尤其是对于集成测试，你的应用程序可能期望所有这些数据都已就位。11

另一种相当快速的加速测试的方法与上下文和单断言测试有关。从审美上讲，我喜欢单断言测试，但不可否认，它可能会减慢测试套件的速度。更准确地说，它可以通过多次运行设置来加剧结构不良测试的影响。如果你有一系列带有某些设置的单断言测试，只需将它们重新组合成一个带有仅执行一次的设置块的单个测试，就能获得一些加速。

在 RSpec 中，你需要手动完成此操作，但如果你使用 Test::Unit 和 Shoulda 上下文，可以使用 `fast_context` gem。安装该 gem 后，你可以将任何对 `Should context()` 方法的调用替换为 `fast_context()` 方法调用，该 gem 会自动将该上下文中的所有测试合并为一个测试。

11. 如果你的应用程序依赖于数据库中实际存在的大量静态数据，你可能需要重新考虑你的设计决策，但那是另一个故事了。





这可以带来巨大的速度提升。12 但是，这要求你所有的单断言测试实际上都是独立的且没有副作用。但如果你一直遵循迄今为止的所有建议，你本来就在这么做。单断言在活跃开发期间非常好。但如果你遇到速度问题，想要回头更新那些不在活跃开发中的代码部分以将测试合并在一起，那以不多的代价获得潜在的巨大速度提升。

### 19.5 使用更快的测试运行器

到了某个阶段，你会发现通过修改测试或应用程序的内容所能合理做到的事情已经做到了头，是时候开始改变这些测试运行的上下文了。许多工具可以让你更高效地利用机器资源，要么是缩短启动 Rails 环境所花费的时间，要么是允许你并行运行测试。我们将在此介绍一些工具，但此列表并非旨在穷尽；外面有很多不同的工具。

在深入探讨各种测试服务器之前，值得一提的是，你可能只需更改 Ruby 版本就能获得速度提升。Ruby 1.9.2 比 Ruby 1.8.7 快得多，但 1.9.2 对于你的生产系统可能不可行。创建 Phusion Passenger 的团队还创建了一个名为 Ruby Enterprise Edition (REE) 的 Ruby 1.8.7 兼容解释器，它针对服务器使用进行了优化，并且比基本的 Ruby 1.8.7 使用更少的内存。对于大多数 Ruby 1.8.7，转换到 REE 应该很简单，你可能会看到巨大的速度提升。13 JRuby 也是出于其整体性能的一种可能性，但 JRuby 对于 TDD 目的的一个重大缺点是其启动时间相当慢，如果你每五分钟就启动一个解释器来运行新测试，这可能会成为问题。

这就引出了 Spork，它允许你保持一个 Ruby 解释器打开，并在该解释器中运行 RSpec 和 Cucumber 测试，而无需重启 Rails。14 这个名称大概源自 "spec" 和 Spork 在运行测试时会 "fork" 出一个新进程这一事实的组合。

12. Nick Gauthier 在他的 Grease Your Suite 演示文稿中，http://grease-your-suite.heroku.com，描述了一个仅使用 fast_context 就将测试套件从 13:15 缩短到 5:32 的测试套件。
13. 根据我的经验，你可以付出很少的努力就获得大约 10-20% 的速度提升。Nick Gauthier 之前提到的演示文稿表明，如果你有足够的内存并且愿意调整一些环境变量，你可以做得更好。
14. 有一个将 Spork 与 Test::Unit 绑定的插件，我们在此不予讨论。

在我写下这些文字时，Spork 尚未完全集成到 RSpec 2，但工作正在进行中，我预计 Spork 的安装过程不会发生实质性变化。Spork 是一个 gem，因此对于 Rails 3，你需要在 Gemfile 的 test 组中添加 gem 'spork'。

安装 gem 后，运行以下命令：

```
spork --bootstrap
```

引导 Spork 会将以下代码放入你的 spec/spec_helper.rb 文件中：

![](img/b5d1ad26fb7b499c4df4d2a46566437c_316_0.png)

```
Spork.prefork do
  # Loading more in this block will cause your tests to run faster. However,
  # if you change any configuration or code from libraries loaded here, you'll
  # need to restart spork for it take effect.
end

Spork.each_run do
  # This code will be run each time you run your specs.
end
```

还有一些带注释的说明；让我们逐一了解一下。Spork 有两种初始化方式。当 Spork 服务器启动时，它会运行一段代码块恰好一次，之后不再运行，然后每次 Spork 生成新的测试进程时，会执行另一段独立的代码。Spork 希望你做的是将 spec_helper.rb 文件中的所有项目（加载 Spork 本身所需的两个 require 语句除外）分成两堆。你希望只运行一次的代码放在 Spork.prefork 块内。你希望每次执行的代码放在 Spork.each_run 块内。

我真的是说所有内容——其他 require 语句、RSpec.configure 块、你定义的任何辅助方法——全部都要放进 prefork 块或 each_run 块中。性能权衡很简单。对于你放在 prefork 块中的任何代码，你可以获得仅在 Spork 服务器生命周期内运行一次的好处，但如果该块中的任何内容发生更改，你需要重启 Spork 服务器才能看到更改。

如果你定义了 Spork 块，然后在没有活动 Spork 服务器的情况下运行测试，你不需要担心会发生什么。这些块会在启动时执行，一切都没问题。

定义好块之后，使用以下简单命令启动 Spork 服务器：

```
$ spork
spork
Using RSpec
Preloading Rails environment
Loading Spork.prefork block...
No server is running
Running specs locally:
Spork is ready and listening on 8989!
```

在 RSpec 方面，你需要将 --drb 添加到 rspec.opts 文件中，或者在运行 specs 时将其作为命令行选项添加。RSpec 使用 Spork 服务器来获取预加载的进程来运行，这应该比正常的 RSpec 会话启动得更快。

Cucumber 的用法类似。你可以在生成初始 Cucumber 文件时向命令添加 --spork 来促进 Spork 设置；相同的 --drb 选项会导致 Cucumber 搜索 Spork 服务器。

Spork 很方便，但它实际上并没有改善测试期间的 CPU 使用模式。如果你使用的是拥有大量 CPU 的开发机器，或者你所在的网络在任何给定时间都有大量空闲处理能力，请查看几种尝试在多个核心上并行运行测试的工具之一。我们将简要地看看两个代表性示例工具，理解这是一个快速变化的领域；似乎没有一种工具对所有用户都最好（最好的工具取决于你的情况），既然你知道存在这类工具，找到当前的最先进技术应该容易得多。

首先是 parallel_tests，你可以在 http://github.com/grosser/parallel_tests 找到它。parallel_tests gem 支持创建多个测试环境，同时运行测试套件的部分内容。它是一个 gem，因此在 Rails 3 中，你需要将其作为 gem 'parallel_tests' 放入 bundler 文件中。与 RSpec 类似，你希望将其放在 development 和 test 组中。

安装 gem 后，你需要添加对多个测试数据库的支持。在你的 database.yml 中，通过追加环境变量来扩展测试数据库名称，如下所示：

```
test:
  database: huddle_test<%= ENV['TEST_ENV_NUMBER'] %>
```

database.yml 文件在加载时通过 ERb 进行求值，测试编号会根据 parallel_tests 管理的各个测试进程获得相应的值。

更改 ERb 后，创建实际的数据库实例，并将数据库架构加载到其中：

```
% rake parallel:create
% rake parallel:prepare
```

然后你可以使用 rake parallel:test 运行 Test::Unit 测试，使用 rake parallel:spec 运行 RSpec 测试，使用 rake parallel:features 运行 Cucumber 测试。如果你有多个 CPU，将会生成多个并行测试进程来运行所有测试。

请注意，运行测试所需的总处理器时间并不会下降。实际上，它会上升，因为每个进程都需要自己的启动时间。但是，随着测试同时运行，实际流逝的时钟时间应该会下降。不过，一个副作用是，测试运行期间你的机器会被相当彻底地占用，所以如果你喜欢在测试运行期间查看电子邮件，请注意这会变慢很多。另外，Spork 和 parallel_tests 完全不兼容——不要同时运行它们。

如果你正在寻找一种在网络上分发测试的简单方法。Specjour 适用于安装了 Bonjour 协议的网络。Specjour 是一个 gem，因此通常的 gem 'specjour' 放入 bundler 文件中。

要使用 specjour，识别网络上可用于运行测试的机器，并设置你的应用程序以允许这些测试运行。可用机器的发现由 specjour 自动管理。

设置工作机器就像运行 specjour 命令一样简单。工作机器不一定会启动你的代码，因此你需要确保该机器上有 Ruby，以及用于来回移动文件的 rsync 系统命令。

在你的实际 Rails 项目中，以与之前为 parallel_tests 指定的完全相同的方式修改 database.yml。与 parallel_tests 不同，specjour



将为您创建并行数据库实例。然后运行 `rake specjour` 或 `rake specjour:cucumber` 应该会启动 specjour 系统，在网络上搜索可用的 worker。如果您只需要并行测试功能，而不需要搜索网络功能，可以在同一台机器上让 specjour 作为 manager 运行。您还可以将 specjour 限制为特定数量的 CPU，或仅接受来自特定项目的请求。

如果您需要更复杂的网络行为，请参考 Hydra，http://github.com/ngauthier/hydra/wiki，它允许更大的灵活性。

缓慢的测试套件会破坏 TDD，因为它使得运行测试的频率难以满足良好 TDD 流程所要求的频率。虽然针对性能问题（无论是在应用程序代码中还是在测试中）不存在一劳永逸的解决方案，但本章中描述的选项应该能为您诊断并采取措施改进测试性能提供一个良好的起点。

### 19.6 最后...

我努力介绍了针对测试驱动开发的最新、最灵活、最强大的工具和实践。自从我第一次使用 JUnit 进行 TDD 以来，大约已经过去了十年，而我所遇到的其他任何单一工具或创新，都没有比它们更能提升我代码的质量和我开发所花时间的质量了。

这个领域的工具变化很快，我相信当你读到这本书时，其中的部分内容最好也显得过时，最坏的情况则显得原始。要是我能预测哪些部分会过时就好了……我希望你能在这里找到一些核心原则，无论你构建何种类型的应用程序或创建何种工具，这些原则都将有价值。迈出小步，先写代码，并让代码和测试频繁地相互反馈。

现在，出去测试点什么吧。

### 示例应用程序设置

本书中的大多数测试示例都基于一个名为 Huddle 的简单 Rails 应用程序，它通过允许敏捷团队在线输入每日状态 scrum 来支持敏捷团队。尽管 Huddle 应用程序的示例代码包含在每章的代码示例中，但我知道许多人喜欢从头开始创建整个示例。

### A.1 基础 Rails

本附录列出了我使用 Devise 进行用户身份验证来创建简单 Rails 应用程序所采取的步骤。其他第三方插件和 gem 的安装说明包含在使用该扩展的章节中。

此设置除了 Ruby、Rails 和 SQLite3 之外，不需要其他任何东西。Rails 3 安装还需要 bundler gem。Rails 3 安装说明将在本章中占据中心位置，Rails 2.x 的不同之处将单独注明。

让我们从使用 rails 命令创建 Huddle 应用程序开始。在 Rails 2.x 中，初始命令是 rails huddle；在 Rails 3.x 中，命令是 rails new huddle。以下是 Rails 3 版本：

```
% rails new huddle
<<many lines of response>>
% cd huddle
% rake db:create:all
(in /Users/noel/Documents/pragprog/nrtest/Book/code/huddle)
```

我使用系统 gem 安装的 Rails，因为我预计会有多个 Huddle 副本，并且不希望在我的仓库中有多个 Rails 副本。不过，这不适用于您。如果您计划在同一台机器上在多个 Rails 项目之间来回切换，我强烈建议您查看 RVM（Ruby 版本管理器），它允许您为每个项目拥有自定义的 Ruby 版本和 gem 集。在 http://rvm.beginrescueend.com/ 找到它。

在 Rails 3.x 中，gem 管理（包括 Rails gem 的管理）由 bundler 处理。您新创建的应用程序中的 Gemfile 包含以 gem 'rails' 开头的命令，该命令将您的应用程序绑定到特定的 Rails 版本。还有一个被注释掉的命令，如果您想要最前沿的 Rails 版本，可以使用。我们在这里不打算担心 bundler 的细节；有关更多详细信息，请参见 http://gembundler.com。

如果您正在运行 Rails 2.3.x 应用程序，并且希望将 Rails 放在 vendor/rails 目录中，请运行以下命令：

```
% rake rails:freeze:edge RELEASE=2.3.5
```

或者，您可以从 GitHub 下载 Rails 发行版 http://github.com/rails/rails/free/master 并将其放置在 vendor/rails 中。

### A.2 Devise

Devise 是一个作为 Rails 引擎分发的 Rails 身份验证解决方案，理论上，这允许它以更少的步骤添加到应用程序中。它也非常模块化，允许您选择一组可能需要的身份验证功能。这些步骤基于 http://github.com/plataformatec/devise 上的 Readme。

Rails 3 和 Rails 2 使用不同版本的 Devise gem。对于 Rails 3，请通过以下方式安装：

```
gem install devise
```

对于 Rails 2，请通过旧版本安装：

```
gem install devise --version=1.0.8
```

在 Rails 3.x 中，gem 由 bundler 管理。您需要将以下行添加到 Gemfile 中，以包含 Devise gem：

```
gem "devise"
```

Devise 通过生成器创建其文件。Rails 3 命令如下：

```
rails generate devise:install
```

以下是 Rails 2 的命令：

```
ruby script/generate devise_install
```

在 Rails 3 中，Devise 在 config/initializers/devise.rb 中创建一个初始化器文件，其中包含许多潜在选项，我们暂时将保持不变。它还创建一个用于国际化目的的 locales 文件。生成器还将一些有用的手动任务放入控制台，这要求我们执行以下操作：

- 1. 将行 config.action_mailer.default_url_options = { :host => 'localhost:3000' } 添加到文件 config/environments/development.rb 中。在实际系统中，我们需要为其他环境添加其他行。
- 2. 取消注释 config/routes.rb 中的行 root :to => "welcome#index"。
- 3. 将以下两行添加到 app/views/layouts/application.html.erb 的 body 标签之间：

```
<p class="notice"><%= notice %></p>
<p class="alert"><%= alert %></p>
```

现在我们可以使用此行创建用户模型。请注意，如果您正在构建此应用程序的 RSpec 版本，则在继续之前必须已在 Gemfile 中包含 RSpec。有关更多信息，请参见第 199 页的第 12.3 节“RSpec 和 Rails”。

```
$ rails generate devise User
```

这将创建一个用户模型，包含测试、数据库迁移以及引用 Devise 引擎的路由。为用户创建的 fixture 文件无效；它没有任何数据，并且测试将会更改。请将 test/fixtures/users.yml 编辑为以下内容：

```
one:
 email: "one@one.com"

two:
 email: "two@two.com"
```

- 1. RSpec 用户不需要处理这个。

这应该足以让我们开始了。

### A.3 Huddle 的数据模型

完成 Devise 样板代码后，我们只需创建 Huddle 使用的基本数据结构。我们已经有一个由 Devise 生成的用户模型。我们需要一个状态报告模型和一个项目模型。目前，Project 只是一个字符串：

```
% rails generate scaffold project name:string
```

StatusReport 引用 Project 和 User，并包含用于“我昨天做了什么”和“我今天要做什么”报告的文本字段。我还为状态添加了一个显式日期，与 created_at 字段分开。

```
% rails generate scaffold status_report project:references \
user:references yesterday:text today:text status_date:date
```

项目和用户之间存在多对多关系，因此您需要为此创建一个连接表：

```
% rails generate migration project_user_join
```

将迁移编辑为如下内容：

下载 huddle/db/migrate/20090802054504_create_project_user_join.rb

```
class ProjectUserJoin < ActiveRecord::Migration
def self.up
 create_table :projects_users, :force => true, :id => false do |t|
 t.references :project
 t.references :user
 t.timestamps
 end
 end

def self.down
 drop_table :projects_users
 end
end
```

然后再次运行 rake db:migrate。

### A.4 第一个测试

仅仅是为了开始就走了这么远。抱歉。这是您必须完成的设置，才能进行任何足够复杂以有用的示例。

不过，值得指出的是，我们已经有一些测试了。运行默认的 Rake 测试任务会产生如下输出（输出略有截断）：

```
% rake
(in /Users/noel/Dropbox/sites/huddle3)
Loaded suite /Library/Ruby/Gems/1.8/gems/rake-0.8.7/lib/rake/rake_test_loader
```





```
Started
...
Finished in 0.059271 seconds.

3 tests, 3 assertions, 0 failures, 0 errors
Loaded suite /Library/Ruby/Gems/1.8/gems/rake-0.8.7/lib/rake/rake_test_loader
Started
...........
Finished in 0.775038 seconds.

14 tests, 20 assertions, 0 failures, 0 errors
```

第一批是单元测试；Rails 为每个模型创建一个虚拟测试。底部的测试是功能测试。Rails 为每个控制器脚手架创建一个基本测试套件，涵盖每个脚手架方法的成功案例。（失败案例可以轻松使用模拟对象来覆盖。）

恭喜，设置已完成；你现在可以重新加入已经进行中的书的其余部分。

## 参考书目

- [CAD+09] David Chelimsky, Dave Astels, Zach Dennis, Aslak Hellesoy, Bryan Helmkamp, and Dan North. _RSpec 指南_. The Pragmatic Programmers, LLC, 北卡罗来纳州罗利, 和德克萨斯州达拉斯, 2009.
- [Fea04] Michael Feathers. _与遗留代码有效地工作_. Prentice Hall, 新泽西州恩格尔伍德悬崖, 2004.
- [Mes07] Gerard Meszaros. _xUnit 测试模式：重构测试代码_. Addison-Wesley, 马萨诸塞州雷丁, 2007.

## 索引

### 符号

- |= 运算符, 193
- &=bp; 标签, 227
- * 运算符, 144
- + 运算符, 145
- < 运算符, 193
- <=> 运算符, 193
- == 运算符, 27
- === 运算符, 144
- ==== 运算符, 193
- => 运算符, 193
- > 运算符, 145, 193
- @wip 标签, 241, 253, 309
- $1, 248
- $ 运算符, 144
- _erbout 变量, 150
- | 字符, 82
- ^= 运算符, 144
- ~ 运算符, 145
- 200-599 HTTP 响应代码, 133

### A

- -o 选项, 265
- -a 标签, 143
- 验收测试驱动开发/设计 (ATDD), 19, 186
- 验收测试与自动化开发者测试, 18, 19
- Capybara, 224-234
- Cucumber, 235-256
- 与集成测试相比, 215
- 遗留代码, 286
- 速度, 314
- 在 TDD 过程中, 223
- Webrat, 224-234
- ActionController, 176, 177, 179
- ActionController::TestCase, 53, 129
- ActionDispatch::PerformanceTest 类, 300
- ActionMailer, 146, 176, 179
- ActionView, 176
- ActionView::TestCase 类, 149, 153
- ActiveRecord, 72-80
  - 工厂, 和, 89
  - 宏, 178
  - 输出, 280
  - RSpec, 202
  - Shoulda, 175, 176
  - 桩和, 111, 125
  - 测试速度和, 314
  - 时间戳, 97
  - YAML 文件和, 38, 83
  - 另请参见 fixtures; fixtures
- ActiveSupport::TestCase 模型测试, 73
  - 父类, 25
  - 单元测试, 33
- add_exception(), 312
- add_mapping, 312
- addMatcher(), 162
- Adium, 313
- after 位置, 157
- after(), 170, 190
- after(each: 0), 170
- after_build(), 93
- after_create(), 93
- after_stub(), 93
- afterEach, 161
- --aggregate fixture 选项, 265, 269
- Ajax, 155-167
  - Capybara 和, 232
  - DOM ID 和, 141
  - 模拟调用, 129, 131
  - 等待周期, 233
  - Webrat 和, 232
- all 选项, 190
- all_good_hook, 312
- 锚链接, 227
- 锚标签, 226, 234
- And 场景部分, 239
- and_raise!, 121, 195
- and_return, 121, 195
- andCallBack(), 165
- andCallThrough(), 165
- andCallReturn(), 165
- andThrow(), 165
- --annotation 选项, 265
- any_instance(), 106, 107, 113, 124
- any_instance_of(), 124
- any_of(), 110, 123
- anything(), 124
- ap 方法, 280
- app/controllers/users_controller.rb 文件, 33
- app 目录, 32
- app/models/user.rb 文件, 33, 38
- ApplicationController, 53, 58
- 任意字符串机制, 151
- as_new_record(), 202
- as_null_object(), 194
- assert(), 27
- assert_bad_value(), 176
- assert_block(), 27
- assert_contains(), 230
- assert_contains(), 175
- assert_date_from_dto, 73
- assert_difference(), 45, 73, 77
- assert_does_not_contain(), 175
- assert_dom_equal(), 151
- assert_email(), 147
- assert_equal(), 27, 192
- assert_generate(), 137
- assert_good_value(), 175
- assert_have_no_selector(), 230
- assert_have_no_xpath(), 230
- assert_have_selector(), 230
- assert_have_xpath(), 230
- assert_in_delta(), 28
- assert_instance_of(), 28
- assert_kind_of(), 28
- assert_match(), 28
- assert_nil(), 28
- assert_no_difference(), 73, 77
- assert_no_email(), 147
- assert_no_match(), 28
- assert_no_queries(), 73
- assert_not_contain(), 230
- assert_not_equal(), 27
- assert_not_nil(), 28
- assert_not_same(), 28
- assert_nothing_raised(), 28
- assert_nothing_thrown(), 29
- assert_operator(), 28
- assert_raise(), 73
- assert_raise(), 28
- assert_recognizes(), 137
- assert_redirected_to(), 133, 134
- assert_response(), 29
- assert_response_redirect(), 134
- assert_response(), 133
- assert_same(), 28
- assert_same_elements(), 175
- assert_save(), 175
- assert_select(), 63, 141-146, 151, 157
- assert_select_email(), 147
- assert_select_rjs(), 156
- assert_send(), 29
- assert_template(), 133
- assert_throw(), 29
- assert_valid(), 73, 175
- 断言
  - 控制器测试, 133
  - 差异, 76
  - 电子邮件测试, 147
  - 辅助方法, 73
  - JavaScript, 156
  - 方法, 27-29
  - 断言顺序, 27
  - 路由测试, 137
  - Shoulda, 175
  - 单个, 46, 75, 169, 173, 183, 191, 315
  - 在测试过程中, 26
  - 视图测试, 141-147, 151
  - Webrat, 230
- assigns, 208
- assigns 变量, 129, 134, 204
- assigns(), 45
- association(), 91
- 关联
  - 属性, 92
  - 自动添加, 47
  - 工厂和, 91
  - 键, 40
  - 遗留代码, 288
  - 命名作用域和, 68
  - 测试速度和, 314
- of_least(), 114, 122, 196
- at_least_once(), 114, 122
- at_most(), 114, 122, 196
- at_most(n) times(), 122
- at_most_once(), 114, 122
- at_most_twice(), 122
- ATDD (验收测试驱动开发/设计), 19, 186
- attach_file(), 226
- 属性, 工厂, 89, 90, 92
- 身份验证, 53, 94, 251, 321
- 自动生成的测试和遗留代码, 284
- 自动化开发者测试与验收测试, 18, 19
- 自动化开发者测试
  - 另请参见 TDD
- autosep 标签, 310
- Autotest, 51, 279, 280, 309-313
- autotest, 51
- autotest-fseven gem, 311
- autotest-rails gem, 310
- autotest/autoupdate, 312
- autotest/bsdnotify 插件, 313
- autotest/email_notify 插件, 313
- autotest/growl 插件, 313
- autotest/heckle 插件, 313
- autotest/html_console 插件, 313
- autotest/jabber 插件, 313
- autotest/kdenotify 插件, 313
- autotest/menu 插件, 313
- autotest/migrate 插件, 313
- autotest/notify 插件, 313
- autotest/pretty 插件, 313
- autotest/rcov 插件, 313
- autotest/redgreen 插件, 313
- autotest/snort 插件, 313
- autotest/Timestamp.rb 插件, 311
- Autotest/Autoupdate/update_cmd = whatever, 312
- awesome_print gem, 280

### B

- 背景行, 238
- 背景对象, 315
- 基础, 120
- Rails 测试基础, 24-41
- BDD (行为驱动开发)
  - Cucumber 和, 245
  - 模拟对象和, 114
  - 术语, 186, 270
- be_a_new() 匹配器, 202
- be_routable(), 207
- be_whatever(), 193, 211
- Beck, Kent, 18, 186, 279
- before 位置, 157
- before(), 170, 190
- before_each(), 170
- before_filter, 59
- before_save(), 48
- beforeEach(), 161
- 行为驱动开发，参见 BDD (行为驱动开发)
- 基准测试, 37, 299-302
  - 另请参见 性能测试
- 最佳实践, 43, 245
- 二分查找工具, 278
- 黑盒测试, 223, 224, 285
- black 插件, 313
- 块助手, 150
- 块
  - assert_select(), 146
  - 断言方法, 27, 63
  - 属性, 92
  - 工厂和, 88
  - 模拟对象和, 195
  - 多个会话和, 221
  - 挂起, 191
  - 代理调用和, 123
  - RJS 调用, 157
  - RSpec 和, 190, 191
  - 设置, 31, 36
  - Spork, 317
  - 步骤定义和, 240
  - 桩和, 109, 121
  - Zebra 和, 183
- body 标签, 166
- body_option, 124
- bootstrap 位置, 157
- Bourne gem, 136
- Bourne 覆盖率, 259
  - 另请参见 测试覆盖率
- Bristol, Stephen, 117
- 浏览器测试, 64
- 缓冲区, Erb 输出, 151
- 错误，参见 调试
- bundler, 322
- 按钮, 227, 231
- by_user_name, 67

### C

- -c 选项, 310
- 日历逻辑, 95
- Calendo, Anthony, 111
- 回调, 304
- 回调块, 93
- 调用列, 303
- Capybara, 223-234, 253
  - Cucumber 安装和, 235
  - 调试, 281
  - 请求规范和, 208
  - 模拟用户操作, 243
- 捕获断言, 29
- --capybara 选项, 236
- Celerity, 224, 232, 253
- :celerity 驱动程序, 233
- chain(), 125
- 链式调用
  - 关联, 288
  - 模拟对象中的方法调用, 125
  - 桩, 195
- Chang, 306
- check(), 227
- 复选框, 227, 228, 244
- Chelimsky, David, 308
- 子列, 303
- 子/父上下文, 172
- 子/父修饰符, 144
- choose(), 227
- 测试清晰度, 273
- 类查找器, 78
- :class 选项, 92
- :class(), 125, 203
- 类
  - 控制器测试和, 129
  - 目录, 32
  - 替身实例, 124
  - 虚拟, 295
  - 工厂和, 92
  - 辅助方法和, 149
  - 遗留代码和, 289
  - 性能测试, 300
  - RSpec 和, 190, 200
  - 桩和, 106, 120
  - 主体和, 199
  - 测试文件和, 35
  - 测试位置, 25
- clear(), 147
- click_button(), 227
- click_link(), 227
- click_link_within(), 227
- clobbertask, 261
- 代码覆盖率，参见 测试覆盖率

- 代码编写
  - 与测试平衡, 20, 51, 68, 252, 299
  - TDD 对其的影响, 16
- 内聚性, 17
- 颜色, 189, 209, 265
- --colour 选项, 189
- 列约束, 290
- 组合选择器, 145
- 命令行提示符
  - Cucumber, 236, 241, 309
  - 调试, 279
  - Jasmine, 159
  - 使用其限制测试, 307
  - Rcov, 264
  - RSpec, 307
- --comments 选项, 265
- 比较运算符, 193
- concat(), 151
- 测试简洁性, 275
- 约束, 数据库, 290
- 内容匹配器, 206
- :content 选项, 230
- :content_type, 226
- Context gem, 170
- context(), 170, 190, 315
- 上下文, 75, 169-185
  - RSpec, 190, 315
  - 模拟控制器调用, 130
  - 速度, 315
- 持续集成
  - 基准测试, 302
  - Jasmine 和, 160
  - 测试性能和, 298
- 持续测试执行工具，参见 autotest
- 模拟控制器调用, 130
- 控制器测试, 128-138
  - 类, 33
  - Cucumber 和, 245
  - 目录, 33
  - 失败条件和桩, 106
  - 与集成测试相比, 216
  - 无效对象, 52
  - 遗留代码, 284
  - 模拟对象和, 117
  - 必要性, 66
  - 重新加载, 48
  - RSpec, 203
  - 速度, 314
  - 子类, 25





### C
walk-through. 42-60
@controller variable. 129
### 转换
- 日期。46, 48
- 值转字符串。132, 137
- Cookie。135
- cookies 变量。129, 134
- :count 选项。63, 133, 142, 231
- 耦合。17
- 覆盖率目录。263
- create()。45, 89, 106
- create_spy()。163
- create_user()。94
- created_at 属性。97
- CRUD 功能。237
- CSS 类。141, 143
- CSS 选择器。231
- CSV 文件。37, 302
### Cucumber。235-256
- 黑盒测试。286
- Capybara 和 Webrat 安装。225
- 文档。236
- 驱动管理。233
- 电子邮件测试。148
- 功能编写。237-240
- 指南。254
- 安装。235
- 限制测试。309
- 日志查看。281
- 并行测试。319
- Rcov 和。267
- 重新运行失败的测试。279
- RSpec 和。205
- save_and_open_page()。228
- Specjour。320
- 速度。286, 314
- Spork。318
- 步骤定义。240-251
- 标签。241, 252, 309
- 在 TDD 过程中。19, 245, 255
- 测试风格。253
- 视图测试和。154
- 何时使用。223
- cucumber gem。235
### cucumber --format rerun --out rerun.txt
- 命令。309
- cucumber @rerun.txt。309
- cucumber 脚本。236
- cucumber-rails gem。235
- cucumber.yml 文件。236
- cucumber.wip。253
- Culerity。224, 232
- :culerity 驱动。233
### 自定义匹配器
- Jasmine。162
- RSpec。211-213
- Shoulda。179
- 自定义验证。52

### D
### -D file 选项。266
### 数据设置。38
- 名称。62
- 性能测试和。305
- 在测试过程中。26
- 另见 fixtures
- 数据。示例。另见 fixtures
- 数据。时间。另见 时间数据
### 数据库迁移。279
### 数据库迁移。313
### database.yml。306, 319
### 数据库。旧版。290
- 另见 旧代码
### Date 类。99
### Date 对象。48
### Date.today()。96, 97
### 日期
- 比较。99
- 错误。46
- fixtures。95-99
- 独立性和。272
- 对象。48
- 在 Capybara 和 Webrat 中选择。228
- YAML 文件和。82
- YAMLTime 类。99
### DateTime 对象。48
### DateTime.now()。97
### 调试。279
- assert_select()。146
- 与 Cucumber 一起。286
- DOM ID 和。141
- 旧代码。285
- 旧数据库。290
- 使用 TDD 减少。15
### 默认值。在 factories 中覆盖。90
### define()。212
### delete()。129, 130
### 依赖。287-296
### describe()。161, 190, 204, 205
### description()。181
### descriptions()。212
### 开发者测试，另见 自动化
### 开发者测试
### Devise。53, 135, 251, 321, 322
### 差异，断言。76
### 目录
- Cucumber。236
- fixtures。86
- 辅助方法。149
- Jasmine。159
- JavaScript。159
- 旧代码测试。287
- Rev。263
- RSpec。189
- 测试。32
### div 元素。157
### div 标签。69, 166
### 文档，测试作为。18
### does_not_match()。213
### DOM ID
- 添加 dom_id() 方法。69
- Capybara 和 Webrat。226, 227
- JavaScript。157, 158
- 使用的视图测试。62, 141, 143
### dom_id()。69, 143
### Double Ruby。103, 118-125, 136
### double()。194
### 替身实例。124
### 驱动，Capybara。233, 253
### duck_type()。124
### 虚拟类。295
### 复制
- 属性。93
- 设置。30, 172
### 动态上下文。171
### 动态值，factories 和。89

### E
### -e 选项。307
### -each。190
### each_run 块。317
### Eclipse。38
### EDD（示例驱动开发）。186
### edit()。107
### edit_user_path。249
### else 子句。249
### 电子邮件测试。146, 179
### 电子邮件，Autotest。313
### email-spec 库。148
### empty 修饰符。144
### 封装。273
### 环境变量。308
### ERb
- 块辅助方法。150
- 日期。96
- fixture 文件。40, 84
- 并行测试。319
- Rcov 和。262
### 错误值。133
### 错误
- ActiveRecord。125, 202
- 断言顺序和。27
- 日期。46
- HTTP 响应代码。133
- 指标。37
- 已知错误测试。74
- stubs。108
### errors()。125
### errors.add_to_base()。52
### errors.empty?。203
### errors.on()。202
### eval()。77
### 事件绑定。167
### 事件处理块。311
### exactly().times()。122
### exactly().times()。196
### 示例驱动开发 (EDD)。186
### 示例组。190
### -example 选项。307
### ExampleGroupMethods 类。190
### 示例，RSpec，另见 specs
### 异常
- 断言。28
- 指标。37
- 使用 stubs 引发。106, 109, 121, 195
### -exclude PATTERNS 选项。265
### expect()。161, 162, 183
### 期望
- 旧代码和。287
- 模拟对象。121, 196
- RSpec 匹配器。191-196
### expects()。113, 122, 123
### 显式测试。253
### 探索，测试驱动。285-288
### extend()。222
### 外部监视器。305

### F
### factories。81, 86–100
- 关联和。91
- 属性。90, 92
- 清晰度和。274
- 独立性和。272
- 旧代码和。288, 291
- 多个。92
- 相对日期和。96
- RESTful Authentication。94
- 速度和。315
- 技巧。93
- 工具。87
### Factory.attributes_for()。90
### Factory.build()。90
### Factory.create()。89
### Factory.sub()。90
### factory_girl。87–93, 292
### FactoryGirl.define。88
### failure_message()。182
### failure_message_for_should()。212
### failure_message_for_should_not()。212
### 失败
- Autotest 和。310
- 指标。37
- 将测试限制为。309
- 匹配。182, 212
- 消息。27
- stubs。108
- 故障排除。278–281
- 验证和。49
### 伪造保存的对象。314
### 伪造用户 ID。56
### fast_context gem。315
### Feathers, Michael。282, 290
### Feature 关键字。238
### features，Cucumber。237–240
### 字段标识符。226
### field_locator。226
### Fields, Jay。73, 269
### 文件附件，模拟。226
### 文件上传测试。132
### files_matching()。312
### fill_in()。227, 228
### filter_run()。308
### filter_run_excluding()。308
### 过滤
- before 过滤器。59
- 模拟对象。123, 196
- Rcov。263
- RSpec。307
### find()。78, 105
### 查找方法。78–80
### Fitzsimmons, Seth。224
### fixture_file_upload()。132
### FixtureReplacement。87, 94
### fixtures。81–100
- 添加。65
- 清晰度和。273
- 日期。95–99
- 定义。38, 81
- 目录。86
- factories。86–100
- 失败和。279
- 文件。38
- id。40, 83
- 独立性和。272
- 实例化。83
- 旧代码和。284
- 加载。84
- 名称。83
- 问题。85
- 重置。36
- 速度和。315
- stubs 和。108
- 语法。82
- 事务。85
- YAML 文件格式和。38, 81
- 另见 fixtures
### fixtures 文件。38
### fixtures: all。84
### flash 变量。129, 131, 134, 204
### 纯文本文件。303
### FlexMock。32, 103, 118–125
### flexmock()。120
### Fitter。289, 293–296
### 浮点数。28
### 浮点数。193
### follow_redirect()。217
### 外键约束。290
### 表单元素测试。141, 142
### 表单标签。64, 143
### 表单测试。144
### freeze()。98
### from 选项。228
### from()。179
### 功能目录。33
### 功能测试。33, 37, 128
- 另见 控制器测试；视图测试

## G
### 垃圾回收器。302
### Gautier, Nick。316
### gc。另见 垃圾回收器
### ge-patch。302
### 生成器
- Cucumber。237
- 性能测试。300
- RSpec。189, 200
- 脚手架。284
### geof。129, 130, 204
### Gherkin。237
### Git。37, 278, 284
### Given 场景部分。239
### 全局数据。272
### Golick, James。183
### graph.html 文件。304
### 图形分析器文件。303
### 图表，性能测试。304
### group_by。67
### Growl。313
### GTK 环境。313
### Gundleroy, Mike。282, 288

## H
### Haml。262
### harmony gem。161
### has_and_belongs_to_many。84, 243
### has_button?。231
### has_checked_field?。231
### has_content?。231
### has_css?。231, 244
### has_field?。110
### has_field?。231
### has_link?。231
### has_many。67, 84
### has_many through。84
### has_select?。231
### has_selector?。231
### has_table?。231
### has_unchecked_field?。231
### has_xpath?。230
### 哈希变量。129, 134
### hash_including。124
### haves。242
### have_selector。202
### have_selector。206
### Heckle。313
### Helmkamp, Brian。224
### 辅助方法
- ActiveRecord 对象。73
### Jasmine。166
- 多个会话和。221
- RSpec。206, 207, 308
- 安全。55
- 视图测试和。62, 148–153
### 辅助模块目录。33
### helper()。208
### Hogan, Brian。74
### 钩子，Autotest。311
### host!。217
### href 属性。143

## HTML
### 使用 Capybara 和 Webrat 的验收测试。226–234
### 属性测试。141, 143
### Autotest 插件。313
### 节点。145
### 解析。63, 141
### Rcov 选项。265
### RJS 调用。157
### 视图测试标签。140
### --html 选项。265
### HTML::Node 类。145
### HTML::Test 插件。141

## HTTP
### 集成测试。216
### 状态代码。133
### 测试方法。130
### Capybara 和 Webrat 中的动词。227
### 控制器测试中的动词。129
### RSpec 中的动词。207
### Shoulda 中的动词。177
### HTTPS。217
### https!。217

## Huddle
### Cucumber。236–253
### 中的 factories。88
### 第一个测试（模型和控制器）。42–60
### fixture 数据。39
### 集成测试。218
### 模拟对象。115
### 并行测试。319
### 性能测试。300, 303
### 重构。47
### 路由测试。137
### RSpec。300–210
### 第二个测试（视图）。61–70
### 安全。53–60
### 设置。321–325
### stubs。107





- Webrat, 229
- Hydra, 320

### I

- -i-DIR 选项, 265
- +PATTERNS 选项, 265
- iChat, 313
- id 固件, 40, 83
- io, 125
- id_pref 选项, 228
- IDEs
  - 单独测试与, 279
  - 内部测试, 38
- if 选项, 52
- if 语句和类, 260
- IM 消息, 313
- img 标签, 143
- 隐式测试, 253
- -include DIR 选项, 265
- -include_file PATTERNS 选项, 265
- 独立性, 测试, 272
  - 另请参阅 删除依赖项
- 单独测试, 24
  - 命令, 38
  - 概述, 26
  - 运行, 279
  - 另请参阅 单元测试
- 继承工厂, 93
- 初始化钩子, 312
- 注入, 73, 295
- input 标签, 143
- 检查, 280
- 安装
  - Capybara, 225
  - Cucumber, 235
  - Devise, 322
  - Double Ruby, 119
  - factory_girl, 87
  - FlexMock, 119
  - Jasmine, 158
  - Mocha, 103, 119
  - Rails, 321
  - Rcov, 260
  - RSpec, 188, 200
  - Shoulda, 173
  - Webrat, 225
  - Zebra, 183
- 实例变量
  - 控制器测试, 45, 129
  - 固件, 83
  - 助手方法与, 208
- 遗留代码, 289
  - 步骤定义与, 242
- instance_of, 110, 123
- instance_of?, 125, 203
- 实例, 替身, 124
- instantiate(), 111
- 已实例化的固件, 83
- 集成测试, 34, 215-223
  - 与验收测试相比, 215
  - Capybara, 223-234
  - 命令, 37
  - 与控制器测试相比, 216
  - Cucumber, 223
  - 遗留代码, 286
  - 性能测试, 300
  - 速度, 314
  - 子类, 25
  - 视图测试与, 154
  - Webrat, 223-234
- 中断钩子, 312
- 无效对象, 52
- is_a?, 110, 124
- is_a?(), 125, 203
- is_at_least(), 178
- is_at_most(), 178
- is_equal_to(), 178
- io(), 161, 191, 198

### J

- Jabber, 313
- Jasmine, 158-167
  - jasmine gem, 158
  - jasmine.yml 文件, 159, 163
  - jasmine_runner.rb 文件, 159
- JavaScript, 155-167
  - Capybara 与, 224, 232
  - Cucumber 标记与, 253
  - Webrat 与, 232
- jQuery, 161
- jQuery, 167
- JRuby, 232, 316

### K

- KDE 环境, 313
- 键
  - 关联, 40
  - YAML, 39
- kind_of?, 193
- kind_of?, 125, 177, 203
- 已知错误测试, 74

### L

- -l 选项, 307
- 遗留代码测试, 282-297
- 遗留数据库, 290
- let(), 190-196
- libffi, 225
- 限制
  - Capybara 和 Webrat, 227
  - Cucumber, 252
  - 测试, 307-309, 314
- 行覆盖率, 259
  - 另请参阅 测试覆盖率
- -line_number 选项, 307
- Linux
  - Autotest, 313
  - Capybara 与, 225
  - Webrat 与, 225, 228
- 定位器, 226
- 日志, 281
- 日志分析器, 305
- 登录, 222
- login_as, 94
- login_as_one(), 54
- 登录
  - 添加到测试, 135
  - Cucumber, 251
  - 使用 Devise, 53
  - 伪造, 56
  - 多个会话与, 222
  - RESTful Authentication, 94
- 长测试, 274
  - 另请参阅 加速测试
- 循环测试和编码, 20, 51, 68, 252, 299

### M

- Mac OS X
  - Autotest, 311, 313
  - 安装 Capybara 和 Webrat, 225
  - Rcov 安装, 260
- Machinist, 87
  - 邮件对象, 148
  - 另请参阅 电子邮件测试
- mime_type, 92
- mime_response(), 152
- 映射, 312
- mock(), 193, 212
- 匹配器对象, 181
- 匹配器
  - Capybara 和 Webrat, 231
  - 控制器测试, 203
  - Jasmine, 162
  - 模拟对象语句, 113, 123, 196
  - RSpec, 191-196, 200, 202, 211
  - Shoulda, 176-182
    - 桩, 109
  - 主体, 198
- 匹配器 DSL, 211
- matches(), 193
- matchers?, 182, 212
- maximum 选项, 143
- McAnally, Jeremy, 170
- 已分配内存, 302
- Autotest 的菜单插件, 313
- Meszaros, Gerard, 101
  - method => value(), 121
  - method 键, 138
  - method 选项, 227
- MIME 类型, 132, 177, 226
  - minimum 选项, 143
  - 微型测试, 25
  - 缺失值, 133
- Mocha, 103-126
  - 与其他包相比, 118-125
  - 使用的控制器测试, 136
  - 创建模拟对象, 112
  - 安装, 103
  - 方法, 104, 108, 114
  - 指定调用次数, 114
  - 间谍, 136
  - 桩, 103-112
- Mocha 期望对象, 105
- 模拟对象, 20, 101-126
  - 优势, 116
  - BDD 与, 114
  - 方法调用链, 125
  - 控制器测试与, 67, 136
  - 创建, 112, 194
  - 定义, 101
  - 期望, 121
  - 过滤, 123, 196
  - 准则, 117
  - 独立性与, 273
  - Jasmine, 163
  - 遗留代码与, 291-296
  - 包, 103, 118-125, 293
  - 问题, 116
  - 使用其删除依赖项, 291-296
  - 鲁棒性, 277
  - RSpec, 194, 202
  - 桩, 103–112, 117
  - 拆卸与, 32
  - 测试速度与, 314
- mock(), 112, 122
- mock_active_record(), 111
- mock_everything!, 278
- mock_model(), 202
- mock_obj 类, 194
- mock_project(), 204
- MockExpectationError, 102
- mock_name(), 10, 113
- mocky_weight(), 113
- 模型测试, 72–80
  - 控制器测试与, 135
  - 目录, 33
  - 鲁棒性, 277
  - RSpec, 201
  - 速度, 314
  - 与单元测试相比, 73
  - 演练, 42–60
  - 另请参阅 单元测试
- 模型, 创建, 39
- 多行字符串, 82
- 集成测试中的多部分交互, 218
- 多个同级对象, 92
- 集成测试中的多用户交互, 220
- MySQL, 85, 306

### N

- -n 选项, 265
- Naik, Pratik, 306
- 名称属性测试, 141, 143
- 名称列, 303
- 命名作用域, 67, 74, 78
- named_scope, 68, 78
- 名称
  - 固件, 83
  - 模型, 39
  - 测试, 25, 183, 274
  - 测试清晰度与, 274
  - 测试数据, 62
- negative_failure_message(), 182
- 嵌套
  - assert_select(), 145
  - 内容, 172
  - Jasmine, 161
  - RSpec 块, 190
- NetBeans, 38
- 网络服务器, 299, 319
- never(), 114, 122
- new_from_params(), 210
- new_instances(), 124
- new_record(), 125, 202
- NewRelic, 305
- Nicklas, Jonas, 224
- nil 变量, 92, 104
- nil?, 193
- --no-color 选项, 265
- --no-colors 选项, 265
- Nokogiri XML 解析器, 225
- 非 ASCII 字符, 25
- not 修饰符, 144
- No(), 110, 123
- not(), 161
- 通知, 313
- 数值, 124

### O

- -o DIR 选项, 266
- 已分配对象, 302
- of-type 修饰符, 144
- once(), 114, 122, 196
- 单一断言测试，另请参阅 单行测试
- 单行测试匹配器, Shoulda, 176–182
- --only-uncovered 选项, 265
- open_session(), 220
- 外发电子邮件测试, 146
- --output DIR 选项, 266
- output_buffer 变量, 151
- 自外向内测试, 19
- 覆盖
  - ActiveRecord::Base#columns, 314
  - 工厂中的默认值, 90
  - 遗留代码中的方法, 294
  - render(), 205

### P

- p0, 280
- 并行测试, 318
- parallel_tests gem, 318
- 参数
  - 控制器测试与, 130, 132
  - 集成测试, 217
  - 模拟, 45
  - 桩, 108–112
- params 哈希, 45, 130, 207
- 父/子上下文, 172
- 父/子修饰符, 144
- :partial 值, 133
- 局部模板, 133
- 路径, 226
- :path 键, 138
- path_to, 247, 249
- 路径, 指定, 247
- 挂起块, 191
- 挂起的迁移, 35
- pending(), 191
- 性能测试, 34, 37, 298-306
- 性能, 测试, 298, 307-320
- persisted?, 202
- 管道字符, 82
- 插件测试, 38
- POST 模拟, 45
- post, 129, 130
- put(), 280
- 谓词方法, 193, 211
- 前缀, 228
- 预分叉块, 317
- 展示器对象, 154
- 美化输出, 280
- 打印 response_body, 281
- 打印语句, 280, 311
- 生产环境, 284, 305
- 性能分析测试, 37, 299, 302-306
- project_id, 55
- 项目, 99
- ProjectsControllerTest, 54
- 代理
  - Double Ruby, 137
  - 带期望的模拟对象, 122
- 伪哈希变量, 129, 134
- 伪类修饰符, 144
- put(), 129, 130
- put(), 280

### Q

- 质量, 测试, 270-281
  - 另请参阅 测试覆盖率
- 查询字符串, 138
- :quit 钩子, 312
- 引号, YAML 字符串解析, 82

### R

- rack_test 驱动程序, 233
- RackTest 驱动程序, 233
- 单选按钮, 227
- Rails 指南, 302
- rails huddle, 321
- rails new_huddle(), 321
- --rails 选项, 266
- Rails 救援手册, 282, 288
- Rails 版本, 25
- rails_logger_error(), 281
- rails_rcov 插件, 261
- 引发的异常, 106, 109, 121, 195
- raise(), 106, 113, 121
- rake 任务, 37
- rake cucumber, 239, 241
- rake cucumber:all, 241
- rake cucumber:rerun, 241, 309
- rake cucumber:wip, 241, 253
- rake jasmine, 159
- rake jasmine:ci, 159
- rake parallel:features, 319
- rake parallel:spec, 319
- rake spec, 209
- rake spec:cucumber, 320
- rake spec:rcov:cucumber, 320
- Rake 任务
  - 默认, 37, 209
  - 并行测试, 319
  - 挂起的迁移与, 35
  - 性能分析测试, 303
  - Rcov, 261
  - 最近文件, 307
  - 重新运行失败的测试, 309
  - RSpec, 189
  - Specjour, 320
  - 教程, 268
- rake test, 另请参阅 Rake 任务
- rake test:benchmark, 37
- rake test:clobber_rcov, 261
- rake test:coverage, 268
- rake test:functionals, 37
- rake test:integration, 37
- rake test:plugins, 38
- rake test:profile, 37, 303
- rake test:rcov, 261
- rake test:recent, 37, 307
- rake test:uncommitted, 37, 307
- rake test:units, 37
- ran_command 钩子, 312
- 随机数, 272
- Rcov, 258-269, 313
- rcov 变量, 267
- Rcov::RcovTask 类, 268
- rcov.opts 变量, 267
- RCOVOPT 变量, 265




- 最近的任务，307
- :redirect 值，133
- redirect_to，217
- 重定向
  - 控制器测试和，133
  - 伪造登录，57
  - 集成测试和，217
  - 遗留代码，293
- REE (Ruby Enterprise Edition)，316
- 重构
  - 文档和，19
  - Huddle 测试，47
  - 遗留代码，283
  - 需求，45
  - 重新测试和，68
- regexp_options()，110, 123
- 回归，18, 310
- 正则表达式
  - 断言，28
  - 字段标识符和，226
  - 在存根中的匹配，110, 123
  - 路径匹配，248
- Rcov，265
- RSpec，307
- 步骤定义和，240
- 视图测试和，140
- 视图测试与，142
- Webrat 和，226
- 关系
  - 工厂和，91
  - 模型测试和，74
- 夹具和工厂中的相对日期，96
- 相关性，260
- reload()，48, 111
- 重新加载测试对象，48
- 移除依赖，288-296
- 另见 独立性，测试
- render()，205
- render_template()，179
- render_views 标签，166
- rendered()，206
- RenderTemplateMatcher，181
- 可重复性，测试，272
- replo()，157
- @reporting 场景，253
- @request 变量，129
- 请求规格，208
- 请求语句，34
- @require.rb，309
- 重新运行失败的测试，309

- :reset 钩子，312
- 重置
  - Autotest，310
  - 夹具数据，36
- @response 变量，129
- @response_body 变量，129, 141, 151
- RESTful 身份验证，94
- RESTful 路由，131, 134, 138, 249
- returns()，105, 113, 184
- returns_false()，184
- returns_nil()，184
- returns_true()，184
- RJS，156
- 鲁棒性，测试，276
- 罗斯福，富兰克林，17
- 根修饰符，144
- 根目录，307
- route_to()，207
- 路由测试，137
  - 控制器测试和，131
  - Cucumber，249
  - RSpec，207
  - Shoulda 和，177
- RR，另见 Double Ruby
- RSpec，186-213
  - 上下文，190, 315
  - 控制器测试，203
  - 计数代码，266
  - Cucumber 和，205
  - 自定义匹配器，211-213
  - Devise 和，323
  - 电子邮件测试，148
  - 辅助方法，206, 207
  - 安装，188, 200
  - let()，196-199
  - 限制测试，307
  - 匹配器，191-196, 202, 231
  - 模拟库，103, 118-125, 194
  - 模拟对象，202
  - 模型测试，201
  - 并行测试，319
  - Rcov 和，267
  - 请求规格，208
  - 路由测试，138, 207
  - Shoulda 集成，173
  - Shoulda 匹配器和，213
  - Spork，318
  - 存根，195
  - 测试速度，314
  - 测试风格和，209
  - 视图测试，205

- .rspec 文件，189
- 《RSpec 图书》，188
- rspec 命令，209, 307
- --spec 选项，236
- rspec -p，314
- rspec rails gem，188, 199
- Ruby
  - 补丁，302
  - 版本，25, 316
- Ruby Eigenclasses，97
- Ruby JavaScript，另见 RJS
- Ruby 版本管理器，另见 RVM
- ruby-prof，34, 300
- RubyMine，38
- run_all_when_everything_filtered_attribute，308
- run_command 钩子，312
- RVM，302, 322

### S

- 安全，121
- 示例数据，另见 夹具
- --save FILE 选项，266
- save()，89
- save()，114, 203
- save_and_open_page()，228, 281
- save_fixture()，166
- 脚手架，106, 284, 325
- 场景，Cucumber，238
- 作用域，命名，67, 74, 78
- script/generate integration_test，34
- script/generate performance_test，34
- script/generate feature，237
- Scrum，42
- 另见 Huddle
- 接缝，293-296
- 安全
  - 控制器测试，130, 132
  - 辅助方法，55
  - Huddle 示例，53-60
  - 视图测试和，139
- 塞弗，杰森，268
- select()，228
- select_date()，228
- select_datetime()，228
- select_time()，228
- 选择器修饰符，143-146
- Selenium，156, 159, 224, 232, 253
- Selenium 驱动程序，233
- %self 列，303
- self 列，303
- self% 行，304
- self()，222
- 序列，属性，90
- 会话变量，129, 131, 134, 204
- session()，218
- 会话
  - Cucumber 和，251
  - 多个，220
  - 集成测试中的值，218
- 设置，29-32
  - 块，31
  - 控制器测试，130
  - 数据，26
  - 重复，30, 172
  - 遗留代码测试，283
  - login_as_one()，54
  - RSpec，190
  - 在测试过程中，36
  - 另见 上下文
- setup()，30, 170
- setup_methods.rb 文件，32
- should allow_mass_assignment_of()，178
- should allow_value()，178
- should assign_to()，177
- should be_kind_of()，193
- should be_close()，192
- should be_false，192
- should be_nil，193
- should be_redirect，203
- should be_routable()，207
- should be_success，203
- should be_true，192
- should belong_to()，178
- should change()，192
- should ensure_inclusion_of()，178
- should ensure_length_of()，178
- should eq()，192
- should have()，193
- should have_and_belong_to_many()，178
- should have_at_least()，194
- should have_at_most()，194
- should have_many()，178
- should have_one()，178
- should have_sent_email()，179
- should match()，192
- should not be_routable()，207
- should raise_error()，192
- should redirect_to()，177, 203
- should render_template()，177, 203
- should render(:view)，204
- should render_with_layout()，177

- should respond_with()，177
- should respond_with_content_type()，177
- should route()，177
- should satisfy()，192
- should set_session()，177
- should set_the_flash()，177
- should validate_acceptance_of()，178
- should validate_numericality_of()，178
- should validate_presence_of()，178
- should validate_uniqueness_of()，178
- should()，173, 176, 192, 198, 212
- should_not()，176, 192, 213
- should_not_have_many()，176
- should_not_receive()，122
- should_receive()，121, 123, 195
- Shoulda，169–185
  - 上下文，315
  - 电子邮件测试，148
  - RSpec 和，213
- show()，65
- 模拟
  - 控制器调用，130
  - 文件附件，226
  - 登录，251
  - 集成测试中的多部分交互，218
  - 集成测试中的多用户交互，220
- 单行测试
  - 优势，46
  - 模型测试，75
  - RSpec，191
  - Shoulda，169, 173, 183
- 速度，315
- Smarl，313
- --sort OPTION 选项，266
- --sort-reverse 选项，266
- 版本控制，284
- span 子元素，146
- spec 目录，159, 189
- spec_to_file，314
- --spec-only 选项，266
- spec/views，209
- spec/controllers，209
- spec/helpers，209
- spec/lib，209
- spec/models，209
- speccov 任务，267
- spec:requests，209
- spec:routing，209
- spec_helper.rb 文件，189, 317

- specify，191, 198
- Specjour，319
- 规格
  - 定义，187
  - 过滤，308
  - 请求规格，208
  - 编写，191
  - 另见 RSpec
- 加速测试，313–320
- 间谍，136, 163
- 探测模式，20
- Spork，316–318
  - spork gem，317
  - Spork.each_run 块，317
  - Spork.prefork 块，317
- spyOn()，163
- SQL 数据库
  - ActiveRecord 对象测试，72–80
  - 性能测试和，306
- SQLite，306
- src 属性，143
- HTTP 状态码，133
- 状态报告，另见 Huddle
- status_reports_controller_test.rb，44
- StatusReportsController，44
- StatusReportsControllerTest，54
- 斯特德曼，JB，165
- 步骤定义，240–251, 254
- StoryRunner，255
- 字符串
  - 视图测试与，142
  - YAML 解析，82
- stub()，103, 195
- stub_everything()，104
- stub_model()，203
- 存根，103–112
  - 控制器测试与，136
  - 创建，119
  - 定义，102
  - 工厂和，90
  - 指南，117
  - 遗留代码和，291
  - 方法，103
  - 与模拟对象相比，117
  - 参数和，108–112
  - RSpec，195, 202
  - 超时，97
- stubs()，104
- 子类，测试位置，25
- subject()，198
- 主体，196–199

### T

- -t 选项，266
- -t 选项，266
- 表格
  - Cucumber，239, 242
  - Capybara 中的匹配器方法，231
- -tags 选项，252
- 标签，Cucumber，241, 252, 309
- 任务期望，136
- 同义反复，277, 292
- 泰勒，斯科特，87
- TDD (测试驱动开发)
  - 验收测试和，223
  - 优势，14
  - 好处，18
  - Cucumber 和，245, 255
  - 目标，186
  - 集成测试和，216, 223
  - 局限性，19
  - 格言，21
  - 概述，16
  - 性能和，299, 320
  - 术语，186, 270
  - 用途，17
  - 视图测试在，154
  - 另见 循环测试和编码
- 清理
  - 上下文和，170
  - 独立性和，272
  - 方法，31
  - RSpec，190
  - 在测试过程中，26, 36
  - 另见 上下文
- teardown!，31, 170
- 模板
  - HTTP 响应代码，133
  - 视图，203
- 临时文件，302
- 测试覆盖率，258-269
  - 另见 测试，质量
- 测试目录，32, 287

- 测试替身，101, 122
  - 另见 模拟对象
- 测试环境，305
- 测试运行器，299, 316-320
- 测试服务器，299, 316-320
- test()，24
- 测试驱动开发，另见 TDD
- (测试驱动开发)
- 测试驱动的探索，285-288
- 测试下一模式，20, 252, 299
- --test-unit-only 选项，266
- Test::Unit 2.0，25
- Test::Unit::TestCase 父类，25
- test/test.rcv，261
- Test::Unit 库
  - 基本测试，24
  - 限制测试，307
  - 方法，27
  - 模型测试和，72
  - test_helper.rb 文件，31, 33, 306
- test_should_actually_work()，173
- TestBed，183, 184
- testbed()，184
- 测试
  - 原则，52
  - 流程概述，26, 34
  - 质量，270-281
- Test::Response 对象，152
- :text 选项，63, 142, 231
- --text-coverage-diff FILE 选项，266
- --text-report 选项，266
- --text-summary 选项，266
- text_or_file_or_jd 变量，227
- Then 场景部分，239, 254
- then()，106
- this.actual，162
- this.after()，162
- ThoughtBot，87
- --throw 选项，265, 266
- --through 选项，84
- 抛出断言，29
- 时间
  - 比较，99
  - 在 Capybara 和 Webrat 中选择，228
  - 另见 日期
- Time 类，99
- 时间数据
  - 夹具，95-99
  - 独立性和，272
- Time.now()，97




### T

- Timecop, 97, 273
- Timecop.freeze, 98
- Timecop.travel, 98
- timeo, 114, 122
- 时间戳, 97, 311
- to, 177, 179
- to_date, 48, 99
- to_datetime, 99
- to_param, 132
- to_params, 125
- to_s, 46, 99
- to_time, 99
- toBeFalse, 162
- toBeGreaterThan, 162
- toBeLessThan, 162
- toBeNil, 162
- toBeTruthy, 162
- toContain, 162
- toEqual, 161, 162
- toHaveBeenCalled, 164
- toHaveBeenCalledWith, 164
- toMatch, 162
- 顶部位置, 157
- 总列, 303
- 总行, 304
- 事务，fixtures 和, 85
- travel, 98
- 故障排除, 278-281
- Trupanio, John, 97
- twilio, 114, 122, 196

### U

- Ubuntu Linux, 225
- unchecked, 228
- 未完成的任务, 37, 307
- 单元/辅助文件, 33
- 单元测试
  - 命令, 37
  - 目录, 33
  - 遗留代码, 286
  - 局限性, 20
  - 另见模型测试
- 非侵入式 JavaScript 风格, 158
- 更新, 106
- update_attributes, 114, 203
- updated_at 属性, 97
- url_convertible, 177
- url_for, 153, 217
- URLs, 228, 243, 247
- 用户面向测试，另见视图测试
- @user_id.to_s, 132
- @user_to_param, 132
- user.yml 文件, 38
- 用户引用和关联, 47
- user_id, 伪造的, 56
- user_test.rb 文件, 33
- @userpage 场景, 253
- users_symbol, 94
- users_controller.rb 文件, 33
- UsersController 类, 33
- UsersControllerTest 类, 33

### V

- 验证, 52
- validates_presence_of, 49, 52
- 验证
  - 自定义, 52
  - 工厂和, 89
  - 视图测试中的表单元素, 63
  - 模型测试和, 74
  - 验证的问题, 49
- 值属性测试, 141
- 值，工厂和, 89
- Van der Auwera, Nathan, 308
- 验证，该, 184
- 验证应用程序, 20
- 版本, 25
- via_redirect, 217
- 视图局部模板, 62
- 视图测试, 139-154
  - 控制器测试和, 128
  - Cucumber 和, 245
  - 与...的困难, 19
  - 目标, 139
  - 辅助方法, 148-153
  - JavaScript, 155-167
  - Rev, 262
  - 健壮性, 277
  - RSpec, 205
  - 在 TDD 过程中, 154
  - 提示, 61, 140
  - 逐步演示, 61-70
- 视图, 206
- 可视选项, 231
- valid(), 228, 243

### W

- wait_column, 303
- 等待周期, 233
- 等待钩子, 311
- wait_time, 301
- Wattr, 232
- Web 步骤, 249
- Webrat, 223-234
  - Cucumber 安装和, 235
  - 调试, 281
  - 安装, 206
  - 请求规范和, 208
  - --webroot 选项, 236
  - Webrat wiki, 232
- whatever?(), 193
- When 场景部分, 239, 254
- White, Solomon, 249
- 白盒测试, 285, 286
- Windows
  - Autotest, 313
  - Rcov 安装, 261
- @wip, 241
- with(), 108, 113, 123, 177, 195
- with_any_of(), 123
- with_body(), 179
- with_child_of(), 177
- with_no_args(), 123
- with_subject(), 179
- within(), 231
- 工作流，测试, 34
- Working Effectively with Legacy Code, 282, 290

### X

- xhr(), 129, 131, 217
- xml?(), 131
- XML 解析器，Nokogiri, 225
- XPath, 226, 230, 231
- --xrefs 选项, 266
- xUnit Test Patterns, 101

### Y

- y(), 280
- YAML 文件, 38, 81, 280
- YAML 语法, 82
- Yandell, Pete, 87

### Z

- Zebra, 183
- zero_or_more_times(), 122

## The Pragmatic Bookshelf

平装书和无 DRM 电子书均有提供，我们的书籍旨在帮助您保持领先。以下书籍截至 2011 年 1 月已出版：请务必访问我们的网站 pragprog.com 了解更新的书目。

| 书名 | 年份 | ISBN | 页数 |
| :--- | :--- | :--- | :--- |
| Advanced Rails Recipes: 84 New Ways to Build Stunning Rails Apps | 2008 | 9780978739225 | 464 |
| Agile Coaching | 2009 | 9781934356432 | 248 |
| Agile Retrospectives: Making Good Teams Great | 2006 | 9780977616640 | 200 |
| Agile Web Development with Rails | 2009 | 9781934356166 | 792 |
| Arduino: A Quick-Start Guide | 2011 | 9781934356661 | 275 |
| Beginning Mac Programming: Develop with Objective-C and Cocoa | 2010 | 9781934356517 | 300 |
| Behind Closed Doors: Secrets of Great Management | 2005 | 9780976694021 | 192 |
| Best of Ruby Quiz | 2006 | 9780976694076 | 304 |
| Cocoa Programming: A Quick-Start Guide for Developers | 2010 | 9781934356302 | 450 |
| Core Animation for Mac OS X and the iPhone: Creating Compelling Dynamic User Interfaces | 2008 | 9781934356104 | 200 |
| Core Data: Apple's API for Persisting Data on Mac OS X | 2009 | 9781934356326 | 256 |
| Data Crunching: Solve Everyday Problems using Java, Python, and More | 2005 | 9780974514079 | 208 |
| Debug It! Find, Repair, and Prevent Bugs in Your Code | 2009 | 9781934356289 | 232 |
| Design Accessible Web Sites: 36 Keys to Creating Content for All Audiences and Platforms | 2007 | 9781934356029 | 336 |
| Desktop GIS: Mapping the Planet with Open Source Tools | 2008 | 9781934356067 | 368 |
| Domain-Driven Design Using Naked Objects | 2009 | 9781934356449 | 375 |
| Driving Technical Change: Why People on Your Team Don't Act on Good Ideas, and How to Convince Them They Should | 2010 | 9781934356609 | 200 |
| Enterprise Integration with Ruby | 2006 | 9780976694069 | 360 |
| Enterprise Recipes with Ruby and Rails | 2008 | 9781934356234 | 416 |
| Everyday Scripting with Ruby: for Teams, Testers, and You | 2007 | 9780977616619 | 320 |
| ExpressionEngine 2: A Quick-Start Guide | 2010 | 9781934356524 | 250 |
| From Java to Ruby: Things Every Manager Should Know | 2006 | 9780976694090 | 160 |
| FXRuby: Create Lean and Mean GUIs with Ruby | 2008 | 9781934356074 | 240 |

| 书名 | 年份 | ISBN | 页数 |
|---|---|---|---|
| GIS for Web Developers: Adding Where to Your Web Applications | 2007 | 9780974514093 | 275 |
| Google Maps API: Adding Where to Your Applications | 2006 | PDF-Only | 83 |
| Grails: A Quick-Start Guide | 2009 | 9781934356463 | 200 |
| Groovy Recipes: Greasing the Wheels of Java | 2008 | 9780978739294 | 264 |
| Hello, Android: Introducing Google's Mobile Development Platform | 2010 | 9781934356562 | 320 |
| HTML5 and CSS3: Develop with Tomorrow's Standards Today | 2010 | 9781934356685 | 280 |
| Interface Oriented Design | 2006 | 9780976694052 | 240 |
| iPad Programming: A Quick-Start Guide for iPhone Developers | 2010 | 9781934356579 | 248 |
| iPhone SDK Development | 2009 | 9781934356258 | 576 |
| Land the Tech Job You Love | 2009 | 9781934356265 | 280 |
| Language Implementation Patterns: Create Your Own Domain-Specific and General Programming Languages | 2009 | 9781934356456 | 350 |
| Learn to Program | 2009 | 9781934356364 | 240 |
| Manage It! Your Guide to Modern Pragmatic Project Management | 2007 | 9780978739249 | 360 |
| Manage Your Project Portfolio: Increase Your Capacity and Finish More Projects | 2009 | 9781934356296 | 200 |
| Mastering Dojo: JavaScript and Ajax Tools for Great Web Experiences | 2008 | 9781934356111 | 568 |
| Metaprogramming Ruby: Program Like the Ruby Pros | 2010 | 9781934356470 | 240 |
| Modular Java: Creating Flexible Applications with OSGi and Spring | 2009 | 9781934356401 | 260 |
| No Fluff Just Stuff 2006 Anthology | 2006 | 9780977616664 | 240 |
| No Fluff Just Stuff 2007 Anthology | 2007 | 9780978739287 | 320 |
| Pomodoro Technique Illustrated: The Easy Way to Do More in Less Time | 2009 | 9781934356500 | 144 |
| Practical Programming: An Introduction to Computer Science Using Python | 2009 | 9781934356272 | 350 |
| Practices of an Agile Developer | 2006 | 9780974514086 | 208 |
| Pragmatic Guide to Git | 2010 | 9781934356722 | 168 |
| Pragmatic Guide to JavaScript | 2010 | 9781934356678 | 150 |
| Pragmatic Guide to Subversion | 2010 | 9781934356616 | 150 |
| Pragmatic Project Automation: How to Build, Deploy, and Monitor Java Applications | 2004 | 9780974514031 | 176 |
| Pragmatic Thinking and Learning: Refactor Your Wetware | 2008 | 9781934356050 | 288 |
| Pragmatic Unit Testing in C# with NUnit | 2007 | 9780977616671 | 176 |

| 书名 | 年份 | ISBN | 页数 |
|---|---|---|---|
| Pragmatic Unit Testing in Java with JUnit | 2003 | 9780974514017 | 160 |
| Pragmatic Version Control using CVS | 2003 | 9780974514000 | 176 |
| Pragmatic Version Control Using Git | 2008 | 9781934356159 | 200 |
| Pragmatic Version Control using Subversion | 2006 | 9780977616657 | 248 |
| Programming Clojure | 2009 | 9781934356333 | 304 |
| Programming Cocoa with Ruby: Create Compelling Mac Apps Using RubyCocoa | 2009 | 9781934356197 | 300 |
| Programming Erlang: Software for a Concurrent World | 2007 | 9781934356005 | 536 |
| Programming Groovy: Dynamic Productivity for the Java Developer | 2008 | 9781934356098 | 320 |
| Programming Ruby: The Pragmatic Programmers' Guide | 2004 | 9780974514055 | 864 |
| Programming Ruby 1.9: The Pragmatic Programmers' Guide | 2009 | 9781934356081 | 944 |
| Programming Scala: Tackle Multi-Core Complexity on the Java Virtual Machine | 2009 | 9781934356319 | 250 |
| Prototype and script.aculo.us: You Never Knew JavaScript Could Do This! | 2007 | 9781934356012 | 448 |
| Rails for .NET Developers | 2008 | 9781934356203 | 300 |
| Rails for PHP Developers | 2008 | 9781934356043 | 432 |
| Rails Recipes | 2006 | 9780977616602 | 350 |
| Rapid GUI Development with QtRuby | 2005 | PDF-Only | 83 |
| Release It! Design and Deploy Production-Ready Software | 2007 | 9780978739218 | 368 |
| Scripted GUI Testing with Ruby | 2008 | 9781934356180 | 192 |
| Seven Languages in Seven Weeks: A Pragmatic Guide to Learning Programming Languages | 2010 | 9781934356593 | 300 |
| Ship It! A Practical Guide to Successful Software Projects | 2005 | 9780974514048 | 224 |
| SQL Antipatterns: Avoiding the Pitfalls of Database Programming | 2010 | 9781934356555 | 352 |
| Stripes ... and Java Web Development Is Fun Again | 2008 | 9781934356210 | 375 |
| Test-Drive ASP.NET MVC | 2010 | 9781934356531 | 296 |
| TextMate: Power Editing for the Mac | 2007 | 9780978739232 | 208 |
| The Agile Samurai: How Agile Masters Deliver Great Software | 2010 | 9781934356586 | 280 |
| The Definitive ANTLR Reference: Building Domain-Specific Languages | 2007 | 9780978739256 | 384 |
| The Passionate Programmer: Creating a Remarkable Career in Software Development | 2009 | 9781934356340 | 232 |
| The RSpec Book: Behaviour-Driven Development with RSpec, Cucumber, and Friends | 2010 | 9781934356371 | 448 |





| 标题 | 年份 | ISBN | 页数 |
|---|---|---|---|
| ThoughtWorks 文集 | 2008 | 9781934356142 | 240 |
| Ubuntu Kung Fu：技巧、窍门、提示和黑客 | 2008 | 9781934356227 | 400 |
| 面向开发者的 Web 设计：程序员的设计工具与技术指南 | 2009 | 9781934356135 | 300 |

## 更多图书

### 闪电敏捷

最好的敏捷书籍不是一本书：闪电敏捷是一副独特的索引卡片，可以整齐地放进你的口袋。你可以把它们贴在墙上。铺在项目桌上。午餐时弄上污渍。这些卡片是用来使用的，而不仅仅是阅读。

**闪电敏捷：敏捷软件开发速学**
杰夫·朗格和蒂姆·奥廷格
(110 页) ISBN：978-1-93435-671-5。15.00 美元
http://pragprog.com/titles/olag

![](img/b5d1ad26fb7b499c4df4d2a46566437c_348_0.png)

### 敏捷武士

面对规模宏大的软件项目？厌倦了过度承诺却交付不足？进入敏捷武士的道场，敏捷专家乔纳森·拉斯穆森将向你展示如何启动、执行并交付你的敏捷项目。你将了解敏捷软件交付的真正运作方式，以及如何帮助团队快速实现敏捷，同时在过程中享受乐趣。

**敏捷武士：敏捷大师如何交付优秀软件**
乔纳森·拉斯穆森
(275 页) ISBN：9781934356586。34.95 美元
http://pragprog.com/titles/jtrap

![](img/b5d1ad26fb7b499c4df4d2a46566437c_348_1.png)

## 更多图书

### 调试它！

《调试它！》将为你提供工具、技术和方法，帮助你自信地应对任何 Bug。这些专业调试的秘诀将照亮 Bug 生命周期的每一个阶段：从构建易于调试的软件，到 Bug 检测、复现和诊断，再到最终修复的部署。无论你是编写 Java 还是汇编语言，针对服务器还是嵌入式微控制器，或是使用敏捷还是传统方法，都能学到更好的调试技巧。

**调试它！：在代码中查找、修复和防止 Bug**
保罗·布彻
(232 页) ISBN：978-1-9343562-8-9，34.95 美元
http://pragprog.com/titles/pbdp

![](img/b5d1ad26fb7b499c4df4d2a46566437c_349_0.png)

### SQL 反模式

如果你正在编写存储数据的应用程序，那么很可能你正在使用 SQL，无论是直接使用还是通过映射层。但大部分被使用的 SQL 效率低下、难以维护，有时甚至完全错误。本书向你展示所有常见错误，然后引导你了解最佳修复方法。不仅如此，它还向你展示这些修复背后的原理，让你在过程中深入了解关系型数据库。

**SQL 反模式：避免数据库编程的陷阱**
比尔·卡温
(300 页) ISBN：978-19343565-5-5，34.95 美元
http://pragprog.com/titles/bksqla

![](img/b5d1ad26fb7b499c4df4d2a46566437c_349_1.png)

## 更多图书

### Arduino：快速入门指南

Arduino 是一个开源平台，让 DIY 电子项目比以往任何时候都更简单。没有电子经验的读者也能在几分钟内制作出自己的第一个小装置。本书针对全新 Arduino Uno 电路板进行了更新，提供了构建通用遥控器、动作感应游戏控制器以及许多其他有趣实用项目的逐步说明。

![](img/b5d1ad26fb7b499c4df4d2a46566437c_350_0.png)

**Arduino：快速入门指南**
米克·施密特
(275 页) ISBN：9781934356661。35.00 美元
http://pragprog.com/titles/msard

### HTML5 和 CSS3

HTML5 和 CSS3 是 Web 开发的未来，但你无需等待即可开始使用它们。尽管规范仍在开发中，许多现代浏览器和移动设备已经支持 HTML5 和 CSS3。本书将帮助你快速掌握当前可用的新 HTML5 元素和 CSS3 特性，而向后兼容的解决方案确保你不会让旧版浏览器的用户被落下。

![](img/b5d1ad26fb7b499c4df4d2a46566437c_350_1.png)

**HTML5 和 CSS3：今天就使用明天的标准进行开发**
布赖恩·P·霍根
(280 页) ISBN：9781934356685。33.00 美元
http://pragprog.com/titles/bh5

## 实用程序员书架

实用程序员书架推出的图书均由开发者为开发者编写。这些书籍延续了广为人知的《程序员修炼之道》风格，并继续获得奖项和热烈好评。随着开发变得越来越困难，实用程序员将推出更多书籍和产品，帮助你保持竞争优势。

## 在线访问我们

- **《Rails 测试处方》主页**
  http://pragprog.com/titles/fr_ltp
  本书的源代码、勘误表和其他资源。欢迎给我们反馈！

- **注册更新**
  http://pragprog.com/updates
  当有更新和新书发布时接收通知。

- **加入社区**
  http://pragprog.com/community
  阅读我们的博客，参与在线讨论，加入我们的邮件列表，与我们的 Wiki 互动，并从其他实用程序员的经验中受益。

- **新书与推荐**
  http://pragprog.com/news
  查看最新的实用程序员动态、新书及其他产品。

## 购买本书

如果你喜欢这本电子书，也许想要一本纸质版。本书可在我们的商店购买：pragprog.com/titles/fr_ltp

## 联系我们

- 在线订购：www.pragprog.com/catalog
- 客户服务：support@pragprog.com
- 非英文版本：translations@pragprog.com
- 实用程序员教学：academic@pragprog.com
- 作者提案：proposals@pragprog.com
- 联系我们：1-800-699-PROG (+1 919 847 3884)

