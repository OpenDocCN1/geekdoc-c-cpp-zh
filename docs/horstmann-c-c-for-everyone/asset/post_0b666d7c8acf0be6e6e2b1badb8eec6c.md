
Instead, you need to store the actual objects elsewhere and collect their locations in an array by storing pointers. We will discuss the use of pointers in the next section.

## 10.4.2 Pointers to Base and Derived Classes

To access objects from different classes in a class hierarchy, use pointers. Pointers to the various objects all have the same size—namely, the size of a memory address—even though the objects themselves may have different sizes.

Here is the code to set up the array of pointers (see Figure 6):

```
Question* quiz[2];
quiz[0] = new Question;
quiz[0]->set_text("Who was the inventor of C++?");
quiz[0]->set_answer("Bjarne Stroustrup");
quiz[1] = new ChoiceQuestion;
quiz[1]->set_text("In which country was the inventor of C++ born?");
quiz[1]->add_choice("Australia", false);
...
quiz[1] = cq_pointer;
```

As the highlighted code shows, you simply define the array to hold pointers, allocate all objects by calling new, and use the -> operator instead of the dot operator.

A derived-class pointer can be converted to a base-class pointer.

Note that the last assignment assigns a derived-class pointer of type ChoiceQuestion* to a base-class pointer of type Question*. This is perfectly legal. A pointer is the starting address of an object. Because every ChoiceQuestion is a special case of a Question, the starting address of a ChoiceQuestion object is, in particular, the starting address of a Question object. The reverse assignment—from a base-class pointer to a derived-class pointer—is an error.

The code to present all questions is

```
for (int i = 0; i < QUIZZES; i++)
{
quiz[i]->display();
cout << "Your answer: ";
getline(cin, response);
cout << quiz[i]->check_answer(response) << endl;
}
```

Again, note the use of the -> operator because quiz[i] is a pointer.

![](img/a735f9b626e35f219906b2e4385b73b7_484_0.png)

Figure 6 An Array of Pointers Can Store Objects from Different Classes

## 10.4.3 Virtual Functions

When you collect objects of different classes in a class hierarchy, and then invoke a member function, you want the appropriate member function to be applied. For example, when you call the display member function on a `Question*` pointer that happens to point to a `ChoiceQuestion`, you want the choices to be displayed.

For reasons of efficiency, this is not the default in C++. By default, a call `quiz[i]->display();` always calls `Question::display` because the type of `quiz[i]` is `Question*`.

However, in this case you really want to determine the actual type of the object to which `quiz[i]` points, which can be either a `Question` or a `ChoiceQuestion` object, and then call the appropriate function. In C++, you must alert the compiler that the function call needs to be preceded by the appropriate function selection, which can be a different one for every iteration in the loop. You use the `virtual` reserved word for this purpose:

```
class Question
{
public:
   Question();
   void set_text(string question_text);
   void set_answer(string correct_response);
   virtual bool check_answer(string response) const;
   virtual void display() const;
private:
   ...
};
```

The `virtual` reserved word must be used in the *base class*. All functions with the same name and parameter variable types in derived classes are then automatically virtual. However, it is considered good taste to supply the `virtual` reserved word for the derived-class functions as well.

```
class ChoiceQuestion : public Question
{
public:
   ChoiceQuestion();
   void add_choice(string choice, bool correct);
   virtual void display() const;
private:
   ...
};
```

You do not supply the reserved word `virtual` in the function definition:

```
void Question::display() const // No virtual reserved word
{
   cout << text << endl;
}
```

> When a virtual function is called, the version belonging to the actual type of the implicit parameter is invoked.

Whenever a virtual function is called, the compiler determines the type of the implicit parameter in the particular call at run time. The appropriate function for that object is then called. For example, when the `display` function is declared virtual, the call `quiz[i]->display();` always calls the function belonging to the actual type of the object to which `quiz[i]` points—either `Question::display` or `ChoiceQuestion::display`.

In the same way that vehicles can differ in their method of locomotion, polymorphic objects carry out tasks in different ways.

![](img/a735f9b626e35f219906b2e4385b73b7_486_0.png)

## 10.4.4 Polymorphism

Polymorphism (literally, “having multiple shapes”) describes objects that share a set of tasks and execute them in different ways.

The quiz array collects a mixture of both kinds of questions. Such a collection is called polymorphic (literally, “of multiple shapes”). Objects in a polymorphic collection have some commonality but are not necessarily of the same type. Inheritance is used to express this commonality, and virtual functions enable variations in behavior.

Virtual functions give programs a great deal of flexibility. The question presentation loop describes only the general mechanism: “Display the question, get a response, and check it.” Each object knows on its own how to carry out the specific tasks: “Display the question” and “Check response.”

Using virtual functions makes programs easily extensible. Suppose we want to have a new kind of question for calculations, where we are willing to accept an approximate answer. All we need to do is to define a new class NumericQuestion, with its own check_answer function. Then we can populate the quiz array with a mixture of plain questions, choice questions, and numeric questions. The code that presents the questions need not be changed at all! The calls to the virtual functions automatically select the correct member functions of the newly defined classes.

Here is the final version of the quiz program, using pointers and virtual functions. When you run the program, you will find that the appropriate versions of the virtual functions are called. (The files question.cpp and choicequestion.cpp are included in your book’s companion code.)

```
ch10/quiz3/question.h
1 #ifndef QUESTION_H
2 #define QUESTION_H
3
4 #include <string>
5
6 using namespace std;
7
8 class Question
9 {
10 public:
11 /**
12 * Constructs a question with empty question and answer.
13 */
14 Question();
15
/**
 * @param question_text the text of this question
 */
void set_text(string question_text);

/**
 * @param correct_response the answer for this question
 */
void set_answer(string correct_response);

/**
 * @param response the response to check
 * @return true if the response was correct, false otherwise
 */
virtual bool check_answer(string response) const;

/**
 * Displays this question.
 */
virtual void display() const;
private:
string text;
string answer;
};
#endif
```

### ch10/quiz3/choicequestion.h

```
#ifndef CHOICEQUESTION_H
#define CHOICEQUESTION_H

#include <vector>
#include "question.h"

class ChoiceQuestion : public Question
{
public:
/**
 * Constructs a choice question with no choices.
 */
ChoiceQuestion();

/**
 * Adds an answer choice to this question.
 * @param answer the choice to add
 * @param correct true if this is the correct choice, false otherwise
 */
void add_choice(string choice, bool correct);

virtual void display() const;
private:
vector<string> choices;
};
#endif
```

### ch10/quiz3/test.cpp

```
#include <iostream>
#include "question.h"
#include "choice_question.h"

int main()
{
    string response;
    cout << boolalpha;

    // Make a quiz with two questions
    const int QUIZZES = 2;
    Question* quiz[QUIZZES];
    quiz[0] = new Question;
    quiz[0]->set_text("Who was the inventor of C++?");
    quiz[0]->set_answer("Bjarne Stroustrup");

    ChoiceQuestion* cq_pointer = new ChoiceQuestion;
    cq_pointer->set_text(
        "In which country was the inventor of C++ born?");
    cq_pointer->add_choice("Australia", false);
    cq_pointer->add_choice("Denmark", true);
    cq_pointer->add_choice("Korea", false);
    cq_pointer->add_choice("United States", false);
    quiz[1] = cq_pointer;

    // Check answers for all questions
    for (int i = 0; i < QUIZZES; i++)
    {
        quiz[i]->display();
        cout << "Your answer: ";
        getline(cin, response);
        cout << quiz[i]->check_answer(response) << endl;
    }

    return 0;
}
```

![](img/a735f9b626e35f219906b2e4385b73b7_488_0.png)

16. Why did the test program introduce the variable cq_pointer instead of directly calling quiz[1]->add_choice("Australia", false)?

17. Which of the following statements are legal?

- a. ChoiceQuestion q;
   Question a = q;
- b. ChoiceQuestion b = a;
- c. a.add_choice("Yes", true);
- d. b.add_choice("No", false);

18. Which of the following statements are legal?

- a. Question* p = new ChoiceQuestion;
- b. ChoiceQuestion* q = p;
- c. p->add_choice("Yes", true);
- d. q->add_choice("No", false);
