+   - Basic Pointer
+   - Arithmetic Pointer
+   - Application of Pointer

# Basic Pointer-

We understand this from a declaration statement. -. int x=5; We know that the compiler gets to know by such a statement. There is a variable named x. And it will take some memory and it will have 5 assign. Three things are clear here.A memory location that can be called a memory block. And this memory location is named after something - x is called it. variable or name of memory block variable and placed in it.-5 which will be called content in memory block.

But apart from these three things, there is also a fourth thing. And that's it. - address This is a number. Like - 2048 this number is given to the memory block of the variable. This number is given to the memory block of the variable. In Dos Architecture, the C program gets 64kb of memory to run. Means 65535 bytes. If we treat these bits as one block. So is 65536 bytes. We have given the first number out of these entire bytes near the entire program - 0, and we will give the next byte as -1, If all these bytes are numbered in the same order, then the last byte will get the number – 65535.

This is a number that has been given to every bytes. We call it address, or reference or sequence number. When any of our variables get memory, it will be found in an address of 64kb.

int x = 5; This variable has two bytes, so it will have an address number of the first byte. So we assumed - 2048, so the address of the second byte is 2049.

This address we have assumed can be anything like that, and the variable will get an address between 0-65535 only.

We can also print the address number of the variable from a small program.

```
Ex-
main() {
int x=5;
printf("%d \n",x);
printf("%d",&x);
}
```