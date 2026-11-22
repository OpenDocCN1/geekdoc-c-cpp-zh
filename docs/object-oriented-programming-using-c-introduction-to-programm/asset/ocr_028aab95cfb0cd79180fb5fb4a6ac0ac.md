+   20. The purpose of the set_new_handler() function is to _______.
+   a. exit a program with insufficient memory
+   b. recognize out-of-memory situations, and call a function you specify
+   c. allocate new memory for dynamically created arrays
+   d. throw memory-exception messages to predefined functions

# EXERCISES

+   1. Create a Job class that holds a Job ID number and the cost of the Job. Include insertion and extraction operators. Create a JobException class that holds a Job and an error message. When the user enters Job data, if the Job fee is below $250, then create a JobException object and throw it. Write a main() function that declares an array of eight Job objects. If a JobException object is thrown during the data entry for any Job, require the user to enter data for a new Job, and replace the invalid Job. Save the file as Job.cpp.

+   2. Create a class named RealEstate that has data members to hold the price of a house, the number of bedrooms, and the number of baths. Member functions include overloaded insertion and extraction operators. Write a main() function that instantiates a RealEstate object, allows the user to enter data, and displays the data members entered. The main() function should display an appropriate thrown error message if non-numeric or negative values are entered for any of the data members. Save the file as RealEstate.cpp.

+   3. Complete the following tasks:
+   a. Create a class named TelevisionException that inherits from runtime_error. The class constructor should accept a string argument that is passed to the parent as the what() message.
+   b. Create a class named Television that has data members to hold the model number of a television, the screen size in inches, and the price. Member functions include overloaded insertion and extraction operators. If more than four digits are entered for the model number, if the screen size is smaller than 12 or greater than 70, or if the price is negative or over $5,000, then throw a TelevisionException object with an appropriate message.
+   c. Write a main() function that instantiates a Television object, allows the user to enter data, and displays the data members. If an exception is caught, replace all the data member values with zero values. Save the file as Television.cpp.
+   d. Create a new application that instantiates an array of five television objects and allows the user to enter data for them. If an exception is caught, make the user reenter the data for that Television. Save the file as Television2.cpp.

+   4. Create an Inventory class with data members for stock number, quantity, and price, and overloaded data entry and output operators. The data entry operator function should throw:
+   » An error message, if the stock number is negative or higher than 999
+   » The quantity, if it is less than 0
+   » The price, if it is over $100.00