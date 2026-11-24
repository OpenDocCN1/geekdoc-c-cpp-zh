# Syntactic Domains

P: Program
L: Statement-list
S: Statement
E: Expression
N: Number
D: Digit
I: Identifier
A: Letter
P -> L
L -> L '; S | S
S -> I ':=' E
E -> E_1 + E_2 | E_1 - E_2 | E_1 '*' E_2
   | '(' E ')' | I | N
N -> N D | D
D -> '0' | '1' | ... | '9'
I -> IA | A
A -> 'a' | 'b' | ... | 'z'

# Semantic Domains

Domain v: Integer = {..., -2, -1, 0, 1, 2, ...}
Operations
+ : Integer x Integer -> Integer
- : Integer x Integer -> Integer
* : Integer x Integer -> Integer
Domain Env: Environment = Identifier -> Integer

# Semantic Functions

P: Program -> Environment
P[[L]] = L[[L]](Env_0)
L: Statement-list -> Environment -> Environment
L[[L_1 '; L_2]] = L[[L_2]] o L[[L_1]]
L[[S]] = S[[S]]

Figure 12.5 A denotational definition for the sample language extended with assignment statements and environments (continues)