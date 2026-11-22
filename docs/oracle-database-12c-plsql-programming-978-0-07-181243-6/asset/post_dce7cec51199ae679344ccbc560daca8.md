
### Multiple Choice:

- 11. Which of the following is a PRAGMA (precompiler directive) reserved to packages? (Multiple answers possible)
  - A. AUTONOMOUS_TRANSACTION
  - B. AUTO_TRANSACTION
  - C. SERIALLY_REUSABLE
  - D. EXCEPTION_INIT
  - E. RESTRICT_REFERENCES

  C is correct. The SERIALLY_REUSABLE precompiler directive only works with packages.

- 12. Which of the following can be defined in a package specification? (Multiple answers possible)
  - A. An object type
  - B. A record type
  - C. A function
  - D. A procedure
  - E. An autonomous function

  B, C, D, and E are correct. An object type is a SQL-only data type and can't be defined inside a package.

- 13. Which of the following is a publicly accessible variable? (Multiple answers possible)
  - A. A variable declared in a function of a package
  - B. A variable declared in a procedure of a package
  - C. A variable declared in a package specification
  - D. A variable declared in a package body outside of a function or procedure
  - E. All of the above

  C is correct. Only variables, data types, functions, and procedures defined in a package specification are publicly accessible.

- 14. Which of the following support overloading? (Multiple answers possible)
  - A. Stand-alone functions
  - B. Stand-alone procedures
  - C. Functions declared in the package specification
  - D. Procedures declared in the package specification
  - E. Functions declared in the package body

  C and D are correct. Only functions and procedures defined in the package specification are overloaded.

- 15. Which of the following guarantees variables are fresh each time you call a package? (Multiple answers possible)
  - A. A declaring variables in an autonomous function
  - B. A declaring variables in a local procedure
  - C. A declaring variables in a local function
  - D. A declaring variables outside a function or procedure in a package body
  - E. A declaring variables outside a function or procedure in a package specification

  A, B, and C are correct. Only variables defined as local variables are truly private. They are refreshed each time the function or procedure is called. Package specification and package body variables have values that persist until they age out of the SGA.

## Chapter 10

### True or False:

- 1. CLOB and NCLOB data types are object types and require explicit construction in a SQL context.

  True. CLOB and NCLOB data types are object types and require explicit construction in a SQL context.

- 2. CLOB and NCLOB data types are subclasses to a generic LOB class.

  False. CLOB and NCLOB data types are not subclasses to a generic LOB class.

- 3. The BLOB data type holds binary streams.

  True. The BLOB data type may hold binary streams but may also hold character streams. As a rule, BLOB data types hold only binary streams.

- 4. You can assign a string literal to a CLOB inside a VALUES clause of an INSERT statement.

  False. You can't assign a string literal to a CLOB or NCLOB inside a VALUES clause of an INSERT statement. You must push the string through a stored function that creates a temporary CLOB and returns a CLOB data type.

- 5. A stored function can convert a LONG data type to a CLOB data type.

  True. A stored function can convert a LONG data type to a CLOB data type, an example of which is provided in the sidebar “Converting a LONG to a CLOB.”

- 6. The empty_blob function supports the CLOB, NCLOB, and BLOB data types.

  False. The empty_clob function supports the CLOB and NCLOB data types but not the BLOB data type. You must use the empty_blob function when you work with BLOB data types.

- 7. You can assign strings of hexadecimal values to BLOB variables in a PL/SQL context.

  True. You can assign hexadecimal values to a BLOB variable in either a SQL or PL/SQL context.

- 8. A BFILE depends on a virtual directory to find the external file.

  True. A locator for a BFILE is a combination of a virtual directory and a filename.

- 9. A SELECT-INTO statement can assign a string to a CLOB variable.

  True. A SELECT-INTO statement runs only inside a PL/SQL block, and it assigns a result from the SELECT list into a local CLOB variable. This type of assignment is limited to the maximum size of a VARCHAR2, which is 32,767 bytes when the max_string_size parameter is set to EXTENDED.

- 10. A SELECT-INTO statement can assign a LONG column value to a CLOB variable.

  False. A SELECT-INTO statement can't assign a LONG column because it doesn't support the LONG data type. The TO_CHAR function doesn't accept a LONG call parameter either. That leaves you with the dbms_sql package as your only means to convert a LONG to a CLOB or NCLOB data type.

### Multiple Choice:

- 11. Which of the following are pass-by-reference procedures in the dbms_lob package? (Multiple answers possible)
  - A. lob_readonly
  - B. write
  - C. lob_readwrite
  - D. writeappend
  - E. isopen

  B and D are correct. The write and writeappend procedures of the dbms_lob package are pass-by-reference procedures. lob_readonly and lob_readwrite are package constants, and isopen is a function.

- 12. Which of the following are functions in the dbms_lob package? (Multiple answers possible)
  - A. open
  - B. isopen
  - C. converttoblob
  - D. unopened_file
  - E. issecurefile

  B and E are correct. The isopen and issecurefile functions of the dbms_lob package are pass-by-reference functions. open and converttoblob are procedures of the dbms_lob package, and isopen is a function.

- 13. Which of the following are exceptions in the dbms_lob package? (Multiple answers possible)
  - A. OPEN_TOOMANY
  - B. NOPRIV_DIR
  - C. NOEXIST_DIRECTORY
  - D. UNINITIALIZED_BLOB
  - E. GETOPTIONS

  A and C are correct. open_toomany and noexist_directory are exceptions declared in the dbms_lob package. nopriv_dir and uninitialized_blob are not any part of the dbms_lob package. getoptions is a function in the dbms_lob package.

- 14. Which of the following are LOBs in an Oracle Database 12c database? (Multiple answers possible)
  - A. A BLOB
  - B. A CLOB
  - C. A NCLOB
  - D. A BFILE
  - E. All of the above

  E is correct. The BLOB, CLOB, NCLOB, and BFILE are all valid large objects in the Oracle Database 12c database.

- 15. Which of the following are internally stored LOBs in Oracle Database 12c? (Multiple answers possible)
  - A. A BLOB
  - B. A CLOB
  - C. A NCLOB
  - D. A BFILE
  - E. All of the above

  A, B, and C are correct. The BLOB, CLOB, and NCLOB are all valid large objects that are stored inside the Oracle Database 12c database. The BFILE only stores a locator and filename in the database; the physical file is stored outside the database as a file.

## Chapter 11

### True or False:

- 1. Object types are instantiable by default.

  True. Object types are instantiable by default. You must provide the optional NOT to negate the default.

- 2. Object types are extensible by default.

  True. Object types are extensible by default, you must provide the optional NOT to negate the default.

- 3. The this keyword references an instance of an object type inside an object body.

  False. Oracle object bodies use SELF to reference the current instance of an object type.

- 4. You can have a MAP function and an ORDER function in the same object type.

  False. Oracle only allows you to implement a MAP function or an ORDER function in the same object type. The ORDER function is the more OOPL-like one, and the preferred solution.

- 5. You can have a MAP procedure and an ORDER procedure in the same object type.

  False. Oracle only allows you to implement a MAP function or an ORDER function in the same object type. You can't implement a MAP procedure or an ORDER procedure in an object type.

- 6. CONSTRUCTOR functions require the name and data type to be the same as the attributes of the object type.

  True. Oracle CONSTRUCTOR functions require the name and data type to be the same as the attributes of the object type.

- 7. Getters always should be implemented as MEMBER procedures.

  False. Getters always should be implemented as MEMBER functions.

- 8. Setters always should be implemented as MEMBER procedures.

  True. Setters always should be implemented as MEMBER procedures.

- 9. The UNDER clause designates a superclass.

  False. The UNDER clause designates a subclass, subtype, or type dependent.

- 10. The OVERRIDING clause lets a subtype override a STATIC function or procedure.

  False. The OVERRIDING clause lets a subtype override a MEMBER function.

### Multiple Choice:

- 11. Which of the following are keywords in object types? (Multiple answers possible)
  - A. The MAP keyword
  - B. The OVERRIDE keyword
  - C. The OVERRIDING keyword
  - D. The NONSTATIC keyword
  - E. The MEMBER keyword

  A and E are correct. An object type may have one MAP function, and all instance-level functions and procedures are MEMBER methods.

- 12. Which of the following are valid types of functions in object types? (Multiple answers possible)
  - A. An ORDER function
  - B. An OVERRIDE function
  - C. A MEMBER function
  - D. An UNDER function
  - E. A STATIC function

  A, C, and E are correct. The ORDER, MEMBER, and STATIC functions are supported.

- 13. Which of the following are valid types of procedures in object types? (Multiple answers possible)
  - A. An ORDER procedure
  - B. A MAP procedure
