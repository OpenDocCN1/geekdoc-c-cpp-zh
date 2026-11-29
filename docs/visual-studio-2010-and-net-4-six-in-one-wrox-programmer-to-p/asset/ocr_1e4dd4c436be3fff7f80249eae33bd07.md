mixing different active patterns in the same match expression will cause the active patterns to execute, possibly more than once (depending on the order of the match cases and the value being matched).

# Exceptions

Exceptions are a way to signal an error to a calling site, breaking the normal flow of execution and exiting without a return value. .NET exceptions are relatively expensive to create, so you should not use exceptions as a control-flow device. Instead, you may try to return option values, and signal an error with a `None` value. However, there are situations where exceptions come handy, some even when they are inevitable.

F# provides a number of shorthand notations for dealing with exceptions. All F# exceptions are subtypes of the `System.Exception` class, the general .NET exception base class. Table 25-18 summarizes the primitives to raise and catch exceptions.

# TABLE 25-18: Language Constructs for Exceptions

| CONSTRUCT | EXAMPLE | DESCRIPTION |
| :--- | :--- | :--- |
| exception id of ty | exception CanNotCompute of string * int | Defines a new F# exception type. |
| raise | raise (new System.ArgumentException("message")) | Raises the given exception, either a type that inherits from System.Exception, or an F# exception. |
| | raise (MyException "message") | |
| try expr with patt -> expr | try | Evaluates an expression and catches any exceptions as specified. |
| | 1/num |> Some | |
| | with | |
| | | _ -> None | |
| try expr finally expr | | |
| failwith | failwith "Can't do it" | Raises a new instance of System.Exception with the given message. |
| failwithf | failwithf "Failed at number %d" i | Same as failwith, but allows to format the error message using a print-style format string. |