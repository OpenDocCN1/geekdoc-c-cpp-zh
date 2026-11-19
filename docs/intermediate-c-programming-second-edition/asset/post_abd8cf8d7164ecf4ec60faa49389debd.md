
## 13.2 One-Way Streets

![](img/53ef1200f60fbd6d474acc5e9724d107_173_0.png)

FIGURE 13.2: (a) A city's streets form a grid. (b) and (c) One way from A to B (East) or from C to D (North). (d) There are some turning options when traversing from E to F.

A city has severe traffic congestion during rush hours so the city government considers adopting a rule: During rush hours, cars can move only east or north. All streets run either East-West or North-South, forming a grid, as shown in Figure 13.2. A car can move only east or north. Assume we have the location of a car's origin and destination. How many ways can the destination be reached? This example may seem artificial but it is actually a reasonable simplification of the one-way streets in the downtown of many cities. These cities often have one-way streets. The simplification is useful for analyzing traffic patterns.

Figure 13.2 marks three pairs of origins and destinations: A → B (west to east), C → D (south to north), and E → F. For the first two pairs A → B and C → D, the driver has only one option; not to turn at all. This is shown in Figure 13.2 (b) and (c). There are more options for E → F. At E, the driver can go eastbound (left to right) first or northbound first (bottom to top), as indicated by the two arrows in Figure 13.2 (d). The question is the number of different paths a driver can make between the origin and the destination.

This question can be answered using the four steps for solving the recursive problem: (1) Identify the arguments of a problem. Suppose E is at the intersection of (x1, y1) and F is at the intersection of (x2, y2). The distance between them can be expressed as (Δx, Δy) = (x2 - x1, y2 - y1). (2) Express the solution based on the arguments. Let f(Δx, Δy) express the number of unique paths. (3) Determine the simple cases when the problem is easy. If Δx < 0, the destination is at the west side of the origin and there is no solution. Similarly, there is no solution if Δy < 0. If Δx > 0 and Δy = 0 (the case A → B), then there is precisely one solution. Likewise, if Δx = 0 and Δy > 0 (the case C → D), there is also precisely one solution. These are the simple cases whose answers can be found easily. A special case occurs when Δx = Δy = 0. This means that the destination is the same as the origin. It can be defined as no solution or one solution depending on what the reader prefers. Our method considers that there is one solution for Δx = Δy = 0. (4) Derive the relationships between the complex cases and the simpler cases. When Δx > 0 and Δy > 0 (the case E → F), then the driver has two options at the origin (i.e., E). Either the driver goes north first or east first. If the driver heads north, then the new origin is at (x1, y1 + 1). There are f(Δx, Δy - 1) possible paths from this point. If the driver goes east first, then the new origin is at (x1 + 1, y1). Similarly, there are f(Δx - 1, Δy) possible paths from this point. These are the only two possible options at position E and they are exclusive. Therefore, when Δx > 0 and \(\Delta y > 0\), the solution can be expressed as \(f(\Delta x, \Delta y) = f(\Delta x, \Delta y - 1) + f(\Delta x - 1, \Delta y)\).

```
\(f(\Delta x, \Delta y) = \begin{cases} 0 & \text{if } \Delta x < 0 \text{ or } \Delta y < 0 \\ 1 & \text{if } \Delta x = 0 \text{ and } \Delta y \ge 0 \\ 1 & \text{if } \Delta x \ge 0 \text{ and } \Delta y = 0 \\ f(\Delta x, \Delta y - 1) + f(\Delta x - 1, \Delta y) & \text{if } \Delta x > 0 \text{ and } \Delta y > 0 \end{cases} \quad (13.2)\)
```

## 13.3 The Tower of Hanoi

Several disks of different sizes are stacked on a single pole. The disks are arranged so that smaller disks are above larger disks. The problem is to move the disks from one pole to another pole. Only one disk can be moved each time. A larger disk cannot be placed atop a smaller disk. The third pole can be used for temporary storage. Figure 13.3 (a) illustrates the problem with three disks. If there are n disks, how many steps are needed to move them? First, consider moving only one disk from A to B. This is the simplest case and that disk can be moved directly from A to B as shown in Figure 13.3 (b). Moving two disks requires more work. It is necessary to move the smaller disk to C before moving the larger disk to B. Then, move the larger disk from A to B and move the smaller disk from C to B. Moving two disks needs three steps. This is the general strategy for moving n disks: If there is only one disk (i.e., n = 1), the problem takes only one step. Otherwise, the solution is divided into three parts: (1) Move the first n - 1 disks from A to C; (2) Move the largest disk from A to B; (3) Move the first n - 1 disks from C to B.

![](img/53ef1200f60fbd6d474acc5e9724d107_174_0.png)

FIGURE 13.3: (a) Move three disks. (b) Moving one disk requires only one step.

Now we put the steps together to solve the problem using recursion. The four-step approach for solving this problem is listed below: (1) Identify the argument of a problem: The number n is naturally the argument for the problem. (2) Express the solution based on the argument: Let f(n) be the answer; how many steps are needed to move n disks from A to B. (3) Determine the simple case when the problem is easy: If n is one, only one step is sufficient; thus, f(1) is 1. (4) Derive the relationships between the complex case and the simpler case: When n is greater than one, the problem can be divided into three parts: (a) Move n - 1 disks from pole A to pole C and this requires f(n - 1) steps. (b) Move the largest disk from pole A to pole B and this requires 1 step. (c) Move n - 1 disks from pole C to pole B and requires f(n - 1) steps. The following formula expresses the steps:

```
f(n) = \begin{cases} 1 & \text{if } n \text{ is } 1 \\ f(n-1) + 1 + f(n-1) = 2f(n-1) + 1 & \text{if } n \ge 2 \end{cases}
(13.3)
```

It is possible to find a closed form formula: f(n) is expressed without f(n - 1) appearing on the right side of the = sign.

```
f(n) = 2f(n - 1) + 1
= 4f(n - 2) + 2 + 1
= 2^k f(n - k) + 2^{k-1} + ... + 4 + 2 + 1
= 2^{n-1} f(1) + 2^{n-2} + ... + 4 + 2 + 1, when k = n - 1
= 2^{n-1} + 2^{n-2} + 2^{n-3} + ... + 4 + 2 + 1, because f(1) = 1
= 2^n - 1
(13.4)
```

## 13.4 Calculate Integer Partitions

| Integer | Partitions |
|---|---|
| 1 | 1 |
| 2 | 1 + 1, 2 |
| 3 | 1 + 1 + 1, 1 + 2, 2 + 1, 3 |
| 4 | 1 + 1 + 1 + 1, 1 + 1 + 2, 1 + 2 + 1, 1 + 3, 2 + 1 + 1, 2 + 2 + 1, 2 + 2, 3 + 1, 4 |

A positive integer can be expressed as the sum of a sequence of positive integers. An integer partition creates such a sequence of integers. For example, 5 can be broken into the sum of 1 + 2 + 2 or 2 + 3. These two partitions use different numbers and thus are considered distinct partitions. The order of the numbers in the partition is also important. Thus, 1 + 2 + 2 and 2 + 1 + 2 are considered different partitions because 1 appears in different positions. Table 13.1 shows integer partition of one to four.

This question is the number of different partitions for a positive integer n. Let f(n) be the number of different partitions for integer n. When n is 1, there is only one way to partition it: the number 1. Thus, f(1) = 1. When n is larger than 2, the solution selects the first number. It must be an integer between 1 and n inclusively. After selecting the first number, we have to partition the remaining number. Thus for each of the n options for the first number, we need to consider the number of options for the remaining partition. The relationship can be expressed in Table 13.2.

| First Number | Remaining Value |
|---|---|
| 1 | n - 1 |
| 2 | n - 2 |
| ... | ... |
| n - 1 | 1 |
| n | 0 |

If the first number is 1, then the remaining value to be partitioned is n - 1. By definition, there are f(n - 1) ways to partition the remaining n - 1. If the first number is 2, there are f(n - 2) ways to partition the remaining n - 2. The first number can be 1, or 2, or 3, .... The value of f(n) is therefore the sum of all the different cases when the first number is 1, 2, 3, ..., n - 1, or n, i.e.,

f(n) = f(n-1) + f(n-2) + ... + f(1) + 1 + \sum_{i=1}^{n-1} f(i), \text{if } n > 1. (13.5)

There is a convenient closed form solution to f(n):

```
f(n)       = f(n-1)      +f(n-2) + f(n-3) + ... + 1
- f(n-1)   =             +f(n-2) + f(n-3) + ... + 1
-----------------------------------------------------
f(n) - f(n-1) = f(n-1)
f(n)       = 2f(n-1)
(13.6)
```

There are $2^{n-1}$ ways to partition the integer n.

### 13.4.1 Count the Number of “1”s

The partition problem has many variations. In this variation, we count how many “1”s are used for partitioning n. Suppose g(n) is the answer. First observe that g(1) = 1 and g(2) = 2. The more complicated cases can be related to the simpler cases with the following logic. Observe that there are $2^{n-2}$ partitions of n that begin with the digit “1”. There may be “1”s in the partitions of the remaining value, n - 1. Thus, when the first number is “1”, we use $2^{n-2} + g(n - 1)$ “1”’s. We do not need to worry about the value of g(n - 1); instead, we just use it. When the first number is “2”, “1” is not used for the first number but “1” may be used for partitioning the remaining value n - 2. By definition, “1” is used g(n - 2) times when partitioning n - 2. The value of g(n) can be calculated

![](img/53ef1200f60fbd6d474acc5e9724d107_176_0.png)

FIGURE 13.4: Count the occurrences of “1” when partitioning n.

g(n) = 2^{n-2} + g(n-1) + g(n-2) + ... + g(1), \text{when } n > 1 (13.7)

To obtain the closed form, first find the relationship between g(n) and g(n - 1):

```
g(n)       = 2^{n-2} + g(n-1)      +g(n-2) + g(n-3) + ... + g(1)
- g(n-1)   = 2^{n-3}             +g(n-2) + g(n-3) + ... + g(1)
----------------------------------------------------------------
g(n) - g(n-1) = 2^{n-3} + g(n-1)
g(n)       = 2^{n-3} + 2g(n-1)
(13.8)
```
