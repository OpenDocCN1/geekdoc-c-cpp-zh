

```
a.setText("Who was the inventor of Python?")
print("Added the text:", a)
q.setAnswer("Guido van Rossum")
print("Added the answer:", q)
```

which produces the following output:

```
Created object: Question[],
Added the text: Question[Who was the inventor of Python?, ]
Added the answer: Question[Who was the inventor of Python?, Guido van Rossum]
```

When debugging your code, knowing the state or contents of an object after an operation is performed is more meaningful than simply knowing the module or class name of the object.

## 10.2 实现子类

在本节中，你将看到如何形成子类，以及子类如何自动从其超类继承功能。

Suppose you want to write a program that handles questions such as the following:

- In which country was the inventor of Python born?
- 1. Australia
- 2. Canada
- 3. Netherlands
- 4. United States

You could write a ChoiceQuestion class from scratch, with methods to set up the question, display it, and check the answer. But you don’t have to. Instead, use inheritance and implement ChoiceQuestion as a subclass of the Question class (see Figure 5). This will allow the ChoiceQuestion subclass to inherit the characteristics and behavior of the Question class that are shared by both.

In Python, you form a subclass by specifying what makes the subclass different from its superclass.

Subclass objects automatically have the instance variables that are declared in the superclass. You declare only instance variables that are not part of the superclass objects.

> A subclass inherits all methods that it does not override.

The subclass inherits all methods from the superclass. You define any methods that are new to the subclass, and change the implementation of inherited methods if the inherited behavior is not appropriate. When you supply a new implementation for an inherited method, you override the method.

![](img/750b92790cdabe8df976962ba8bc905d_536_0.png)

Figure 5 The ChoiceQuestion Class is a Subclass of the Question Class

Like the manufacturer of a stretch limo, who starts with a regular car and modifies it, a programmer makes a subclass by modifying another class.

![](img/750b92790cdabe8df976962ba8bc905d_537_0.png)

> A subclass can override a superclass method by providing a new implementation.

A ChoiceQuestion object differs from a Question object in three ways:

- Its objects store the various choices for the answer.
- There is a method for adding answer choices.
- The display method of the ChoiceQuestion class shows these choices so that the respondent can choose one of them.

When the ChoiceQuestion class inherits from the Question class, it needs to spell out these three differences:

```
class ChoiceQuestion(Question) :
    # The subclass has its own constructor.
    def __init__(self) :
        # This instance variable is added to the subclass.
        self._choices = []

    # This method is added to the subclass.
    def addChoice(self, choice, correct) :
        ...

    # This method overrides a method from the superclass.
    def display(self) :
        ...
```

The class name inside parentheses in the class header denotes inheritance.

## Syntax 10.1 Subclass Definition

| Syntax | class SubclassName(SuperclassName) : |
| :--- | :--- |
| | constructor methods |
| Instance variables can be added to the subclass. | class ChoiceQuestion(Question) : |
| | def __init__(self) : |
| | ... |
| | self._choices = [] |
| Define methods that are added to the subclass. | def addChoice(self, choice, correct) : |
| | ... |
| Define methods that the subclass overrides. | def display(self) : |
| | ... |

A class name inside parentheses in the class header indicates that a class inherits from a superclass.

![](img/750b92790cdabe8df976962ba8bc905d_538_0.png)

## Figure 6 Data Layout of Subclass Object

Figure 6 shows the layout of a ChoiceQuestion object. It has the _text and _answer instance variables that are declared in the Question superclass, and it adds an additional instance variable, _choices.

The addChoice method is specific to the ChoiceQuestion class. You can only apply it to ChoiceQuestion objects, not general Question objects.

In contrast, the display method is a method that already exists in the superclass. The subclass overrides this method, so that the choices can be properly displayed.

All other methods of the Question class are automatically inherited by the ChoiceQuestion class.

You can call the inherited methods on a subclass object:

```
choiceQuestion.setAnswer("2")
```

However, the instance variables of the superclass are private to that class. Only the methods of the superclass should access its instance variables. Note that while Python does not provide a way to protect the instance variables of a superclass, good programming practice dictates that we should enforce this rule ourselves.

In particular, the ChoiceQuestion methods should not directly access the instance variable _answer. These methods must use the public interface of the Question class to access its private data, just like every other function or method.

To illustrate this point, let's implement the addChoice method. The method has two arguments: the choice to be added (which is appended to the list of choices), and a Boolean value to indicate whether this choice is correct. For example,

```
question.addChoice("Canada", True)
```

The first argument is added to the _choices instance variable. If the second argument is True, then the _answer instance variable becomes the number of the current choice. For example, if len(self._choices) is 2, then _answer is set to the string "2".

```
def addChoice(self, choice, correct) :
    self._choices.append(choice)
    if correct :
        # Convert the length of the list to a string
        choiceString = str(len(self._choices))
        self.setAnswer(choiceString)
```

You should not access the _answer variable in the superclass. Fortunately, the Question class has a setAnswer method. You can call that method. On which object? The question that you are currently modifying—that is, the object on which the addChoice method was called. As you learned in Chapter 9, a reference to the object on which a method is called is automatically passed to the self parameter variable of the method. Thus, to call the setAnswer method on that object, use the self reference:

```
self.setAnswer(choiceString)
```

## SELF CHECK

- 6. Suppose q is an object of the class Question and cq an object of the class ChoiceQuestion. Which of the following calls are legal?
  - a. q.setAnswer(response)
  - b. cq.setAnswer(response)
  - c. q.addChoice(choice, True)
  - d. cq.addChoice(choice, True)

```
7. Suppose the Employee class and the Manager class are defined as follows:
class Employee :
    def __init__(self) :
    def setName(self, newName) :
    def setBaseSalary(self, newSalary) :
    def getName(self) :
    def getSalary(self) :
    ...
class Manager(Employee) :
    def __init__(self) :
    def setBonus(self, amount) :
    def getSalary(self) :
    ...
Which methods does the Manager class inherit?
```

- 8. Suppose e is an instance of the Employee class and m is an instance of the Manager class. Which of the following calls are legal?
  - a. x = e.getSalary()
  - b. y = m.getSalary()
  - c. m.setBonus(125.0)
  - d. e.setBonus(20.0)

- 9. Define a class hierarchy that represents different types of airplanes. Include at least 4 classes.

- 10. Define a class SalariedEmployee that is a subclass of the Employee class with a constructor that accepts a salary as an argument. Omit the implementation of the constructor.

## Practice It

Now you can try these exercises at the end of the chapter: R10.3, P10.6, P10.10.

## Common Error 10.1 Confusing Super- and Subclasses

![](img/750b92790cdabe8df976962ba8bc905d_539_0.png)

If you compare an object of type ChoiceQuestion with an object of type Question, you find that
- The ChoiceQuestion object is larger; it has an added instance variable, _choices.
- The ChoiceQuestion object is more capable; it has an addChoice method.

It seems a superior object in every way. So why is ChoiceQuestion called the subclass and Question the superclass?

