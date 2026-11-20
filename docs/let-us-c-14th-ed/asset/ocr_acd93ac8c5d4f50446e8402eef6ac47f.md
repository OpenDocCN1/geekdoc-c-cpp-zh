```
for ( i = 0 ; i <= 29 ; i++ )
{
    printf( "Enter marks " ) ;
    scanf( "%d", &marks[i] ) ; /* store data in array */
}

for ( i = 0 ; i <= 29 ; i++ )
    sum = sum + marks[ i ] ; /* read data from an array*/

avg = sum / 30 ;
printf( "Average marks = %d\n", avg ) ;
return 0 ;
}
```

There is a lot of new material in this program, so let us take it apart slowly.

# Array Declaration

To begin with, like other variables, an array needs to be declared so that the compiler will know what kind of an array and how large an array we want. In our program, we have done this with the statement:

```
int marks[30] ;
```

Here, int specifies the type of the variable, just as it does with ordinary variables and the word marks specifies the name of the variable. The [ 30 ] however is new. The number 30 tells how many elements of the type int will be in our array. This number is often called the 'dimension' of the array. The bracket ( [ ] ) tells the compiler that we are dealing with an array.

# Accessing Elements of an Array

Once an array is declared, let us see how individual elements in the array can be referred. This is done with subscript, the number in the brackets following the array name. This number specifies the element's position in the array. All the array elements are numbered, starting with 0. Thus, marks[ 2 ] is not the second element of the array, but the third. In our program, we are using the variable i as a subscript to refer to various elements of the array. This variable can take different values and hence can refer to the different elements in the array in turn. This ability to use variables to represent subscripts is what makes arrays so useful.