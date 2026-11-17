**P9.3** Reimplement the CashRegister class so that it keeps track of the price of each added item in a vector<double>. Remove the item_count and total_price data members. Reimplement the clear, add_item, get_total, and get_count member functions. Add a member function display_all that displays the prices of all items in the current sale.

**P9.4** Reimplement the CashRegister class so that it keeps track of the total price as an integer: the total cents of the price. For example, instead of storing 17.29, store the integer 1729. Such an implementation is commonly used because it avoids accumulation of roundoff errors. Do not change the public interface of the class.

**P9.5** Add a feature to the CashRegister class for computing sales tax. The tax rate should be supplied when constructing a CashRegister object. Add add_taxable_item and get_total_tax member functions. (Items added with add_item are not taxable.)

**P9.6** After closing time, the store manager would like to know how much business was transacted during the day. Modify the CashRegister class to enable this functionality. Supply member functions get_sales_total and get_sales_count to get the total amount of all sales and the number of sales. Supply a member function reset_sales that resets all counters and totals so that the next day’s sales start from zero.

**P9.7** Reimplement the Menu class so that it stores all menu items in one long string. Hint: Keep a separate counter for the number of options. When a new option is added, append the option count, the option, and a newline character.

**P9.8** Implement a class StreetAddress. An address has a house number, a street, an optional apartment number, a city, a state, and a postal code. Supply two constructors: one with an apartment number and one without. Supply a print function that prints the address with the street (and optional apartment number) on one line and the city, state, and postal code on the next line. Supply a member function comes_before that tests whether one address comes before another when the addresses are compared by postal code.

**P9.9** Implement a class SodaCan with member functions get_surface_area() and get_volume(). In the constructor, supply the height and radius of the can.

![](bbox=[0.856, 0.567, 0.918, 0.664])

**P9.10** Implement a class Portfolio. This class has two data members, checking and savings, of the type BankAccount that was developed in Worked Example 9.1 (ch09/account.cpp in your code files). Implement four member functions:

```
deposit(double amount, string account)
withdraw(double amount, string account)
transfer(double amount, string account)
print_balances()
```

Here the account string is "S" or "C". For the deposit or withdrawal, it indicates which account is affected. For a transfer, it indicates the account from which the money is taken; the money is automatically transferred to the other account.

**P9.11** Implement a class Student. For the purpose of this exercise, a student has a name and a total quiz score. Supply an appropriate constructor and functions get_name(), add_quiz(int score), get_total_score(), and get_average_score(). To compute the latter, you also need to store the number of quizzes that the student took.

**P9.12** Modify the Student class of Exercise P9.11 to compute grade point averages. Member functions are needed to add a grade and get the current GPA. Specify grades as