
- 7. A PRAGMA is a precompiler instruction or compiler directive.
  True. A PRAGMA is a compiler directive. Alternatively, a PRAGMA is also frequently referred to as a precompiler instruction.

- 8. An EXCEPTION_INIT compiler directive lets you map a user-defined EXCEPTION variable to a message.
  False. While an EXCEPTION_INIT is a compiler directive, it maps a user-defined EXCEPTION variable and an error code number.

- 9. A RAISE_APPLICATION_ERROR function call lets you map only a user-defined error code to a custom error message.
  True. A RAISE_APPLICATION_ERROR function call does let you map a user-defined error code to a custom error message.

- 10. A call to the format_error_backtrace function from the utl_call_stack package creates a stack trace.
  False. The format_error_backtrace function doesn't belong to the utl_call_stack package. The format_error_backtrace function belongs to the dbms_utility package.

### Multiple Choice:

- 11. Which of the following error codes belongs to a predefined exception? (Multiple answers possible)
  A. ORA-01402
  B. ORA-01722
  C. ORA-06548
  D. ORA-01422
  E. ORA-00001
  B, C, and D are correct. The ORA-01722 error belongs to the predefined INVALID_NUMBER exception, the ORA-06548 error belongs to the NO_DATA_NEEDED exception, and the ORA-01422 error belongs to the TOO_MANY_ROWS exception.

- 12. Which of the following is a predefined exception keyword? (Multiple answers possible)
  A. CURSOR_IS_OPEN
  B. INVALID_NUMBER
  C. LOGIN_DENIED
  D. NO_DATA_FOUND
  E. VALUE_INCORRECT
  B, C, and D are correct. The predefined INVALID_NUMBER predefined error belongs to an ORA-01722 error, the predefined LOGIN_DENIED predefined error belongs to an ORA-01017 error, and the predefined NO_DATA_FOUND predefined error belongs to an ORA-01403 error. CURSOR_IS_OPEN and VALUE_INCORRECT are invalid predefined exceptions.

- 13. Which of the following lets you raise an exception in PL/SQL? (Multiple answers possible)
  A. A THROW e; statement
  B. A RAISE e; statement
  C. A THROW; statement
  D. A RAISE; statement
  E. A RAISE_APPLICATION_ERROR function call
  B and E are correct. The RAISE statement requires a locally declared exception variable. A RAISE_APPLICATION_ERROR function call is also correct.

- 14. Which of the following are functions of the utl_call_stack package? (Multiple answers possible)
  A. The backtrace_error function
  B. The backtrace_depth function
  C. The error_number function
  D. The subprogram_name function
  E. The error_depth function
  B, C, and E are correct. The backtrace_depth, error_number, and error_depth functions are valid elements of the utl_call_stack package.

- 15. Which of the following displays an HTML-ready stack trace? (Multiple answers possible)
  A. The utl_call_stack.current_edition function
  B. The dbms_utility.format_stack_trace function
  C. The dbms_utility.format_error_backtrace function
  D. All of the above
  E. None of the above
  C is correct. The format_error_backtrace function is the only valid way to generate a HTML-ready stack trace.

## Chapter 8

### True or False:

- 1. A pass-by-value function takes parameters that are consumed completely and changed into some outcome-based value.
  True. The pass-by-value function takes parameter values and uses them to produce a result. The values are not returned individually.

- 2. An INLINE compiler directive lets you include a stand-alone module as part of your compiled program unit.
  True. The INLINE compiler directive lets you include other routines inside your program unit at compilation.

- 3. A pass-by-reference function takes literal values for any of the call parameters.
  False. A pass-by-reference function can take literal values for any pass-by-value or IN mode parameter, but it can't take a literal value for any pass-by-reference parameter—those are IN OUT or OUT mode parameters.

- 4. A pass-by-value procedure takes literal values for any of the call parameters.
  True. A pass-by-value procedure can be a string or numeric literal value.

- 5. The RETURN statement must always include a literal or variable for all pass-by-value and pass-by-reference functions.
  False. The RETURN statement takes a literal or variable in all but two cases: a pipelined table function and an object type. This chapter covers the RETURN statement in a pipelined table function.

- 6. You need to provide forward-referencing stubs for local functions or procedures to avoid a procedure or function “not declared in this scope” error.
  True. You should provide forward-referencing stubs to avoid a forward reference, which I interpret as you need to do it.

- 7. You can’t assign an IN mode parameter a new value inside a stored function or procedure.
  True. You can’t assign a value to an IN mode parameter.

- 8. You can’t assign an IN OUT mode parameter a new value inside a stored function or procedure.
  False. You can assign a value to an IN OUT or OUT mode parameter.

- 9. You can’t embed an INSERT, UPDATE, or DELETE statement in any function that you plan to call from a SQL SELECT statement.
  False. You can embed an INSERT, UPDATE, or DELETE statement and call it from a SQL SELECT statement when you designate it as an AUTONOMOUS function.

- 10. Some functions can only be called from within a PL/SQL scope.
  False. You can call a nonautonomous function with an embedded INSERT, UPDATE, or DELETE statement from a PL/SQL context. You can’t call the same program from a SQL context.

### Multiple Choice:

- 11. Which types of subroutines return a value at completion? (Multiple answers possible)
  A. A pass-by-value function
  B. A pass-by-value procedure
  C. A pass-by-reference function
  D. A pass-by-reference procedure
  E. All of the above
  A and B are correct. A pass-by-value or pass-by-reference function returns a variable.

- 12. Which of the following clauses are supported in PL/SQL? (Multiple answers possible)
  A. An INLINE clause
  B. A PIPELINED clause
  C. A DETERMINISTIC clause
  D. A NONDETERMINISTIC clause
  E. A RESULT_CACHE clause

  **B, C, and E are correct.** PIPELINED, DETERMINISTIC, and RESULT_CACHE are valid function clauses.

- 13. Which call notations are supported by the Oracle Database 12c database? (Multiple answers possible)
  A. Positional notation
  B. Named notation
  C. Mixed notation
  D. Object notation
  E. Exclusionary notation

  **A, B, C, and E are correct.** Positional, named, mixed, and exclusionary notation are supported. There isn't any such thing as object notation.

- 14. Which of the following isn't possible with a result cache function in the Oracle Database 12c database? (Multiple answers possible)
  A. A definer rights deterministic pass-by-value function
  B. An invoker rights deterministic pass-by-value function
  C. A definer rights nondeterministic pass-by-value function
  D. An invoker rights nondeterministic pass-by-value function
  E. A definer rights nondeterministic pass-by-reference function

  **A, B, C, and D are correct.** You can create result cached functions for any pass-by-value functions, as of Oracle Database 12c. Prior to Oracle Database 12c, you could not implement options B and D because invoker rights programs weren't supported.

- 15. Which of the following are specifically backward-compatible Oracle 8i Database compiler directives?
  A. RESTRICT_ACCESS
  B. INLINE
  C. AUTONOMOUS
  D. DETERMINISTIC
  E. EXCEPTION_INIT

  **A is correct.** Oracle supports only the RESTRICT_ACCESS compiler directive for Oracle 8i Database backward compatibility. The AUTONOMOUS, EXCEPTION_INIT, and INLINE compiler directives were introduced in prior releases but are also part of this release.

## Chapter 9

### True or False:

- 1. Package specifications can define only functions and procedures.
  **False.** While a package specification can define functions and procedures, it can also define variables and data types.

- 2. Package bodies can define variables, data types, functions, and procedures.
  **True.** Package bodies can define variables, data types, functions, and procedures but they're private to the package.

- 3. You define functions and procedures in package specifications and implement them in package bodies.
  **True.** Package specifications define functions and procedures, while package bodies implement them.

- 4. You define function stubs and provide their implementations in package bodies.
  **True.** You can define forward-referencing stubs, like package specifications, but they're only useful during the compilation of the package body. You must also provide the implementation for any package body function stubs or else compilation of the package body will fail.

- 5. A forward reference is required for any function or procedure to avoid inadvertent use before its implementation in the package body.
  **False.** Is this a hair splitter? No. You need to know that while not required, providing forward references for package-level functions and procedures is highly advised.

- 6. A grant of EXECUTE on a package lets a user in another schema run a definer rights package against the definer's local data.
  **True.** That's the purpose of granting the EXECUTE privilege to another user when they're going to run the definer rights package.

- 7. A SYNONYM provides an alias for a privilege.
  **False.** That's not the purpose of a SYNONYM. A SYNONYM provides an alias for a table, view, function, procedure, package, object type, or database link.

- 8. A package must contain all autonomous and non-autonomous functions and procedures.
  **False.** A package may contain one to many autonomous program units, but it may have a mix of autonomous and non-autonomous program units.

- 9. A package maintains a variable value until it's aged out of the SGA or you issue a FLUSH VARIABLE variable_name statement.
  **False.** There's no such SQL statement. You have two alternatives. One is that you wait until the package ages out of the SGA. The other requires you to take action, like altering the package or changing the session.

- 10. You can query a serially reusable package from a SELECT statement.
  **False.** You can't query a serially reusable program from a SELECT statement.
