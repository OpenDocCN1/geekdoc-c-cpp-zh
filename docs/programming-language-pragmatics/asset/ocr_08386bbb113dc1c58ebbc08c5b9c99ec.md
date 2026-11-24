```
(define apply-to-L
 (lambda (f l)
   (if (null? l) '()
       (cons (f (car l)) (apply-to-L f (cdr l))))))
```

Since Scheme is dynamically typed, there is no need to specify the type of f. At run time, a Scheme implementation will announce a dynamic semantic error in `(f (car l))` if f is not a function, and in `(null? l)`, `(car l)`, or `(cdr l)` if l is not a list.

# EXAMPLE 9.22 First-class subroutines in OCaml

The code in OCaml and other ML dialects is similar, but the implementation uses inference (Section 7.2.4) to determine the types of f and l at compile time:

```
let rec apply_to_L f l =
 match l with
 | [] -> []
 | h :: t -> f h :: apply_to_L f t;;
```

# EXAMPLE 9.23 Subroutine pointers in C and C++

```
void apply_to_A(int (*f)(int), int A[], int A_size) {
 int i;
 for (i = 0; i < A_size; i++) A[i] = f(A[i]);
}
```

The syntax f (n) is used not only when f is the name of a function but also when f is a pointer to a subroutine; the pointer need not be dereferenced explicitly.

In object-oriented languages, one can approximate the behavior of a subroutine closure, even without nested subroutines, by packaging a method and its “environment” within an explicit object. We described these object closures in Section 3.6.3, noting in particular their integration with lambda expressions and the standard function class in C++11. Because they are ordinary objects, object closures require no special mechanisms to pass them as parameters or to store them in variables.

The delegates of C# extend the notion of object closures to provide type safety without the restrictions of inheritance. A delegate can be instantiated not only with a specified object method (subsuming the object closures of C++ and Java) but also with a static function (subsuming the subroutine pointers of C and C++) or with an anonymous nested delegate or lambda expression (subsuming true subroutine closures). If an anonymous delegate or lambda expression refers to objects declared in the surrounding method, then those objects have unlimited extent. Finally, as we shall see in Section 9.6.2, a C# delegate can actually contain a list of closures, in which case calling the delegate has the effect of calling all the entries on the list, in turn. (This behavior generally makes sense only when each entry has a void return type. It is used primarily when processing events.)