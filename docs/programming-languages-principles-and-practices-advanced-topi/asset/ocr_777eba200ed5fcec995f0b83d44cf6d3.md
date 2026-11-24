We repeat the example of Figure 7.4 in Figure 7.5, drawing brackets to indicate the scope of each declaration.

```
int x;
void p(void)
{ char y;
  ...
} /* p */
void q(void)
{ double z;
  ...
} /* q */
main()
{ int w[10];
  ...
}
```

Figure 7.5 C Program from Figure 7.4 with brackets indicating scope

Blocks in other Algol-like languages establish similar scope rules. For example, in the following Ada code,

```
B1: declare
x: integer;
y: boolean;
begin
x := 2;
y := false;
B2: declare
a, b: integer;
begin
if y then a := x;
else b := x;
end if;
end B2;
...
end B1;
```