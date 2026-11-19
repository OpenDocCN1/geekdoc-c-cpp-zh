```
public interface BankAccount {
  String getName();
  int getBalance();
}
```

This supertype is made using a Java construct called an interface. You can think of an interface as being like a trait that has no data members and where everything is abstract. Basically, an interface is a completely abstract supertype. An interface provides subtyping only, there is no code that goes into the subtypes. Java also only allows single inheritance of classes. This makes some things simpler as Java has no need to linearize virtual method resolution. The downside is that interfaces never have all that many methods as no one would want to ever implement an interface that forces them to write many tens of methods.

This interface will be inherited by a CheckingAccount class. Note that when inheriting from an interface in Java you use the implements keyword. When you inherit from a class you use the same extends keyword that you are used to from Scala. Multiple interfaces can follow implements and they are separated by commas.

```
package javacode;

public class CheckingAccount implements BankAccount {
  private final String name;
  private int balance = 0;

  public CheckingAccount(String n,int b) {
    name = n;
    balance = b;
  }

  @Override
  public String getName() {
    return name;
  }

  @Override
  public int getBalance() {
    return balance;
  }

  public boolean deposit(int amount) {
    if(amount>0) {
      balance += amount;
      return true;
    } else {
      return false;
    }
  }

  public boolean withdraw(int amount) {
    if(amount>0 && amount<=balance) {
      balance -= amount;
      return true;
    } else {
      return false;
    }
  }
}
```