
int main()
{
   InsurancePolicy aPolicy;
   aPolicy.setPolicy(1771, "Johnson", 299.95);
   cout << "Directly from main(), annual rate is "
      << aPolicy.annualRate << endl;
   /* cout << "Directly from main(), policy holder is "
      << aPolicy.policyHolder << endl; */
   /* cout << "Directly from main(), policy number is "
      << aPolicy.policyNumber << endl; */
   return 0;
}

Figure 10-10 Program using the InsurancePolicy class

However, the two shaded and commented cout statements in Figure 10-10 are not correct. If you remove the comment designation from either of these statements, the program does not compile, and you receive an error message indicating that you cannot access protected or private members of the class. The InsurancePolicy class fields policyNumber and policyHolder are not accessible from within the main() function because they are not public.

If a derived class, AutomobileInsurancePolicy, uses the protected access specifier when inheriting from InsurancePolicy, then the following statements hold true:

- The field named policyNumber, which is private in InsurancePolicy, is inaccessible in the derived class.
- The field named policyHolder, which is protected in the base class, remains protected in the derived class.
- The field named annualRate, which is public in the base class, becomes protected in the derived class.
- The functions setPolicy() and showPolicy(), which are public in InsurancePolicy, become protected in the derived class.

In other words, with a protected inheritance specifier, all public and protected members of the base class become protected in the child class, and all private members of the base class remain inaccessible to the child class.

Suppose you want three of the protected and public members of the base class (policyHolder, annualRate, and setPolicy()) to remain protected in the AutomobileInsurancePolicy class, but you want only the showPolicy() function to become public. You still can derive AutomobileInsurancePolicy with protected access, but you also can override the protected inheritance access specifier for only the showPolicy() function. In the AutomobileInsurancePolicy class definition, you could add the code shown in Figure 10-11.

The shaded statement shows that access for the showPolicy() function is public within AutomobileInsurancePolicy, even though all other public members of InsurancePolicy are protected within the child, AutomobileInsurancePolicy. Notice that you do not use parentheses after the name of the showPolicy() function in the statement that alters its access. If you do, the C++ compiler attempts to declare the same function multiple times.

```
class AutomobileInsurancePolicy : protected InsurancePolicy
// inheritance is still protected
{
public:
    InsurancePolicy::showPolicy;
    // showPolicy() is public in the
    // AutomobileInsurancePolicy class
}
```

Figure 10-11 AutomobileInsurancePolicy class with one function's access overriding the class access specifier

For the showPolicy() function to become public within the AutomobileInsurancePolicy subclass, the shaded statement in Figure 10-11 must appear in the public section of the AutomobileInsurancePolicy class. The statement includes the public class name and the name of the method whose access will be different than that indicated by the inheritance access specifier. The InsurancePolicy class name and scope resolution operator must appear before the showPolicy() function name. Additionally, and most oddly, no parentheses appear after the showPolicy() function name within the child class. The use of showPolicy indicates neither a function definition nor a function call, and you must omit the parentheses to compile the program without errors.

The showPolicy() function that is public within the InsurancePolicy class is also public in the AutomobileInsurancePolicy class, even though protected inheritance was used. The showPolicy() function can be used in a main() function (or other function) with any InsurancePolicy or AutomobileInsurancePolicy object. If showPolicy() remained protected in the child class, only functions that were members of InsurancePolicy or AutomobileInsurancePolicy (or their future descendants) could use it.

Within the AutomobileInsurancePolicy class, the protected access specifier is overridden for the showPolicy() function. In this example, showPolicy() is allowed more liberal access than other class members, but the function does not have more liberal access than it originally has in InsurancePolicy. You can override a function's original access specifier in a parent class to make it more liberal in the child. However, you can override the inherited access to make an individual member's access more conservative.

Remember: For most C++ classes, data is `private` or `protected`, and most functions are `public`. Most inheritance is activated with `public` access so that child class members retain the same access that's available in the parent class. However, you can achieve a variety of effects by inheriting with any of the three access specifiers, and overriding the access specifier for particular child class members.

> As a real-life analogy of a situation in which child class members should have varying privileges, consider a parent with money that is accessible to a child for some functions such as `payCollegeTuition()` but not for others, such as `throwWildParty()`.

## TWO TRUTHS AND A LIE: OVERRIDING INHERITED ACCESS

- Base class members that are `private`, `protected`, or `public` can be inherited with `private`, `protected`, or `public` access; therefore there are nine possible combinations.
- You can override the class access specifier for any specific class members; when you do so for functions, you do not use parentheses after the function name.
- With `protected` inheritance specifier, all members of the base class become protected in the child class.

## OVERRIDING AND OVERLOADING PARENT CLASS FUNCTIONS

When a new class is derived from an existing class, the derived class has access to nonprivate member functions in the base class. The new class also can have its own member functions. Those functions can have names that are identical to the function names in the base class. Any child class function with the same name and argument list as the parent overrides the parent function; any child class function with the same name as the parent, yet with an argument list that differs from the parent's, overloads the parent function.

> When a child class function overrides a parent class function, the parent class function can still be called if you have redefined the function.

Recall the `Person` class from Figure 10-8, and repeated for your convenience in Figure 10-42. (In this example, the data fields have been declared `protected` so a child class can access them directly.) It contains three fields (`idNum`, `lastName`, and `firstName`) and three functions (`setFields()`, `outputData()`, and `getId()`).

```
class Person
{
    protected:
        int idNum;
        string lastName;
        string firstName;
    public:
        void setFields(int, string, string);
        void outputData();
        int getId();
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
int Person::getId()
{
    return idNum;
}
```

Figure 10-12 The Person class

Suppose you create a class named Employee that derives from Person. The Employee class inherits the members of Person, so every Employee has an idNum, lastName, and firstName; additionally, Employee includes a department number and an hourly pay rate. The Employee class also includes a new setFields() function because it has additional data members—a department number and pay rate—that must be accommodated. Figure 10-13 shows the definition of the Employee class. The shaded setFields() function has the same name as the setFields() function in the parent class, but has an extended argument list so that values can be assigned for department number and pay.

```
class Employee : public Person
{
    private:
        int dept;
        double hourlyRate;
    public:
        void setFields(int, string, string, int, double);
    :
```

Figure 10-13 The Employee class definition
