# (4) Two's complement

We can obtain two's complement of a binary by using its one's complement plus one at the end (the least significant bit). The addition is an arithmetic addition and may cause a carry to the higher bit. We can use the `binaryadd` procedure that we just defined for this purpose. The one's complement can be obtained by inverting each bit. Again, we assume the binary numbers we are dealing with are in their list format.

```
```scheme
(define twoscomplement (lambda (x)
  (binaryadd ' (1) (onescomplement x))
  ))
```
```

```
```scheme
(define onescomplement (lambda (x)
  (if (null? x)
    ' ()
    (if (= (car x) 0)
      (cons 1 (onescomplement (cdr x)))
      (cons 0 (onescomplement (cdr x)))))))
```
```

The procedure `onescomplement` is recursive. The stopping condition is when the list is empty. The corresponding return value is empty list ' (). The size-n problem is `(onescomplement x)`, where `x` is a list with `n` elements. The size-(n-1) problem is `(onescomplement (cdr x))`, where `(cdr x)` is a list with `n-1` elements.

# 4.8.2 Character and string manipulations

In Chapter 2, we wrote a C program to encrypt a string. Now we use Scheme to implement a similar string-encryption program.

Assuming `str` is a string of length `n`, we would like to add an integer `k` to the integer value of each character in the string. The integer value of each character is given in the ASCII table in Appendix C.

The idea of the string-encryption is as follows:

If `str` is an empty string "" (stopping condition), then return empty string. There is no character to encrypt.

The size-n problem is `(string-encryption str)`, where `str` has `n` characters.

We reduce the size-n problem to a size-(n-1) problem by removing the first character from the string.

We construct the solution of the size-n problem `(string-encryption str)` by encrypting the first character of `str`, and append the solution of the size-(n-1) problem to the encrypted character.

Before we write the main procedure `(string-encryption str)`, we need to write a few helper procedures:

+   (character-encryption ch) encrypts a character;

+   (string-car s) returns the first (leftmost) character of string `s`;

+   (string-cdr s) returns the substring of `s` after removing the first character.

The Scheme program including all necessary procedures is given as follows. The basic operations defined on characters and strings have been given in Tables 4.4 and 4.5.

```
```scheme
(define string-encryption (lambda (str key)
  (if (string=? str "") ; stopping condition
```
```