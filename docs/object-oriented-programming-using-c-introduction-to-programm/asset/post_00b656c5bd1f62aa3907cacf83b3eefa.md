
Consider the BaseballPlayer structure in Figure 3-32. It contains two public fields: a player number and the number of hits.

Remember that a struct definition always ends with a semicolon following the closing curly brace.

```cpp
struct BaseballPlayer
{
    int playerNumber;
    int numberOfHits;
};
```

Figure 3-32 A BaseballPlayer structure with two fields

A program that declares a BaseballPlayer object named ourShortStop is shown in Figure 3-33; a sample execution is shown in Figure 3-34. The program prompts the user for ourShortStop's data, then uses a nested decision to display one of three messages about the player's performance. The program is straightforward; examine it so that you understand that structure object fields are simply variables like any other. Although their identifiers might look long because of the need for the object name, the dot, and the field name, structure object fields still can be used to control decisions the same way as simple variables do.

```cpp
#include<iostream>
using namespace std;
struct BaseballPlayer
{
    int playerNumber;
    int numberOfHits;
};
int main()
{
    BaseballPlayer ourShortStop;
    const int LOW_HITS = 5;
    const int HIGH_HITS = 20;
    cout << "Enter baseball player's number ";
    cin >> ourShortStop.playerNumber;
    cout << "Enter number of hits ";
    cin >> ourShortStop.numberOfHits;
    cout << "Player number " << ourShortStop.playerNumber <<
        " with " << ourShortStop.numberOfHits << " hits." <<
        endl;
    if(ourShortStop.numberOfHits < LOW_HITS)
        cout << "Player is performing poorly" << endl;
    else
        if(ourShortStop.numberOfHits >= HIGH_HITS)
            cout << "Player is doing well" << endl;
        else
            cout << "Wow!" << endl;
    return 0;
}
```

Figure 3-33 A program that declares and uses a BaseballPlayer object

![](img/931ae0131a3043a96531f0f62c6ccd8c_130_0.png)

Figure 3-34 A sample execution of the program in Figure 3-33

## TWO TRUTHS AND A LIE: MAKING DECISIONS WITH STRUCTURE FIELDS

Consider the following Mortgage structure:

```cpp
struct Mortgage
{
    int accountNum;
    double balance;
};
```

Assume you have made these declarations: Mortgage mort1, mort2;

- 1. The following is a valid Boolean expression: Mortgage.balance < 0
- 2. The following is a valid Boolean expression: mort1.balance == mort2.balance
- 3. The following is a valid Boolean expression: mort1.accountNum == 9999

The key statement is if you use the name of the object, add a dot, and then the member name to make comparisons; you do not use the structure name

## YOU DO IT

### USING A SINGLE-ALTERNATIVE if

In the following steps, you create a program that demonstrates some of the decision-making capabilities of C++. You will write an interactive program that offers advice on what type of pet to select, based on the potential owner's time at home and availability and size of a yard.

- 1. Open your C++ editor and type identifying comment lines. Then type the following statements:

```cpp
#include<iostream>
using namespace std;
```

- 2. Begin the `main()` function and declare a variable that will hold the number of hours the user is gone from home on a typical day. Also declare a constant that will serve as the cut-off number of hours gone from home, over which the user should consider owning a cat.

```cpp
int main()
{
    int hoursGone;
    const int MANY_HOURS = 6;
}
```

- 3. Ask the user how many hours he or she is gone from home, accept the answer, and if the user is gone more than 6 hours, suggest owning a cat. You will use a simple, single-alternative `if` statement. Also add the `return 0;` statement.

```cpp
cout << "On average, how many hours are you gone from home each day? ";
cin >> hoursGone;
if (hoursGone > MANY_HOURS)
    cout << "You should consider a cat" << endl;
```

- 4. Add the `return 0;` statement and the closing curly brace for the program, then save it as `PetChooserCat.cpp`.

- 5. Compile and execute the program. When you enter a value that is 7 or more, the program advises you to consider owning a cat. Execute the program again, and when you enter a value less than 6, the program just ends, with no output offered.

### USING A DUAL-ALTERNATIVE `if`

In the next steps, you will add an `else` clause to the decision in the PetChooserCat application.

- 1. Open the `PetChooserCat.cpp` application if it is not still open on your screen. Immediately save the file as `PetChooserCatOrDog.cpp`.

- 2. Add an `else` clause to the `hoursGone` decision. After the output statement that advises owning a cat, add the following:

```cpp
else
    cout << "You can consider a dog" << endl;
```

- 3. Save the application, compile and execute it. This time, at the prompt, if you enter a value 6 or less hours gone from home, the application displays the message that you can consider owning a dog. Figure 3-35 shows a sample execution.

![](img/931ae0131a3043a96531f0f62c6ccd8c_131_0.png)

Figure 3-35 Sample execution of PetChooserCatOrDog application

### USING A COMPOUND CONDITION AND NESTED ifs

In the next steps, you will increase the sophistication of the pet-choosing application by providing advice on the specific breed of dog the user can consider owning.

- 1. Open the PetChooserCatOrDog.cpp application if it is not still open on your screen. Immediately save the file as PetChooser.cpp.

- 2. Near the other variables at the top of the file, add a new variable that holds the user's response to a question about a fenced yard, and another variable that holds the size of the yard. Also, add two constants that set the limits for yards considered to be small and large.

```cpp
char haveYard;
int sizeOfYardInSqFeet;
const int SMALL_YARD = 400;
const int LARGE_YARD = 2500;
```

- 3. Next, you will modify the output of the application by adding another question to the else clause of the existing decision, so you can ask more questions before advising the user on a breed of dog. Modify the else clause in the current program decision by inserting curly braces around the statement cout << "You can consider a dog" << endl;. Also, modify this cout statement by inserting a comma and a space after dog and before the closing quote, and by removing << endl (but retaining the semicolon). This last modification will allow more output to appear as part of the << "You can consider a dog" statement, on the same line.

- 4. Within the newly created else block of the application, just after the opening curly brace but before the output statement, add a fenced-yard prompt and response as follows:

```cpp
cout << "Do you have a fenced yard? Y or N ";
cin >> haveYard;
```

- 5. After the output statement, but before the closing curly brace of the else clause, add the following new selection that offers advice on the size of the breed.

```cpp
if(haveYard == 'N' || haveYard == 'n')
    cout << "but a very small breed, such as a Chihuahua" <<
    endl;
else
    cout << "but you can consider a larger breed" << endl;
}
```

- 6. Save, compile, and test the program.

- 7. Next, you can make the application offer more detailed advice on the larger dog breeds. After the output statement advising a larger breed, but before the last three closing curly braces in the program, add another question about yard size. Notice, the user only sees the yard size question if the user has not entered 'N' or 'n' to the question that asks whether there is a yard.

```cpp
cout << "What is the size of your yard in square feet? ";
cin >> sizeOfYardInSqFeet;
```

```cpp
if(sizeOfYardInSqFeet <= SMALL_YARD)
    cout << "Consider a Schnauzer" << endl;
else
    if(sizeOfYardInSqFeet <= LARGE_YARD)
        cout << "Consider a Golden or Labrador Retriever" <<
            endl;
    else
        cout << "You can consider a Great Dane" << endl;
```

- 8. Save the file, then compile it. (To help you locate any errors, Figure 3-36 shows the entire application). Execute the program several times using different combinations of responses, and make sure the program’s output is correct. For example, Figure 3-37 shows a sample execution when the user is gone only 2 hours a day and has a medium-sized yard.

```cpp
#include<iostream>
using namespace std;
int main()
{
    int hoursGone;
    const int MANY_HOURS = 6;
    char haveYard;
    int sizeOfYardInSqFeet;
    const int SMALL_YARD = 400;
    const int LARGE_YARD = 2500;
    cout << "On average, how many hours are you " <<
        "gone from home each day? ";
    cin >> hoursGone;
    if(hoursGone > MANY_HOURS)
        cout << "You should consider a cat" << endl;
    else
    {
        cout << "Do you have a fenced yard? Y or N ";
        cin >> haveYard;
        cout << "You can consider a dog, ";
        if((haveYard == 'N' || haveYard == 'n'))
            cout << "but a very small breed, " <<
                "such as a Chihuahua" << endl;
        else
        {
            cout << "but you can consider a larger breed" <<
                endl;
            cout << "What is the size of your yard " <<
                "in square feet? ";
            cin >> sizeOfYardInSqFeet;
            if(sizeOfYardInSqFeet <= SMALL_YARD)
                cout << "Consider a Schnauzer" << endl;
        }
    }
}
