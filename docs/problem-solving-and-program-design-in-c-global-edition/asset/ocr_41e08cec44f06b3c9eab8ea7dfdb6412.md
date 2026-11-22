a simple output argument is passed. Both arr and in_use are output arguments, but the address-of operator & is applied only to the simple variable in_use. Since arr is an array name with no subscript, it already represents an address, the address of the initial array element.

# Stacks

A stack is a data structure in which only the top element can be accessed. To illustrate, the plates stored in the spring-loaded device in a buffet line perform like a stack. A customer always takes the top plate; when a plate is removed, the plate beneath it moves to the top.

The following diagram shows a stack of three characters. The letter C, the character at the top of the stack, is the only one we can access. We must remove C from the stack in order to access the symbol +. Removing a value from a stack is called popping the stack, and storing an item in a stack is called pushing it onto the stack.

+   - pop remove the top element of a stack.
+   - push insert a new element at the top of the stack.

![](bbox=[0.55, 0.42, 0.6, 0.48])

Figure 7.13 shows functions pop and push. The formal parameter top points to the variable that stores the subscript of the element at the top of the stack. Each push operation increments the value pointed to by top before storing the new item at the top of the stack (i.e., in element stack[*top]). Each pop operation returns the item currently at the top of the stack and then decrements the value pointed to by top. The if condition in push checks that there is room on the stack before storing a new item. The if condition in pop checks that the stack is not empty before popping it. If the stack is empty, STACK_EMPTY (a previously defined constant macro) is returned instead.

We can use the array s declared next to store a stack of up to STACK_SIZE characters where s_top stores the subscript of the element at the top of the stack. Giving s_top an initial value of -1 ensures that the first item pushed onto the stack will be stored in the stack element s[0].

```
char s[STACK_SIZE]; /* a stack of characters */
int s_top = -1; /* stack s is empty */
```

The statements

```
push(s, '2', &s_top, STACK_SIZE);
push(s, '+', &s_top, STACK_SIZE);
push(s, 'C', &s_top, STACK_SIZE);
```

create the stack shown earlier where the last character pushed (C) is at the top of the stack (array element s[2]).