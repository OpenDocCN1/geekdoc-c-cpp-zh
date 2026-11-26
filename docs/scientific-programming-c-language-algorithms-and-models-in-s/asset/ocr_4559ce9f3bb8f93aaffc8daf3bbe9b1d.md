function sortByParity has two tasks: divide the input array in even and odd numbers and sort them. The function delegates the sorting task to the `bubblesort` function (Listing 7.7), and limits itself to the separation of the even from the odd numbers. Note that the `bubblesort` function does not necessarily have to be defined in Listing 7.8. It could for example be contained in a library which is to be linked during compilation to the executable program. Instead, the file containing the `main` function has to include the prototypes of the two functions we are using, as in the following lines of code:

```
void bubblesort(int *, int);
void sortByParity(int *, int *, int *, int *);
main() {
    ... omitted code ...
}
```

As we already mentioned before, if the function code is not directly available, the information on the parameters of `bubblesort` must be supplied separately, usually in the related documentation. In Listing 7.8 we applied the pointer arithmetics rules discussed in Section 6.3 to scroll through the array `data` in a more efficient way. We also run through the arrays containing `even` and `odd` numbers by incrementing the respective pointers. Note that the way in which we wrote the function `sortByParity` does not return to the calling function any information on how many even or odd numbers have been found. In case we want this kind of information, we at least have to define an integer variable counting the even or odd numbers. We could write, for example, for the odd numbers,

```
*(odd + ko) = *pd;
ko++;
```

instead on line 6 in Listing 7.8. Obviously, in this case, we need to return the value of the counter `ko` to the calling function (the number of even numbers is `n - ko`).

# Hands on 7.1 - Returning more than one value

![](bbox=[0.1, 0.78, 0.3, 0.85])

Suppose you need to classify a numeric sample in more than two categories. In this case, the function sorting the sample has to return more than one value to the calling function. Adapt the function `sortByParity` such that it returns for example the number of even numbers, the number of multiples of 3, and the number of multiples of 5, using what we just discussed. This