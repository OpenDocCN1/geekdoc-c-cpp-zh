
Because the self parameter references an object of type ChoiceQuestion, and there is a method named display in the ChoiceQuestion class, that method will be called—but that is the method you are currently writing! Written that way, the method would call itself over and over.

Here is the complete program that lets you take a quiz consisting of two ChoiceQuestion objects. We construct both objects and pass each, in turn, to a function presentQuestion. That function displays the question to the user and checks whether the user response is correct.

```
ch10/questiondemo2.py

##
# This program shows a simple quiz with two choice questions.
#
from questions import ChoiceQuestion

def main() :
    first = ChoiceQuestion()
    first.setText("In what year was the Python language first released?")
    first.addChoice("1991", True)
    first.addChoice("1995", False)
    first.addChoice("1998", False)
    first.addChoice("2000", False)
    second = ChoiceQuestion()
    second.setText("In which country was the inventor of Python born?")
    second.addChoice("Australia", False)
    second.addChoice("Canada", False)
    second.addChoice("Netherlands", True)
    second.addChoice("United States", False)
    presentQuestion(first)
    presentQuestion(second)

# Presents a question to the user and checks the response.
# @param q the question
#
def presentQuestion(q) :
    q.display()
    response = input("Your answer: ")
    print(q.checkAnswer(response))

# Start the program.
main()
```

```
ch10/questions.py

## A question with multiple choices.
#
class ChoiceQuestion(Question) :
    # Constructs a choice question with no choices.
    def __init__(self) :
        super().__init__()
        self._choices = []

## Adds an answer choice to this question.
# @param choice the choice to add
# @param correct True if this is the correct choice, False otherwise
##
def addChoice(self, choice, correct):
    self._choices.append(choice)
    if correct:
        # Convert len(choices) to string.
        choiceString = str(len(self._choices))
        self.setAnswer(choiceString)

## Override Question.display().
def display(self):
    # Display the question text.
    super().display()

    # Display the answer choices.
    for i in range(len(self._choices)):
        choiceNumber = i + 1
        print("%d: %s" % (choiceNumber, self._choices[i]))
```

## Program Run

```
In what year was the Python language first released?
1: 1991
2: 1995
3: 1998
4: 2000
Your answer: 2
False
Which country was the inventor of Python born?
1: Australia
2: Canada
3: Netherlands
4: United States
Your answer: 3
True
```

![](img/750b92790cdabe8df976962ba8bc905d_546_0.png)

- 16. What is wrong with the following implementation of the display method?

```
class ChoiceQuestion(Question) :
    ..
    def display(self) :
        print(self._text)
        for i in range(len(self._choices)) :
            choiceNumber = i + 1
            print("%d: %s" % (choiceNumber, self._choices[i]))
```

- 17. What is wrong with the following implementation of the display method?

```
class ChoiceQuestion(Question) :
    ..
    def display(self) :
        self.display()
        for i in range(len(self._choices)) :
            choiceNumber = i + 1
            print("%d: %s" % (choiceNumber, self._choices[i]))
```

- 18. Look again at the implementation of the addChoice method that calls the setAnswer method of the superclass. Why don't you need to call super().setAnswer?
- 19. In the Manager class of Self Check 7, override the getName method so that managers have a * before their name (such as *Lin, Sally).
- 20. In the Manager class of Self Check 7, override the getSalary method so that it returns the sum of the salary and the bonus.

## Practice It

Now you can try these exercises at the end of the chapter: P10.1, P10.2.

## Common Error 10.2 Forgetting to Use the super Function When Invoking a Superclass Method

![](img/750b92790cdabe8df976962ba8bc905d_547_0.png)

A common error in extending the functionality of a superclass method is to forget the super function. For example, to compute the salary of a manager, get the salary of the underlying Employee object and add a bonus:

```
class Manager(Employee) :
    ...
    def getSalary(self) :
        base = self.getSalary()    # Error: should be super().getSalary()
        return base + self._bonus
```

Here self refers to an object of type Manager and there is a getSalary method in the Manager class. Calling that method is a recursive call, which will never stop. Instead, you must explicitly invoke the superclass method:

```
class Manager(Employee) :
    ...
    def getSalary(self) :
        base = super().getSalary()
        return base + self._bonus
```

Whenever you call a superclass method from a subclass method with the same name, be sure to use the super function in place of the self reference.

## 10.5 Polymorphism

In this section, you will learn how to use inheritance for processing objects of different types in the same program.

Consider our first sample program. It presented two Question objects to the user. The second sample program presented two ChoiceQuestion objects. Can we write a program that shows a mixture of both question types?

With inheritance, this goal is very easy to realize. In order to present the question to the user, we need not know the exact type of the question. We just display the question and check whether the user supplied the correct answer. The Question superclass has methods for this purpose. Therefore, we can define the presentQuestion function to expect a Question type object:

```
def presentQuestion(q) :
    q.display()
    response = input("Your answer: ")
    print(q.checkAnswer(response))
```

A subclass reference can be used when a superclass reference is expected.

That is, we can call any method on the q parameter variable that is defined by the Question class.

As discussed in Section 10.1, we can substitute a subclass object whenever a superclass object is expected:

```
second = ChoiceQuestion()
presentQuestion(second) # OK to pass a ChoiceQuestion
```

But you cannot substitute a superclass object when a subclass object is expected. For example, suppose we define the function addAllChoices to add the strings from a list to a ChoiceQuestion object as the choices from which to choose:

```
def addAllChoices(q, choices, correct) :
   for i in range(len(choices)) :
      if i == correct :
         q.addChoice(choices[i], True)
      else :
         q.addChoice(choices[i], False)
```

This function works correctly if we pass a ChoiceQuestion object as the first argument:

```
text = "In which year was Python first released?"
answers = ["1991", "1995", "1998", "2000"]
correct = 1

first = ChoiceQuestion()
first.setText(text)
addAllChoices(first, answers, correct)
```

When the addAllChoices function executes, the q parameter variable refers to a ChoiceQuestion object. But if we create a Question object and pass it to the addAllChoices function instead:

```
...
first = Question()
first.setText(text)
addAllChoices(first, answers, correct)
```

an AttributeError exception will be raised. That is as it should be. The q parameter variable refers to a Question object, but the Question class does not define the addChoice method. You cannot invoke a method on an object that has not been defined by that object's class.

Now let's have a closer look inside the presentQuestion function. It starts with the call

```
q.display() # Does it call Question.display or ChoiceQuestion.display?
```

Which display method is called? If you look at the program output on page 527, you will see that the method called depends on the contents of the parameter variable q. In the first case, q refers to a Question object, so the Question.display method is called. In the second case, q refers to a ChoiceQuestion, so the ChoiceQuestion.display method is called, showing the list of choices.

Method calls are always determined at run time based on the type of the actual object. This is called dynamic method lookup. Dynamic method lookup allows us to treat objects of different classes in a uniform way. This feature is called polymorphism. We ask multiple objects to carry out a task, and each object does so in its own way.

Polymorphism ('having multiple shapes') allows us to manipulate objects that share a set of tasks, even though the tasks are carried out in different ways.
