+   14. What is constant member function?

+   15. How can we initialize array of objects?

# C. Brain Drill :

+   1. Write a function that takes two Distance (structure) value as arguments and returns the larger one. Include the main program that accepts two Distance values from the user, compare them and display the larger.

+   2. Define a class fract whose object represent rational numbers (i.e., fractions). Inside integer data members numr and denr for storing a numerator and a denominator respectively. Provide a constructor and member function eval_fract() for evaluating the value of the rational number, invert() for inverting the rational number, print() for printing the rational number in the form numr/denr(for example, 22/7). Also provide access functions get_numr and get_denr for returning the values of the private data members. Include a member function reduce_fract(), that reduces the fraction numr/denr to lowest term. For example, the fraction 54/90 is stored as the object 3/5. Invoke these member functions in the main () module to test them with suitable data.

+   3. Assume that an object has a name being accessed by the pointer. Write a program using reference variable for interchanging the names of two objects.

+   4. Write a program using to declare private data member and function. Also declare public member function. Read and display the data using private function.

+   5. Write a program to declare a class with two integers. Read values using member functions. Pass the object to another member function. Display the difference between them.

+   6. Create a class that imitates part of the functionality of the basic data type int. Call the class Int (not different spelling). The only data in this class is an int variable. Include member functions to initialize an Int to 0, to initialize it to an int value, to display it (it looks just like an int), and to add two Int values. Write a program that exercise this class by creating two initialized and one uninitialized Int values, adding these two initialized values ad placing the response in the uninitialized value, and then displaying this result.

+   7. Create a class that includes a data member that holds a “serial number” for each object created from the class. That is, the first object created will be numbered 1, the second 2 and so on. To do this, you will need another data member that records a count of how many object have been created so far. (This member should apply to the class as a whole; not to individual objects. What keyword specifies this?) Then, as each object is created, its constructor can examine this count member variable to determine the appropriate serial number for the new object. Add a member function that permits an object to report its own serial number. Then write a main () program that creates three objects and quires each one about its serial number. They should respond I am object number 2, and so on.

+   8. Create a class time that has separate int member data for hours, minutes and seconds. One constructor should initialize this data to 0, and another should initialize it to fixed values. Another member function should display it, in 11:59:59 format. The final member function should add two objects of type time passed as arguments. A main program should create two initialized time objects (should they be const?) and one that is not initialized. Then it should add the two initialized values together, leaving the result in the third time variable. Finally, it should display the value of this third variable. Make appropriate member functions const.