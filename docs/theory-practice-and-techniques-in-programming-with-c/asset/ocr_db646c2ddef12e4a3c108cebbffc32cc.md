```
std::cout<<"\n greatest number = "<<max;
}
int fung(int a[], int size){
int j, maxp=0;
for (j=0; j<size; j++){ 
if(a1[j] > maxp) {
maxp=a1[j];
}
}
return maxp;
}
```

# ### Result of Program 2.5

greatest number = 911

The objective of the above example is to find out the greatest number in an array. In the program, an array called 'array' is initialized with 5 values and a variable called size is assigned a value of 5. Then a function called fung has been declared which passes an array and an integer to the called function. The array size has not been mentioned. The called function returns an integer. The next statement calls fung and passes all elements of the array and an integer 5 equal to size. The function gets the actual values and size at 5. The maximum value in the array is found in the for loop and stored in maxp. The value of maxp is returned to the main function and thereafter outputted. Thus, the function is called by value again.

We have passed an integer array into a function. We can pass any other type of array also. What is an array of characters? It is nothing but a string. A string is terminated by Null or \'0\. It is different from the character 0 whose ASCII value is 48. There is an essential difference between C and C++ with regard to size of string. When we store a string in C, the size of the array is declared equal to the number of characters in the array. But in C++, the size of the array must be incremented by one to store the null character. An example to pass a string is given below: