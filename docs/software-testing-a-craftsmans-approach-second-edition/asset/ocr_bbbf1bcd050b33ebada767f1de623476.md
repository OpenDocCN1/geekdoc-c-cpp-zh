When we look more closely at individual methods, we see the happy consequence of encapsulation: they are generally simple. In the next subsection, please find the pseudocode and corresponding program graphs for the classes that make up the o-oCalendar application. Notice that the cyclomatic complexity is uniformly low; the increment method of the Date class has the highest cyclomatic complexity, and it is only V(G) = 3. To be fair, this implementation is intentionally simple — no checking is necessary for valid inputs. If there were, the cyclomatic complexity would increase.

Even though the cyclomatic complexity is low, the interface complexity is quite high. Looking at Date.increment again, notice the intense messaging: messages are sent to two methods in the Day class, to one message in the Year class, and to two methods in the Month class. This means that nearly as much effort will be made to create the proper stubs as in identifying test cases. Another more important consequence is that much of the burden is shifted to integration testing. In fact, we can identify two levels of integration testing: intraclass and interclass integration.

# 17.1.1 Pseudocode for o-oCalendar

Very little documentation is required by UML at the unit/class level. Here, we add the class responsibility collaboration (CRC) cards for each class, followed by the class pseudocode, and then the program graphs for the class operations (see Figures 17.1, 17.2, 17.3, and 17.4).

# 17.1.1.1 Class: CalendarUnit

Responsibility: Provides an operation to set its value in inherited classes and provides a Boolean operation that tells whether an attribute in an inherited class can be incremented.

+   Collaborates with: Day, Month, and Year

```
class CalendarUnit 'abstract class
currentPos As Integer

CalendarUnit(pCurrentPos)
currentPos = pCurrentPos
End 'CalendarUnit

a. setCurrentPos(pCurrentPos)
b. currentPos = pCurrentPos
End 'setCurrentPos

abstract protected boolean increment()
```

# 17.1.1.2 Class: testIt

Responsibility: Serves as a test driver by creating a test date object, then requesting the object to increment itself, and finally, to print its new value.