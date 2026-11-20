

System.out.print、System.out.println 和 System.out.printf。在这个案例研究中，我们设计了类 Screen，使其具有一个操作——displayMessage。为了在向 Screen 显示消息时获得更大的灵活性，我们现在声明了三个 Screen 方法——displayMessage、displayMessageLine 和 displayDollarAmount。

```java
// Screen.java
// Represents the screen of the ATM

public class Screen
{
   // display a message without a carriage return
   public void displayMessage( String message )
   {
      System.out.print( message );
   } // end method displayMessage

   // display a message with a carriage return
   public void displayMessageLine( String message )
   {
      System.out.println( message );
   } // end method displayMessageLine

   // displays a dollar amount
   public void displayDollarAmount( double amount )
   {
      System.out.printf( "%,.2f", amount );
   } // end method displayDollarAmount
} // end class Screen
```

图 13.14 | 类 Screen 表示 ATM 的屏幕。

方法 displayMessage（第 7–10 行）接受一个 String 参数并将其打印到控制台。光标停留在同一行，因此此方法适合向用户显示提示。方法 displayMessageLine（第 13–16 行）使用 System.out.println 做同样的事情，它输出一个换行符以将光标移到下一行。最后，方法 displayDollarAmount（第 19–22 行）输出格式正确的美元金额（例如，$1,234.56）。第 21 行使用 System.out.printf 输出带有逗号以提高可读性和两位小数的 double 值。

### 13.4.3 类 Keypad

类 Keypad（图 13.15）表示 ATM 的键盘，负责接收所有用户输入。请记住，我们正在模拟此硬件，因此使用计算机键盘来近似键盘。我们使用类 Scanner 从用户处获取控制台输入。计算机键盘包含 ATM 键盘上没有的许多键。但是，我们假设用户只按计算机键盘上也出现在键盘上的键——即编号为 0–9 的键和 Enter 键。

类 Keypad 的第 3 行导入类 Scanner 以供类 Keypad 使用。第 7 行将 Scanner 变量 input 声明为实例变量。构造函数中的第 12 行创建一个新的 Scanner 对象，从标准输入流（System.in）读取输入，并将对象的引用赋给变量 input。方法 getInput（第 16–19 行）调用 Scanner

```java
// Keypad.java
// Represents the keypad of the ATM
import java.util.Scanner; // program uses Scanner to obtain user input
public class Keypad
{
   private Scanner input; // reads data from the command line
   // no-argument constructor initializes the Scanner
   public Keypad()
   {
      input = new Scanner( System.in );
   } // end no-argument Keypad constructor
   // return an integer value entered by user
   public int getInput()
   {
      return input.nextInt(); // we assume that user enters an integer
   } // end method getInput
} // end class Keypad
```

图 13.15 | 类 Keypad 表示 ATM 的键盘。

方法 nextInt（第 18 行）以返回用户输入的下一个整数。[注意：如果用户输入非整数，方法 nextInt 可能会抛出 InputMismatchException。因为真实 ATM 的键盘只允许整数输入，我们假设不会发生异常，并且不尝试修复此问题。有关捕获异常的信息，请参见第 11 章，异常处理：深入探讨。] 请记住，nextInt 获取 ATM 使用的所有输入。Keypad 的 getInput 方法只是返回用户输入的整数。如果类 Keypad 的客户端需要满足某些条件的输入（即，对应有效菜单选项的数字），则客户端必须执行错误检查。

### 13.4.4 类 CashDispenser

类 CashDispenser（图 13.16）表示 ATM 的现金出钞机。第 7 行声明常量 INITIAL_COUNT，它指示 ATM 启动时现金出钞机中的钞票初始数量（即，500）。第 8 行实现属性 count（在图 13.10 中建模），它随时跟踪 CashDispenser 中剩余的钞票数量。构造函数（第 11–14 行）将 count 设置为初始数量。CashDispenser 有两个公共方法——dispenseCash（第 17–21 行）和 isSufficientCashAvailable（第 24–32 行）。该类信任客户端（即，Withdrawal）仅在通过调用 isSufficientCashAvailable 确认有足够现金可用后才调用 dispenseCash。因此，dispenseCash 只是模拟出钞请求的金额，而不检查是否有足够现金可用。

```java
// CashDispenser.java
// Represents the cash dispenser of the ATM
```

图 13.16 | 类 CashDispenser 表示 ATM 的现金出钞机。（第 1 部分，共 2 部分。）

```java
4 public class CashDispenser
5 {
6 // the default initial number of bills in the cash dispenser
7 private final static int INITIAL_COUNT = 500;
8 private int count; // number of $20 bills remaining
9
10 // no-argument CashDispenser constructor initializes count to default
11 public CashDispenser()
12 {
13 count = INITIAL_COUNT; // set count attribute to default
14 } // end CashDispenser constructor
15
16 // simulates dispensing of specified amount of cash
17 public void dispenseCash( int amount )
18 {
19 int billsRequired = amount / 20; // number of $20 bills required
20 count -= billsRequired; // update the count of bills
21 } // end method dispenseCash
22
23 // indicates whether cash dispenser can dispense desired amount
24 public boolean isSufficientCashAvailable( int amount )
25 {
26 int billsRequired = amount / 20; // number of $20 bills required
27
28 if ( count >= billsRequired )
29 return true; // enough bills available
30 else
31 return false; // not enough bills available
32 } // end method isSufficientCashAvailable
33 } // end class CashDispenser
```

图 13.16 | 类 CashDispenser 表示 ATM 的现金出钞机。（第 2 部分，共 2 部分。）

方法 isSufficientCashAvailable（第 24–32 行）有一个参数 amount，用于指定相关的现金金额。第 26 行计算出钞指定金额所需的 $20 钞票数量。ATM 只允许用户选择 $20 的倍数作为取款金额，因此我们将 amount 除以 20 以获得 billsRequired 的数量。第 28–31 行如果 CashDispenser 的 count 大于或等于 billsRequired（即，有足够的钞票可用）则返回 true，否则返回 false（即，钞票不足）。

例如，如果用户希望取出 $80（即，billsRequired 为 4），但只剩三张钞票（即，count 为 3），则该方法返回 false。

方法 dispenseCash（第 17–21 行）模拟出钞操作。如果我们的系统连接到真实的硬件出钞机，此方法将与设备交互以物理出钞。我们的方法版本只是将剩余钞票数量减少出钞指定金额所需的数量（第 20 行）。通知用户现金已出钞是该类客户端（即，Withdrawal）的责任——CashDispenser 无法直接与 Screen 交互。

### 13.4.5 类 DepositSlot

类 DepositSlot（图 13.17）表示 ATM 的存款槽。与类 CashDispenser 类似，类 DepositSlot 仅模拟真实硬件存款槽的功能。DepositSlot 没有属性，只有一个方法——isEnvelopeReceived（第 8–11 行）——用于指示是否接收到存款信封。

```java
// DepositSlot.java
// Represents the deposit slot of the ATM

public class DepositSlot
{
   // indicates whether a envelope was received (always returns true,
   // because this is only a software simulation of a real deposit slot)
   public boolean isEnvelopeReceived()
   {
      return true; // deposit envelope was received
   } // end method isEnvelopeReceived
} // end class DepositSlot
```

图 13.17 | 类 DepositSlot 表示 ATM 的存款槽。

根据需求文档，ATM 允许用户最多花两分钟插入信封。方法 isEnvelopeReceived 的当前版本会立即返回 true（第 10 行），因为这只是一个软件模拟，并且我们假设用户已在规定时间内插入了信封。如果实际硬件存款槽连接到我们的系统，方法 isEnvelopeReceived 可能会被实现为最多等待两分钟，以接收来自硬件存款槽的信号，指示用户确实已插入存款信封。如果 isEnvelopeReceived 在两分钟内收到此类信号，则该方法将返回 true。如果两分钟过去了而该方法仍未收到信号，则该方法将返回 false。

### 13.4.6 类 Account

类 Account（图 13.18）表示银行账户。每个 Account 有四个属性（在图 13.10 中建模）——accountNumber、pin、availableBalance 和 totalBalance。第 6–9 行将这些属性实现为私有字段。变量 availableBalance 表示可用于取款的资金金额。变量 totalBalance 表示可用资金金额，加上仍在等待确认或清算的已存资金金额。

```java
// Account.java
// Represents a bank account

public class Account
{
   private int accountNumber; // account number
   private int pin; // PIN for authentication
   private double availableBalance; // funds available for withdrawal
   private double totalBalance; // funds available + pending deposits
```

图 13.18 | 类 Account 表示银行账户。（第 1 部分，共 2 部分。）

