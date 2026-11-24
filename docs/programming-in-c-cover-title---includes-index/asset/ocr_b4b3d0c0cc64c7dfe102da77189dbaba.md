104. The operator that cannot be applied on variables defined with register storage class specifiers is
a. sizeof
b. Address-of
c. Logical negation
d. None of these

105. While resolving name, the declaration of the name is first searched in
a. Immediate scope
b. Global scope
c. Enclosing scope
d. None of these

# Outputs and Explanations to Code Snippets

36. The value of var in main is 100
The value of var in fun is 300

Explanation:
Two things to be kept in mind while determining the output of this code snippet are:
1. Whether some declaration of the name is visible at the point of its usage. If no declaration is visible at the point of usage of the name, there will be a compilation error.
2. With which definition of the name, the present usage of the name is resolved and associated.

In the given code snippet:
1. The global declaration of the identifier var is visible inside both the functions main and fun. Hence, there will be no compilation error.
2. Since there is no local definition of the identifier var in the function main, the name var used inside the function main is resolved and associated with the global definition having value 100. This is printed and later var is modified to 300. In the function fun also, no local definition with the identifier var is present. Hence, the name var used inside the function fun is also resolved with the same global definition of var, having the changed value 300. This value is printed inside the function fun.

37. The value of var in main is 100
The value of var in fun is 50

Explanation:
In the given code snippet:
1. The global declaration of identifier var is visible inside the function main. Since there is no local definition of the identifier var in the function main, the identifier name var used inside the function main is resolved and is associated with the global definition having the value 100. This is printed and later var is modified to 300.
2. However, in the function fun, a local definition of the identifier var is present. This local definition of var shadows the global definition of the identifier var. Hence, the name var used inside the function fun is resolved with the local definition of var and not with the global definition of the identifier var. The local identifier var has the value 50. This value is printed in the function fun.

38. Compilation error: “Undefined symbol ‘var’ in function main”

Explanation:
Although the identifier var has been declared inside the function fun, it is not visible inside the body of the function main. As no declaration of the identifier var is visible at the point of its usage in the function main, there will be a compilation error.

39. The value of var in main is 100
The value of var in fun is 50