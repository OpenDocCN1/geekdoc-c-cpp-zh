

同样，语句：

```
enum coins {PENNY, NICKEL, DIME, HALFDOLLAR, DOLLAR} change, usCoins;
```

定义了枚举类型 coins，并声明了两个类型为 coins 的变量 change 和 usCoins。

## 匿名数据类型

一种在变量声明中直接指定值且没有类型名的数据类型称为 **匿名类型**。以下语句创建一个匿名类型：

```
enum {BASKETBALL, FOOTBALL, BASEBALL, HOCKEY} mySport;
```

该语句指定值并声明变量 mySport，但未为数据类型命名。

然而，创建匿名类型有缺点。首先，因为类型没有名称，你不能将匿名类型作为参数传递给函数，函数也不能返回匿名类型值。其次，一个匿名类型中使用的值可以在另一个匿名类型中使用，但这些类型的变量被不同对待。请考虑以下语句：

```
enum {ENGLISH, FRENCH, SPANISH, GERMAN, RUSSIAN} languages;
enum {ENGLISH, FRENCH, SPANISH, GERMAN, RUSSIAN} foreignLanguages;
```

尽管变量 languages 和 foreignLanguages 具有相同的值，但编译器将它们视为不同类型的变量。因此，以下语句是非法的：

```
languages = foreignLanguages; //illegal
```

尽管这些功能可用，请谨慎使用。为避免混淆，首先定义枚举类型，然后声明变量。

我们现在来描述 C++ 中的 typedef 语句。

## typedef 语句

在 C++ 中，可以使用 typedef 语句为先前定义的数据类型创建同义词或别名。typedef 语句的一般语法是：

```
typedef existingTypeName newTypeName;
```

在 C++ 中，typedef 是保留字。请注意，typedef 语句不会创建任何新数据类型；它只为现有数据类型创建别名。

## 示例 7-6

语句：

```
typedef int integer;
```

为数据类型 `int` 创建别名 `integer`。同样，语句：

```
typedef double real;
```

为数据类型 `double` 创建别名 `real`。语句：

```
typedef double decimal;
```

为数据类型 `double` 创建别名 `decimal`。

使用 `typedef` 语句，你可以创建自己的布尔数据类型，如示例 7-7 所示。

## 示例 7-7

回顾第 4 章，C++ 中的逻辑（布尔）表达式求值为 1 或 0，它们实际上是 `int` 值。作为逻辑值，1 表示 `true`，0 表示 `false`。请考虑以下语句：

```
typedef int Boolean; //Line 1
const Boolean TRUE = 1; //Line 2
const Boolean FALSE = 0; //Line 3
Boolean flag; //Line 4
```

第 1 行的语句为数据类型 `int` 创建别名 Boolean。第 2 行和第 3 行的语句声明名为常量 `TRUE` 和 `FALSE`，并分别将它们初始化为 1 和 0。第 4 行的语句声明 `flag` 为类型 `Boolean` 的变量。因为 `flag` 是类型 `Boolean` 的变量，所以以下语句是合法的：

```
flag = TRUE;
```

## 编程示例：石头剪刀布游戏

儿童经常玩石头剪刀布游戏。该游戏有两名玩家，每人从三个物体中选择一个：石头、剪刀或布。如果玩家 1 选择石头，玩家 2 选择布，则玩家 2 获胜，因为布包裹石头。游戏按照以下规则进行：

- 如果两名玩家选择相同的物体，则此局为平局。
- 如果一名玩家选择石头，另一名玩家选择剪刀，则选择石头的玩家赢得此局，因为石头砸碎剪刀。
- 如果一名玩家选择石头，另一名玩家选择布，则选择布的玩家赢得此局，因为布包裹石头。
- 如果一名玩家选择剪刀，另一名玩家选择布，则选择剪刀的玩家赢得此局，因为剪刀剪断布。

编写一个交互式程序，允许两人玩这个游戏。

### 输入

该程序有两种输入：

- 用户在被询问是否要玩游戏时的响应。
- 玩家的选择。

### 输出

每局玩家的选择和获胜者。游戏结束后，还应输出总局数以及每位玩家获胜的次数。

### 问题分析与算法设计

两名玩家玩这个游戏。玩家通过键盘输入他们的选择。每个玩家输入 R 或 r 表示石头，P 或 p 表示布，S 或 s 表示剪刀。在第一个玩家输入选择时，第二个玩家看向别处。一旦两个输入都完成，如果输入有效，程序将输出玩家的选择并宣布此局的获胜者。游戏持续进行，直到其中一名玩家决定退出游戏。游戏结束后，程序输出总局数以及每位玩家获胜的次数。此讨论转化为以下算法：

1. 简要介绍游戏及其玩法。
2. 询问用户是否想玩游戏。
3. 获取两名玩家的出招。
4. 如果出招有效，输出出招和获胜者。
5. 更新总局数和获胜次数。
6. 只要用户同意玩游戏，就重复步骤 2 到 5。
7. 输出局数以及每位玩家获胜的次数。

我们将使用枚举类型来描述物体。

```
enum objectType {ROCK, PAPER, SCISSORS};
```

```
int gameCount; //variable to store the number of
//games played
int winCount1; //variable to store the number of games
//won by player 1
int winCount2; //variable to store the number of games
//won by player 2
int gameWinner;
char response; //variable to get the user's response to
//play the game
char selection1;
char selection2;
objectType play1; //player1's selection
objectType play2; //player2's selection
```

该程序分为以下函数，后续章节将详细描述。

- **displayRules**：此函数显示关于游戏及其规则的一些简要信息。
- **validSelection**：此函数检查玩家的选择是否有效。唯一有效的选择是 R、r、P、p、S 和 s。
- **retrievePlay**：因为枚举类型不能直接读取，此函数转换输入的选择（R、r、P、p、S 或 s）并返回相应的对象类型。
- **gameResult**：此函数输出玩家的选择和游戏的获胜者。
- **convertEnum**：此函数由函数 gameResult 调用，用于输出枚举类型值。
- **winningObject**：此函数确定并返回获胜物体。
- **displayResults**：游戏结束后，此函数显示最终结果。

函数 displayRules 此函数没有参数。它仅由用于解释游戏和玩法规则的输出语句组成。本质上，此函数的定义是：

```
void displayRules()
{
    cout << " Welcome to the game of Rock, Paper, "
         << "and Scissors." << endl;
    cout << " This is a game for two players. For each "
         << "game, each" << endl;
    cout << " player selects one of the objects Rock, "
         << "Paper, or Scissors." << endl;
    cout << " The rules for winning the game are: " << endl;
    cout << "1. If both players select the same object, it "
         << "is a tie." << endl;
    cout << "2. Rock breaks Scissors: So player who selects "
         << "Rock wins." << endl;
    cout << "3. Paper covers Rock: So player who selects "
         << "Paper wins." << endl;
    cout << "4. Scissors cut Paper: So player who selects "
         << "Scissors wins." << endl;
    cout << "Enter R or r to select Rock, P or p to select "
         << "Paper, and S or s to select Scissors." << endl;
}
```

函数 validSelection 此函数检查玩家的选择是否有效。

如果选择是 'R' 或 'r' 或 'S' 或 's' 或 'P' 或 'p'，则是有效选择；否则选择无效。

让我们使用 switch 语句来检查有效选择。此函数的定义是：

```
bool validSelection(char selection)
{
   switch (selection)
   {
      case 'R':
      case 'r':
      case 'P':
      case 'p':
      case 'S':
      case 's':
         return true;
      default:
         return false;
   }
}
```

函数 retrievePlay 因为枚举类型不能直接读取，此函数转换输入的选择（R、r、P、p、S 或 s）并返回相应的对象类型。因此，此函数有一个 char 类型的参数。它是一个值返回函数，返回类型为 objectType。伪代码中，此函数的算法是：

```
if selection is 'R' or 'r'
   return ROCK;
if selection is 'P' or 'p'
   return PAPER;
if selection is 'S' or 's'
   return SCISSORS;
```

