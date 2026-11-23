c. In a class, such a section is by default a private: section.

d. In a struct, such a section is by default a public: section.

19. A possible correct answer is as follows:

```
double difference(BankAccount account1, BankAccount account2)
{
   return (account1.get_balance() - account2.get_balance());
}
```

Note that the following is not correct, because balance is a private member.

```
double difference(BankAccount account1, BankAccount account2)
{
   return (account1.balance - account2.balance); //ILLEGAL
}
```

```
void double_update(BankAccount& the_account)
{
   the_account.update();
   the_account.update();
}
```

Note that since this is not a member function, you must give the object name and dot operator when you call update.

```
BankAccount new_account(BankAccount old_account)
{
   BankAccount temp;
   temp.set(0, old_account.get_rate( ));
   return temp;
}
```

```
YourClass an_object(42, 'A'); //LEGAL
YourClass another_object; //LEGAL
YourClass yet_another_object(); //PROBLEM
an_object = YourClass(99, 'B'); //LEGAL
an_object = YourClass(); //LEGAL
an_object = YourClass; //ILLEGAL
```

The statement marked //PROBLEM is not, strictly speaking, illegal, but it does not mean what you might think it means. If you mean this to be a declaration of an object called yet_another_object, then it is wrong. It is a correct function declaration for a function called yet_another_object that takes zero arguments and that returns a value of type YourClass, but that is not the intended meaning. As a practical matter, you can probably consider it illegal. The correct way to declare an object called