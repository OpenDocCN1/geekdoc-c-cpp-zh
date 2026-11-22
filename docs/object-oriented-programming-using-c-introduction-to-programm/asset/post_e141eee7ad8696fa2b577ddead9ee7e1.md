
Consider a simple Dog class like the one shown in Figure 12-30. It holds a Dog's name and age, and supports overloaded insertion and extraction operators. In this example, the overloaded extraction operator that provides data entry uses the shaded if statement to instantiate and throw a RangeException object (as defined in Figure 12-23) if the Dog's age is higher than the specified limit.

```
class Dog
{
   friend ostream& operator<<(ostream&, Dog&);
   friend istream& operator>>(istream&, Dog&) throw(RangeException);
   private:
      string name;
      int age;
};
ostream& operator<<(ostream& out, Dog& dog)
{
   out << dog.name << " Age: " << dog.age << " years old";
   return out;
}
istream& operator>>(istream& in, Dog& dog)
{
   const int HIGH_AGE = 20;
   cout << "Enter dog's name ";
   in >> dog.name;
   cout << "Enter age ";
   in >> dog.age;
   if(dog.age > HIGH_AGE)
   {
      RangeException re(dog.age);
      throw(re);
   }
   return in;
}
```

Figure 12-30 The Dog class

```
class KennelReservation
{
   friend ostream& operator<<(ostream&, KennelReservation);
   friend istream& operator>>(istream&, KennelReservation&)
      throw (RangeException);
   private:
      int kennelNumber;
      Dog dog;
      int month;
      int day;
};
ostream& operator<<(ostream& out, KennelReservation res)
{
   out << "Reservation for " << res.dog << " for " <<
      res.month << "/" << res.day << " for kennel #" <<
      res.kennelNumber;
   return out;
}
istream& operator>>(istream& in, KennelReservation& res)
   throw (RangeException)
{
   cout << "Enter kennel # ";
   in >> res.kennelNumber;
   cout << "Enter month: ";
   in >> res.month;
   cout << "Enter day: ";
   in >> res.day;
   in >> res.dog; // call to Dog operator>>()
   return in;
}
```

Figure 12-31 The KennelReservation class

Within the KennelReservation class in Figure 12-31, both shaded exception specifications could be deleted if the program is compiled using Visual C++, and the class still would function properly. However, they provide useful documentation. Without the exception specifications, a client who uses the KennelReservation class might be unaware or forget that the dog class throws an exception. Using the exception specification clause in the KennelReservation input function prototype and header provides a reminder to users that they might want to place the KennelReservation operator>>() call within a try block, and they might want to catch any potentially thrown RangeException object.

Figure 12-32 shows a main() function that instantiates a KennelReservation object, and Figure 12-33 shows a typical function. When the user enters KennelReservation data, Dog data also is entered. When the user's data causes an exception, the istream input function throws an exception to the KennelReservation input function, which throws the exception to main(), which in turn catches it and displays a message. In this main() function, the Dog is allowed to have a high age, but a warning message is issued. Other client programs that use the KennelReservation class might use a default age or require the user to reenter the age.

```
int main()
{
   KennelReservation aRes;
   try
   {
      cin >> aRes;
   }
   catch (RangeException re)
   {
      cout << "Age was entered as " << re.getUser() <<
         "." << endl;
      cout << "That is a very high age, " <<
         "but technically possible." << endl;
      cout << "Please call the owner and verify the age." <<
         endl;
   }
   cout << aRes << endl;
   return 0;
}
```

Figure 12-32 A main() function that instantiates a KennelReservation

![](img/931ae0131a3043a96531f0f62c6ccd8c_611_0.png)

Figure 12-33 Typical execution of program in Figure 12-32

### TWO TRUTHS AND A LIE: UNWINDING THE STACK

- 1. If a function doesn't catch a thrown exception, then another function that it calls can catch it.
- 2. Each time a program calls a function, the address of the place to which the logic should return at the end of the function is stored in a memory location called the stack.
- 3. A function might contain an exception specification, yet not contain any throw statements.

## RETHROWING EXCEPTIONS

In the KennelReservation example in the last section, a Dog class function threw an exception to a KennelReservation class function. The KennelReservation function did not catch the exception, so the exception automatically was thrown up the stack to the main() function. If main() had not caught the exception, the program would have terminated.

The KennelReservation function was written to not handle the exception, but it could have been written to handle it, and then the exception would have stopped there and not have traveled up the stack to main(). As yet another alternative, the KennelReservation function could have been written to partially handle the exception but still send it on to main(). When a catch block receives an exception, it can handle it completely, partially handle it and pass it on, or just pass it on. Rethrowing an exception is the act of explicitly passing a caught exception along to a higher-level catch block. You rethrow an exception using the following statement:

```
throw;
```

Figure 12-34 shows a rewritten operator>>() function for the KennelReservation class. The only changes from Figure 12-31 are shaded:

- The statement that accepts Dog information has been placed in a try block.
- Instead of allowing any thrown exception to just be passed up the chain, a catch block is inserted to display a message for a new rule about purchasing an insurance policy that the kennel has implemented.
- The throw statement throws the caught RangeException object up the stack to any function that calls this one.

```
istream& operator>>(istream& in, KennelReservation& res)
{
    cout << "Enter kennel # ";
    in >> res.kennelNumber;
    cout << "Enter month: ";
    in >> res.month;
    cout << "Enter day: ";
    in >> res.day;

    try
    {
        in >> res.dog; // call to Dog operator>>()
    }
    catch (RangeException re)
    {
        cout << endl << "Note - as of January first" << endl <<
            "owners of dogs that are " << re.getUser() <<
            " years old " << endl <<
            "are required to purchase " <<
            "a $20 insurance policy" << endl << endl;
        throw;
    }
    return in;
}
```

Figure 12-34 A function that handles, then rethrows, an exception

Figure 12-35 shows an execution of the program in Figure 12-31 into which the revised KennelReservation class operator>>() function has been inserted. You can see from the output that when an exception is thrown from the Dog class, the KennelReservation class handles it by displaying the insurance message, and then main() handles it further by displaying the reminder to check with the owner about the accuracy of the age.

![](img/931ae0131a3043a96531f0f62c6ccd8c_613_0.png)

Figure 12-35 Typical execution of the program in Figure 12-34
