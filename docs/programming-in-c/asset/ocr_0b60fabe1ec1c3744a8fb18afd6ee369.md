# Algorithm Development

An algorithm has to be developed from the problem definition. At this stage also there may be doubts or certain issues regarding implementation. These are to be discussed point by point with the user, and all doubts resolved. After the problems are resolved, the requirement documents should be finalized again with the concurrence of the user. Anyway in this problem there are no doubts, so we could finalize the algorithm and document it. The algorithm for finding the sum of a set of numbers is given below:

# Algorithm 1

To find the sum of a set of numbers.

Step 1:

Declarations:

+   (a) How many numbers - size - integer.

+   (b) int array fa[size]; since size will be known only at run time, size can be declared as 100.

+   (c) counter

Step 2:

+   Scan the value of size. If size <=0 print error message;

+   else

Step 3:

+   Scan the numbers in array.

Step 4:

+   Call function array_add and pass the size and the values of the numbers.

Step 5:

+   Print the values of the sum in the function array-add.

# ALGORITHM for function array_add

Step 1:

+   (a) declare counter a.

+   (b) declare sum = 0

Step 2:

+   Loop a = 0 ; a <= size - 1 ; a ++

+   sum = sum + array [a]

Step 3:

+   Print sum .

This program could have been implemented in the main function itself. However, developing a specialized function array_add will improve the quality of the program. This function can be used in other programs as well. The function has to be passed the size of the array and the actual elements of the array. This completes the algorithm development. The algorithm has to be checked for correctness. A sample set of values could be considered to check whether it will do what is required. In this program the problem is a trivial one, but algorithms, which implement scientific and mathematical problems will be more complex. They should be evaluated to check whether they achieve the required objectives.

# Coding

Once the algorithm is finalized, it is easy to write the program, which is known as coding. Each step in the algorithm has to be converted into valid "C" statements. The program is given below: