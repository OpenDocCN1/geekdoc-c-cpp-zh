
## 10.1 Inheritance Hierarchies

A subclass inherits data and behavior from a superclass.

In object-oriented design, **inheritance** is a relationship between a more general class (called the **superclass**) and a more specialized class (called the **subclass**). The subclass inherits data and behavior from the superclass. For example, consider the relationships between different kinds of vehicles depicted in Figure 1.

Every *car* is a *vehicle*. Cars share the common traits of all vehicles, such as the ability to transport people from one place to another. We say that the class *car* inherits from the class *vehicle*. In this relationship, the *vehicle* class is the superclass and the *Car* class is the subclass. In Figure 2, the superclass and subclass are joined with an arrow that points to the superclass.

You can always use a subclass object in place of a superclass object.

Suppose we have an algorithm that manipulates a *Vehicle* object. Because a car is a special kind of vehicle, we can use a *Car* object in such an algorithm, and it will work correctly. The **substitution principle** states that you can always use a subclass object when a superclass object is expected. For example, consider a function that takes an argument of type *Vehicle*:

```
processVehicle(vehicle)
```

![](img/750b92790cdabe8df976962ba8bc905d_531_0.png)

Figure 1 An Inheritance Hierarchy of Vehicle Classes

Figure 2
An Inheritance Diagram

![](img/750b92790cdabe8df976962ba8bc905d_532_0.png)

Because Car is a subclass of Vehicle, you can call that function with a Car object:

```
myCar = Car( . . . )
processVehicle(myCar)
```

Why provide a function that processes Vehicle objects instead of Car objects? That function is more useful because it can handle any kind of vehicle (including Truck and Motorcycle objects). In general, when we group classes into an inheritance hierarchy, we can share common code among the classes.

In this chapter, we will consider a simple hierarchy of classes representing questions. Most likely, you have taken computer-graded quizzes. A quiz consists of questions, and there are different kinds of questions:

- Fill-in-the-blank
- Choice (single or multiple)
- Numeric (when an approximate answer is ok; e.g., 1.33 when the actual answer is 4/3)
- Free response

Figure 3 shows an inheritance hierarchy for these question types.

![](img/750b92790cdabe8df976962ba8bc905d_532_1.png)

We will develop a simple but flexible quiz-taking program to illustrate inheritance.

![](img/750b92790cdabe8df976962ba8bc905d_532_2.png)

Figure 3
Inheritance Hierarchy
of Question Types

At the root of this hierarchy is the question type. A question can display its text, and it can check whether a given response is a correct answer.

```
ch10/questions.py

1 ##
2 # This module defines a hierarchy of classes that model exam questions.
3 #
4 #
5 # A question with a text and an answer.
6 ##
7 class Question :
8     # Constructs a question with empty question and answer strings.
9     #
10    def __init__ (self) :
11        self.__text = ""
12        self.__answer = ""
13
14    ## Sets the question text.
15    # @param questionText the text of this question
16    #
17    def setText(self, questionText) :
18        self.__text = questionText
19
20    ## Sets the answer for this question.
21    #
22    # @param correctResponse the answer
23    #
24    def setAnswer(self, correctResponse) :
25        self.__answer = correctResponse
26
27    ## Checks a given response for correctness.
28    # @param response the response to check
29    # @return True if the response was correct, False otherwise
30    #
31    def checkAnswer(self, response) :
32        return response == self.__answer
33
34    ## Displays this question.
35    #
36    def display(self) :
37        print(self.__text)
```

This question class is very basic. It does not handle multiple-choice questions, numeric questions, and so on. In the following sections, you will see how to form subclasses of the question class.

Here is a simple test program for the Question class:

```
ch10/questiondemo1.py

1 ##
2 # This program shows a simple quiz with one question.
3 #
4 #
5 from questions import Question
6 #
7 # Create the question and expected answer.
q = Question()
9 q.setText("Who is the inventor of Python?")
10 q.setAnswer("Guido van Rossum")

12 # Display the question and obtain user's response.
13 q.display()
14 response = input("Your answer: ")
15 print(q.checkAnswer(response))
```

### Program Run

Who was the inventor of Python?
Your answer: Guido van Rossum
True

## SELF CHECK

- 1. Consider classes Manager and Employee. Which should be the superclass and which should be the subclass?
- 2. What are the inheritance relationships between classes BankAccount, CheckingAccount, and SavingsAccount?
- 3. Figure 7.5 shows an inheritance diagram of exception classes in Python. List all superclasses of the class RuntimeError.
- 4. Consider the method doSomething(car) that takes an argument of type car. List all vehicle classes from Figure 1 whose objects cannot be passed to this method.
- 5. Should a class quiz inherit from the class question? Why or why not?

## Practice It

Now you can try these exercises at the end of the chapter: R10.1, R10.6, R10.8.

## Programming Tip 10.1

### Use a Single Class for Variation in Values, Inheritance for Variation in Behavior

The purpose of inheritance is to model objects with different behavior. When students first learn about inheritance, they have a tendency to overuse it, creating multiple classes even though the variation could be expressed with a simple instance variable.

Consider a program that tracks the fuel efficiency of a fleet of cars by logging the distance traveled and the refueling amounts. Some cars in the fleet are hybrids. Should you create a subclass hybridCar? Not in this application. Hybrids don't behave any differently than other cars when it comes to driving and refueling. They just have better fuel efficiency. A single Car class with an instance variable milesPerGallon that stores a floating-point value is entirely sufficient.

However, if you write a program that shows how to repair different kinds of vehicles, then it makes sense to have a separate class hybridCar. When it comes to repairs, hybrid cars behave differently from other cars.

## Special Topic 10.1

### The Cosmic Superclass: object

In Python, every class that is declared without an explicit superclass automatically extends the class object. That is, the class is the direct or indirect superclass of every class in Python (see Figure 4). The object class defines several very general methods, including the __repr__ method.

The __repr__ method returns a string representation for each object. By default, this includes the name of the class from which the object was created and the name of the module in which the class was defined. For example, we can create two Question objects and print the string representation of each:

```
first = Question()
second = Question()
print(repr(first))
print(repr(second))
```

which results in the output

```
<questions.Question object at 0xb7498d0c>
<questions.Question object at 0xb7498d0c>
```

As you learned in Section 9.11, the __repr__ method can be overridden in a user-defined class to provide a more meaningful representation of the object. For example, in the Fraction class, we defined the __repr__ method to return the string representation of a rational number in the form #/#.

The __repr__ method is often overridden in subclasses for use in debugging. For example, we can override the __repr__ method in the Question class to return both the question and correct answer:

```
class Question :
    ...
    def __repr__(self) :
        return "Question[%s, %s]" % (self._text, self._answer)
```

When testing implementation of the Question class, we can create test objects and print them to verify that they contain the correct data:

```
q = Question()
print("Created object:", q)
```

![](img/750b92790cdabe8df976962ba8bc905d_535_0.png)

Figure 4 The object Class is a Superclass of Every Python Class
