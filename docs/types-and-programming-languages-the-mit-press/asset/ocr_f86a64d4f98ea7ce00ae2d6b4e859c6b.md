The definition of System F is a straightforward extension of $\lambda_\to$, the simply typed lambda-calculus. In $\lambda_\to$, lambda-abstraction is used to abstract terms out of terms, and application is used to supply values for the abstracted parts. Since we want here a mechanism for abstracting types out of terms and filling them in later, we introduce a new form of abstraction, written $\lambda X. t$, whose parameter is a type, and a new form of application, $t [T]$, in which the argument is a type expression. We call our new abstractions *type abstractions* and the new application construct *type application* or *instantiation*.

When, during evaluation, a type abstraction meets a type application, the pair forms a redex, just as in $\lambda_\to$. We add a reduction rule

$(\lambda X. t_{12}) [T_2] \longrightarrow [X \mapsto T_2]t_{12}$ (E-TAPPTABS)

analogous to the ordinary reduction rule for abstractions and applications.

$(\lambda x: T_{11}. t_{12}) v_2 \longrightarrow [x \mapsto v_2]t_{12}$ (E-APPABS)

For example, when the *polymorphic identity function*

$\text{id} = \lambda X. \lambda x: X. x;$

is applied to Nat by writing $\text{id} [\text{Nat}]$, the result is $[X \mapsto \text{Nat}](\lambda x: X. x)$, i.e., $\lambda x: \text{Nat}. x$, the identity function on natural numbers.

Finally, we need to specify the *type* of a polymorphic abstraction. We use types like $\text{Nat} \rightarrow \text{Nat}$ for classifying ordinary functions like $\lambda x: \text{Nat}. x$; we now need a different form of “arrow type” whose domain is a type, for classifying polymorphic functions like id. Notice that, for each argument T to which it is applied, id yields a function of type $T \rightarrow T$; that is, the type of the result of id depends on the actual type that we pass it as argument. To capture this dependency, we write the type of id as $\forall X. X \rightarrow X$. The typing rules for polymorphic abstraction and application are analogous to the rules for term-level abstraction and application.

$$ \frac{\Gamma, X \vdash t_2 : T_2}{\Gamma \vdash \lambda X. t_2 : \forall X. T_2} $$ (T-TABS)

$$ \frac{\Gamma \vdash t_1 : \forall X. T_{12}}{\Gamma \vdash t_1 [T_2] : [X \mapsto T_2]T_{12}} $$ (T-TAPP)

Note that we include the type variable X in the context used by the subderivation for t. We continue the convention (5.3.4) that the names of (term or type) variables should be chosen so as to be different from all the names already bound by $\Gamma$, and that lambda-bound type variables may be renamed at will in order to satisfy this condition. (In some presentations of System F, this freshness condition is given as an explicit side condition on the T-TABS rule, instead of being built into the rules about how contexts are constructed, as we are doing here.) For the moment, the only role of type variables in contexts