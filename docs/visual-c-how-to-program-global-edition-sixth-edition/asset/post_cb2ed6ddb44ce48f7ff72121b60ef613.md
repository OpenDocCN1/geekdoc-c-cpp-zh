
## Consecutive case Labels

The switch's cases explicitly test for the values 10, 9, 8, 7 and 6. Lines 33–34 test for the values 9 and 10 (both of which represent the grade A). Listing case labels consecutively in this manner with no statements between them enables the cases to perform the same set of statements—when the switch expression evaluates to 9 or 10, the statements in lines 35–36 execute. The switch statement does not provide a mechanism for testing ranges of values, so every value to be tested must be listed in a separate case label. Each case can have multiple statements. The switch statement differs from other control statements in that it does not require braces around multiple statements in each case.

## The default Case

If no match occurs between the switch expression's value and a case label, the statements after the default label (lines 47–48) execute. We use the default label in this example to process all switch-expression values that are less than 6—that is, all failing grades. If no match occurs and the switch does not contain a default label, program control simply continues with the first statement (if there's one) after the switch statement.

> **Good Programming Practice 6.1**
> Although each case and the default label in a switch can occur in any order, place the default label last for clarity.

## No "Fall Through" in the C# switch Statement

In many other programming languages containing switch, the break statement is not required at the end of a case. In those languages, without break statements, each time a match occurs in the switch, the statements for that case and subsequent cases execute until a break statement or the end of the switch is encountered. This is often referred to as "falling through" to the statements in subsequent cases. This leads to logic errors when you forget the break statement. C# is different from other programming languages—after the statements in a case, you're required to include a statement that terminates the case, such as a break, a return or a throw, otherwise, a compilation error occurs.

1. We discuss the throw statement in Chapter 13, Exception Handling: A Deeper Look.
2. You can implement fall through by replacing the break statement after a case's or default's actions with a statement of the form goto case value; (where value is a literal or constant in one of the switch's cases) or goto default;

## Displaying the Grade Report

Lines 54–76 output a report based on the grades entered (as shown in the input/output window in Fig. 6.9). Line 57 determines whether the user entered at least one grade—this helps us avoid dividing by zero. If so, line 60 calculates the average of the grades. Lines 63–71 then output the total of all the grades, the class average and the number of students who received each letter grade. If no grades were entered, line 75 outputs an appropriate message. The output in Fig. 6.9 shows a sample grade report based on 10 grades.

## 6.8.2 switch Statement UML Activity Diagram

Figure 6.10 shows the UML activity diagram for the general switch statement. Every set of statements after a case label normally ends its execution with a break or return statement to terminate the switch statement after processing the case. Typically, you'll use break statements. Figure 6.10 emphasizes this by including break statements in the activity diagram. The diagram makes it clear that the break statement at the end of a case causes control to exit the switch statement immediately.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_250_0.png)

Fig. 6.10 | switch multiple-selection statement UML activity diagram with break statements.

## 6.8.3 Notes on the Expression in Each case of a switch

In the switch statements cases, constant integral expressions—specific characters in single quotes, such as 'A', '7' or '5'—which represent the integer values of characters. (Appendix C shows the integer values of the characters in the ASCII character set, which is a popular subset of the Unicode character set used by C#.) A string constant (or string literal) is a sequence of characters in double quotes, such as "Welcome to C# Programming!" or const string variable. For strings, you also can use null or string.Empty.

The expression in each case also can be a constant—a value which does not change for the entire app. Constants are declared with the keyword const (discussed in Chapter 7). C# also has a feature called enumerations, which we also present in Chapter 7. Enumeration constants also can be used in case labels. In Chapter 12, we present a more elegant way to implement switch logic—we use a technique called polymorphism to create apps that are often clearer, easier to maintain and easier to extend than apps using switch logic.

## 6.9 Class AutoPolicy Case Study: strings in switch Statements

strings can be used in switch expressions, and string literals can be used in case labels. To demonstrate this, we'll implement an app that meets the following requirements:

> You've been hired by an auto insurance company that serves these northeast states—Connecticut, Maine, Massachusetts, New Hampshire, New Jersey, New York, Pennsylvania, Rhode Island and Vermont. The company would like you to create a program that produces a report indicating for each of their auto insurance policies whether the policy is held in a state with “no-fault” auto insurance—Massachusetts, New Jersey, New York and Pennsylvania.

The app contains two classes—AutoPolicy (Fig. 6.11) and AutoPolicyTest (Fig. 6.12).

## Class AutoPolicy

Class AutoPolicy (Fig. 6.11) represents an auto insurance policy. The class contains:

- auto-implemented int property AccountNumber (line 5) to store the policy’s account number,
- auto-implemented string property MakeAndModel (line 6) to store the car’s make and model (such as a “Toyota Camry”),
- auto-implemented string property State (line 7) to store a two-character state abbreviation representing the state in which the policy is held (e.g., “MA” for Massachusetts),
- a constructor (lines 10–15) that initializes the class’s properties and
- read-only property IsNoFaultState (lines 18–37) to return a bool value indicating whether the policy is held in a no-fault auto insurance state; note the property name—a common naming convention for a bool property is to begin the name with “Is”.

In property IsNoFaultState, the switch expression (line 25) is the string returned by AutoPolicy’s State property. The switch statement compares the switch expression’s value with the case labels (line 27) to determine whether the policy is held in Massachusetts, New Jersey, New York or Pennsylvania (the no-fault states). If there’s a match, then line 28 sets local variable noFaultState to true and the switch statement terminates; otherwise, the default case sets noFaultState to false (line 31). Then IsNoFaultState’s get accessor returns local variable noFaultState’s value.

```csharp
// Fig. 6.11: AutoPolicy.cs
// Class that represents an auto insurance policy.
class AutoPolicy
{
   public int AccountNumber { get; set; } // policy account number
   public string MakeAndModel { get; set; } // car that policy applies to
   public string State { get; set; } // two-letter state abbreviation

   // constructor
   public AutoPolicy(int accountNumber, string makeAndModel, string state)
   {
       AccountNumber = accountNumber;
       MakeAndModel = makeAndModel;
       State = state;
   }

   // returns whether the state has no-fault insurance
   public bool IsNoFaultState
   {
       get
       {
           bool noFaultState;

           // determine whether state has no-fault auto insurance
           switch (State) // get AutoPolicy object's state abbreviation
           {
               case "MA": case "NJ": case "NY": case "PA":
                   noFaultState = true;
                   break;

               default:
                   noFaultState = false;
                   break;
           }

           return noFaultState;
       }
   }
}
```

Fig. 6.11 | Class that represents an auto insurance policy. (Part 1 of 2.)

Fig. 6.11 | Class that represents an auto insurance policy. (Part 2 of 2.)

For simplicity, we do not validate an AutoPolicy's properties, and we assume that state abbreviations are always two uppercase letters. In addition, a real AutoPolicy class would likely contain many other properties and methods for data such as the account holder's name, address, birth date, etc. In Exercise 6.28, you'll be asked to enhance class AutoPolicy by validating its state abbreviation using techniques that you'll learn in Section 6.11.

## Class AutoPolicyTest

Class AutoPolicyTest (Fig. 6.12) creates two AutoPolicy objects (lines 10–11 in Main). Lines 14–15 pass each object to static method policyInNoFaultState (lines 20–28), which uses AutoPolicy methods to determine and display whether the object it receives represents a policy in a no-fault auto insurance state.

```csharp
// Fig. 6.12: AutoPolicyTest.cs
// Demonstrating strings in switch.
using System;
```

Fig. 6.12 | Demonstrating strings in switch. (Part 1 of 2.)
