It is sometimes impossible or inconvenient to test a function without using some other function that has not yet been written or has not yet been tested. In this case, you can use a simplified version of the missing or untested function. These simplified functions are called stubs. These stubs will not necessarily perform the correct calculation, but they will deliver values that suffice for testing, and they are simple enough that you can have confidence in their performance. For example, the program in Display 5.11 is designed to test the function give_output from Display 5.9 as well as the basic layout of the program. This program uses the function get_input, which we already

# DISPLAY 5.11 Program with a Stub (part 1 of 2)

```
1 //Determines the retail price of an item according to
2 //the pricing policies of the Quick-Shop supermarket chain.
3 #include <iostream>
4 void introduction( );
5 //Postcondition: Description of program is written on the screen.
6 void get_input(double& cost, int& turnover);
7 //Precondition: User is ready to enter values correctly.
8 //Postcondition: The value of cost has been set to the
9 //wholesale cost of one item. The value of turnover has been
10 //set to the expected number of days until the item is sold.
11 double price(double cost, int turnover);
12 //Precondition: cost is the wholesale cost of one item.
13 //turnover is the expected number of days until sale of the item.
14 //Returns the retail price of the item.
15 void give_output(double cost, int turnover, double price);
16 //Precondition: cost is the wholesale cost of one item; turnover is the
17 //expected time until sale of the item; price is the retail price of the item.
18 //Postcondition: The values of cost, turnover, and price have been
19 //written to the screen.
20 int main( )
21 {
22 double wholesale_cost, retail_price;
23 int shelf_time;
24 introduction( );
25 get_input(wholesale_cost, shelf_time);
26 retail_price = price(wholesale_cost, shelf_time);
27 give_output(wholesale_cost, shelf_time, retail_price);
28 return 0;
29 }
```