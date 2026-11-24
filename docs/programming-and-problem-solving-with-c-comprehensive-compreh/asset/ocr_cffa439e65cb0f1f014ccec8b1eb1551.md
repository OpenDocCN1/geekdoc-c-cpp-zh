# QUICK CHECK

![](bbox=[0.46, 0.142, 0.535, 0.188])

8.4.1 Why does C++ mostly allow only variables to be passed as an argument to a reference parameter? (p. 371)

8.4.2 Why is it important for a programmer to not only make sure that the argument list and parameter list match up syntactically but also semantically? (p. 372) 8.4.3 Which character do we use to indicate a reference parameter, and where does it appear in the parameter's declaration? (pp. 361-365) 8.4.4 Where do arguments appear, and where do parameters appear? (pp. 361-366)

8.4.5 You are writing a function to return the first name from a string containing a full name. How many parameters does the function have, and which of them are reference parameters and which are value parameters? (pp. 361-366) 8.4.6 Which kind of parameter would you use for an incoming value from an argument? For an outgoing value? For a value that comes in, is changed, and returns to the argument? (pp. 361-366)

# Problem-Solving Case Study

# Lawn Care Company Billing

PROBLEM: A lawn care company has hired you to write a program to help with monthly billing. The company works for each client several times a month. Customers are billed by the number of hours spent on each job. The monthly record for a client consists of a sheet with the client's name, address, and a series of times in hours and minutes. Your program will read this information from a file, print a bill for each client, and output the monthly total and average of the time and charges for the company.

INPUT: A file contains a series of client records. Each client record begins with the customer's name and address. On the following line is a number indicating how many jobs were done for the