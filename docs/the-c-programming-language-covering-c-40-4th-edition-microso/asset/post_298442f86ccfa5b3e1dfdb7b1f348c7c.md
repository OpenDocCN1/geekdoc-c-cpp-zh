
The optional argument-list (§7.5.1) provides values or variable references for the parameters of the method.

The result of evaluating an invocation-expression is classified as follows:

- If the invocation-expression invokes a method or delegate that returns void, the result is nothing. An expression that is classified as nothing is permitted only in the context of a statement-expression (§8.6) or as the body of a lambda-expression (§7.15). Otherwise, a binding-time error occurs.

- Otherwise, the result is a value of the type returned by the method or delegate.

## 7.6.5.1 Method Invocations

For a method invocation, the primary-expression of the invocation-expression must be a method group. The method group identifies the one method to invoke or the set of overloaded methods from which to choose a specific method to invoke. In the latter case, determination of the specific method to invoke is based on the context provided by the types of the arguments in the argument-list.

The binding-time processing of a method invocation of the form M(A), where M is a method group (possibly including a type-argument-list) and A is an optional argument-list, consists of the following steps:

- The set of candidate methods for the method invocation is constructed. For each method F associated with the method group M:
  - If F is nongeneric, F is a candidate when:
    - M has no type argument list, and
    - F is applicable with respect to A (§7.5.3.1).
  - If F is generic and M has no type argument list, F is a candidate when:
    - Type inference (§7.5.2) succeeds, inferring a list of type arguments for the call, and
    - Once the inferred type arguments are substituted for the corresponding method type parameters, all constructed types in the parameter list of F satisfy their constraints (§4.4.4), and the parameter list of F is applicable with respect to A (§7.5.3.1).

> **VLADIMIR RESHETNIKOV** Note that only constraints on constructed types appearing in the parameter list are checked during this step. Constraints on the generic method itself are checked later, during the final validation.

  - If F is generic and M includes a type argument list, F is a candidate when:
    - F has the same number of method type parameters as were supplied in the type argument list, and
    - Once the type arguments are substituted for the corresponding method type parameters, all constructed types in the parameter list of F satisfy their constraints (§4.4.4), and the parameter list of F is applicable with respect to A (§7.5.3.1).

- The set of candidate methods is reduced to contain only methods from the most derived types: For each method C.F in the set, where C is the type in which the method F is declared, all methods declared in a base type of C are removed from the set. Furthermore, if C is a class type other than object, all methods declared in an interface type are removed from the set. (This latter rule takes effect only when the method group was the result of a member lookup on a type parameter having an effective base class other than object and a non-empty effective interface set.)

> **VLADIMIR RESHETNIKOV** This rule implies that an applicable method from the most derived type is selected, even if a method with better parameter types exists in a base type, and even if the selected method from the most derived type will not pass the final validation. Also remember that all overrides were removed before this step, during member lookup (§7.4).

```
class Base
{
    public virtual void Foo(int x) { }
}

class Derived : Base
{
    public override void Foo(int x) { }

    static void Foo(object x) { }

    static void Main()
    {
        var d = new Derived();
        d.Foo(1);
        // Error CS0176: Member 'Derived.Foo(object)'
        // cannot be accessed with an instance reference;
        // qualify it with a type name instead
    }
}
```

- If the resulting set of candidate methods is empty, then further processing along the following steps are abandoned, and instead an attempt is made to process the invocation as an extension method invocation (§7.6.5.2). If this fails, then no applicable methods exist, and a binding-time error occurs.

- The best method of the set of candidate methods is identified using the overload resolution rules of §7.5.3. If a single best method cannot be identified, the method invocation is ambiguous, and a binding-time error occurs. When performing overload resolution, the parameters of a generic method are considered after substituting the type arguments (supplied or inferred) for the corresponding method type parameters.

- Final validation of the chosen best method is performed:
  - The method is validated in the context of the method group: If the best method is a static method, the method group must have resulted from a `simple-name` or a `member-access` through a type. If the best method is an instance method, the method group must have resulted from a `simple-name`, a `member-access` through a variable or value, or a `base-access`. If neither of these requirements is true, a binding-time error occurs.

> > **VLADIMIR RESHETNIKOV** If the best method is an instance method, and the method group has resulted from a `simple-name`, then the `simple-name` must not appear in a static context (i.e., in static members, nested types, instance fields, or field-like event initializers or constructor-initializers); otherwise, a binding-time error occurs.

  - If the best method is a generic method, the type arguments (supplied or inferred) are checked against the constraints (§4.4.4) declared on the generic method. If any type argument does not satisfy the corresponding constraint(s) on the type parameter, a binding-time error occurs.

> > **VLADIMIR RESHETNIKOV** If this check succeeds, it automatically guarantees that all constraints on all constructed types in the return type and the body of the method are also satisfied.

> > **ERIC LIPPERT** The rule described above has provoked much debate: Why does the compiler go through all the work of type inference, overload resolution, and elimination of inapplicable candidates, only to then say, "I've chosen a method that doesn't work after all"? Why not simply say that methods that don't satisfy their constraints are not even candidates? The reason is subtle but important: A fundamental design principle of C# is that the language does not second-guess the user. If the best possible choice implied by the arguments and parameter types is invalid, then either the user intended the best choice to be used but made some sort of mistake, or the user intended the compiler to choose something else. The safest thing to do is assume the former, rather than possibly guessing wrong.

Once a method has been selected and validated at binding time by the above steps, the actual runtime invocation is processed according to the rules of function member invocation described in §7.5.4.

> > **BILL WAGNER** The following paragraph is key: Extension methods cannot replace behavior defined by a type author.

The intuitive effect of the resolution rules described above is as follows: To locate the particular method invoked by a method invocation, start with the type indicated by the method invocation and proceed up the inheritance chain until at least one applicable, accessible, non-override method declaration is found. Then perform type inference and overload resolution on the set of applicable, accessible, non-override methods declared in that type and invoke the method thus selected. If no method is found, try instead to process the invocation as an extension method invocation.

> > **ERIC LIPPERT** Under this design, even if a “better” method might be found in a base class, any applicable method in a derived class gets priority. The reasoning for this design is twofold.

> First, the implementers of the derived class presumably have better information about the desired semantics of this operation on their class than the implementers of the base class did; the derived class exists because it added some functionality or specialization to the base class.

> Second, this design avoids one of the “brittle base class” family of problems. Suppose you have code that relies on a call to a method in a derived class. If overload resolution is choosing that method today, then a change to the base class tomorrow should not cause overload resolution to silently and suddenly start choosing the base class method upon recompilation.

> Of course, this scheme also introduces the opposite scenario: If you depend on overload resolution to choose a method of the base class, then someone who adds a method to a more derived class can silently change the choice overload resolution upon compilation as well. However, this “brittle derived class” problem is rarely an issue in real production code; most of the time, you want the more derived method chosen for the reasons given above.
