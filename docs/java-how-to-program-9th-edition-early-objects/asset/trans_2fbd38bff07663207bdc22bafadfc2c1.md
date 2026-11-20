

```java
1 // Deposit.java
2 // Represents a deposit ATM transaction
3
4 public class Deposit extends Transaction
5 {
6    private double amount; // amount to deposit
7    private Keypad keypad; // reference to keypad
8    private DepositSlot depositSlot; // reference to deposit slot
9    private final static int CANCELED = 0; // constant for cancel option
10
11   // Deposit constructor
12   public Deposit( int userAccountNumber, Screen atmScreen,
13      BankDatabase atmBankDatabase, Keypad atmKeypad,
14      DepositSlot atmDepositSlot )
15   {
16      // initialize superclass variables
17      super( userAccountNumber, atmScreen,
18         atmBankDatabase );
19
20      // initialize references to keypad and deposit slot
21      keypad = atmKeypad;
22      depositSlot = atmDepositSlot;
23   } // end Deposit constructor
24
25   // perform transaction
26   @Override
27   public void execute()
28   {
29      BankDatabase bankDatabase = getBankDatabase(); // get reference
30      Screen screen = getScreen(); // get reference
31
32      amount = promptForDepositAmount(); // get deposit amount from user
33
34      // check whether user entered a deposit amount or canceled
35      if ( amount != CANCELED )
36      {
37         // request deposit envelope containing specified amount
38         screen.displayMessage(
39            "\nPlease insert a deposit envelope containing " +
40            screen.displayDollarAmount( amount );
41         screen.displayMessageLine( ". " );
42
43         // receive deposit envelope
44         boolean envelopeReceived =
45            depositSlot.isEnvelopeReceived();
46
47         // check whether deposit envelope was received
48         if ( envelopeReceived )
49         {
50            screen.displayMessageLine( "\nYour envelope has been " +
51               "received.\nNOTE: The money just deposited will not " +
52               "be available until we verify the amount of any " +
// credit account to reflect the deposit
bankDatabase.credit( getAccountNumber(), amount );
} // end if
else // deposit envelope not received
{
screen.displayMessageLine( "\nYou did not insert an " +
"envelope, so the ATM has canceled your transaction." );
} // end else
} // end if
else // user canceled instead of entering amount
{
screen.displayMessageLine( "\nCanceling transaction..." );
} // end else
} // end method execute

// prompt user to enter a deposit amount in cents
private double promptForDepositAmount()
{
Screen screen = getScreen(); // get reference to screen

// display the prompt
screen.displayMessage( "\nPlease enter a deposit amount in " +
"CENTS (or 0 to cancel): " );
int input = keypad.getInput(); // receive input of deposit amount

// check whether the user canceled or entered a valid amount
if ( input == CANCELED )
return CANCELED;
else
{
return ( double ) input / 100; // return dollar amount
} // end else
} // end method promptForDepositAmount
} // end class Deposit
```

图 13.23 || 类 Deposit 表示存款 ATM 事务。（第 2 部分，共 2 部分。）

与 Withdrawal 类似，类 Deposit 包含一个构造函数（第 12–22 行），它将三个参数传递给超类 Transaction 的构造函数。该构造函数还具有参数 atmKeypad 和 atmDepositSlot，并将其分配给相应的属性（第 20–21 行）。

方法 execute（第 25–66 行）用具体实现重写了超类 Transaction 中的抽象版本，以执行存款事务所需的步骤。第 28–29 行获取数据库和屏幕的引用。第 31 行通过调用私有实用方法 promptForDepositAmount（在第 69–85 行声明）提示用户输入存款金额，并将属性 amount 设置为返回的值。方法 promptForDepositAmount 要求用户以美分整数形式输入存款金额（因为 ATM 的键盘不包含小数点；这与许多真实 ATM 一致），并返回表示要存入的美元金额的 double 值。

方法 promptForDepositAmount 中的第 71 行获取 ATM 屏幕的引用。第 74–75 行显示一条消息，要求用户以美分数量或“0”来输入存款金额以取消事务。第 76 行从键盘接收用户的输入。第 79–84 行确定用户是输入了真实的存款金额还是选择了取消。如果是后者，第 80 行返回常量 CANCELED。否则，第 83 行通过将 input 强制转换为 double 然后除以 100，将美分数量转换为美元金额后返回存款金额。例如，如果用户输入 125 作为美分数量，第 83 行返回 125.0 除以 100，即 1.25——125 美分是 $1.25。方法 execute 中的第 64–65 行确定用户是选择取消事务而不是输入存款金额。如果用户取消，第 64 行显示适当的消息，然后方法返回。如果用户输入存款金额，第 37–40 行指示用户插入带有正确金额的存款信封。请回顾，Screen 方法 displayDollarAmount 输出格式化为美元金额的 double。第 43 行将局部布尔变量设置为 depositSlot 的 isEnvelopeReceived 方法返回的值，指示是否已接收存款信封。请回顾，我们将方法 isEnvelopeReceived（图 13.17 的第 8–11 行）编码为始终返回 true，因为我们正在模拟存款插槽的功能，并假设用户总是插入信封。但是，我们将类 Deposit 的方法 execute 编码为测试用户未插入信封的可能性——良好的软件工程要求程序考虑所有可能的返回值。因此，类 Deposit 已准备好应对未来可能返回 false 的 isEnvelopeReceived 版本。如果存款插槽接收到信封，则执行第 48–54 行。第 48–51 行向用户显示适当的消息。然后第 54 行将存款金额记入数据库中用户的账户。如果存款插槽未接收到存款信封，则将执行第 58–59 行。在这种情况下，我们向用户显示一条消息，说明 ATM 已取消事务。然后方法返回，而不修改用户的账户。

## 13.4.12 类 ATMCaseStudy

类 ATMCaseStudy（图 13.24）是一个简单的类，允许我们启动或“打开”ATM 并测试我们 ATM 系统模型的实现。类 ATMCaseStudy 的 main 方法（第 7–11 行）仅实例化一个名为 theATM 的新 ATM 对象（第 9 行）并调用其 run 方法（第 10 行）以启动 ATM。

```
// ATMCaseStudy.java
// Driver program for the ATM case study

public class ATMCaseStudy
{
   // main method creates and runs the ATM
   public static void main( String[] args )
   {
      ATM theATM = new ATM();
      theATM.run();
   } // end main
} // end class ATMCaseStudy
```

图 13.24 ATMCaseStudy.java 启动 ATM。

## 13.5 总结

在本章中，你使用继承来优化 ATM 软件系统的设计，并使用 Java 完全实现了 ATM。恭喜你完成了整个 ATM 案例研究！我们希望你觉得这次经历很有价值，并且它加强了你所学的许多面向对象编程概念。在下一章中，我们将更深入地探讨图形用户界面（GUI）。

## 自测练习答案

- 13.1 正确。减号 (-) 表示私有可见性。

- 13.2 b。

- 13.3 类 Keypad 的设计产生图 13.25 中的代码。请回顾，类 Keypad 目前没有属性，但随着我们继续实现，属性可能会变得明显。另外，如果我们正在设计真实的 ATM，方法 getInput 需要与 ATM 的键盘硬件交互。在编写第 13.4 节中的完整 Java 代码时，我们将从个人计算机的键盘读取输入。

```
// Class Keypad represents an ATM's keypad
public class Keypad
{
   // no attributes have been specified yet

   // no-argument constructor
   public Keypad()
   { } // end no-argument Keypad constructor

   // operations
   public int getInput()
   { } // end method getInput
} // end class Keypad
```

图 13.25 | 基于图 13.1–13.2 的类 Keypad 的 Java 代码。

- 13.4 b。

- 13.5 错误。UML 要求我们将抽象类名和方法名斜体化。

- 13.6 类 Transaction 的设计产生图 13.26 中的代码。类构造函数和方法的主体在第 13.4 节中完成。在完全实现之前，方法 getScreen 和 getBankDatabase 将分别返回超类 Transaction 的私有引用属性 screen 和 bankDatabase。这些方法允许 Transaction 的子类访问 ATM 的屏幕并与银行数据库交互。

```
// Abstract class Transaction represents an ATM transaction
public abstract class Transaction
{ // attributes
   private int accountNumber; // indicates account involved
   private Screen screen; // ATM's screen
   private BankDatabase bankDatabase; // account info database
```

图 13.26 | 基于图 13.9 和 13.10 的类 Transaction 的 Java 代码。（第 1 部分，共 2 部分。）

