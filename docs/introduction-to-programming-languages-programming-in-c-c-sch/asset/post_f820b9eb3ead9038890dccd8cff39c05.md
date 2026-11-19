
### (1) Addition and Multiplication

We start with a few simple procedure definitions. We first define an add procedure that adds two numbers together.

```scheme
(define Add (lambda (x y)
        (+ x y)
        )
)
```

Then, we write a recursive procedure to compute the square using a sequence of additions, based on the mathematical formula n² = 1 + 3 + ... + 2n - 1. The procedure can take both positive and negative numbers as input.

```scheme
(define Square1 (lambda (x) ; Solution 1
  (if (= x 0)
      0
      (Add (Square1 (- (abs x) 1)) (Add (- (abs x) 1) (abs x)))))
(define Square2 (lambda (x) ; Solution 2
  (if (= x 0)
      0
      (if (< x 0)
          (Square2 (- x))
          (Add (Square2 (- x 1)) (Add (- x 1) x)))))
(define square3 (lambda (x) ; Solution 3
  (square-helper x x))
(define square-helper (lambda (x n)
  (if (= n 0)
      0
      (if (< x 0)
          (square-helper (- x) (- n))
          (Add (square-helper x (- n 1)) x))))
```

All three solutions use recursion. Please identify the four steps of the fantastic approach used in these three procedures.

### (2) Decimal-binary conversion

How do we convert a decimal number to a binary number? One of the algorithms frequently used is shown in Figure 4.7. We divide the decimal number by 2, and keep dividing the quotient by 2, until the quotient becomes 0. The remainder in each step of division forms the binary number that is equivalent to the decimal number.

![](img/2d62ff58ee858b9744f03ead2bbceaf2_287_0.png)

### Figure 4.7. Converting a decimal number to a binary number.

Following the same algorithm, we can devise a Scheme program to convert decimal number in the list format [e.g., the list format of 354 is (3 5 4)], into the equivalent binary number in list format.

```scheme
(define dtob (lambda (n)
  (if (= n 0)                   ; stopping conditions
      (list 0)                 ; return value at stopping
      (append (dtob (quotient n 2)) ; size-m problem and from
              (list (remainder n 2)) ; size-m to size-n solution
      )
  )
))
```

The output of the procedure call (dtob 19) is

```
(0 1 0 0 1 1)
```

The stopping condition is n = 0 and the corresponding return value is a list (0), because the binary number corresponding to decimal number 0 is also 0. The size-n problem is (dtob n) and the size-m problem is (dtob (quotient n 2)), where m = (quotient n 2), because the quotient of n/2 is smaller than n, and, thus, the size of the problem will eventually be reduced to the stopping condition.

Constructing the solution of the size-n problem is done by appending the current remainder of n/2 to the solution of the size-(n-1) problem:

```
(append (dtob (quotient n 2))) (list (remainder n 2)))
```

### (3) Binary addition

How do we add two binary numbers arithmetically? The algorithm that we use is shown in Figure 4.8. We add from right to left. A carry will be generated if the result of addition at a position is greater than or equal to 2. The final result may have one more bit than the two numbers to be added.

The following Scheme program mimics the addition process. The program consists of multiple procedures, and all procedures are recursive.

```scheme
(define binaryadd (lambda(L1 L2)
  (let ((len1 (length L1)) (len2 (length L2)))
    (if (> len1 len2)
        (binaryadd L2 L1)
        (if (< len1 len2)
        (binaryadd (append '(0) L1) L2)
        (recursiveAdd (append '(0) L1) (append '(0) L2) 0
        ))))
(define recursiveAdd (lambda (L1 L2 carry)
  (if (null? L1)
  '()
  (let ((t (+ (tail L1) (tail L2) carry)))
  (append (recursiveAdd (rmtail L1)
  (rmtail L2)
  (quotient t 2))
  (list (remainder t 2)))))
  ))))
```

![](img/2d62ff58ee858b9744f03ead2bbceaf2_288_0.png)

### Figure 4.8. Adding two binary numbers.

In the main procedure, the procedure that is called first, we first define two local variables len1 and len2 to represent the lengths of the two binary numbers in list format. The size-n problem that the procedure is dealing with is (binaryadd L1 L2), where n is the absolute value |length(L1) - length(L2))|. The procedure exits the recursive call (stopping condition) when len1=len2, or when n=0. If len1>len2, we recursively call (binaryadd L1 L2), which means we swap the positions of L1 and L2. In other words, we always use the shorter number as the first argument. If len1<len2, we recursively call (binaryadd (append '(0) L1) L2), which means we add one 0 to the left of the shorter number, attempting to make the two numbers to be added the same length. We keep adding 0 until the two numbers have same length in their list format.

When len1=len2, we exit the main procedure and call the recursiveAdd procedure. We add a 0 to the left of both numbers to handle the situation when the addition result takes one extra bit. Again, the recursiveAdd procedure is recursive. The size-n problem that recursiveAdd is dealing with is (recursiveAdd L1, L2, carry), where n is the length of lists L1 and L2. The procedure stops when the lists become empty, or the length becomes 0. The size-(n-1) problem is (recursiveAdd (rmtail L1) (rmtail L2) (quotient t 2)), where (rmtail L) returns the list without the last element of L or having the last element of L removed. Thus, the size (length of the lists) of the problem becomes n-1. In the program, the addition of three binary bits is done in the definition of the local variable t: (let ((t (+ (tail L1) (tail L2) carry))) ...), where, the procedure (tail L) returns the last element of the list L.

The implementations of (rmtail L) and (tail L) are not given here. You are asked to complete the recursive procedures as exercises. The procedures will be recursive, and you can follow the four-step abstract approach to implement them.

### (4) Two's complement

We can obtain two's complement of a binary by using its one's complement plus one at the end (the least significant bit). The addition is an arithmetic addition and may cause a carry to the higher bit. We can use the `binaryadd` procedure that we just defined for this purpose. The one's complement can be obtained by inverting each bit. Again, we assume the binary numbers we are dealing with are in their list format.

```scheme
(define twoscomplement (lambda (x)
  (binaryadd '(1) (onescomplement x))
  ))
```

```scheme
(define onescomplement (lambda (x)
  (if (null? x)
    '()
    (if (= (car x) 0)
      (cons 1 (onescomplement (cdr x)))
      (cons 0 (onescomplement (cdr x)))))))
```

The procedure `onescomplement` is recursive. The stopping condition is when the list is empty. The corresponding return value is empty list '(). The size-n problem is `(onescomplement x)`, where `x` is a list with `n` elements. The size-(n-1) problem is `(onescomplement (cdr x))`, where `(cdr x)` is a list with `n-1` elements.

## 4.8.2 Character and string manipulations

In Chapter 2, we wrote a C program to encrypt a string. Now we use Scheme to implement a similar string-encryption program.

Assuming `str` is a string of length `n`, we would like to add an integer `k` to the integer value of each character in the string. The integer value of each character is given in the ASCII table in Appendix C.

The idea of the string-encryption is as follows:

If `str` is an empty string "" (stopping condition), then return empty string. There is no character to encrypt.

The size-n problem is `(string-encryption str)`, where `str` has `n` characters.

We reduce the size-n problem to a size-(n-1) problem by removing the first character from the string.

We construct the solution of the size-n problem `(string-encryption str)` by encrypting the first character of `str`, and append the solution of the size-(n-1) problem to the encrypted character.

Before we write the main procedure `(string-encryption str)`, we need to write a few helper procedures:

- (character-encryption ch) encrypts a character;
- (string-car s) returns the first (leftmost) character of string `s`;
- (string-cdr s) returns the substring of `s` after removing the first character.

The Scheme program including all necessary procedures is given as follows. The basic operations defined on characters and strings have been given in Tables 4.4 and 4.5.

```scheme
(define string-encryption (lambda (str key)
  (if (string=? str "") ; stopping condition
```
