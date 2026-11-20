12. Assume the definition of class houseType as given in Exercise 11. Answer the following questions: (1, 2, 3, 4, 5)

+   a. Write the definition of the member function set so that private members are set according to the parameters.
+   b. Write the definition of the member function print that prints the values of the data members.
+   c. Write the definition of the constructor of the class houseType so that the private member variables are initialized according to the parameters.
+   d. Write a C++ statement that prints the value of the object newHouse.
+   e. Write a C++ statement that declares an object house of type newHouse, and initializes the member variables of house to "Ranch", 3, 2, 2, 2005, 1300, 185000, and 3600.0, respectively.
+   f. Which function members are accessors and which are mutators?

13. Consider the following statements: (1, 2, 3, 5, 7)

```
class temporary
{
public:
    void set(string, double, double);
    void print();
    void manipulate();
    void get(string&, double&, double&);
    void setFirst(string);
    void setSecond(double);
    void setSecond(double);
    string getDescription() const;
    double getFirst() const;
    double getSecond() const;

    temporary(string = "", double = 0.0, double = 0.0);

private:
    string description;
    double first;
    double second;
};
```

+   a. How many members does class temporary have?
+   b. How many private members does class temporary have?
+   c. How many constructors does class temporary have? Can this constructor be used to initialize an object without specifying any parameters? If yes, then illustrate with an example; otherwise, explain why it cannot be used to initialize an object without specifying any parameters.

14. Assume the definition of class temporary as given in Exercise 13. Answer the following questions: (1, 2, 3, 5)

+   a. Write the definition of the member function set so that the instance variables are set according to the parameters.