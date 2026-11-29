
### 4.9 (Account Modification)

Modify class Account (Fig. 4.11) to provide a Withdraw method that withdraws money from an Account. Ensure that the withdrawal amount doesn't exceed the balance. If it does, the balance should not be changed and the method should display a message indicating "withdrawal amount exceeded account balance." Modify class AccountTest (Fig. 4.12) to test method Withdraw.

### 4.10 (Student Record Class)

Create a class called Student that an institute might use to represent a record for students qualifying from the institute. A Student record should include five pieces of information as either instance variables or auto-implemented properties: a student’s id (type string), a student’s name (type string) and three separate values for scores in three subjects (type decimal). Your class should have a constructor that initializes the five values. Provide a property with a get and set accessor for any instance variables. For the scores in subjects, if the value passed to the set accessor is negative, the value of the instance variable should be left unchanged. Also, provide methods named GetAggregate and GetPercentage that calculate the aggregate marks in the three subjects (sum of three subject marks) and the percentage (i.e., sum divided by the maximum marks, 50, and then multiplied by 100), and then return the aggregate and percentage as decimal value. Write a test app named StudentRecordTest that demonstrates class Student’s capabilities.

### 4.11 (Asset Class)

Create a class called Asset that includes three pieces of information as either instance variables or auto-implemented properties—asset name (type string), asset value (type decimal) and depreciation rate (type decimal). Your class should have a constructor that initializes the three values. Provide a property with a get and set accessor for any instance variables. If the asset value or depreciation rate is negative, the set accessor should leave the instance variable unchanged. Write a test app named AssetTest that demonstrates class Asset’s capabilities. Create two Asset objects and display each object’s amount of depreciation and their depreciated value. Then increase the value of each asset by 5% and display each asset’s amount of depreciation and their depreciated value.

### 4.12 (Coaching Class)

Create a class called Coaching that includes four pieces of information as auto-implemented properties—the coaching type (type string), the number of players (type int), class timings (type string) and charges (type decimal). Your class should have a constructor that initializes the four automatic properties and assumes that the values provided are correct. Provide a method DisplayDetails that displays the coaching type, number of players, class timing and charges (in $) separated by tabs. Write a test app named CoachingTest that demonstrates class Coaching’s capabilities.

### 4.13 (Removing Duplicated Code in Method Main)

In the AccountTest class of Fig. 4.12, method Main contains six statements (lines 13–14, 15–16, 26–27, 29–30 and 41–42) that each display an Account object’s Name and Balance. Study these statements and you’ll notice that they differ only in the Account object being manipulated—account1 or account2. In this exercise, you’ll define a new DisplayAccount method that contains one copy of output statement. The method’s parameter will be an Account object and the method will output the object’s Name and Balance. You’ll then replace the six duplicated statements in Main with calls to DisplayAccount, passing as an argument the specific Account object to output. Modify class AccountTest of Fig. 4.12 to declare the following DisplayAccount method after the closing right brace of Main and before the closing right brace of class AccountTest:

```
static void DisplayAccount(Account accountToDisplay)
{
    // place the statement that displays
    // accountToDisplay’s Name and Balance here
}
```

Replace the comment in the member function’s body with a statement that displays accountToDisplay’s Name and Balance.
Note that Main is a static method. We also declared method DisplayAccount as a static method. When Main needs to call another method in the same class without first creating an object of that class, the other method also must be declared static.

Once you've completed DisplayAccount's declaration, modify Main to replace the statements that display each Account's Name and Balance with calls to DisplayAccount—each receiving as its argument the account1 or account2 object, as appropriate. Then, test the updated AccountTest class to ensure that it produces the same output as shown in Fig. 4.12.

## Making-a-Difference Exercises

### 4.14 (Target-Heart-Rate Calculator)

While exercising, you can use a heart-rate monitor to see that your heart rate stays within a safe range suggested by your trainers and doctors. According to the American Heart Association (AHA) (http://bit.ly/1AHAtargetHeartRates), the formula for calculating your maximum heart rate in beats per minute is 220 minus your age in years. Your target heart rate is a range that is 50–85% of your maximum heart rate. [Note: These formulas are estimates provided by the AHA. Maximum and target heart rates may vary based on the health, fitness and gender of the individual. Always consult a physician or qualified health care professional before beginning or modifying an exercise program.] Create a class called HeartRates. The class attributes should include the person’s first name, last name, year of birth and the current year. Your class should have a constructor that receives this data as parameters. For each attribute provide a property with set and get accessors. The class should also include a property that calculates and returns the person’s age (in years), a property that calculates and returns the person’s maximum heart rate and properties that calculate and return the person’s minimum and maximum target heart rates. Write an app that prompts for the person’s information, instantiates an object of class HeartRates and displays the information from that object—including the person’s first name, last name and year of birth—then calculates and displays the person’s age in years, maximum heart rate and target-heart-rate range.

### 4.15 (Computerization of Health Records)

A health-care issue that has been in the news lately is the computerization of health records. This possibility is being approached cautiously because of sensitive privacy and security concerns, among others. [We discuss such concerns in later exercises.] Computerizing health records could make it easier for patients to share their health profiles and histories among their various health-care professionals. This could improve the quality of health care, help avoid drug conflicts and erroneous drug prescriptions, reduce costs and, in emergencies, could save lives. In this exercise, you’ll design a “starter” HealthProfile class for a person. The class attributes should include the person’s first name, last name, gender, date of birth (consisting of separate attributes for the month, day and year of birth), height (in inches) and weight (in pounds). Your class should have a constructor that receives this data. For each attribute provide a property with set and get accessors. The class should also include methods that calculate and return the user’s age in years, maximum heart rate and target-heart-rate range (see Exercise 4.14), and body mass index (BMI). Write an app that prompts for the person’s information, instantiates an object of class HealthProfile for that person and displays the information from that object—including the person’s first name, last name, gender, date of birth, height and weight—then calculates and displays the person’s age in years, BMI, maximum heart rate and target-heart-rate range.

## Algorithm Development and Control Statements: Part I

### Objectives

In this chapter you will:

- Learn basic problem-solving techniques.
- Develop algorithms through the process of top-down, stepwise refinement with pseudocode.
- Use the `if` and `if...else` selection statements to choose between actions.
- Use the `while` statement to execute statements repeatedly.
- Use counter-controlled and sentinel-controlled iteration.
- Use nested control statements.
- Use the increment, decrement and compound assignment operators.
- Learn about the simple types.
- Understand the elements of structured programming with the sequence, selection and iteration control structures.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_182_0.png)
