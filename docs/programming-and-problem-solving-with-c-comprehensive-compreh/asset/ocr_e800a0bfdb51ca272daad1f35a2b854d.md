notation. The value 123456789.5 may print on some systems as 1.23457e+08

You can use the manipulator named fixed to force all subsequent floating-point output to appear in decimal form rather than scientific notation: cout << fixed << 3.8 * x;

Second, if the number is a whole number, C++ doesn't print a decimal point. Thus the value 95.0 is output as

95

To force decimal points to be displayed in subsequent floating-point output, even for whole numbers, you can use the manipulator showpoint: cout << showpoint << floatVar;

Third, you often would like to control the number of decimal places (digits to the right of the decimal point) that are displayed. If your program is supposed to print the 5% sales tax on a certain amount, for example, the statement cout << "Tax is $" << price * 0.05;

may produce the following output:

Tax is $17.7435

Obviously, you would prefer to display the result to two decimal places. To do so, use the setprecision manipulator as follows: cout << fixed << setprecision(2) << "Tax is $" << price * 0.05;

Provided that fixed has already been specified, the argument to setprecision specifies the desired number of decimal places. Unlike setw, which applies only to the very next item printed, the value sent to setprecision remains in effect for all subsequent output (until you change it with another call to setprecision). Here are some examples in which setprecision is used in conjunction with setw, given that x is 310.0 and y is 4.827: