Guaranteeing the ACID compliance of two or more DML statements when they work against one or more tables is the core purpose of functions and procedures. The other purpose of functions and procedures is to isolate and modularize your program logic.

Transaction scope is fairly straightforward when you work within a single context. A context is a process or program scope. Oracle Database 12c manages program scope by individual sessions. That means any program that runs inside a single session has one operational context. Within that operational context or session, Oracle functions and procedures may call SQL statements, and SQL statements may call named PL/SQL blocks. These internal calls within the scope of an operational transaction are known as context switches.

Functions and procedures have one of two types of scope. They are dependently scoped by default, which means that they run inline or in the same transaction scope as the main process. The main process is the calling program. However, you can set functions or procedures to run in their own operational scope by defining them as autonomous transactions. It’s always more complex to manage autonomous transactions because they run independently.

NOTE Don't confuse an inline flow with a compiler trick of inlining subroutines. The latter means taking a copy of a discrete stand-alone program and embedding it as a local routine.

Autonomous transactions can commit their local work independently of the calling program—that is, provided they don’t create resource contention, which is where two independent processes try to change the same data. Oracle’s MVCC architecture prevents a direct collision, and that’s one of the reasons individual autonomous programs must have their own COMMIT statement. The COMMIT statement makes all changes spawned by autonomous block changes permanent notwithstanding the main program control rules.

Autonomous transactions are great when you want something to happen notwithstanding the success or failure of something else. They’re useful when you want to write data in a trigger before raising an exception that causes the main program’s failure. However, they’re dangerous for the same reason. You can inadvertently write data states when you don’t want them written.

You should note that transaction scope is controlled by using the SAVEPOINT, ROLLBACK, and COMMIT commands. Both autonomous functions and procedures must include their own COMMIT statement. If you fail to provide a minimum of a COMMIT statement inside an autonomous program unit, it fails to compile.

# Calling Subroutines

Prior to Oracle Database 11g, you could use both positional notation and named notation when calling subroutines in PL/SQL program units, but you could not used named notation in SQL calls to functions. Oracle Database 11g fixed that shortfall and introduced mixed notation calls too.

Positional notation means that you provide a value for each variable in the formal parameter list. The values must be in sequential order and must also match the data type. Named notation means that you pass actual parameters by using their formal parameter name, the association operator (=>), and the value. Named notation lets you only pass values to required parameters, which means you accept the default values for any optional parameters.

The new mixed notation means that you can now call subroutines by a combination of positional notation and named notation. This becomes very handy when parameter lists are defined with all