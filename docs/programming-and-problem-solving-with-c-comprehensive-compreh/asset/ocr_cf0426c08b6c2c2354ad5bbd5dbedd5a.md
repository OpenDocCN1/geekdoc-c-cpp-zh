available to us from our library. We can use inheritance to create an EntryWithDate class from either our Entry class or our ExpandedEntry class. The ComparedTo operation provided in the ExpandedEntry class compares the time field. It is logical to keep an appointment ordered by date, so let's have EntryWithDate inherit its attributes directly from Entry.

| Class Name: EntryWithDate | Superclass: Entry | Subclasses: None |
|---|---|---|
| Responsibilities | Collaborations | |
| Create EntryWithDate(Name, Time, Date) | Name, TimeOfDay, Date | |
| Get Date returns Date | Date | |
| RelationType ComparedTo(EntryWithDate) | Date | |
| | | |
| | | |
| | | |
| | | |

Scenario Walk-through: To further expand the responsibilities of the classes and see how they collaborate, we process the scenarios by hand. We ask a question such as “What happens when the user wants to change the name?” We then answer the question by observing how each object is involved in accomplishing this task. In a team setting, the cards are distributed among team members. When an object of a class is doing something, its card is held in the air to visually signify that it is active. If you’re walking through the scenario by yourself, you may set the card off to one side or put it on a bulletin board.

What are the responsibilities of the User Interface and Appointment Calendar for getting the Entry and displaying it? Let’s have the User Interface input the name and date and retrieve the appropriate Entry. To do so, it must ask the Appointment Calendar to provide the Entry, based on