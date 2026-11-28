

## STEP 6

代码的工作方式与你预期的一样，用户输入了一个数字，但如果你想在用户输入数字 30 时显示某些内容，该怎么办？试试这个：

```
{
 int num;
 cout << "Enter a number: ";
 cin >> num;
 if ( num < 30 )
 {
 cout << "The number is less than 30!" <<
 endl;
 }
 else if ( num > 30 )
 {
 cout << "The number is greater than 30!"
 << endl;
 }
 else if ( num == 30 )
 {
 cout << "The number is exactly 30!" <<
 endl;
 }
 return 0;
}
```

![](img/140ffc487d82ceeb0aea36a604da7885_134_0.png)

## STEP 7

代码中新增的内容被称为嵌套 if...else 语句。这允许你检查多个条件。在这种情况下，如果用户输入的数字小于 30、大于 30 或正好是 30，会向他们呈现不同的结果。

![](img/140ffc487d82ceeb0aea36a604da7885_134_1.png)

## STEP 8

你可以再进一步，创建一个双人猜数字游戏。首先创建变量：

```
int num, guess, tries = 0;
cout << "****** Two-player number guessing game
****** << endl;
cout << "\nPlayer One, enter a number for
Player Two to guess: " << endl;
cin >> num;
cout << string(50, '\n');
```

## STEP 9

The cout << string(50, '\n') 行会清除屏幕，这样玩家二就看不到输入的数字了。现在你可以创建一个 do...while 循环，并结合 if...else：

```
do {
cout << "\nPlayer Two, enter your guess: ";
cin >> guess;
tries++;
if (guess > num)
{
cout << "\nToo High!\n" << endl;
}
else if (guess < num)
{
cout << "\nToo Low!\n" << endl;
}
else if (guess == num)
{
cout << "Well done! You got it in " <<
tries << "guesses!" << endl;
}
} while (guess != num);
return 0;
```

![](img/140ffc487d82ceeb0aea36a604da7885_134_2.png)

## STEP 10

找一位第二位玩家，然后构建并运行代码。玩家一输入要猜的数字。玩家二然后猜测所需的次数，直到猜中正确数字。想增加难度吗？也许可以使用小数。

![](img/140ffc487d82ceeb0aea36a604da7885_134_3.png)

## 使用代码

![](img/140ffc487d82ceeb0aea36a604da7885_135_0.png)

到现在，你应该已经掌握了在 Python 和 C++ 中编程的基本构建块。你可以创建代码、存储数据、向用户提问、为他们提供选择，并重复函数直到条件成立并提供正确的输出。接下来呢？

本最终部分将探讨 Python 和 C++ 初学者常见的一些编程错误，以及你可以转向哪里来继续你的编程冒险。

- 138 Common Coding Mistakes
- 140 Beginner Python Mistakes
- 142 Beginner C++ Mistakes
- 144 Where Next?

## 常见编程错误

当你开始做一件新事物时，难免会犯错误，这纯粹是由于缺乏经验，而这些错误本身就是伟大的老师。然而，即使是专家也会偶尔出错。关键是尽可能从中吸取教训。

### X=MISTAKE, PRINT Y

程序员需要注意的陷阱有很多，远多于此处所能列举的。能够识别错误并修复它，就是你开始进入更高级领域的时候。

### SMALL CHUNKS

能像《黑客帝国》电影中的尼奥那样工作该多好。只需提出请求，你的操作员就将知识加载到你的记忆中，你就能立刻对该主题了如指掌。遗憾的是，我们做不到。第一个主要陷阱是有人试图学习太多、太快。所以，要分小块学习编程，并花时间。

![](img/140ffc487d82ceeb0aea36a604da7885_137_0.png)

### EASY VARIABLES

为变量进行有意义的命名是消除常见编程错误的必然条件。使用字母表中的字母没问题，但当代码指出 x 变量有问题时会发生什么呢？给变量命名为 lives、money、player1 等等并不困难。

```
1 var points = 1023;
2 var lives = 3;
3 var totalTime = 45;
4 write("Points: " + points);
5 write("Total Time: " + totalTime);
6 write("Total Time: " + totalTime + " secs");
7 write("Your Total Score is: " + totalScore);
8 var totalScore = 0;
9 write("Your Total Score is: " + totalScore);
```

### //COMMENTS

使用注释。这是一个简单的概念，但对代码进行注释在你下次查看时可以节省很多问题。插入注释行可以帮助你快速浏览导致问题的代码部分；如果你需要审查一段旧代码，这也很有用。

```
53 orig = 4;
54 target = 2;
55 ...
56 #endif
57 if (n == 0)
58 return;
59 ...
60 // loop unrolling...
61 ...
62 ...
63 // (n & -3) is the greatest multiple of 4 <= n
64 // In the while loop ahead, orig will move 4 or
65 // increments (4 elements of 2 bytes).
66 // The following code is not falling over
67 char const *const end = orig + ((n & -3) << 1);
68 ...
69 // See if we're aligned for writing in
70 #if defined __GNUC__ || defined __GNUC__
71 #if defined __amd64__ || defined __x86_64__
```

### PLAN AHEAD

虽然一大早醒来决定编写一个经典文本冒险游戏很棒，但如果没有一个好的计划，这并不总是实际可行的。小段代码可以在不经过太多思考和规划的情况下编写，但更长、更深入的代码需要一个良好的工作计划来遵循，并帮助解决错误。

![](img/140ffc487d82ceeb0aea36a604da7885_137_1.png)

### USER ERROR

用户输入往往是代码中令人瘫痪的错误。例如，当用户本应输入年龄数字，却输入了字母。用户往往可以向输入中输入大量内容，导致某些内部缓冲区溢出，从而使代码崩溃。注意那些用户输入，并清楚地说明你需要他们提供什么。

```
Enter an integer number
abcdefg
You have entered wrong input
You have entered wrong input
You have entered wrong input
You have entered wrong input
abcdefg12121212
You have entered wrong input
1232323232323243243243
You have entered wrong input
12
You have entered wrong input
the number is: 12
Process returned 0 (0x0)   execution time : 21.495 s
Press any key to continue.
```

![](img/140ffc487d82ceeb0aea36a604da7885_138_0.png)

### BACKUPS

始终备份你的工作，并为所做的任何更改准备第二个备份。如果有良好的备份可以回滚，那么当出问题时，错误是可以纠正的。从你中断的地方开始，比从头再来要容易得多。

![](img/140ffc487d82ceeb0aea36a604da7885_138_1.png)

### RE-INVENTING WHEELS

你很容易花几天时间试图弄明白一段代码以实现给定结果，这令人沮丧且往往浪费时间。虽然自己解决问题同样有成就感，但通常相同的代码在互联网上的某个地方。不要试图重新发明轮子，先看看是否有人已经做过了。

![](img/140ffc487d82ceeb0aea36a604da7885_138_2.png)

### SECURE DATA

如果你正在编写处理用户名和密码或其他此类敏感数据的代码，请确保数据不是明文。学习如何创建一个函数来加密敏感数据，然后进入一个可以传输或存储它的例程，以防有人能够查看它。

![](img/140ffc487d82ceeb0aea36a604da7885_138_3.png)

### HELP!

寻求帮助是我们大多数人过去都曾挣扎过的事情。我们请求帮助的人会嘲笑我们吗？我是在浪费每个人的时间吗？有人默默忍受是一个常见的错误。但是，只要你以正确的方式提问，遵守任何论坛规则并保持礼貌，你的问题就不愚蠢。

![](img/140ffc487d82ceeb0aea36a604da7885_138_4.png)

### MATHS

如果你的代码进行多次计算，则需要确保其背后的数学是可靠的。有成千上万的例子表明，程序基于糟糕的数学编码提供了错误的数据，这可能会产生灾难性的影响，具体取决于代码设定的功能。简而言之，仔细检查你的代码方程。

```
set /a hours=1
set /a mins=1
set /a secs=1
set /a hours1=%hours% * 60 * 60
set /a mins1=%mins% * 60
set /a total=%hours1% + %mins1% + %secs%
echo %total%
pause
set /a days=%total% / 86400
set /a hours2=%total% %% 86400 / 3600
set /a mins2=%total% %% 3600 / 60
set /a secs2=%total% %% 60
echo %days% days %hours2% hours %mins2% minutes %secs2% seconds
pause
```

