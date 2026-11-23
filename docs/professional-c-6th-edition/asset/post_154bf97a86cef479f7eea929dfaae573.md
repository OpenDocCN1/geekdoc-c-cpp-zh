
## SUMMARY

The C++ language provides a number of stylistic tools without any formal guidelines on how to use them. Ultimately, any style convention is measured by how widely it is adopted and how much it benefits the readability of the code. When coding as part of a team, you should raise issues of style early in the process as part of the discussion of what language and tools to use.

The most important point about style is to appreciate that it is an important aspect of programming. Teach yourself to check over the style of your code before you make it available to others. Recognize good style in the code you interact with, and adopt the conventions that you and your organization find useful.

To conclude this chapter, keep the following in mind:

> Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live. Code for readability.
> JOHN F. WOODS, SEP 24, 1991, COMP.LANG.C++

This chapter concludes the first part of this book. The next part discusses software design on a high level.

## EXERCISES

By solving the following exercises, you can practice the material discussed in this chapter. Solutions to all exercises are available with the code download on the book’s website at www.wiley.com/go/progc++6e. However, if you are stuck on an exercise, first reread parts of this chapter to try to find an answer yourself before looking at the solution from the website.

Code comments and coding style are subjective. The following exercises do not have a single perfect answer. The solutions from the website provide one of many possible correct answers to the exercises.

Exercise 3-1: Chapter 1 discusses an example of an employee records system. That system has a database, and one of the member functions of the database is displayCurrent(). Here is the implementation of that member function with some comments:

```
void Database::displayCurrent() const {
    for (const auto& employee : m_employees) {
        if (employee.isHired()) {
            employee.display();
        }
    }
}
```

Do you see anything wrong with these comments? Why? Can you come up with better comments?

Exercise 3-2: The employee records system from Chapter 1 contains a Database class. The following is a snippet of that class with only three member functions. Add proper JavaDoc-style comments to this code snippet. Consult Chapter 1 to brush up on what exactly these member functions do.

```
class Database
{
public:
    Employee& addEmployee(const std::string& firstName,
                          const std::string& lastName);
    Employee& getEmployee(int employeeNumber);
    Employee& getEmployee(const std::string& firstName,
                          const std::string& lastName);
    // Remainder omitted...
};
```

Exercise 3-3: The following class has a number of naming issues. Can you spot them all and propose better names?

```
class xrayController
{
public:
    // Gets the active X-ray current in µA.
    double getCurrent() const;

    // Sets the current of the X-rays to the given current in µA.
    void setIt(double Val);

    // Sets the current to 0 µA.
    void clearCurrent();

    // Gets the X-ray source type.
    const std::string& getSourceType() const;

    // Sets the X-ray source type.
    void setSourceType(std::string_view);

private:
    double d; // The X-ray current in µA.
    std::string m_src_type; // The type of the X-ray source.
};
```

Exercise 3-4: Given the following code snippet, reformat the snippet three times: first put curly braces on their own lines, then indent the curly braces themselves, and finally remove the curly braces for single-statement code blocks. This exercise allows you to get a feeling of different formatting styles and what the impact is on code readability.

```
Employee& Database::getEmployee(int employeeNumber)
{
    for (auto& employee : m_employees) {
        if (employee.getEmployeeNumber() == employeeNumber) {
            return employee;
        }
    }
    throw logic_error { "No employee found." };
}
```

## PART II

## Professional C++ Software Design

- CHAPTER 4: Designing Professional C++ Programs
- CHAPTER 5: Designing with Classes
- CHAPTER 6: Designing for Reuse

## Designing Professional C++ Programs

### WHAT'S IN THIS CHAPTER?

- The definition of programming design
- The importance of programming design
- The aspects of design that are unique to C++
- The two fundamental themes for effective C++ design: abstraction and reuse
- The different types of code available for reuse
- The advantages and disadvantages of code reuse
- Guidelines for choosing a library to reuse
- Open-source libraries
- The C++ Standard Library

Before writing a single line of code in your application, you should design your program. What data structures will you use? What classes will you write? This plan is especially important when you program in groups. Imagine sitting down to write a program with no idea what your co-worker, who is working on the same program, is planning! In this chapter, you'll learn how to use the Professional C++ approach to C++ design.

Despite the importance of design, it is probably the most misunderstood and underused aspect of the software-engineering process. Too often, programmers jump into applications without a clear plan; they design as they code. This approach can lead to convoluted and overly complicated designs. It also makes development, debugging, and maintenance tasks more difficult.

Although it seems counterintuitive, investing extra time at the beginning of a project to design it properly actually saves time over the life of the project.

### WHAT IS PROGRAMMING DESIGN?

The first step when starting a new program, or a new feature for an existing program, is to analyze the requirements. This involves having discussions with your stakeholders. A vital outcome of this analysis phase is a **functional requirements** document describing *what* exactly the new piece of code has to do, but it does not explain *how* it has to do it. Requirements analysis can also result in a **non-functional requirements** document describing how the final system should be, compared to what it should do. Examples of non-functional requirements are that the system needs to be secure, extensible, satisfy certain performance criteria, and so on.

Once all requirements have been collected, the design phase of the project can start. Your **program design**, or **software design**, is the specification of the architecture that you will implement to fulfill all functional and non-functional requirements of the program. Informally, the design is how you plan to write the program. You should generally write your design in the form of a **design document**. Although every company or project has its own variation of a desired design document format, most design documents share the same general layout, which includes two main parts:

- The gross subdivision of the program into subsystems, including interfaces and dependencies between the subsystems, data flow between the subsystems, input and output to and from each subsystem, and a general threading model

- The details of each subsystem, including subdivision into classes, class hierarchies, data structures, algorithms, specific threading models, and error-handling specifics

The design documents usually include diagrams and tables showing subsystem interactions and class hierarchies. The Unified Modeling Language (UML) is the industry standard for such diagrams and is used for diagrams in this and subsequent chapters. See Appendix D, "Introduction to UML," for a brief introduction to the UML syntax. With that being said, the exact format of the design document is less important than the process of thinking about your design.

> **NOTE** The point of designing is to think about your program before you write it.

You should generally try to make your design as good as possible before you begin coding. The design should provide a map of the program that any reasonable programmer could follow in order to implement the application. Of course, it is inevitable that the design will need to be modified once you begin coding and you encounter issues that you didn't think of earlier. Software-engineering processes have been designed to give you the flexibility to make these changes. Scrum, an agile software development methodology, is one example of such an iterative process whereby the application is developed in cycles, known as **sprints**. With each sprint, designs can be modified, and new requirements can be taken into account. Chapter 28, "Maximizing Software Engineering Methods," describes various software-engineering process models in more detail.
