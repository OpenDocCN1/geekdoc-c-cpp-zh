```
```
a = 0; b = 1; p = 2;
return p;
}
void print(){
printf("%d\n%d\n",a,b);
}
void q (){
int b;
/* point 2 */
a = 3; b = 4;
print();
}
main(){
/* point 3 */
a = p();
q();
}
```
```

7.9 Using the second organization of the symbol table described in the text (a stack of tables), show the symbol table for the following Ada program at the three points indicated by the comments (a) using lexical scope and (b) using dynamic scope. What does the program print using each kind of scope rule?

```
```
procedure scope2 is
a, b: integer;
function p return integer is
a: integer;
begin -- point 1
a := 0; b := 1; return 2;
end p;
procedure print is
begin -- point 2
put(a); new_line; put(b); new_line; put(p);
new_line;
end print;
procedure q is
b, p: integer;
begin -- point 3
a := 3; b := 4; p := 5; print;
end q;
```
```