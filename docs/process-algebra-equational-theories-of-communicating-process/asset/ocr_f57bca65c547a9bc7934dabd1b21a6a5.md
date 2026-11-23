__ (BSP\(_\perp\) + SHD)(A):
(BSP\(_\perp\) + RSE)(A):
unary: rs, (P.A)\(_{P \in FB}\):
x, y:

| Formula | Label |
| :--- | :--- |
| P \(\Delta\) 1 = \(\perp\) | SHD1 |
| P \(\Delta\) (\(\phi \to A\)) = (\(\phi\) [true/P] \(\lor\) \(\phi\) [false/P]) * 0 | SHD2 |
| P \(\Delta\) (\(\phi * y\)) ... | SHD3 |
| ((\(\phi \land \psi\)) [true/P] ... | SHD4 |
| P \(\Delta\) (x + y) = P \(\Delta\) (rs(x) + x) . P \(\Delta\) (rs(x) + y) | SHD5 |
| rs(1) = \(\perp\) | RS1 |
| rs(0) = 0 | RS2 |
| rs(0) = 0 | RS3 |
| rs(x.a) = 0 | RS4 |
| rs(x + y) = rs(x) + rs(y) | RS5 |
| rs(\(\phi \to x\)) = \(\phi \to\) rs(x) | RS6 |
| rs(\(\phi * x\)) = \(\phi *\) rs(x) | RS7 |

Table 10.14. The process theory BSP(A) with signal hiding (with \(\phi, \psi \in \mathbf{FB}\) and P \(\in \mathbf{P}\) a propositional variable).

+   (a) \(\phi * x = (\phi * 0) + x\);
+   (b) (\(\phi * x\)) + (\(\psi * x\)) = (\(\phi \land \psi\)) * (x + y).

10.4.3 Prove Proposition 10.4.3 (Reduction to basic terms).

10.4.4 Prove that theory (BSP\(_\perp\) + RSE)(A) is a conservative ground-extension of theory (BSP\(_\perp\) + GC)(A).

10.4.5 Modify the specification of the stack in Example 10.4.5 (Stack) so that the top element is only shown when an action top is executed. Executing actions top and pop(d) on an empty stack will cause an error signal to be emitted. Give different variants of the stack, where an error leads to deadlock, or to a state of underflow from which recovery is possible by execution of a push action.

10.4.6 Show that equation \(\perp \| x = \perp\) is derivable from theory (BCP\(_\perp\) + RSE)(A, y).

10.4.7 Show that equation \(\phi * x \| y = \phi * (x \| y)\) is not derivable from theory (BCP\(_\perp\) + RSE)(A, y).

10.4.8 Prove that, for any closed (BCP\(_\perp\) + RSE)(A, y)-terms p and q and any H \(\subseteq\) A, the following identities for the root-signal operator are derivable from theory (BCP\(_\perp\) + RSE)(A, y):