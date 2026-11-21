# The Dot Operator

The dot operator is used to specify a member variable of a structure variable.

# SYNTAX

```
Structure_Variable_Name.Member_Variable_Name
```

```
struct StudentRecord
{
   int student_number;
   char grade;
};

int main()
{
   StudentRecord your_record;
   your_record.student_number = 2001;
   your_record.grade = 'A';
}
```

Some writers call the dot operator the structure member access operator although we will not use that term.

# Structures as Function Arguments

A function can have call-by-value parameters of a structure type and/or call-by-reference parameters of a structure type. The program in Display 10.1, for example, includes a function named get_data that has a call-by-reference parameter with the structure type CDAccount.

A structure type can also be the type for the value returned by a function. For example, the following defines a function that takes three appropriate arguments and returns a value of type CDAccount:

```
CDAccount shrink_wrap(double the_balance,
                     double the_rate, int the_term)
{
   CDAccount temp;
   temp.balance = the_balance;
   temp.interest_rate = the_rate;
   temp.term = the_term;
   return temp;
}
```

Notice the local variable temp of type CDAccount; temp is used to build up a complete structure value, which is then returned by the function. Once you

Functions can return structures