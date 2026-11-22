+   **Use pronounceable names.** A data name like zbq is neither pronounceable nor meaningful. Sometimes a name looks meaningful when you write it, but `gcout` () might mean "go out" to you and mean "goat" to others. However, standard abbreviations do not always have to be pronounceable. For example, anyone in business probably interprets `ssn` as a Social Security number.

+   **Be judicious in your use of abbreviations.** You might save a few keystrokes if you create a class function called `getStat()`, but is its purpose to output static variables, determine the status of flags, or print statistics?

+   **Avoid using digits in a name.** Zero (0) can be confused with the letter "O" and "1" (one) can be misread as a lowercase L ("l"). In a short test program, it is sometimes convenient to name variables `var1` and `var2`, but a final professional class design should use clearer names. The digits in the identifier `budgetFor2010`, however, probably will not be misinterpreted and are therefore acceptable.

+   **Use capitalization freely in multivord names.** The `gcout` () function is better written as `goOut()`. A function name such as `initializeIntegers()` is far more readable when it is changed to `initializeIntegerValues()`. Some C++ programmers prefer to use underscores to separate words, as in `initialize_integer_values()`, but it is more common to use camel casing, running the words together and capitalizing each new word.

+   **Include a form of "to be," such as "is" or "are," in names for variables that hold a status.** For example, whether the `isOverdrawn` variable is of type integer or boolean (a C++ type that holds true or false), the intent of the name is clearer than if the variable is simply called `overdrawn`.

+   **Often a verb-noun provides a good combination for a function.** Names such as `computeBalance()` or `displayTotal()` are descriptive.

33 Some unprofessional programmers name data members after their dogs or children or favorite sports. Not only does this approach make maintenance more difficult to understand, but it also marks them as amateurs.

When you begin to design a class, the process of determining which data members and functions you need and what names they should receive can seem overwhelming. The design process is crucial, however. When you are given your first programming assignment, the design process might very well have been completed already. Most likely, your first assignment will be to write or modify one small member function in a much larger class. The better the original design, the easier your job will be.

When you design your own classes as a professional, you should make all identifiers as clear as possible so that you can assign the individual functions to other programmers for writing and, eventually, for maintenance. When you design your own classes as a student, you still need to make all identifiers clear so that you can keep track of your work. You want to identify what needs to be done, choose names for those processes, and then write the code that makes up those processes.

Luckily, you do not have to write a C++ class or program completely before you can see whether the overall plan works. Most programmers use stubs during the initial phases of a project. Stubs are simple routines that do nothing (or very little); you incorporate them into a program as placeholders. For example, if you need to write a `calculateInsurancePremium()`