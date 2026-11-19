| Accessor functions | Meaning | Predicate functions | Meaning |
|---|---|---|---|
| (cons <expr><lst>) | form a new pair | (list? <expr>) | Is it a pair? |
| (car <lst>) | return first element | (null? <lst>) | Is list empty? |
| (cdr <lst>) | return residual list when the first element is removed | (member x <lst>) | Is x a member of list? |
| (lst<expr> ... <expr>) | return (<expr> ... <expr>) | | |
| (append <lst><lst>) | append two list into one | (equal? <lst><lst>) | Are they equal? |
| (length <lst>) | return the length of list | | |
| (lst-ref <lst><p>) | return element at position p | | |
| (lst-tail <lst><k>) | return the list after removal of the first k elements | | |

# Table 4.88. Operations defined on list type.

The member function (member x <list> will return false if x is not a member if the lst. if x is a member of lst, it will return the sub-list from the first x found in lst. This is similar to C, where 0 is false and any nonzero number is considered true. We can define a member that returns true or false only, as shown in the following code:

```
(define (member? element lst)
  (cond ((null? lst) #f)
        ((equal? element (car lst)) #t)
        (else (member? element (cdr lst)))))
```

# 4.4.8 Application of Questions

We have seen that we use quotes in symbols, pairs, and lists, for example:

```
(symbol->string 'James) ; the symbol must be quoted
(cdr (car '((2 . 4) . 5))) ; the pair must be quoted at the outermost
level
(cons '(2 (5 . 6) 9) '(3 7)) ; the list must be quoted at the outermost
level
```

It is clear that we need to quote a symbol. But it is not so straightforward to understand why and when we need to quote pairs and lists. As we can see from the example above, we only quote the outermost level of a pair or a list. Can we also quote the pairs or lists inside a pair or a list? First examine the following example:

```
(cdr (car '((2 . 4) . 5))) ; only quote the outermost level
(cdr (car '((2 . 4) . 5))) ; quote the inner pair too
```

What is the difference between these forms? To see the difference, we must understand the way Scheme forms are evaluated. Scheme uses the prefix notation. Every form to be evaluated starts with a left parenthesis. The first element, or the element that immediately follows the left parenthesis, is always the operator. The operator will be compared with the operators stored in the operator table. When a match is found, Scheme will perform the operation defined for the operator.

A list and a pair also start with a left parenthesis. To let the language know that lists and pairs are not forms for evaluation and that their first elements should not be considered an operator, we use a quote prior to the left parenthesis. When Scheme sees a quote and a left parenthesis, it knows that the parenthesis does not