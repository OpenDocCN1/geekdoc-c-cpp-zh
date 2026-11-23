# DISPLAY 10.7 Alternative BankAccount Class Implementation (part 3 of 4)

```
86 {
87     //Body intentionally empty.
88 }
89 
90 double BankAccount::fraction(double percent_value)
91 {
92     return (percent_value/100.0);
93 }
94 
95 //Uses cmath:
96 void BankAccount::update( )
97 {
98     double balance = get_balance( );
99     balance = balance + interest_rate * balance;
100    dollars_part = static_cast<int>(floor(balance));
101    cents_part = static_cast<int>(floor((balance - dollars_part)*100));
102 }
103 
104 double BankAccount::get_balance( )
105 {
106    return (dollars_part + 0.01 * cents_part);
107 }
108 
109 double BankAccount::percent(double fraction_value)
110 {
111    return (fraction_value * 100);
112 }
113 
114 double BankAccount::get_rate( )
115 {
116    return percent(interest_rate);
117 }
118 
119 //Uses iostream:
120 void BankAccount::output(ostream& outs)
121 {
122    outs.setf(ios::fixed);
123    outs.setf(ios::showpoint);
124    outs.precision(2);
125    outs << "Account balance $" << get_balance( ) << endl;
126    outs << "Interest rate " << get_rate( ) << "%" << endl;
127 }
128 
129 void BankAccount::set(int dollars, int cents, double rate)
130 {
131    if ((dollars < 0) || (cents < 0) || (rate < 0))
132    {
133    cout << "Illegal values for money or interest rate.\n";
134    exit(1);
135    }
```

> The new definitions of get_balance and get_rate ensure that the output will still be in the correct units.