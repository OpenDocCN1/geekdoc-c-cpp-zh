

quence的起点。每个新的Random对象会根据对象创建时计算机系统时钟的值为自身设置种子，从而使程序的每次执行都能产生不同的随机数序列。

调试应用程序时，在程序的每次执行中重复完全相同的伪随机数序列通常很有用。这种可重复性使您能够在使用不同随机数序列进行测试之前，证明您的应用程序对特定随机数序列能够正常工作。当可重复性很重要时，您可以按如下方式创建Random对象：

```
Random randomNumbers = new Random( seedValue );
```

seedValue参数（long类型）为随机数计算设置种子。如果每次都使用相同的seedValue，Random对象将产生相同的数字序列。您可以在程序执行期间随时通过调用对象的setSeed方法来设置Random对象的种子，如下所示：

```
randomNumbers.setSeed( seedValue );
```

**错误预防提示 6.2**
在开发程序时，使用特定的种子值创建Random对象，以便在程序每次执行时都产生可重复的数字序列。如果发生逻辑错误，请修复错误并使用相同的种子值再次测试程序——这样可以重建导致错误的相同数字序列。一旦逻辑错误被消除，请在不使用种子值的情况下创建Random对象，这会导致Random对象在程序每次执行时生成一组新的随机数。

## 6.10 案例研究：机会游戏：枚举简介

一种流行的机会游戏是名为craps的骰子游戏，在世界各地的赌场和小巷中都有玩家。该游戏的规则很简单：

您掷两个骰子。每个骰子有六个面，分别有一、二、三、四、五、六个点。骰子停止后，计算两个向上朝向的面上的点数之和。如果第一次掷出的点数和是7或11，您获胜。如果第一次掷出的点数和是2、3或12（称为"craps"），您输（即"庄家"获胜）。如果第一次掷出的点数和是4、5、6、8、9或10，该点数和即成为您的点数。要获胜，您必须继续掷骰子，直到"掷出您的点数"（即掷出相同的点数值）。如果在掷出点数之前掷出7，您就输了。

图6.8模拟了craps游戏，使用方法来实现游戏逻辑。main方法（第21-65行）根据需要调用rollDice方法（第68-81行）来掷骰子并计算它们的和。示例输出显示第一次掷骰时的获胜和输掉，以及后续掷骰时的获胜和输掉。

```
1 // Fig. 6.8: Craps.java
2 // Craps class simulates the dice game craps.
3 import java.util.Random;

public class Craps
{
    // create random number generator for use in method rollDice
    private static final Random randomNumbers = new Random();

    // enumeration with constants that represent the game status
    private enum Status { CONTINUE, WON, LOST };

    // constants that represent common rolls of the dice
    private static final int SNAKE_EYES = 2;
    private static final int TREY = 3;
    private static final int SEVEN = 7;
    private static final int YO_LEVEN = 11;
    private static final int BOX_CARS = 12;

    // plays one game of craps
    public static void main( String[] args )
    {
        int myPoint = 0; // point if no win or loss on first roll
        Status gameStatus; // can contain CONTINUE, WON or LOST

        int sumOfDice = rollDice(); // first roll of the dice

        // determine game status and point based on first roll
        switch ( sumOfDice )
        {
            case SEVEN: // win with 7 on first roll
            case YO_LEVEN: // win with 11 on first roll
                gameStatus = Status.WON;
                break;

            case SNAKE_EYES: // lose with 2 on first roll
            case TREY: // lose with 3 on first roll
            case BOX_CARS: // lose with 12 on first roll
                gameStatus = Status.LOST;
                break;

            default: // did not win or lose, so remember point
                gameStatus = Status.CONTINUE; // game is not over
                myPoint = sumOfDice; // remember the point
                System.out.printf( "Point is %d\n", myPoint );
                break; // optional at end of switch
        } // end switch

        // while game is not complete
        while ( gameStatus == Status.CONTINUE ) // not WON or LOST
        {
            sumOfDice = rollDice(); // roll dice again

            // determine game status
            if ( sumOfDice == myPoint ) // win by making point
                gameStatus = Status.WON;
            else
                if ( sumOfDice == SEVEN ) // lose by rolling 7 before point
                    gameStatus = Status.LOST;
        } // end while

        // display won or lost message
        if ( gameStatus == Status.WON )
            System.out.printf( "Player wins" );
        else
            System.out.println( "Player loses" );
    } // end main

    // roll dice, calculate sum and display results
    public static int rollDice()
    {
        // pick random die values
        int die1 = 1 + randomNumbers.nextInt( 6 ); // first die roll
        int die2 = 1 + randomNumbers.nextInt( 6 ); // second die roll

        int sum = die1 + die2; // sum of die values

        // display results of this roll
        System.out.printf( "Player rolled %d + %d = %d\n",
            die1, die2, sum );

        return sum; // return sum of dice
    } // end method rollDice
} // end class Craps
```

玩家掷出 5 + 6 = 11
玩家获胜

玩家掷出 5 + 4 = 9
点数是 9
玩家掷出 4 + 2 = 6
玩家掷出 3 + 6 = 9
玩家获胜

玩家掷出 1 + 2 = 3
玩家输掉

玩家掷出 2 + 6 = 8
点数是 8
玩家掷出 5 + 1 = 6
玩家掷出 2 + 1 = 3
玩家掷出 1 + 6 = 7
玩家输掉

图 6.8 | Craps类模拟骰子游戏craps。（第3部分，共3部分。）

### rollDice方法

根据游戏规则，玩家在第一次掷骰时必须掷两个骰子，并在所有后续掷骰时也这样做。我们声明rollDice方法（图6.8，第68-81行）来掷骰子并计算和打印它们的和。rollDice方法只声明一次，但在main中从两个位置（第26行和第50行）调用，main包含一局完整craps游戏的逻辑。rollDice方法不接受参数，因此具有空参数列表。每次调用时，rollDice返回骰子的和，因此方法头（第68行）中指示了返回类型int。尽管第71行和第72行看起来相同（除了骰子名称），但它们不一定产生相同的结果。这些语句中的每一条都生成1-6范围内的随机值。变量randomNumbers（在第71-72行中使用）未在方法中声明。相反，它被声明为类的私有静态最终变量，并在第8行初始化。这使我们能够创建一个Random对象，在每次调用rollDice时都重复使用它。如果程序包含Craps类的多个实例，它们都将共享这一个Random对象。

### main方法的局部变量

该游戏相当复杂。玩家可能在第一次掷骰时获胜或输掉，也可能在任何后续掷骰时获胜或输掉。main方法（第21-65行）使用局部变量myPoint（第23行）来存储“点数”（如果玩家在第一次掷骰时既不获胜也不输掉），使用局部变量gameStatus（第24行）来跟踪整体游戏状态，并使用局部变量sumOfDice（第26行）来保存最近一次掷骰的骰子和。变量myPoint初始化为0，以确保应用程序能够编译。如果不初始化myPoint，编译器会发出错误，因为myPoint在switch语句的每种情况中都未被赋值，因此程序可能会在myPoint被赋值之前尝试使用它。相比之下，gameStatus在switch语句的每种情况中都被赋值——因此，它在使用之前保证已被初始化，不需要初始化。

### enum类型 Status

局部变量gameStatus（第24行）被声明为一种名为Status的新类型（在第11行声明）。类型Status是Craps类的私有成员，因为Status仅在该类中使用。Status是一种称为枚举的类型，在其最简单的形式中，声明一组由标识符表示的常量。枚举是一种特殊的类，由关键字enum和类型名称（在此例中为Status）引入。与类一样，大括号界定枚举声明的主体。大括号内是一个由逗号分隔的枚举常量列表，每个常量代表一个唯一值。枚举中的标识符必须唯一。您将在第8章中了解更多有关枚举的信息。

**良好编程实践 6.1**
使用仅大写字母作为枚举常量名称是一种惯例。这使它们突出，并提醒您它们不是变量。

Status类型的变量只能被赋值为枚举中声明的三个常量（第11行），否则将发生编译错误。当游戏获胜时，程序将局部变量gameStatus设置为Status.WON（第33行和第54行）。当游戏输掉时，程序将局部变量gameStatus设置为Status.LOST（第38行和第57行）。否则，程序将局部变量gameStatus设置为Status.CONTINUE（第41行）以指示游戏未结束且必须再次掷骰子。

