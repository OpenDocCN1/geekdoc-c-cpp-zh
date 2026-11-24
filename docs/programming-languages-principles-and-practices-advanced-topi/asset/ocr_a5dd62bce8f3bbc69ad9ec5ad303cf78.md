```
generic
type T is private;
with function gt(x, y : T) return boolean;
function max (x, y : T) return T;
```

Notice that, rather than making the gt function a parameter to the max function itself, we have included it as a "generic" parameter to the unit; this is explicitly constrained parametric polymorphism, which, unlike the implicitly constrained polymorphism of C++, makes explicit that the max function depends on the gt function, even though it is not in the list of parameters to the function call itself.

The max function unit requires also a body, where the actual code for the max function is written:

```
-- body of max unit
function max (x,y:T) return T is
begin
if gt(x,y) then return x;
else return y;
end if;
end max;
```

Now the max function can be used by an Ada program as follows:

```
with max; -- import the max unit
...
function maxint is new max(integer,">");
-- instantiate the max function for integers,
-- using the ">" function as the gt function.

i : integer;
...
i := maxint(1,2); -- i is now 2
```

As is generally true with Ada, everything must be done explicitly in the code. That is, polymorphism must always be explicit, parametricity must make all dependencies explicit, and instantiation must be made explicit. This is true, even to the extent of requiring a new name--e.g., maxint above.

# 8.10 Case Study: Type Checking in TinyAda

In Section 7.8, we added code for static semantic analysis to a parser for TinyAda. In this code, identifiers are checked to ensure that they are declared before they are used and that they are not declared more than once in the same block. Also, the role of an identifier, as a constant, variable, procedure, or type name, is recorded when it is declared. This information is used to ensure that the identifier is being