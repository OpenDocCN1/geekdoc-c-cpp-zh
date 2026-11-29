
separate mechanism; in nominal systems, the run-time tags are identified with the compile-time types.

A less essential, but pleasant, property of nominal systems is that they offer a natural and intuitive account of recursive types—types whose definition mentions the type itself. (We will discuss recursive types in detail in Chapter 20.) Such types are ubiquitous in serious programming, being required to describe such common structures as lists and trees, and nominal type systems support them in the most straightforward possible way: referring to List in the body of its own declaration is just as easy as referring to any other type. Indeed, even *mutually* recursive types are straightforward. We view the set of type names as being given from the beginning, so that, if the definition of type A involves the name B and the definition of B refers to A, there is no issue about “which is defined first.” Of course, recursive types can also be handled in structural type systems. Indeed, high-level languages with structural typing, such as ML, generally “bundle” recursive types with other features, so that, for the programmer, they are just as natural and easy to use as in nominal languages. But in calculi intended for more foundational purposes, such as type safety proofs, the mechanisms required to deal rigorously with recursive types can become rather heavy, especially if mutually recursive types are allowed. The fact that recursive types come essentially for free in nominal systems is a decided benefit.

Another advantage of nominal systems is that checking whether one type is a subtype of another becomes almost trivial. Of course, the compiler must still do the work of verifying that the declared subtype relations are safe, which essentially duplicates the structural subtype relation, but this work needs to be done only once per type, at the point where it is defined, rather than during every subtype check. This makes it somewhat easier to achieve good performance in typecheckers for nominal type systems. In more serious compilers, though, it is not clear that the difference between nominal and structural styles has much effect on performance, since well-engineered typecheckers for structural systems incorporate representation techniques that reduce most subtype checks to a single comparison—see page 222.

A final advantage often cited for explicit subtype declarations is that they prevent “spurious subsumption,” where the typechecker fails to reject a program that uses a value of one type where a completely different, but structurally compatible, type is expected. This point is more contentious than the ones above, since there are other—arguably better—ways of preventing spurious subsumption, for example using single-constructor datatypes (page 138) or abstract data types (Chapter 24).

Given all these advantages—especially the general usefulness of type tags and the simple treatment of recursive types—it is no surprise to find that nominal type systems are the norm in mainstream programming languages. The research literature on programming languages, on the other hand, is almost completely concerned with structural type systems. One immediate reason for this is that, at least in the absence of recursive types, structural systems are somewhat tidier and more elegant. In a structural setting, a type expression is a closed entity: it carries with it all the information that is needed to understand its meaning. In a nominal system, we are always working with respect to some global collection of type names and associated definitions. This tends to make both definitions and proofs more verbose.

A more interesting reason is that the research literature tends to focus on more advanced features—in particular, on powerful mechanisms for type abstraction (parametric polymorphism, abstract data types, user-defined type operators, functors, etc.)—and on languages such as ML and Haskell that embody these features. Unfortunately, such features do not fit very comfortably into nominal systems. A type like List(T), for example, seems irreducibly compound—there will be just one definition somewhere in the program for the constructor List, and we need to refer to this definition to see how List(T) behaves, so we cannot treat List(T) as an atomic name. A few nominal behaviors have been extended with such “generic” features (Myers, Bank, and Liskov, 1997; Agesen, Freund, and Mitchell, 1997; Bracha, Odersky, Stoutamire, and Wadler, 1998; Cartwright and Steele, 1998; Stroustrup, 1997), but the results of such extensions are no longer pure nominal systems, but somewhat complex hybrids of the two approaches. Designers of languages with advanced typing features thus tend to favor the structural approach. A full account of the relation between nominal and structural type systems remains a topic of ongoing research.

## 19.4 Definitions

We now turn to the formal definition of FJ.

### Syntax

The syntax of FJ is given in Figure 19-1. The metavariables A, B, C, D, and E range over class names; f and g range over field names; m ranges over method names; x ranges over parameter names; s and t range over terms; u and v range over values; CL ranges over class declarations; K ranges over constructor declarations; M ranges over method declarations. We assume that the set of variables includes the special variable this, but that this is never used as

| Syntax | Subtyping |
|--------|-----------|
| CL ::= class declarations: | C <: C |
| class C extends C { C f; K M; } | C <: D  D <: E<br>-----------<br>C <: E |
| K ::= constructor declarations: | |
| K(C f) { super(f); this.f=f; } | |
| M ::= method declarations: | CT(C) = class C extends D { ... } |
| C m(C x) { return t; } | ----------- |
| t ::= terms: | C <: D |
| x variable | |
| t.f field access | |
| t.m(t) method invocation | |
| new C(t) object creation | |
| (C) t cast | |
| v ::= values: | |
| new C(v) object creation | |

Figure 19-1: Featherweight Java (syntax and subtyping)

the name of an argument to a method. Instead, it is considered to be implicitly bound in every method declaration. The evaluation rule for method invocation (rule E-INVKNEW in Figure 19-3) will substitute an appropriate object for this in addition to substituting argument values for parameters.

We write f̄ as shorthand for f₁, ..., fₙ (similarly C̄, x̄, etc.) and write M̄ for M₁, ..., Mₙ (with no commas). We abbreviate operations on pairs of sequences similarly, writing "C̄ f̄" for "C₁ f₁, ..., Cₙ fₙ", where n is the length of C̄ and f̄, for the declarations "C₁ f₁; ...; Cₙ fₙ" and "this.f₁=f₁; ...; this.fₙ=fₙ." Sequences of field declarations, parameter names, and method declarations are assumed to contain no duplicate names.

The declaration class C extends D { C f; K M } introduces a class named C with superclass D. The new class has fields f̄ with types C̄, a single constructor K, and a suite of methods M̄. The instance variables declared by C are added to the ones declared by D and its superclasses, and should have names distinct from these. The methods of C, on the other hand, may either override methods with the same names that are already present in D or add new functionality special to C.

The constructor declaration C(C g, g, F f) {super(g); this.f=f;} shows how to initialize the fields of an instance of C. Its form is completely determined by the instance variable declarations of C and its superclasses: it must take exactly as many parameters as there are instance variables, and its body must consist of a call to the superclass constructor to initialize its fields from the parameters, followed by an assignment of the parameters f to the new fields of the same names declared by C. (These constraints are enforced by the typing rule for classes in Figure 19-4.) In full Java, a subclass constructor must contain a call to its superclass constructor (when the superclass constructor takes arguments); this is the reason that the constructor body here calls super to initialize the superclass's instance variables. If we did not care about making FJ a literal subset of Java, we could drop the call to super and make each constructor initialize all the instance variables directly.

The method declaration m(C g) {return t;} introduces a method named m with result type D and parameters g of types C. The body of the method is the single statement return t. The variables g are bound in t. The special variable this is also considered bound in t.

A class table CT is also considered bound in t.

A program is a pair (CT, t) of a class table and a term. To lighten the notation in what follows, we always assume a fixed class table CT.

Every class has a superclass, declared with extends. This raises a question: what is the superclass of the Object class? There are various ways to deal with this issue; the simplest one (which we adopt here) is to take Object as a distinguished class name whose definition does not appear in the class table. The auxiliary function that looks up fields in the class table is equipped with a special case for Object that returns the empty sequence of fields, denoted •. Object is also assumed to have no methods.⁴

By looking at the class table, we can read off the subtype relation between classes. We write C <: D when C is a subtype of D—i.e., subtyping is the reflexive and transitive closure of the immediate subclass relation given by the extends clauses in CT. It is defined formally in Figure 19-1.

The given class table is assumed to satisfy some sanity conditions:
- (1) CT(C) = class C ... for every C ∈ dom(CT);
- (2) Object ∉ dom(CT);
- (3) for every class name C (except Object) appearing anywhere in CT, we have C ∈ dom(CT);
- (4) there are no cycles in the subtype relation induced by CT—that is, the <: relation is antisymmetric.
