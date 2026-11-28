data is controlled through methods, such as getters and setters.

Here's an example that demonstrates encapsulation and data hiding:

```
```cpp
class BankAccount {
private:
    std::string accountNumber;
    double balance;

public:
    // Getter for accountNumber
    std::string getAccountNumber() {
        return accountNumber;
    }

    // Setter for balance
    void setBalance(double amount) {
        if (amount >= 0) {
            balance = amount;
        }
    }
};
```
```