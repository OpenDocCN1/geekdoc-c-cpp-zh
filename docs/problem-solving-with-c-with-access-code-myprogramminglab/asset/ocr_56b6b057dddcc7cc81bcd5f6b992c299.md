```
42 int digit_to_int(char c);
43 //Function declaration for function used in the definition of Money::input:
44 //Precondition: c is one of the digits '0' through '9'.
45 //Returns the integer for the digit; for example, digit_to_int('3') returns 3.
46
47 int main()
48 {
49     Money your_amount, my_amount(10, 9), our_amount;
50     cout << "Enter an amount of money: ";
51     your_amount.input(cin);
52     cout << "Your amount is ";
53     cout << your_amount.output(cout);
54     cout << endl;
55     cout << "My amount is ";
56     my_amount.output(cout);
57     cout << endl;
58
59     if (equal(your_amount, my_amount))
60         cout << "We have the same amounts.\n";
61     else
62     {
63         cout << "One of us is richer.\n";
64         our_amount = add(your_amount, my_amount);
65         your_amount.output(cout);
66         cout << " + ";
67         my_amount.output(cout);
68         cout << " equals ";
69         our_amount.output(cout);
70         cout << endl;
71         return 0;
72     }
73 }
74 Money add(Money amount1, Money amount2)
75 {
76     Money temp;
77     temp.all_cents = amount1.all_cents + amount2.all_cents;
78     return temp;
79 }
80
81 bool equal(Money amount1, Money amount2)
82 {
83     return (amount1.all_cents == amount2.all_cents);
84 }
85 Money::Money(long dollars, int cents)
86 {
87     if (dollars * cents < 0) //If one is negative and one is positive
```