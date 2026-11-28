```
private class Account {
// Maintains all banking related data such as account balance
boolean overdraft() {
balance += 300; // Add 300 in case there is an overdraft
System.out.printin("Added back-up amount. The balance is :"
+ balance);
return true;
}
// other Account methods
}
public class BankAccount extends Account {
// Subclass handles authentication
// NOTE: unchanged from previous version
// NOTE: lacks override of overdraft method
}
public class Client {
public static void main(String[] args) {
Account account = new BankAccount();
// Enforce security manager check
boolean result = account.withdraw(200.0);
if (!result) {
result = account.overdraft();
}
System.out.println("Withdrawal successful? " + result);
}
}
```

While this code works as expected, it adds a dangerous attack vector. Because there is no security check on the `overdraft()` method, a malicious client can invoke it without authentication:

```
public class MaliciousClient {
public static void main(String[] args) {
Account account = new BankAccount();
// No security check performed
boolean result = account.overdraft();
System.out.println("Withdrawal successful? " + result);
}
}
```

# Compliant Solution

In this compliant solution, the `BankAccount` class provides an overriding version of the `overdraft()` method that immediately fails, preventing misuse of the overdraft feature. All other aspects of the compliant solution remain unchanged.