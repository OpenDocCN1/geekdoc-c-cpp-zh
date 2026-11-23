# Answers to Self-Test Exercises

+   1. a. double
+      b. double
+      c. illegal—cannot use struct tag instead of a structure variable
+      d. illegal—savings_account undeclared
+      e. char
+      f. TermAccount

+   2. A $9.99
+      A $1.11

+   3. Many compilers give poor error messages. Surprisingly, the error message from g++ is quite informative.
+   
+   g++ -fsyntax-only c10testq3.cc
+   c10testq3.cc:8: semicolon missing after declaration of
+   'Stuff'
+   c10testq3.cc:8: extraneous 'int' ignored
+   c10testq3.cc:8: semicolon missing after declaration of
+   'struct Stuff'

+   4. A x = {1,2};

+   5. a. Too few initializers, not a syntax error. After initialization, due_date.month == 12, due_date.day == 21, due_date.year == 0. Member variables not provided an initializer are initialized to a zero of appropriate type.
+   
+      b. Correct after initialization: 12 == due_date.month, 21 == due_date.day, 2022 == due_date.year.
+   
+      c. Error: too many initializers.
+   
+      d. May be a design error, that is, an error in intent. The author of the code provides only two digits for the date initializer. There should be four digits used for the year because a program using two-digit dates could fail in ways that vary from amusing to disastrous at the turn of the century.

+   6. struct EmployeeRecord
+   {
+      double wage_rate;
+      int vacation;
+      char status;
+   };

+   7. void read_shoe_record(ShoeType& new_shoe)
+   {