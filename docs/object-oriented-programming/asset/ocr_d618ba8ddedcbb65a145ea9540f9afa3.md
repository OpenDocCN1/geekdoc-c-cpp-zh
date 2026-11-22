```
int roll_no [] = { 121, 122, 123, 124, 125, 126, 127, 128, 129, 130};
```

You can also assign an array object to another array object, as shown in the following code snippet:

```
int roll_no [] = {121, 122, 123};
int roll_no1 [] ;
roll_no1 = roll_no;
```

Now, you have learned how an array is initialized. you can start working with it in the next subsection.

# Developing a Program Using One-Dimensional Array

After initializing a one-dimensional array, you can display array elements and can also perform operations, such as addition, subtraction, on them. Listing 6 segregates and displays even values from the elements stored in a one-dimensional array (you can find the ArrayExample1.java file on the CD in the code/chapter 3 folder):

+   Listing 6: Showing the Program to Segregate and Display Even Values

```
public static void main(String args[]) {
 int x;
 int even[];
 even = new int[10];
 even [0]=121;
 even [1]=142;
 even [2]=149;
 even [3]=163;
 even [4]=163;
 even [5]=174;
 even [6]=174;
 even [7]=129;
 even [8]=138;
 even [9]=146;
 for (x=0; x<even.length;x++) {
 if(even[x]%2==0) {
 System.out.println(even[x]+ " is an even number");
 }
 }
 }
}
```

In Listing 6, a one-dimensional array called even of int type is declared. The array is then initialized with 10 numeric values. These values are accessed using for loop where each value stored in the array is accessed using their respective index numbers. Accessed values are then checked for even numbers and are displayed one by one. In the for loop, you used the length variable of the even array to execute the loop up to the allocated size. The length variable is a built-in Java variable, which stores an array size. The output of Listing 6 is shown in Figure 8: