```
class Yard
{
private:
    int length, width;
public:
    Yard()
    {
        length = 0; width = 0; }
    setLength(int len)
    {
        length = len; }
    setWidth(int w)
    {
        width = w; }
};

int main()
{
    // Finish this program
}
```

# # Focus on Problem Solving and Program Design:
## An OOP Case Study

You are a programmer for the Home Software Company. You have been assigned to develop a class that models the basic workings of a bank account. The class should perform the following tasks:

+   - Save the account balance.
+   - Save the number of transactions performed on the account.
+   - Allow deposits to be made to the account.
+   - Allow withdrawals to be taken from the account.
+   - Calculate interest for the period.
+   - Report the current account balance at any time.
+   - Report the current number of transactions at any time.

# ## Private Member Variables

Table 13-4 lists the private member variables needed by the class.

| Variable | Description |
|---|---|
| balance | A double that holds the current account balance. |
| interestRate | A double that holds the interest rate for the period. |
| interest | A double that holds the interest earned for the current period. |
| transactions | An integer that holds the current number of transactions. |

# ## Public Member Functions

Table 13-5 lists the public member functions needed by the class.