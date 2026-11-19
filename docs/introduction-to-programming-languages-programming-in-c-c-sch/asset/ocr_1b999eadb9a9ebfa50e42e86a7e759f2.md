(tail '(7))
Hint: To handle the empty list, you can write a separate procedure to check if x is null. If it is, you return "error"; otherwise, you call the procedure that handles a nonempty list.

32. Write a recursive program to implement (rmtail x): remove the last element of list x and return the resulting list. If the initial x is empty, the program must return "error." For example, (rmtail '() => "error," (rmtail '(a 3 b)) => (a 3) and (tail '(1 2 w 5 7)) => (1 2 w 5). You must follow the fantastic-four abstract approach to write a recursive program to do the job. You may NOT call (reverse x) procedure in your program. Use the following test cases to test your program:
(rmtail '())
(rmtail '(2 3 4 ab 4 5 cd))
(rmtail '((2 3 (5))))
(rmtail '(7))

*33. Repeat the question above, but use C or C++.

34. Given the following Scheme program:
(define mymax (lambda (lst)
(if (null? (cdr lst))
(car lst)
(let ((m (mymax (cdr lst))))
(if (> (car lst) m)
(car lst)
m)))))

34.1 Add a procedure to handle the case of an empty list, that is, if the given list is empty, the program should return "error: list empty."

34.2 Consider that the fantastic-four abstract approach is used to solve the problem. Describe each step and the solution obtained in each step.

34.3 Compare and contrast the algorithm used in this program and the divide-and-conquer algorithm used in the next question.

34.4 Use C to reimplement the program. Compare and contrast the C and Scheme programs.

35. Use the divide-and-conquer algorithm to implement a procedure (maxdac lst) that finds the largest number in the given list lst. A divide-and-conquer algorithm divides a size-n problem into two half-sized problems, solves each of them recursively, and combines the solutions of the two half-sized problems.

35.1 Define two procedures to find the first and the second halves of a given list: (firsthalf lst) and (secondhalf lst), where their lengths are ⌈n/2⌉ (ceiling) and ⌊n/2⌋ (floor), respectively.

35.2 Write an umbrella procedure to handle the empty list, that is, if the list is initially empty, the procedure should return "error: list empty."

35.3 Use the divide-and-conquer algorithm and follow the four design steps to devise the solution of the size-n problem (maxdac lst). In each step, the list is divided into two sublists of length ⌊n/2⌋ and