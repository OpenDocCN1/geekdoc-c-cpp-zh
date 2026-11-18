# Extended concept of pointers-

```
void main() {
int x=5, *p, **q, ***r;
p=&x
q=&p
r=&q
}
```

![](bbox=[0.28, 0.27, 0.72, 0.35])

We first created a x variable, put 5 in it. And we took its address as 1000 and now we want that we could put the address of this variable in another variable. So we know that pointer variables are there to keep the address. So now we create a pointer variable named * p. In which x will be the address of the variable. And then in this way there will also be an address of p pointer variable, which now we have assume 2000. It does not even matter but we want another pointer variable to be named q and we keep it in it. *p pointer address 2000. And q will also be the address of the pointer that we have assume 3000. This is a bit strange but the thing to think about is how will we declare the q variable. We know that whenever we create a pointer variable, we put * symbol before it. Whereas we do not put anything in the ordinary * variable. So when declaring the q variable, we need to apply not one, but two ** symbols(like- **q).

"When creating any pointer variable, put as many * symbols on it. So it is said that the pointer belongs to that level of indirection. So in this way the q pointer has a level of -2. and in this way p pointer has a level of -1. and in this way x pointer has a level of -0."

Rules- (As much as the level of the pointer is, it is known that keeping the address of a lower level than that.)

This means that if the p variable is of 1 level then it will be able to keep the address of 0 level only (like – x).

Similarly, q's level is 2, so it can only hold the address of 1 level. (like – p)

Similarly, we can put the address of q pointer in any variable, we have to create another variable for this. So for this we created r variable and its own address is 4000 and in it the address of q variable will be kept 3000.