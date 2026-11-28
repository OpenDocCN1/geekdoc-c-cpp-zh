

## 之所以行不通，是因为我并不确定它是否可行。

即使无法完成，你仍然可以承诺采取一些能让你更接近目标的行动。弄清楚它是否可行，本身也可以是你承诺采取的一项行动！

与其承诺在发布前修复所有剩余的25个bug（这可能做不到），不如承诺采取这些能让你更接近目标的具体行动：

- 逐一排查所有25个bug，并尝试重现它们。
- 与发现每个bug的QA坐下来，查看该bug的复现过程。
- 花掉本周所有时间，尝试修复每个bug。

## 之所以行不通，是因为有时我就是做不到。

这种情况会发生。可能会发生意外，这就是生活。但你仍然希望达到预期。在这种情况下，是时候尽快更改预期了。

如果你无法履行承诺，最重要的是要尽早向承诺对象拉响警报。

你越早向所有利益相关者拉响警报，团队就越有可能有时间停下来，重新评估当前采取的行动，并决定是否可以做些什么或做出改变（例如，在优先级方面）。这样做，你的承诺仍然可以履行，或者你可以改为另一个承诺。

一些示例如下：

- 如果你和同事约好中午在市中心咖啡馆见面，却被堵在路上，你怀疑自己无法履行准时到场的承诺。你一意识到可能会迟到，就可以立即给同事打电话告知。也许你可以找个更近的地方见面，或者推迟会议。

- 如果你承诺解决一个你认为可以解决的bug，但后来发现这个bug比之前想象的要糟糕得多，你可以拉响警报。团队随后可以决定采取什么行动来履行该承诺（结对编程、针对潜在解决方案进行尖峰调研、头脑风暴），或者更改优先级，让你去处理另一个更简单的bug。

这里有一个重要的观点：如果你不尽早向任何人说明潜在问题，你就没有给任何人机会来帮助你履行承诺。

## 总结

建立一种承诺语言可能听起来有点可怕，但它可以帮助解决程序员今天面临的许多沟通问题——估算、截止日期以及面对面沟通中的失误。人们会把你视为一位言行一致的严肃开发者，这是我们行业中所能期望的最好的事情之一。

~~~

## 学习如何说“是”

我请Roy贡献那篇文章，因为它触动了我的内心。我一直在宣扬学习如何说“不”，但学习如何说“是”同样重要。

## “尝试”的另一面

让我们想象一下，Peter负责对评分引擎进行一些修改。他私下估计这些修改需要他五六天时间。他还认为编写修改的文档需要几个小时。周一早上，他的经理Marge向他询问进度。

> Marge: "Peter, will you have the rating engine mods done by Friday?" Peter: "I think that's doable."

Marge: "Will that include the documentation?"
Peter: "I'll try to get that done as well."

也许Marge听不出Peter话语中的犹豫不决，但他肯定没有做出多少承诺。Marge在询问需要非黑即白回答的问题，而Peter的回答却含糊其辞。

注意"try"一词的滥用。在上一章中，我们使用了"try"的"额外努力"定义。在这里，Peter使用的是"也许会，也许不会"的定义。

Peter最好这样回答：

Marge: "Peter, will you have the rating engine mods done by Friday?"
Peter: "Probably, but it might be Monday."
Marge: "Will that include the documentation?"
Peter: "The documentation will take me another few hours, so Monday is possible, but it might be as late as Tuesday."

在这种情况下，Peter的语言更诚实。他正在向Marge描述自己的不确定性。Marge可能能够处理这种不确定性。另一方面，她可能不能。

## 有纪律地承诺

Marge: "Peter, I need a definite yes or no. Will you have the rating engine finished and documented by Friday?"

Marge问这个问题完全合理。她需要维护进度表，并且需要关于周五的非黑即白的答案。Peter应该如何回答？

Peter: "In that case, Marge, I'll have to say no. The soonest I can be sure that I'll be done with the mods and the docs is Tuesday."
Marge: "You are committing to Tuesday?"
Peter: "Yes, I will have it all ready on Tuesday."

但如果Marge真的需要在周五前完成修改和文档呢？

Marge: "Peter, Tuesday gives me a real problem. Willy, our tech writer, will be available on Monday. He's got five days to finish up the user guide. If I don't have the rating engine docs by Monday morning, he'll never get the manual done on time. Can you do the docs first?"

Peter: "No, the mods have to come first, because we generate the docs from the output of the test runs."

Marge: "Well, isn't there some way you can finish up the mods and the docs before Monday morning?"

现在Peter需要做出决定。他很有可能在周五完成评分引擎的修改，甚至可能在周末下班前完成文档。如果事情比他希望的花更多时间，他周六也可以再工作几个小时。那么他应该告诉Marge什么呢？

Peter: "Look Marge, there's a good chance that I can get everything done by Monday morning if I put in a few extra hours on Saturday."

这能解决Marge的问题吗？不能，它只是改变了概率，而这就是Peter需要告诉她的。

Marge: "Can I count on Monday morning then?"

Peter: "Probably, but not definitely."

这可能对Marge来说还不够好。

Marge: "Look, Peter, I really need a definite on this. Is there any way you can commit to get this done before Monday morning?"

Peter此时可能会想打破纪律。如果他不写测试，可能能更快完成。如果他不重构，可能能更快完成。如果他不运行完整的回归测试套件，可能能更快完成。

专业人士就在这里划清界限。首先，Peter的假设完全错误。如果他不写测试，他不会完成得更快。如果他不重构，他不会完成得更快。如果他省略完整的回归测试套件，他不会完成得更快。多年的经验告诉我们，打破纪律只会让我们变慢。

其次，作为专业人士，他有责任维持某些标准。他的代码需要经过测试，并且需要有测试。他的代码需要保持整洁。而且他必须确保没有破坏系统中的其他任何东西。

作为专业人士，Peter已经承诺维护这些标准。他做出的所有其他承诺都应该服从于此。因此，这种整个推理过程需要中止。

Peter: "No, Marge, there's really no way I can be certain about any date before Tuesday. I'm sorry that that messes up your schedule, but it's just the reality we're faced with."
Marge: "Damn. I was really counting on bringing this one in sooner. You're sure?"
Peter: "I'm sure that it might be as late as Tuesday, yes."
Marge: "OK, I guess I'll go talk to Willy to see if he can rearrange his schedule."

在这种情况下，Marge接受了Peter的回答，并开始寻找其他选择。但是如果Marge的所有选择都用完了呢？如果Peter是最后的希望呢？

Marge: "Peter, look, I know this is a huge imposition, but I really need you to find a way to get this all done by Monday morning. It's really critical. Isn't there something you can do?"

现在Peter开始考虑加很多班，可能大部分周末都要工作。他需要非常诚实地面对自己的精力和储备。说周末能完成很多工作很容易，但要真正鼓起足够的精力做出高质量的工作却难得多。

