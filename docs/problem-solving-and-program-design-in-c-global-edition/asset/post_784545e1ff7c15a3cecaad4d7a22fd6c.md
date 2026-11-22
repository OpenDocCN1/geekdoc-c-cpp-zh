
### Original list

| Name | Value |
|---|---|
| Ryan, Elizabeth | 62 |
| McIntyre, Osborne | 84 |
| DuMond, Kristin | 18 |
| Larson, Lois | 42 |
| Thorpe, Trinity | 15 |
| Ruiz, Pedro | 35 |

### Alphabetized list

| Name | Value |
|---|---|
| DuMond, Kristin | 18 |
| Larson, Lois | 42 |
| McIntyre, Osborne | 84 |
| Ruiz, Pedro | 35 |
| Ryan, Elizabeth | 62 |
| Thorpe, Trinity | 15 |

- 7. Write a C program that prompts the user to input exactly two strings. The program must offer an output whether the second string entered by the user is a part of the first string entered by the user or not. If so, the program must also print the total number of times the second string appears in the first string. The program must distinguish between lowercase and uppercase characters. Check the program for the following input: Input 1: String 1 – Madam, String 2 – Mad

- 8. Write a C program that displays the total number of vowels and consonants in the sentence (string) given as an input by the user. Check the program for the following input: Welcome to C Programming

- 9. Write a program that processes a data file of names in which each name is on a separate line of at most 80 characters. Here are two sample names: Hartman-Montgomery, Jane R. Doe, J. D. On each line the surname is followed by a comma and a space. Next comes the first name or initial, then a space and the middle initial. Your program should scan the names into three arrays—surname, first, and middle_init. If the surname is longer than 15 characters, store only the first 15. Similarly, limit the first name to ten characters. Do not store periods in the first and middle_init arrays. Write the array's contents to a file, aligning the contents of each column:

| Hartman-Montgom | Jane | R |
|---|---|---|
| Doe | J | D |

![](img/e2e5ec857f54673e4aa2136a3f11f564_540_0.png)

- 10. You are developing software to use in a smartphone app to assist health care providers applying Advanced Cardiac Life Support (ACLS) algorithms in treating patients with moderate to severe cardiac problems. Your program should load a data file containing the names of the recommended drugs and the instructions for their administration. Each drug has a single line in the text data file (even though amiodarone appears to extend over 3 lines, you may assume there is no \n until after the semi-colon following “18 hrs.”) Your program should scan the drug names into an array of strings and should store the accompanying dosing instructions in a second array of strings (maximum string length 120 characters). In this second array, replace all semicolons by \n characters. Thus, display the string of instructions associated with amiodarone would appear as:

```
Dose 1: 300 mg IV push
Dose 2: 150 mg IV push
Infusion 1: 1 mg/min for 6 hrs
Infusion 2: 0.5 mg/min for 18 hrs
```

After loading the drugs and instructions, instruct the user to enter only the first three characters of a desired drug. Then repeatedly prompt the user to enter drugs (or q to quit), search for the requested drug, and display the full drug name and dosing instructions.

### Data file:

```
amiodarone Dose 1: 300 mg IV push;Dose 2: 150 mg IV push;
Infusion 1: 1 mg/min for 6 hrs; Infusion 2: 0.5 mg/min for
18 hrs;
adenosine Dose 1: 6 mg rapid IV push;Dose 2: 12 mg rapid IV
push;
atropine 0.5 mg IV push every 3-5 min;max 3 mg;
dopamine Infusion 2-10 mcg/kg/min;
epinephrine 1 mg IV push every 3-5 min;Infusion: 2-10 mcg/min
magnesium Infusion: 1-2g over 5 to 20 min;
vasopressin 40 units IV push;
```

## Recursion

### CHAPTER OBJECTIVES

- To understand how recursion is used as a problem solving tool
- To learn how to write and trace recursive functions
- To see how to implement mathematical functions with recursive definitions as C functions
- To learn how to use recursion to solve problems involving arrays and strings
- To learn how to write a recursive sort function
- To understand a recursive solution to the Towers of Hanoi Problem

recursive function function that calls itself or that is part of a cycle in the sequence of function calls

A function that calls itself is said to be **recursive**. A function f1 is also recursive if it calls a function f2, which under some circumstances calls f1, creating a cycle in the sequence of calls. The ability to invoke itself enables a recursive function to be repeated with different parameter values. You can use recursion as an alternative to iteration (looping). Generally, a recursive solution is less efficient than an iterative solution in terms of computer time due to the overhead for the extra function calls; however, in many instances, the use of recursion enables us to specify a very natural, simple solution to a problem that would otherwise be very difficult to solve. For this reason, recursion is an important and powerful tool in problem solving and programming.

### 9.1 The Nature of Recursion

Problems that lend themselves to a recursive solution have the following characteristics:

simple case: problem case for which a straightforward solution is known

- One or more **simple cases** of the problem have a straightforward, nonrecursive solution.
- The other cases can be redefined in terms of problems that are closer to the simple cases.
- By applying this redefinition process every time the recursive function is called, eventually the problem is reduced entirely to simple cases, which are relatively easy to solve.

The recursive algorithms that we write will generally consist of an if statement with the following form:

```
if this is a simple case
    solve it
else
    redefine the problem using recursion
```

Figure 9.1 illustrates this approach. Let's assume that for a particular problem of size n, we can split the problem into a problem of size 1, which we can solve (a simple case), and a problem of size n - 1. We can split the problem of size n - 1 into another problem of size 1 and a problem of size n - 2, which we can split further. If we split the problem n - 1 times, we will end up with n problems of size 1, all of which we can solve.

### FIGURE 9.1 Splitting a Problem into Smaller Problems

![](img/e2e5ec857f54673e4aa2136a3f11f564_543_0.png)

### EXAMPLE 9.1

As a simple example of this approach, let's consider how we might solve the problem of multiplying 6 by 3, assuming we know our addition tables but not our multiplication tables. We do know, however, that any number multiplied by 1 gives us the original number, so if we ever come across this simple case, we'll just solve it. The problem of multiplying 6 by 3 can be split into the two problems:

- 1. Multiply 6 by 2.
- 2. Add 6 to the result of problem 1.

Because we know our addition tables, we can solve problem 2 but not problem 1. However, problem 1 is closer to the simple case than the original problem was. We can split problem 1 into the following two problems, 1.1 and 1.2, leaving us three problems to solve, two of which are additions.

- 1. Multiply 6 by 2.
  - 1.1 Multiply 6 by 1.
  - 1.2 Add 6 to the result of problem 1.1.
- 2. Add 6 to the result of problem 1.

Problem 1.1 is one of the simple cases we were looking for. By solving problem 1.1 (the answer is 6) and problem 1.2, we get the solution to problem 1 (the answer is 12). Solving problem 2 gives us the final answer (18).

Figure 9.2 implements this approach to doing multiplication as the recursive C function multiply that returns the product m x n of its two arguments. The body of function multiply implements the general form of a recursive algorithm shown earlier. The simplest case is reached when the condition n == 1 is true. In this case, the statement

```
ans = m; /* simple case */
```

executes, so the answer is m. If n is greater than 1, the statement

```
ans = m + multiply(m, n - 1); /* recursive step */
```

### FIGURE 9.2 Recursive Function Multiply

```
/*
* Performs integer multiplication using + operator.
* Pre: m and n are defined and n > 0
* Post: returns m * n
*/
int
multiply(int m, int n)
{
    int ans;
    if (n == 1)
        ans = m; /* simple case */
    else
        ans = m + multiply(m, n - 1); /* recursive step */
    return (ans);
}
```

executes, splitting the original problem into the two simpler problems:

- multiply m by n-1
- add m to the result

The first of these problems is solved by calling multiply again with n-1 as its second argument. If the new second argument is greater than 1, there will be additional calls to function multiply.

At first, it may seem odd that we must rely on the function multiply before we have even finished writing it! However, this approach is the key to developing recursive algorithms. In order to solve a problem recursively, first we must trust our function to solve a simpler version of the problem. Then we build the solution to the whole problem on the result from the simpler version.

For now, you will have to take our word that function multiply performs as desired. We will see how to trace the execution of a recursive function in the next section.

One group of problems for which recursive solutions seem very natural are problems involving varying-length lists. Since a string is a varying-length list of characters, this chapter contains numerous examples of recursive functions that process strings.
