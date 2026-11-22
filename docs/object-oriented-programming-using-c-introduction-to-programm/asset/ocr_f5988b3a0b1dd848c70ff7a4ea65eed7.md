alternative to the function version in Figure 12-4 is to let the function discover the error, and then to notify the calling function of the error so the calling function can decide what to do about it. This approach provides flexibility by letting the calling function decide whether to carry on or terminate when the invalid data entry occurs. This approach promotes function reusability—the getUserNumber( ) function can be used no matter what actions are needed after invalid data is entered.

Fortunately, object-oriented programming languages provide you with techniques that circumvent the problems of traditional error handling. The name for this group of error-handling techniques is exception handling; the actions you take with exceptions involve trying, throwing, and catching them. You try a function; if it throws an exception, you catch and handle it.

# TWO TRUTHS & A LIE: UNDERSTANDING THE LIMITATIONS OF TRADITIONAL ERROR HANDLING METHODS

+   1. Error-handling has emerged as a problem since the introduction of object-oriented techniques.
+   2. When error-handling is interspersed with the logic of a program, the program is harder to read and maintain.
+   3. A general rule of modular programming that provides the most flexibility is that a function should be able to determine an error situation, but not necessarily take action on it.

# THROWING EXCEPTIONS

33 In object-oriented terminology, you generally say that you throw an exception... Every time a function throws an exception, messages are thrown also are messages.

A function can contain code to check for errors, and then send a message when it detects an error. In object-oriented terminology, an exception is an object that contains information that is passed from the place where a problem occurs to another place that will handle the problem. In C++, an exception object can be of any data type, including a scalar or class type, and a variety of exception objects of different types can be sent from the same function, regardless of the function’s return type. In addition, true object-oriented style, you can create your own exception types that inherit from a built-in base exception class.

Keep in mind that the general principle underlying good object-oriented error handling is that any called function should check for errors, but should not be required to handle an error if one is found. You find this form of error handling convenient in real life. For example, suppose you call your hair stylist to make a 1 o’clock appointment on Thursday, and suppose the stylist has no openings then. Rather than have the stylist make a decision that, instead, you will come in on Thursday at 3 o’clock, you want to be notified of the error situation. Sometimes you will choose to handle the exception by rescheduling for Thursday at 3 o’clock, but other times you will choose a different time, different day, or perhaps a different stylist. Maximum flexibility is achieved when the calling function is responsible for handling the error detected by the called function.