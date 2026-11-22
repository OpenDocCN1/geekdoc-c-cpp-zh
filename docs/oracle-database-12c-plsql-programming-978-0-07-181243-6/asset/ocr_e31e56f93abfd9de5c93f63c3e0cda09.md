Line 27 calls the local procedure, and you get the following output when you run the program:

```
Outer [OUTER] [OUTER]
Inner [OUTER] [INNER]
Inner [INNER] [INNER]
Outer [INNER] [OUTER]
```

As you can see, you get the same output as when you ran the nested block in the previous section. That's true because local functions and procedures have access to variables declared in the calling block where they're defined.

The difference between a local procedure and a nested block may appear to be small, but defining a local procedure lets you call the logic multiple times in the same program from a single code base. This approach of putting code logic into a named program is often labeled modularity, and it typically improves the clarity of your programming code.

The problem with nested named blocks, however, is that they're not published blocks. This means that one function or procedure may call another before it's defined. This type of design problem is known as a scope error, and it raises a compile-time PLS-00313 exception.

Scope errors typically occur because PL/SQL is a single-pass parse operation, meaning that the compiler reads through the source once, from top to bottom. That means any identifiers, such as function and procedure names, must be defined before they're called or they'll raise a runtime error.

The following code generates a compile-time PLS-00313 error because the jack procedure refers to the hector function before it's defined.

```
SQL> DECLARE
2 PROCEDURE jack IS
3 BEGIN
4 dbms_output.put_line(hector||' World!');
5 END jack;
6 FUNCTION hector RETURN VARCHAR2 IS
7 BEGIN
8 RETURN 'Hello';
9 END hector;
10 BEGIN
11 jack;
12 END;
13 /
```

Lines 2 through 5 define a local procedure, jack. Inside procedure jack is a call on line 4 to the function hector. The function isn't defined at this point in the anonymous block, and it raises an out-of-scope error:

```
dbms_output.put_line(hector||' World!');
*
ERROR at line 4:
ORA-06550: line 4, column 26:
PLS-00313: 'B' not declared in this scope
ORA-06550: line 4, column 5:
PL/SQL: Statement ignored
```

As mentioned, this is a compile-time error because all anonymous block programs are parsed before they're executed, and parsing is a compile-time process. Parsing is a process that