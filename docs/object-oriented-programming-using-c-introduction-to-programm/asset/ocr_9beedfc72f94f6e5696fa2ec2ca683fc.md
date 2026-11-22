30 A fully developed Person class most likely would contain more information, such as home address, phone number, and e-mail address. Additionally, you might include a birth date, a Social Security number, or a driver's license number. For simplicity, this Person class is short

```
class Person
{
   private:
      int idNum;
      string lastName;
      string firstName;
   public:
      void setFields(int, string, string);
      void outputData();
};
void Person::setFields(int num, string last, string first)
{
   idNum = num;
   lastName = last;
   firstName = first;
}
void Person::outputData()
{
   cout << "ID #" << idNum << " Name: " <<
      firstName << " " << lastName << endl;
}
```

Figure 10-1 The Person class

The company that uses the Person class soon realizes that the class can be used for all kinds of individuals; customers, full-time employees, part-time employees, and suppliers all have names and numbers as well. The Person class appears to be a good candidate to be inherited by new classes.

30 Often, you can distinguish child and parent classes by the order in which you would most commonly use the terms—you use the child class first and the base class last. For example, Dog represents a category of animals, and Poodle is more specific. You might refer to a “Poodle Dog” but not a “Dog Poodle,” because a Poodle is a more specific example that describes a type of Dog. Similarly, a Customer Person is a more specific example of a Person

To create a derived class, you include the following elements in the order listed:

+   » keyword class
+   » derived class name
+   » colon
+   » class access specifier, either public, private, or protected
+   » base class name
+   » opening brace
+   » class definition statements
+   » closing brace
+   » semicolon