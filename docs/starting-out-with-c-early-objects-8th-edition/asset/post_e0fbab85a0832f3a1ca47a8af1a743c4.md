
There is a logical error. The value divided by 2 should be number, not half.
The results are never output.
There is no return 0;

- B) There shouldn't be a semicolon after the #include directive.
- name should be declared as a string or a char array. If declared as string, a
- #include <string> directive is needed.
- The statement cin.getline >> name; should read
- cin >> name;
- The statement cin >> go; should read
- cin.get(go);

## Chapter 4

- 1. relational
- 3. false, true
- 5. true, false
- 7. false
- 9. !
- 11. &&
- 13. block (or local)
- 15. break
- 17. if (y == 0)
    x = 100;
- 19. if (score >= 90)
    cout << "Excellent";
    else if (score >= 80)
    cout << "Good";
    else
    cout << "Try Harder";
- 21. if(x < y)
    q = a + b;
    else
    q = x * 2;
- 23. T, F, T
- 25. if (grade >= 0 && grade <= 100)
    cout << "The number is valid.";
- 27. if (hours < 0 || hours > 80)
    cout << "The number is not valid.";

- 29. 
- if(sales < 10000)
-  commission = .10;
-  else if (sales <= 15000)
-  commission = .15;
-  else
-  commission = .20;

- 31. It should read
- if (!(x > 20))

- 33. It should use || instead of &&.

- 35. A) The first cout statement is terminated by a semicolon too early.
- The definition of score1, score2, and score3 should end with a semicolon.
- The following statement:
- if (average = 100)
- should read:
- if (average == 100)
- perfectScore is used before it is declared.
- The following if statement should not be terminated with a semicolon:
- if (perfectScore);
- The conditionally executed block in the if statement shown above should
- end with a closing brace.
- B) The conditionally executed blocks in the if/else construct should be
- enclosed in braces.
- The following statement:
- cout << "The quotient of " << num1 <<
- should end with a semicolon, rather than with a <<.
- C) The trailing else statement should come at the end of the if/else construct.
- D) A switch case construct cannot be used to test relational expressions.
- An if/else if statement should be used instead.

## Chapter 5

- 1. increment
- 3. prefix
- 5. body
- 7. pretest
- 9. infinite (or endless)
- 11. running total
- 13. sentinel
- 15. do-while

- 17. initialization, test, update

- 19. break

- 21. fstream

- 23. It will be erased and a new file with the same name will be created.

- 25. It marks the location of the next byte to be read. When an input file is opened, its read position is initially set to the first byte in the file.

```
int num;
cin >> num;
num *=2;
while (num < 50)
{   cout << num << endl;
    num *=2;
}
```

```
for (int x = 0; x <= 1000; x += 10)
    cout << x;
```

```
for (int row = 1; row <= 3; row++)
{   for (int star = 1; star <= 5; star++)
        cout << '*';
    cout << endl;
}
```

```
char doAgain;
int sum = 0;

cout << "This code will increment sum 1 or more times.\n";
do
{   sum++;
    cout << "Sum has been incremented. "
         << "Increment it again(y/n)? ";
    cin >> doAgain;
} while ((doAgain == 'y') || (doAgain == 'Y'));

cout << "Sum was incremented " << sum << " times.\n";
```

```
for (int count = 0; count < 50; count++)
    cout << "count is " << count << endl;
```

```
ofstream outfile;
outfile.open("numbers.txt");
for (int num = 1; num <= 100; num++)
    outfile << num << "  ";
outfile.close();
```

- 39. Nothing will print. The erroneous semicolon after the while condition causes the while loop to end there. Because x will continue to remain 1, x < 10 will remain true and the infinite loop can never be exited.

- 41. 2 4 6 8 10

- 43. A) The statement `result = ++(num1 + num2);` is invalid.
- B) The while loop tests the variable `again` before any values are stored in it.
- The while loop is missing its opening and closing braces.
- 45. A) The expression tested by the do-while loop should be `choice == 1` instead of `choice = 1`.
- B) The variable `total` is not initialized to 0.
- The while loop does not change the value of `count`, so it iterates an infinite number of times.

## Chapter 6

- 1. header
- 3. `showValue(5);`
- 5. arguments
- 7. value
- 9. local
- 11. Global
- 13. local
- 15. `return`
- 17. last
- 19. reference
- 21. reference
- 23. parameter lists
- 25. Arguments appear in the parentheses of a function call. They are the actual values passed to a function. Parameters appear in the parentheses of a function heading. They are the variables that receive the arguments.
- 27. Function overloading means including more than one function in the same program that has the same name. C++ allows this providing the overloaded functions can be distinguished by having different parameter lists.
- 29. You want the function to change the value of a variable that is defined in the calling function.
- 31. Yes, but within that function only the local variable can be “seen” and accessed.

```
33. `double half(double value)`
{
   `return value / 2;`
}
```

```
35. `void timesTen(int num)`
{
   `cout << num * 10;`
}
```

```
37. void getNumber(int &number)
{
    cout << "Enter an integer between 1 and 100";
    cin >> number;
    while (number < 1 || number > 100)
    {
        cout << "This value is out of the allowed range.\n"
        << "Enter an integer between 1 and 100";
    }
}
```

- 39. A) The data type of value2 and value3 must be declared.
- The function is declared void but returns a value.
- B) The assignment statement should read:
- average = (value1 + value2 + value3) / 3.0;
- The function is declared as a double but returns no value.
- C) width should have a default argument value.
- The function is declared void but returns a value.
- D) The parameter should be declared as:
- int &value
- The cin statement should read:
- cin >> value;
- E) The functions must have different parameter lists.

## Chapter 7

- 1. Abstract Data Type
- 3. procedural and object-oriented
- 5. data and procedures (i.e., functions)
- 7. instantiating
- 9. member variables
- 11. encapsulation
- 13. member variables, member functions
- 15. mutator
- 17. class
- 19. return
- 21. destroyed
- 23. default
- 25. constructor, destructor
- 27. public
- 29. False. It can be both passed to a function and returned from a function.

separate (i.e., each in their own file)

Canine.cpp

public

initialization list, constructor

Inventory trivet = {555, 110};

```
struct TempScale
{   double fahrenheit;
    double celsius;
};
struct Reading
{   int windSpeed;
    double humidity;
    TempScale temperature;
};
Reading today;
today.windSpeed = 37;
today.humidity = .32;
today.temperature.fahrenheit = 32;
today.temperature.celsius = 0;
```

```
void inputReading(Reading &r)
{
    cout << "Enter the wind speed: ";
    cin >> r.windSpeed;
    cout << "Enter the humidity: ";
    cin >> r.humidity;
    cout << "Enter the fahrenheit temperature: ";
    cin >> r.temperature.fahrenheit;
    cout << "Enter the celsius temperature: ";
    cin >> r.temperature.celsius;
}
```

```
union Items
{
    char alpha;
    int num;
    long bigNum;
    double real;
};
Items anItem;
```

```
Inventory(string id = 0, string descrip = "new", int qty = 0)
{ prodID = id; prodDescription = descrip; qtyInStock = qty; }
```

A) The structure declaration has no tag.
B) The semicolon is missing after the closing brace.

A) The Names structure needs a constructor that accepts 2 strings.
B) Structure members cannot be initialized in the structure declaration.

- 53. A) The semicolon should not appear after the word DumbBell in the class declaration.
- Even though the weight member variable is private by default, it should be
- preceded with the private access specifier.
- Because the setWeight member function is defined outside the class
- declaration, its function header must appear as:

```
void DumbBell::setWeight(int w)
```

- The line that reads:

```
DumbBell.setWeight(200);
```

- should read:

```
bar.setWeight(200);
```

- Because the weight member variable is private, it cannot be accessed outside
- the class, so the cout statement cannot legally output bar.weight. There
- needs to be a public getWeight() function that the main program can call.

- B) Constructors must be public, not private.
- Both constructors are considered the default constructor. This is illegal since
- there can be only one default constructor.
- All the parameters in the change function header should have a data type.

- 55. A) The nouns are

| Bank | Savings Account | Money | Interest rate |
|---|---|---|---|
| Account | Checking Account | Balance | |
| Customer | Money market account | Interest | |

- After eliminating duplicates, objects, and simple values that can be stored in
- class variables, the potential classes are: Bank, Account, and Customer.

- B) The only class needed for this particular problem is Account.

- C) The Account class must know its balance and interest rate.
- The Account class must be able to handle deposits and withdrawals and
- calculate interest earned. It is this last capability, calculating interest earned, that
- this application will use.

## Chapter 8

- 1. size declarator
- 3. subscript
- 5. size declarator, subscript
- 7. initialization
- 9. initialization list
- 11. subscript
- 13. value
- 15. multidimensional
- 17. two
- 19. columns
