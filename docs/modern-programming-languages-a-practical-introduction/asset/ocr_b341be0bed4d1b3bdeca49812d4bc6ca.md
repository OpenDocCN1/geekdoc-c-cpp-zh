```
int max(int a, int b) {
    return a>b ? a : b;
}

char max(char a, char b) {
    return a>b ? a : b;
}
```

From that point on, it would work just like overloading, as already described. All the polymorphism would be removed before the program ran. A strength of this implementation is that each definition can be optimized by the system for the particular types involved. A weakness of this implementation is that the system must make (perhaps many) similar copies of the code.

The other way to implement parametric polymorphism is for the language system to create only a single copy of the polymorphic function, which is used by all callers. This implementation avoids the problem of having to create many different copies of the polymorphic code, but it cannot be as efficient as the previous implementation since it cannot optimize the code for each instantiation of the type variables. It must generate code that is general enough to work on all types.

The statement above that there are two different ways to implement parametric polymorphism is an oversimplification. The two alternatives outlined above are two extremes; between them lie a great many variations. The development of improved implementations for parametric polymorphism is an active area of programming-language research.

# 8.5 Subtype Polymorphism

As shown in Chapter 6, a subtype is just a subset. If a function can work on any parameter in a given set, it certainly also can work on any parameter in a subset of that set. So it is natural for languages to permit a function that expects a parameter of some type t to be called with a parameter of any subtype of t. Here is an example from Pascal:

```
type
    Day = (Mon, Tue, Wed, Thu, Fri, Sat, Sun);
    Weekday = Mon..Fri;

function nextDay(D: Day): Day;
    begin
        if D=Sun then nextDay:=Mon else nextDay:=D+1
    end;
```