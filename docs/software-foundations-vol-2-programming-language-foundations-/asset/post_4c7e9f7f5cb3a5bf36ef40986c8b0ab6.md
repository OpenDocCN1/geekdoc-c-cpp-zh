
Qed.

```
Example assert_assume_example:
  {{fun st => True}}
ASSUME (X = 1);;
X ::= X + 1;;
ASSUME (X = 2)
{{fun st => True}}.
Proof.
  (* FILL IN HERE *) Admitted.
End HoareAssertAssume.
```

(* Thu Feb 7 20:09:23 EST 2019 *)

## HOARE2

## HOARE LOGIC, PART II

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From Coq Require Import Bool.Bool.
From Coq Require Import Arith.Arith.
From Coq Require Import Arith.EqNat.
From Coq Require Import Arith.PeanoNat. Import Nat.
From Coq Require Import omega.Omega.
From PLF Require Import Hoare.
From PLF Require Import Imp.
```

### Decorated Programs

The beauty of Hoare Logic is that it is *compositional*: the structure of proofs exactly follows the structure of programs.

This suggests that we can record the essential ideas of a proof (informally, and leaving out some low-level calculational details) by “decorating” a program with appropriate assertions on each of its commands.

Such a *decorated program* carries within it an argument for its own correctness.

For example, consider the program:

```
X ::= m;;
Z ::= p;;
WHILE ~ (X = 0) DO
  Z ::= Z - 1;;
  X ::= X - 1
END
```

(Note the parameters m and p, which stand for fixed-but-arbitrary numbers. Formally, they are simply Coq variables of type nat.) Here is one possible specification for this program:

```
{{ True }}
X ::= m;;
Z ::= p;;
WHILE ~ (X = 0) DO
  Z ::= Z - 1;;
  X ::= X - 1
END
{{ Z = p - m }}
```

Here is a decorated version of the program, embodying a proof of this specification:

```
{{ True }} -->
{{ m = m }}
X ::= m;;
{{ X = m }} -->
{{ X = m  p = p }}
Z ::= p;;
{{ X = m  Z = p }} -->
{{ Z - X = p - m }}
WHILE ~ (X = 0) DO
{{ (Z - X = p - m  X != 0) }} -->
{{ (Z - 1) - (X - 1) = p - m }}
Z ::= Z - 1;;
{{ Z - (X - 1) = p - m }}
X ::= X - 1
{{ Z - X = p - m }}
END
{{ Z - X = p - m  ~(X != 0) }} -->
{{ Z = p - m }}
```

Concretely, a decorated program consists of the program text interleaved with assertions (either a single assertion or possibly two assertions separated by an implication).

To check that a decorated program represents a valid proof, we check that each individual command is locally consistent with its nearby assertions in the following sense:

- SKIP is locally consistent if its precondition and postcondition are the same:
  - `{{ P }} SKIP {{ P }}`

- The sequential composition of c1 and c2 is locally consistent (with respect to assertions P and R) if c1 is locally consistent (with respect to P and Q) and c2 is locally consistent (with respect to Q and R):
  - `{{ P }} c_1;;c_2 {{ Q }} c_2 {{ R }}`

- An assignment is locally consistent if its precondition is the appropriate substitution of its postcondition:

```
{{ P [X := a] }}
X ::= a
{{ P }}
```

- A conditional is locally consistent (with respect to assertions P and Q) if the assertions at the top of its "then" and "else" branches are exactly P  b and P  ¬b and if its "then" branch is locally consistent (with respect to P  b and Q) and its "else" branch is locally consistent (with respect to P  ¬b and Q):

```
{{ P }}
TEST b THEN
{{ P  b }}
c1
{{ Q }}
ELSE
{{ P  ¬b }}
c2
{{ Q }}
FI
{{ Q }}
```

- A while loop with precondition P is locally consistent if its postcondition is P  ¬b, if the pre- and postconditions of its body are exactly P  b and P, and if its body is locally consistent:

```
{{ P }}
WHILE b DO
{{ P  b }}
c1
{{ P }}
END
{{ P  ¬b }}
```

- A pair of assertions separated by --> is locally consistent if the first implies the second:

```
{{ P }} -->
{{ P' }}
```

This corresponds to the application of hoare_consequence, and it is the only place in a decorated program where checking whether decorations are correct is not fully mechanical and syntactic, but rather may involve logical and/or arithmetic reasoning.

These local consistency conditions essentially describe a procedure for verifying the correctness of a given proof. This verification involves checking that every single command is locally consistent with the accompanying assertions.

If we are instead interested in finding a proof for a given specification, we need to discover the right assertions. This can be done in an almost mechanical way, with the exception of finding loop invariants, which is the subject of the next section. In the remainder of this section we explain in detail how to construct decorations for several simple programs that don't involve non-trivial loop invariants.

### Example: Swapping Using Addition and Subtraction

Here is a program that swaps the values of two variables using addition and subtraction (instead of by assigning to a temporary variable).

```
X ::= X + Y;;
Y ::= X - Y;;
X ::= X - Y
```

We can prove (informally) using decorations that this program is correct — i.e., it always swaps the values of variables X and Y.

- 1. {{ X = m  Y = n }} -->
- 2. {{ ((X + Y) - ((X + Y) - Y) = n  (X + Y) - Y = m }}
  - X ::= X + Y;;
- 3. {{ X - (X - Y) = n  X - Y = m }}
  - Y ::= X - Y;;
- 4. {{ X - Y = n  Y = m }}
  - X ::= X - Y
- 5. {{ X = n  Y = m }}

These decorations can be constructed as follows:

- We begin with the undecorated program (the unnumbered lines).
- We add the specification — i.e., the outer precondition (1) and postcondition (5). In the precondition, we use parameters m and n to remember the initial values of variables X and Y so that we can refer to them in the postcondition (5).
- We work backwards, mechanically, starting from (5) and proceeding until we get to (2). At each step, we obtain the precondition of the assignment from its postcondition by substituting the assigned variable with the right-hand-side of the assignment. For instance, we obtain (4) by substituting X with X - Y in (5), and we obtain (3) by substituting Y with X - Y in (4).
- Finally, we verify that (1) logically implies (2) — i.e., that the step from (1) to (2) is a valid use of the law of consequence. For this we substitute X by m and Y by n and calculate as follows:

```
(m + n) - ((m + n) - n) = n   (m + n) - n = m
(m + n) - m = n       m = m
n = n       m = m
```

Note that, since we are working with natural numbers rather than fixed-width machine integers, we don't need to worry about the possibility of arithmetic overflow anywhere in this argument. This makes life quite a bit simpler!

### Example: Simple Conditionals

Here is a simple decorated program using conditionals:

```
(1) {{True}}
TEST X <= Y THEN
(2) {{True X <= Y}} -->
(3) {{(Y - X) + X = Y (Y - X) + Y = X}}
Z ::= Y - X
(4) {{Z + X = Y Z + Y = X}}
ELSE
(5) {{True ~(X <= Y)}} -->
(6) {{((X - Y) + X = Y (X - Y) + Y = X}}
Z ::= X - Y
(7) {{Z + X = Y Z + Y = X}}
FI
(8) {{Z + X = Y Z + Y = X}}
```

These decorations were constructed as follows:

- We start with the outer precondition (1) and postcondition (8).
- We follow the format dictated by the `hoare_if` rule and copy the postcondition (8) to (4) and (7). We conjoin the precondition (1) with the guard of the conditional to obtain (2). We conjoin (1) with the negated guard of the conditional to obtain (5).
- In order to use the assignment rule and obtain (3), we substitute `Z` by `Y - X` in (4). To obtain (6) we substitute `Z` by `X - Y` in (7).
- Finally, we verify that (2) implies (3) and (5) implies (6). Both of these implications crucially depend on the ordering of `X` and `Y` obtained from the guard. For instance, knowing that `X <= Y` ensures that subtracting `X` from `Y` and then adding back `X` produces `Y`, as required by the first disjunct of (3). Similarly, knowing that `~(X <= Y)` ensures that subtracting `Y` from `X` and then adding back `Y` produces `X`, as needed by the second disjunct of (6). Note that `n - m + m = n` does _not_ hold for arbitrary natural numbers `n` and `m` (for example, `3 - 5 + 5 = 5`).

### Exercise: 2 stars, standard (if_minus_plus_reloaded)

Fill in valid decorations for the following program:

```
{{ True }}
TEST X <= Y THEN
-->
-->
Z ::= Y - X
-->
ELSE
```
