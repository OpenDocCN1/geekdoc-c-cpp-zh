# DISPLAY 10.7 Alternative BankAccount Class Implementation (part 3 of 4)

```
86 {
87 //Body intentionally empty.
88 }
89 
90 double BankAccount::fraction(double percent_value)
91 {
92 return (percent_value/100.0);
93 }
94 //Uses cmath:
95 void BankAccount::update( )
96 {
97 double balance = get_balance( );
98 balance = balance + interest_rate * balance;
99 dollars_part = static_cast<int>(floor(balance));
100 cents_part = static_cast<int>((balance - dollars_part)*100);
101 }
102 
103 double BankAccount::get_balance( )
104 {
105 return (dollars_part + 0.01 * cents_part);
106 }
107 
108 double BankAccount::percent(double fraction_value)
109 {
110 return (fraction_value * 100);
111 }
112 
113 double BankAccount::get_rate( )
114 {
115 return percent(interest_rate);
116 }
117 
118 //Uses iostream:
119 void BankAccount::output(ostream& outs)
120 {
121 outs.setf(ios::fixed);
122 outs.setf(ios::showpoint);
123 outs.precision(2);
124 outs << "Account balance $" << get_balance( ) << endl;
125 outs << "Interest rate %" << get_rate( ) << "%" << endl;
126 }
127 
128 void BankAccount::set(int dollars, int cents, double rate)
129 {
130 if ((dollars < 0) || (cents < 0) || (rate < 0))
131 {
132 cout << "Illegal values for money or interest rate.\n";
133 exit(1);
134 }
135 }
```

The new definitions of get_balance and get_rate ensure that the output will still be in the correct units.