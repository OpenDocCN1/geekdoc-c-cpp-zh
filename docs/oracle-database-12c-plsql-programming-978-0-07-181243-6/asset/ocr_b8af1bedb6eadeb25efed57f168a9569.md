Appendix A). You need to understand how to use at least one of these tools to operate the Oracle database more effectively.

The command line is an essential tool when you write production code. Production code must be runnable, which means you can run the command when it has already been run before. To make production code rerunnable, you package together a set of related SQL and/or PL/SQL commands that you previously typed into a console interactively, and then put them into a file. The file, also known as a script file, could, for instance, drop a table before trying to re-create it. Dropping the table before re-creating it could inevitably avoid an ORA-00955 error, which tells you that you're trying to reuse a name already stored in the data catalog.

You run the script file from the command line, or from another script that calls scripts, which is why I'll show you how to use the command line in the “Two-Tier Model” section later in the chapter.

# The PL/SQL Language

The PL/SQL Language is a robust tool with many options. PL/SQL lets you write code once and deploy it in the database nearest the data. PL/SQL can simplify application development, optimize execution, and improve resource utilization in the database. PL/SQL isn't a replacement for SQL, which is a set-based declarative language that lets you interact with data and the database. As mentioned, PL/SQL is a powerful imperative language with both event-driven and object-oriented features.

# Is PL/SQL Programming a Black Art?

Early on, PL/SQL 1.0 was little more than a reporting tool. Now the `CASE` statement in SQL delivers most of that original functionality. In the mid-1990s, developers described PL/SQL 2.x programming as a “black art.” This label was appropriate then: there was little written about the language, and the availability of code samples on the Web was limited because the Web didn't really exist as you know it today.

Today, there are still some who see PL/SQL as a black art. They also are passionate about writing database-neutral code in Java or other languages. This is politically correct *speak for avoiding PL/SQL solutions* notwithstanding their advantages. Why is Oracle PL/SQL still considered a black art to these people when there are so many PL/SQL books published today?

Perhaps the reason is the cursors, but the cursors exist in any program that connects through the Oracle Call Interface (OCI) or Java Database Connectivity (JDBC). If not cursors, perhaps it's the syntax, user-defined types, or nuances of functions and procedures. Are those really that much different from their equivalents in other programming languages? If you answer “no” to this question, you've been initiated into the world of PL/SQL. If you answer “yes” or think there's some other magic to the language, you haven't been initiated.

How do you become initiated? The cute answer is to read this book. The real answer is to disambiguate the Oracle jargon that shrouds the PL/SQL language. For example, a variable is always a variable of some type, and a function or procedure is always a subroutine that manages formal parameters by reference or by value and the subroutine may or may not return a result as a right operand. These types of simple rules hold true for every component in the PL/SQL language.