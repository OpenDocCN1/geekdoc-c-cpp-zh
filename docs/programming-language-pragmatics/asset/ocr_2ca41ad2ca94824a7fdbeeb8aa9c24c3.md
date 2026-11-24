```
(define simulate
  (lambda (dfa input)
    (letrec ((helper ; note that helper is tail recursive,
               ; but builds the list of moves in reverse order
               (lambda (moves d2 i)
               (let ((c (current-state d2)))
               (if (null? i) (cons c moves)
               (helper (cons c moves) (move d2 (car i)) (cdr i)))))))
      (let ((moves (helper '() dfa input)))
      (reverse (cons (if (is-final? (car moves) dfa)
                       'accept 'reject) moves))))))
; : access functions for machine description:
(define current-state car)
(define transition-function cdr)
(define final-states caddr)
(define is-final? (lambda (s dfa) (memq s (final-states dfa))))

(define move
  (lambda (dfa symbol)
    (let ((cs (current-state dfa)) (trans (transition-function dfa)))
      (list
       (if (eq? cs 'error)
           'error
           (let ((pair (assoc (list cs symbol) trans)))
             (if (pair (car pair) 'error)))) ; new start state
       trans ; same transition function
       (final-states dfa))))) ; same final states
```

Figure 11.1 Scheme program to simulate the actions of a DFA. Given a machine description and an input symbol i, function move searches for a transition labeled i from the start state to some new state s. It then returns a new machine with the same transition function and final states, but with s as its “start” state. The main function, simulate, encapsulates a tail-recursive helper function that accumulates an inverted list of moves, returning when it has consumed all input symbols. The wrapper then checks to see if the helper ended in a final state; it returns the (properly ordered) series of moves, with accept or reject at the end. The functions cadr and caddr are defined as (lambda (s) (car (cdr s))) and (lambda (s) (car (cdr (cdr s)))), respectively. Scheme provides a large collection of such abbreviations.

# ✓ CHECK YOUR UNDERSTANDING

+   1. What mathematical formalism underlies functional programming?
+   2. List several distinguishing characteristics of functional programming languages.
+   3. Briefly describe the behavior of the Lisp/Scheme read-eval-print loop.
+   4. What is a first-class value?