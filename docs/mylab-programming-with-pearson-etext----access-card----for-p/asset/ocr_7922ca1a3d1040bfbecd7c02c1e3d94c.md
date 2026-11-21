# DISPLAY 10.7 Alternative BankAccount Class Implementation (part 4 of 4)

```
129 dollars_part = dollars;
130 cents_part = cents;
131 interest_rate = fraction(rate);
132 }
133 void BankAccount::set(int dollars, double rate)
134 {
135 if ((dollars < 0) || (rate < 0))
136 {
137 cout << "Illegal values for money or interest rate.\n";
138 exit(1);
139 }
140 dollars_part = dollars;
141 interest_rate = fraction(rate);
142 }
```

# Changing private member functions

Notice that there is an important difference between how you treat the public member functions and how you treat the private member functions. If you want to preserve the interface of an ADT class so that any programs that use it need not change (other than changing the definitions of the class and its member functions), then you must leave the public member function declarations unchanged. However, you are free to add, delete, or change any of the private member functions. In this example, we have added one additional private function called percent, which is the inverse of the function fraction. The function fraction converts a percentage to a fraction, and the function percent converts a fraction back to a percentage. For example, fraction(4.7) returns 0.047, and percent(0.047) returns 4.7.

# Information Hiding

We discussed information hiding when we introduced functions in Chapter 3. We said that information hiding, as applied to functions, means that you should write your functions so that they could be used as black boxes, that is, so that the programmer who uses the function need not know any details about how the function is implemented. This principle means that all the programmer who uses a function needs to know is the function declaration and the accompanying comment that explains how to use the function. The use of private member variables and private member functions in the definition of an abstract data type is another way to implement information hiding, but now we apply the principle to data values as well as to functions.