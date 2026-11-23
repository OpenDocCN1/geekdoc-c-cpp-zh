```
41   double fraction(double percent);
42   //Converts a percentage to a fraction. For example, fraction(50.3)
43   //returns 0.503.
44   double percent(double fraction_value);
45   //Converts a fraction to a percentage. For example, percent(0.503)
46   //returns 50.3.
47   };
48  
49   int main()
50   {
51     BankAccount account1(100, 2.3), account2;
52     cout << "account1 initialized as follows:\n";
53     account1.output(cout);
54     cout << "account2 initialized as follows:\n";
55     account2.output(cout);
56  
57   account1 = BankAccount(999, 99, 5.5);
58   cout << "account1 reset to the following:\n";
59   account1.output(cout);
60   return 0;
61   }
62  
63   BankAccount::BankAccount(int dollars, int cents, double rate)
64   {
65     if ((dollars < 0) || (cents < 0) || (rate < 0))
66     {
67       cout << "Illegal values for money or interest rate.\n";
68       exit(1);
69     }
70     dollars_part = dollars;
71     cents_part = cents;
72     interest_rate = fraction(rate);
73   }
74  
75   BankAccount::BankAccount(int dollars, double rate)
76   {
77     if ((dollars < 0) || (rate < 0))
78     {
79       cout << "Illegal values for money or interest rate.\n";
80       exit(1);
81   }
82   dollars_part = dollars;
83   cents_part = 0;
84   interest_rate = fraction(rate);
85   BankAccount::BankAccount() : dollars_part(0), cents_part(0), interest_rate(0.0)
```

New

Since the body of main is identical to that in Display 10.6, the screen output is also identical to that in Display 10.6

In the old implementation of this ADT, the private member function fraction was used in the definition of update. In this implementation, fraction is instead used in the definition of constructors and in the set function.