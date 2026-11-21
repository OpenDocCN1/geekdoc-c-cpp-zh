

```cpp
if (answer == guess)
{
    cout<< "You're right! You win!" <<endl;
    return true;
}
else if (answer < guess)
    cout<< "Your guess is too high." <<endl;
else
    cout<< "Your guess is too low." <<endl;
    return false;
}
```

```cpp
void play(Player &player1, Player &player2)
{
    int answer = 0, guess = 0;
    answer = rand() % 100;
    bool win = false;
    while (!win)
    {
        cout<< "Player 1's turn to guess." <<endl;
        guess = player1.getGuess();
        win = checkForWin(guess, answer);
        if (win) return;
        cout<< "Player 2's turn to guess." <<endl;
        guess = player2.getGuess();
        win = checkForWin(guess, answer);
    }
}
```

play 函数的输入为两个 Player 对象。定义 Player 类，包含一个名为 getGuess() 的虚函数。Player::getGuess() 的实现可以简单地返回 0。接下来，定义一个名为 HumanPlayer 的类，继承自 Player。HumanPlayer::getGuess() 的实现应提示用户输入一个数字，并返回从键盘输入的值。接下来，定义一个名为 ComputerPlayer 的类，继承自 Player。ComputerPlayer::getGuess() 的实现应随机选择 0 到 99 之间的一个数字（有关随机数生成的信息见附录 4）。最后，构建一个 main 函数，调用 play(Player &player1, Player &player2)，分别传入两个 HumanPlayer 实例（人对人）、一个 HumanPlayer 实例和一个 ComputerPlayer 实例（人机对战），以及两个 ComputerPlayer 实例（机器对机器）。

11. 编程项目 10 中的计算机玩家在猜数字游戏中表现不佳，因为它只进行随机猜测。修改程序，使计算机能够进行更明智的游戏。具体策略由你决定，但你必须向 Player 和 ComputerPlayer 类添加函数，以便 play(Player& player1, Player &player2) 函数可以将猜测结果反馈给计算机玩家。换句话说，必须告知计算机其上一次猜测是偏高还是偏低，同时也必须告知其对手的上一次猜测是偏高还是偏低。计算机随后可以利用这些信息修改其下一次猜测。此外，添加任何必要的函数，以允许计算机进行多局连续游戏。

12. 以第 13.2 节中给出的 Queue 类定义为起点，将其修改为存储整数而非字符。一种特殊的队列是优先队列。优先队列的行为与普通队列类似，只不过 remove 函数始终提取值最小的项目（即优先级最高的项目）。创建一个从 Queue 类派生的 PriorityQueue 类，并提供适当的构造函数。在 PriorityQueue 类中重新定义 remove 函数，以提取值最小的项目。通过向 PriorityQueue 对象添加若干数字，然后逐一移除并打印被移除的数字来测试 PriorityQueue 类。

13. 以下是尝试创建一个表示宠物信息的类：

```cpp
class Pet
{
public:
    Pet();
    void printDescription();
    string name;
    int type;
    bool neuterSpayed;
    bool talks;
};
Pet::Pet() : type(0), neuterSpayed(false),
    talks(false)
{ }
void Pet::printDescription()
{
    switch (type)
    {
    case 0:
        cout << "Dog named " << name << endl;
        cout << "Neuter/Spayed: " <<
            neuterSpayed;
        break;
    case 1:
        cout << "Cat named " << name << endl;
        cout << "Neuter/Spayed: " <<
            neuterSpayed;
    break;
case 2:
    cout << "Bird named " << name << endl;
    cout << "Talks: " << talks << endl;
    break;
}
cout << endl;
}
```

使用继承重写此代码。你应该有一个 Pet 类，并为 Dog、Cat 和 Bird 提供子类。变量应与相应的类关联，在适当时定义为私有，并提供适当的函数来访问这些变量。将 printDescription 函数重写为虚函数。不再需要 switch 语句或 type 变量。

编写一个 main 函数，创建一个包含至少一只鸟、一只狗和一只猫的宠物 vector 或数组，然后循环遍历并输出每个宠物的描述。

## 异常处理 16

### 16.1 异常处理基础 895

- 异常处理的玩具示例 895
- 定义你自己的异常类 904
- 多次抛出和捕获 904
- 陷阱：先捕获更具体的异常 908
- 编程提示：异常类可以很简单 909
- 在函数中抛出异常 909
- 异常规范 911
- 陷阱：派生类中的异常规范 913

### 16.2 异常处理的编程技术 914

- 何时抛出异常 914
- 陷阱：未捕获的异常 916
- 陷阱：嵌套的 try-catch 块 916
- 陷阱：过度使用异常 916
- 异常类层次结构 917
- 测试可用内存 917
- 重新抛出异常 918

![](img/5a11fc34633840a56950175c34ea4b9c_924_0.png)

> > 例外证明了规则。
> > 通用格言（可能是对类似“例外检验了规则”之类的话的讹传。）

## 简介

编写程序的一种方法是首先假设不会发生任何不寻常或错误的情况。例如，如果程序从列表中取出一项，你可能会假设列表不为空。在程序能够处理事情总是按计划进行的核心情况后，你可以添加代码来处理异常情况。在 C++ 中，有一种方法可以在代码中体现这种方法。基本上，你编写代码仿佛没有发生任何非常不寻常的事情。之后，你使用 C++ 异常处理设施为这些不寻常的情况添加代码。异常处理通常用于处理错误情况，但也许更好的看待异常的方式是将其视为处理“异常情况”的一种方式。毕竟，如果你的代码正确处理了一个“错误”，那么它就不再是错误了。

异常最重要的用途或许是处理那些具有特殊情况的函数，该特殊情况的处理方式取决于函数的使用方式。该函数可能会在许多程序中使用，有些程序以一种方式处理特殊情况，而有些程序则以另一种方式处理。例如，如果函数中存在除以零的情况，那么对于某些函数调用，程序可能应该结束，而对于其他调用，则应该发生其他事情。你会发现，可以定义这样的函数，在发生特殊情况时抛出异常，该异常允许在函数外部处理特殊情况。这样，特殊情况可以针对不同的函数调用以不同的方式处理。

在 C++ 中，异常处理的过程如下：某些库软件或你的代码提供了一种机制，用于在发生不寻常情况时发出信号。这称为抛出异常。在程序的另一处，你放置处理异常情况的代码。这称为处理异常。这种编程方法可以使代码更清晰。当然，我们仍需要解释在 C++ 中如何执行此操作的详细信息。

## 先决条件

除了一个可以跳过的小节外，第 16.1 节仅使用第 2 至 6 章和第 10 至 11 章的内容。第 16.1 节中标题为“派生类中的异常规范”的陷阱小节使用第 15 章的内容。这个陷阱小节可以跳过而不会影响连贯性。

除了一个可以跳过的小节外，第 16.2 节仅使用第 2 至 8 章和第 10 至 12 章以及第 15 章第 15.1 节的内容，此外还使用第 16.1 节。第 16.2 节中标题为“测试可用内存”的小节使用第 15 章的内容。这个小节可以跳过而不会影响连贯性。

## 16.1 异常处理基础

> 嗯，程序在大多数情况下都能运行。我不知道它还得针对那种情况运行。
> 计算机科学专业学生，对成绩提出申诉

异常处理旨在谨慎使用，并用于比在简单的入门示例中合理包含的内容更复杂的情况。因此，我们将通过你通常不会使用异常处理的简单示例来教你 C++ 的异常处理细节。这对于学习异常处理非常有意义，但不要忘记这些最初的示例是玩具示例，在实际中，你不会对任何如此简单的事情使用异常处理。

### 异常处理的玩具示例

为此示例，假设牛奶在我们的文化中是一种非常重要的食物，人们几乎从不喝完牛奶，但我们仍希望程序能够容纳喝完牛奶这种极不可能发生的情况。假设我们不会喝完牛奶的基本代码可能如下所示：

```cpp
cout << "Enter number of donuts:\n";
cin >> donuts;
cout << "Enter number of glasses of milk:\n";
cin >> milk;
dpg = donuts/static_cast<double>(milk);
cout << donuts << " donuts.\n"
     << milk << " glasses of milk.\n"
     << "You have " << dpg
     << " donuts for each glass of milk.\n";
```

如果没有牛奶，那么这段代码将包含除以零的操作，这是一个错误。为了处理喝完牛奶这种特殊情况，我们可以针对这种不寻常的情况添加一个测试。添加了针对这种特殊情况的测试后的完整程序如显示 16.1 所示。显示 16.1 中的程序不使用异常处理。现在，让我们看看如何使用 C++ 异常处理设施重写此程序。

