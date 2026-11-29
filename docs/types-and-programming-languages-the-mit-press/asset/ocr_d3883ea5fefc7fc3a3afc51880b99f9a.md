New syntactic forms

t ::= ...
   | inl t as T      tagging (left)
   | inr t as T      tagging (right)

v ::= ...
   | inl v as T      tagged value (left)
   | inr v as T      tagged value (right)

New evaluation rules

case (inl v0 as T0)
   of inl x1=>t1 | inr x2=>t2   (E-CASEINL)
   -> [x1 => v0]t1

terms:
case (inr v0 as T0)
   of inl x1=>t1 | inr x2=>t2   (E-CASEINR)
   -> [x2 => v0]t2

t1 --> t1'
inl t1 as T2 --> inl t1' as T2   (E-INL)

t1 --> t1'
inr t1 as T2 --> inr t1' as T2   (E-INR)

New typing rules

Γ |- t1 : T1                  (T-INL)
Γ |- inl t1 as T1+T2 : T1+T2

Γ |- t1 : T2                  (T-INR)
Γ |- inr t1 as T1+T2 : T1+T2

# Figure 11-10: Sums (with unique typing)

+   3. We can demand that the programmer provide an explicit annotation to indicate which type T2 is intended. This alternative is the simplest—and it is not actually as impractical as it might at first appear, since, in full-scale language designs, these explicit annotations can often be “piggybacked” on other language constructs and so made essentially invisible (we’ll come back to this point in the following section). We take this option for now.

Figure 11-10 shows the needed extensions, relative to Figure 11-9. Instead of writing just inl t or inr t, we write inl t as T or inr t as T, where T specifies the whole sum type to which we want the injected element to belong. The typing rules T-Inl and T-Inr use the declared sum type as the type of the injection, after checking that the injected term really belongs to the appropriate branch of the sum. (To avoid writing T1+T2 repeatedly in the rules, the syntax rules allow any type T to appear as an annotation on an injection. The typing rules ensure that the annotation will always be a sum type, if the injection is well typed.) The syntax for type annotations is meant to suggest the ascription construct from §11.4: in effect these annotations can be viewed as syntactically required ascriptions.