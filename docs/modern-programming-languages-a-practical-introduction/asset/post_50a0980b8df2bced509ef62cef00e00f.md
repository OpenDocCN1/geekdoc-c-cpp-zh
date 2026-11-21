
becomes zero and the loop will stop. Because the values of variables change over time, the order in which the statements of the program are executed is critical.

To most C programmers, these ideas are so elementary that they go unexamined. Of course the order of execution is critical; of course variables have current values that can be changed by assignment. But there are many languages that have no such ideas; no assignment statement, no iteration, and no concept of a changeable “current value” of a variable.

## Functional Languages

Here is the same function implemented in the language ML:

```
fun fact x =
  if x <= 0 then 1 else x * fact(x - 1);
```

This shows two of the hallmarks of functional programs: recursion and single-valued variables. Recursion is as natural to ML programmers as iteration is to C programmers.

Here is the same function in another functional language, Lisp:

```
(defun fact (x)
  (if (<= x 0) 1 (* x (fact (- x 1)))))
```

As you can see, Lisp has a unique syntax. This syntactic difference is superficial. Deep down, the Lisp fact function and the ML fact function are much more closely related to each other than they are to the C fact function: they are both written in a functional style, without assignment or iteration.

These examples look elegant compared with the C version, but the comparison is not really fair. The factorial function is exactly the sort of thing that functional languages do most naturally. There are other kinds of operations (for instance, matrix multiplication) that would show imperative languages to better advantage.

## Logic Programming Languages

If the factorial function is most natural for ML, it is perhaps least natural for Prolog. Nevertheless, here it is in Prolog:

```
fact(X,1) :-
  X =:= 1.
  !
fact(X,Fact) :-
  X > 1,
  NewX is X - 1,
  fact(NewX,NF),
  Fact is X * NF.
```

The first three lines give a rule that allows the Prolog system to conclude that the factorial of X is 1 whenever X is equal to 1. The remaining five lines give a more general way to conclude that the factorial of X is some value Fact. They say, “To prove that the factorial of X is Fact, you must do the following things: prove that X is greater than one, prove that NewX is one less than X, prove that the factorial of NewX is NF, and prove that Fact is X times NF.” Expressing a program in terms of rules about logical inference is the hallmark of logic programming. It is not particularly well suited to computing mathematical functions, but there are problem domains where it really shines, as you will see starting in Chapter 19.

## Object-Oriented Languages

In Java, the factorial function looks almost the same as in C. But Java is an object-oriented language, which means that in addition to being imperative, it also makes it easier to solve programming problems using objects. An object is a little bundle of data that knows how to do things to itself. For example, this is a Java definition for objects that hold an integer value and know how to report both that value and its factorial:

```
public class MyInt {
    private int value;
    public MyInt(int value) {
        this.value = value;
    }
    public int getValue() {
        return value;
    }
    public MyInt getFact() {
        return new MyInt(fact(value));
    }
    private int fact(int n) {
        int sofar = 1;
        while (n > 1) sofar *= n--;
        return sofar;
    }
}
```

This object-oriented example looks wordy in comparison with the others, but again, the comparison is not really fair. The object-oriented style helps keep large programs organized; it does not show to advantage on very small examples.

You have now seen examples from four language families: imperative languages (like C), functional languages (like ML), logic programming languages (like Prolog), and object-oriented languages (like Java). With a little effort, you can fit any language into one of these four categories. But these four categories are not well defined, and the best way to categorize a language is not always clear. There are plenty of languages that straddle the boundaries. There are, in fact, many categories of languages, not just these four. Languages have been variously categorized as applicative, concurrent, constraint, declarative, definitional, procedural, scripting, single-assignment, and so forth. Some modern language designs have intentionally tried to combine the features of one or more families. Such multi-paradigm languages include JavaScript, OCaml, Python, and Ruby.

Some programming languages are so unique that assigning them to a language family would be pointless. Take Forth, for example. Here is a factorial function in Forth:

```
: FACTORIAL
1 SWAP BEGIN ?DUP WHILE TUCK * SWAP 1- REPEAT ;
```

Forth is a stack-oriented language, similar to the page-oriented graphical language PostScript. The Forth word SWAP exchanges the two top elements of the stack. Forth could be called an imperative language, but it has little in common with most other imperative languages. Consider APL. Here is an APL expression to compute the factorial of X:

```
× / ⍳ X
```

APL is famous for using a large character set that includes many symbols not present on ordinary keyboards. The expression above works by expanding X into the vector of the numbers 1 through X and then multiplying them all together. (In practice, you would not write the expression that way in APL, since you could just write ! X for the factorial of X.) APL could be called a functional language, but it has little in common with most other functional languages.

## 1.3 The Odd Controversies

There are some fields of study that seem inherently controversial. Evolution, the big bang, human sexuality—any subject that makes regular appearances in the Science section of the New York Times is bound to stir up an argument. But programming languages? Our field of study rarely makes it into the popular press, and comparatively few people know or care about it. Nevertheless, and oddly enough, the study of programming languages is full of heated debates.

First of all, there are partisans for every language, eagerly defending the virtues of their favorite against all others. Some partisans of ML are at daggers drawn with partisans of Haskell. Partisans of Forth will be sorry, but not surprised, to find they are holding yet another book that neglects their favorite language. Some partisans of Prolog cannot understand why logic programming has not been universally adopted. Some partisans of Fortran are confident that theirs is the not only the first but also the most important high-level language.

Among the proponents of a particular language are heated debates of another sort. The standards for programming languages are often developed by international committees. Who are the stakeholders, and who gets to participate in such decisions? What will and will not be in the next official version of the language? The development of language standards can be astonishingly slow, complicated, and rancorous.

Of more interest to us is the frequent disagreement about basic definitions. We have already used at least one heavily debated term: object oriented. Exactly what are the properties a language must have to be considered object oriented? This book dodges the question, giving only an informal description of object-oriented languages. It generally avoids giving strict definitions for such terms for two reasons. First, it would not be completely honest to pretend there is a definition, when in fact there are many competing and conflicting definitions. Second, strict definitions wouldn't be useful; the only use for a strict definition of “object oriented” is fueling partisan debates (my language is and your language isn’t!). In the case of this book, informal descriptions are more useful. Some languages are more object oriented than others; such things are left to the reader’s judgment.²

2. In mathematical circles, a rancorous yet obscure argument is sometimes called a “frog-mouse battle.” Albert Einstein famously referred to a hot debate on the foundations of mathematics, involving the mathematicians David Hilbert and L. E. J. Brouwer, as a “Frosch-Maus-Krieg” (that is, frog-mouse battle). The term comes from an ancient and often-retold fable; it appears in the Hellenistic parody of The Iliad called Batrachomyomachia (again, frog-mouse battle). The odd controversies surrounding programming languages often have a frog-mouse-battle quality.

## 1.4 The Intriguing Evolution

People invent new languages all the time. Well, perhaps not completely new—language designers build on ideas from languages that have come before. But the designer of a new language has a free hand, since there are no issues of compatibility with existing code. Some new languages are widely used, while others languish. Used or unused, new languages can provide the ideas from which the next generation of languages develops.

A good deal of language invention is slow and incremental. Almost all languages, even relatively new ones, evolve multiple dialects. The venerable language
